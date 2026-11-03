# 阶段 2 TCP 接入与 epoll 就绪通知

[阶段 1](01-进程与FD交接.md) 解释了主进程怎样把已连接的 TCP socket 交给业务子进程。本阶段跟踪两类就绪通知。监听 socket 就绪时，主进程尝试接受连接。已连接 socket 可读时，业务工作线程尝试读取请求字节。

读完后，你应能根据事件和系统调用的返回值判断下一步是接受连接、读取数据、重新启用事件通知，还是移除连接。

## 1. TCP 接入和业务处理各用哪套 epoll

| 位置 | 关注的 FD | 注册的事件 | 就绪后做什么 |
| --- | --- | --- | --- |
| 主进程的 `CServer` | TCP 监听 socket | 默认 `EPOLLIN` | 调用 `CSocket::Link()` 的服务端分支，内部执行 `accept()` |
| 业务子进程的 `CEdoyunPlayerServer` | 从主进程收到的已连接 TCP socket | `EPOLLIN \| EPOLLRDHUP \| EPOLLONESHOT` | 通过 `events[i].data.fd` 找到连接状态，再判断是否读取 |

两套 epoll 分别在各自进程中创建。主进程用监听 FD 接受连接，业务子进程用已连接 FD 读写客户端数据。对照 [CServer::Init()](../src/CServer.cpp) 和 [BusinessProcess()](../src/EdoyunPlayerServer.cpp) 的注册点，各自找出等待事件的 `ThreadFunc()`。

epoll 把就绪事件交给应用。应用随后调用 `accept()`、`read()` 或 `send()`，再根据这些调用的结果决定下一步。因此，**事件表示现在可以尝试 I/O，实际接入和收发的结果要看后续调用**。 [Linux epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)

## 2. 看懂 CEpoll 包装

`CEpoll` 的实现主要在 [Epoll.h](../inc/Epoll.h)。第一遍沿下面几个方法找 Linux 接口即可。

| 项目方法 | 对应操作 | 阅读时关注什么 |
| --- | --- | --- |
| `Create()` | `epoll_create()` | 创建一个 epoll 实例，得到 epoll 自己的 FD |
| `Add(fd, data, events)` | `epoll_ctl(EPOLL_CTL_ADD)` | 注册被监控的 FD、事件掩码和应用自定义数据 |
| `WaitEvents(events, timeout)` | `epoll_wait()` | 返回本轮的事件数。调用方只处理前 `count` 项 |
| `Modify(fd, events, data)` | `epoll_ctl(EPOLL_CTL_MOD)` | 更新注册信息，也可重新启用该 FD 的事件通知 |
| `Del(fd)` | `epoll_ctl(EPOLL_CTL_DEL)` | 从 epoll 移除这条注册。socket 的关闭由持有它的对象负责 |

`epoll_event.events` 是内核返回的事件位，`epoll_event.data` 是应用注册时附带、事件到来时原样取回的数据。在接入侧，`EpollData(m_server)` 存的是监听对象指针，当前接入循环直接使用成员 `m_server`。在业务侧，`EpollData(descriptor)` 存的是业务进程的连接 FD，工作线程用它查询连接表。 [Linux epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)

两个工作循环都调用 `WaitEvents(events, 50)`，这里的 `50` 是等待超时的毫秒数。`count > 0` 处理事件，`count == 0` 继续下一轮，`count < 0` 退出当前工作循环。`CEpoll` 也把 `EINTR` 和 `EAGAIN` 转成 `0`，因此 `0` 的含义是「本轮没有事件可处理」。

## 3. 主进程：监听就绪后接受连接

在 [Socket.h](../inc/Socket.h) 中找到 `CSocket::Init()` 的服务端分支。主进程用 `SOCK_ISSERVER | SOCK_ISIP | SOCK_ISREUSE | SOCK_ISNONBLOCK` 配置监听对象。它创建 IPv4 流式 socket，设置 `SO_REUSEADDR`，调用 `bind()` 和 `listen()`，随后设为非阻塞。

```mermaid
flowchart TD
    Register["CServer::Init()<br/>创建非阻塞监听 socket，注册 EPOLLIN"]
    Wait["接入线程<br/>WaitEvents()"]
    Event{"监听事件包含 EPOLLIN？"}
    Accept["CSocket::Link()<br/>调用 accept()"]
    Result{"Link() 成功？"}
    Handoff["SendSocket()<br/>发送已连接 FD 和客户端地址"]
    Release["释放主进程的临时 client 对象<br/>发送失败则记录日志"]
    Next{"本轮还有待处理的事件？"}

    Register --> Wait
    Wait -->|取到一个事件| Event
    Event -->|否| Next
    Event -->|是| Accept --> Result
    Result -->|否| Next
    Result -->|是| Handoff --> Release --> Next
    Next -->|是| Event
    Next -->|否| Wait
```

图展示取到事件后的处理路径。监听 FD 上的 `EPOLLIN` 提醒应用尝试 `accept()`，新返回的 FD 才代表一条已连接 socket。即使监听事件已送达，另一个接入线程也可能先取走待接入连接。监听 socket 设为非阻塞，此时如果队列已空，`accept()` 立即返回 `-1`，并将 `errno` 设为 `EAGAIN` 或 `EWOULDBLOCK`。接入循环在 `Link()` 失败后继续处理后续事件。 [CServer::ThreadFunc()](../src/CServer.cpp) · [Linux accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html)

**区分两次设置非阻塞。** 在 Linux 上，`accept()` 返回的新 socket 不会继承监听 socket 的 `O_NONBLOCK`。本项目在业务子进程接管 FD 后，用 `SOCK_ISIP | SOCK_ISNONBLOCK` 调用 `Init()`，然后才把它交给业务 epoll。 [Linux accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html) · [业务连接注册点](../src/EdoyunPlayerServer.cpp)

## 4. 业务子进程：连接可读后读取字节

业务入口线程先把 `ClientState` 放进连接表，再注册 epoll。工作线程收到事件后，在 `m_clientsMutex` 保护下用 FD 查找状态，并复制一份 `shared_ptr`，随后释放锁。这样读取和解析可以在锁外执行，局部引用会保持本次处理需要的对象存活。

### 4.1 先看事件位，再看 Recv 的返回值

| 事件或注册选项 | 含义 | 当前项目的处理 |
| --- | --- | --- |
| `EPOLLIN` | FD 具备读取条件 | 调用 `Recv()`，以返回值区分读到数据、暂时无数据和连接结束 |
| `EPOLLRDHUP` | 对端关闭连接或关闭了写方向 | 若同时有 `EPOLLIN`，仍会先尝试读取。没有 `EPOLLIN` 的事件直接进入移除分支 |
| `EPOLLONESHOT` | 注册选项。事件交付后，暂停该 FD 的后续事件通知 | 请求未完成时，调用 `Modify()` 重新启用事件通知，保留该选项 |

`EPOLLIN` 和 `EPOLLRDHUP` 可以同时出现在返回的事件掩码中。业务循环先检查 `events[i].events & EPOLLIN`，因为对端结束写入时，缓冲区里仍可能有数据。`EPOLLONESHOT` 则在 `Add()` 和 `Modify()` 时设置，用来控制后续通知。 [业务接收循环](../src/EdoyunPlayerServer.cpp) · [Linux epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)

[CSocket::Recv()](../inc/Socket.h) 底层使用 `read()`。业务线程每轮给它一个 `8192` 字节的缓冲区。记住两层返回值的差异：

| 底层 `read()` 结果 | `Recv()` 的返回值 | 业务线程的动作 |
| --- | --- | --- |
| `n > 0`，可能少于缓冲区容量 | `n`，缓冲区缩到实际长度 | 追加到 `state->request`，把本次片段交给 parser |
| `-1` 且 `errno == EAGAIN` | `0` | 本轮没有新字节，继续根据现有解析状态判断下一步 |
| `0`，到达字节流末尾 | `-3` | 移除连接 |
| 被 `EINTR` 中断 | 包装层重新调用 `read()` | 等重试结果再决定 |
| 其他读错误 | `-2` | 移除连接 |

**底层 `read() == 0` 和项目里的 `Recv() == 0` 含义不同。** 前者表示读到流末尾，后者表示此次没有读到可用字节。短读也很正常，TCP 字节流不保留应用的发送或 HTTP 消息边界。

### 4.2 从一次事件追到重新启用或关闭

下面的图从业务工作线程已经取到一个连接事件开始，对应 [CEdoyunPlayerServer::ThreadFunc()](../src/EdoyunPlayerServer.cpp)。

```mermaid
flowchart TD
    Event["收到业务 epoll 事件<br/>按 data.fd 查连接表"]
    State{"找到 ClientState？"}
    Readable{"有 EPOLLIN？"}
    Read["Recv()"]
    ReadError{"返回负数？"}
    HasBytes{"返回正数？"}
    Parse["追加本次字节<br/>推进连接级 parser"]
    Invalid{"请求超限或解析错误？"}
    Complete{"parser.Complete()？"}
    FailResponse["尝试发送错误响应"]
    Response["调用已绑定的接收回调<br/>生成并尝试发送响应"]
    Rearm{"Modify() 成功重新启用事件通知？"}
    Remove["RemoveClient()<br/>先移除 epoll 注册，再擦除连接表项"]
    Next["继续处理事件"]

    Event --> State
    State -->|否| Next
    State -->|是| Readable
    Readable -->|否| Remove
    Readable -->|是| Read --> ReadError
    ReadError -->|是| Remove
    ReadError -->|否| HasBytes
    HasBytes -->|是| Parse --> Invalid
    HasBytes -->|否| Invalid
    Invalid -->|是| FailResponse --> Remove
    Invalid -->|否| Complete
    Complete -->|是| Response --> Remove
    Complete -->|否| Rearm
    Rearm -->|是| Next
    Rearm -->|否| Remove
    Remove --> Next
```

请求长度超过 `1 MiB` 或 parser 报错时，代码会尝试发送 `status: -1` 的响应并移除连接。完整请求走 `Received()`，处理完也移除连接。`RemoveClient()` 先调用 `Del()` 移除 epoll 注册，再擦除连接表项。工作线程的局部引用可能仍在，socket 随最后一个持有者释放而关闭。

## 5. 为什么半个请求需要 Modify

业务侧的注册掩码没有 `EPOLLET`，所以触发方式是默认的 LT。掩码包含 `EPOLLONESHOT`，一次事件交付后就暂停该 FD 的后续事件通知。若请求仍未完成，工作线程用 `Modify()` 重新启用事件通知，并保留 `EPOLLONESHOT`。之后，同一条或另一条工作线程都可能收到下一轮就绪事件。 [Linux epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)

把一个 HTTP 请求当成下面两次读取的输入。拆分位置只是练习假设，实际 TCP 收发可以在其他位置分段，也可能一次读齐。

| 时刻 | 业务线程读到什么 | 连接状态 | 接下来做什么 |
| --- | --- | --- | --- |
| 第一次可读 | `GET /login HTTP/1.1\r\nHost: local` | 累积了部分请求，parser 尚未完成 | 用 `Modify()` 重新启用事件通知，保留 `ClientState` |
| 第二次可读 | `host\r\n\r\n` | 收齐请求头，parser 判定请求完成 | 调用接收回调处理完整请求，之后移除连接 |

两次事件可以由不同的业务线程处理，连接表中的状态保存了解析进度。读到完整 HTTP 请求只说明格式层面的输入已经齐全，登录参数和签名还要由业务代码检查。阶段 5 会把这里的 parser 状态展开。

## 6. 发送路径和失败边界

[CSocket::Send()](../inc/Socket.h) 在循环里调用 `send()`。如果只发送了一部分，按实际发送的字节数推进偏移量，再尝试发送剩余部分。遇到 `EINTR` 会重试，遇到 `EAGAIN` 或其他发送错误则返回失败。当前业务循环随后移除连接，发送路径没有注册 `EPOLLOUT` 来等待续发。

因此要分清两个结论。`Send() == 0` 表示这段数据已全部交给内核发送，客户端是否完整收到还要从客户端侧确认。若发送途中失败，之前成功提交的部分字节仍可能到达客户端。对照 [Received() 和业务接收循环](../src/EdoyunPlayerServer.cpp)，找出发送返回值从哪一层返回，以及调用方接下来执行的动作。

## 7. 练习与自测

先用 [TestSocketAndEpoll()](../tests/components.cpp) 跟一遍本机的 `ping` / `pong`。测试先接受连接，再把**已连接 socket**注册到 epoll。找出是哪一端发送 `ping`，哪一个 FD 出现在事件里，以及客户端关闭后 `Recv()` 预期返回什么范围。监听 socket 就绪后怎样调用 `accept()`、请求未收齐时怎样重新启用事件通知，则分别用 [接入循环](../src/CServer.cpp) 和 [业务循环](../src/EdoyunPlayerServer.cpp) 推演。运行组件测试的入口见 [项目 README](../README.md#测试)。

- [ ] 能分别指出接入 epoll 和业务 epoll 注册的 FD、事件位和 `data` 类型。
- [ ] 能解释为什么监听已经就绪，非阻塞 `accept()` 仍可能失败，以及业务侧为何还要为已连接 FD 设置非阻塞。
- [ ] 能根据 `Recv()` 的返回值，区分短读、暂时无数据和对端关闭。
- [ ] 能推演一次请求分两段到达时，什么时候重新启用事件通知，什么时候执行接收回调。
- [ ] 能说清发送部分成功后遇到 `EAGAIN` 时，当前实现怎样结束这条连接。

[阶段 3](03-回调与线程池.md) 会追这些循环是怎样作为任务进入线程池的，以及连接回调和接收回调分别在哪条线程上执行。
