# 阶段 5 用分段请求复习 HTTP

[阶段 4](04-日志链路.md) 看到一次读取可能只拿到一段日志字节。回到业务连接，同样的问题变成：TCP 上收到的几个片段，怎样组成一条完整 HTTP 请求？本阶段跟踪 `ClientState`、`CHttpParser` 和 `UrlParser`，一直走到登录参数被提取出来。

学完后，你应能用一条具体请求解释两次读取之间保存了什么、何时调用接收回调，以及为什么 HTTP 解析完成后仍可能返回登录失败。

## 1. 先读懂这条 HTTP 请求

下面是本章使用的请求示例。代码块用换行展示结构，实际发送时，请求行和每个请求头字段都以 `\r\n` 结尾。请求头之后还有一个空行。

```http
GET /login?user=hello%20world&salt=a%2Bb HTTP/1.1
Host: localhost

```

| 组成 | 示例 | 本章要看什么 |
| --- | --- | --- |
| 请求行 | `GET /login?user=hello%20world&salt=a%2Bb HTTP/1.1` | 方法是 `GET`，请求目标包含路径和查询串 |
| 请求头 | `Host: localhost` | 字段名和值可能在任意字节处被拆开 |
| 空行 | 最后一个请求头字段的换行加上空行，合起来是 `\r\n\r\n` | 标记请求头结束 |
| 请求体 | 此示例没有请求体 | 如果带有请求体，读完请求头后还要判断请求体是否收齐 |

这是 HTTP/1.1 的结构边界。TCP 提供字节流，`Recv()` 只告诉你这次读到了多少字节。示例特意省略了 `time` 和 `sign`，可以观察解析与参数提取，也可以在源码中推演参数校验失败，无需进入用户查询。 [HTTP/1.1 消息格式](https://www.rfc-editor.org/rfc/rfc9112.html#section-2.1)

## 2. 连接级状态怎样跨两次读取保存

在 [ClientState](../inc/EdoyunPlayerServer.h) 里找到这两项：

| 状态 | 保存内容 | 谁使用 |
| --- | --- | --- |
| `request` | 当前连接累计收到的原始请求字节 | 请求完整后，作为接收回调的输入 |
| `parser` | 第三方 parser 的解析进度，以及已解析的 URL、请求头和请求体 | 每次收到新字节后推进，用 `Errno()` 和 `Complete()` 判断下一步 |

[业务线程的接收循环](../src/EdoyunPlayerServer.cpp) 只有在 `Recv()` 返回正数时才执行：

```cpp
state->request += chunk;
state->parser.Parser(chunk);
```

`request` 保存截至本轮收到的全部原始字节，连接级 parser 每轮只处理**新增的片段**。下一次事件即使由另一条工作线程处理，也会通过连接 FD 找到同一个 `ClientState`，继续使用原有解析进度。

把示例拆成两次读取：

| 第几次读取 | 假定读到的字节 | parser 状态 | 业务线程接下来做什么 |
| --- | --- | --- | --- |
| 第一次 | `GET /login?user=hello%20world&salt=a%2Bb HTTP/1.1\r\nHost: local` | `Errno() == 0`，`Complete() == false` | 保留状态，调用 `Modify()` 重新启用事件通知 |
| 第二次 | `host\r\n\r\n` | `Errno() == 0`，`Complete() == true`，`Host` 已拼成 `localhost` | 把累计的 `request` 交给接收回调，之后移除连接 |

```mermaid
sequenceDiagram
    participant Worker as 处理本轮事件的工作线程
    participant State as 同一个 ClientState
    participant Parser as 连接级 CHttpParser

    Worker->>State: 追加第一段原始字节
    Worker->>Parser: Parser(第一段)
    Parser-->>Worker: 返回本次解析处理的字节数
    Worker->>Worker: 请求未超限、解析未报错且尚未完整，调用 Modify() 重新启用事件通知
    Note over Worker,State: 下一轮事件可以由另一条工作线程处理
    Worker->>State: 追加第二段原始字节
    Worker->>Parser: Parser(第二段)
    Parser->>Parser: OnMessageComplete() 设置完成标记
    Parser-->>Worker: 返回本次解析处理的字节数
    Worker->>Worker: 检查请求已完成，调用 Received() 并传入累计字节
    Worker->>Worker: RemoveClient()
```

图中的两段是为了练习指定的读取结果。两次客户端发送可能被一次读取合并，也可能被拆成更多次读取。工作线程在**请求未超限、解析未报错且请求尚未完整**时重新启用事件通知，与客户端调用了几次发送无关。

## 3. C 回调怎样更新 C++ 对象

[CHttpParser](../inc/HttpParser.h) 把第三方 `http_parser` 的 C 状态和项目自己的字符串放在同一个 C++ 对象里。跟 [HttpParser.cpp](../src/HttpParser.cpp) 时，按下面的顺序：

1. 构造函数以 `HTTP_REQUEST` 初始化 parser，把 `m_parser.data` 指向当前对象，并在 `m_settings` 里登记静态回调。
2. `Parser(data)` 把本次片段的指针和长度传给 `http_parser_execute()`。返回值是本次解析处理的字节数，是否完整要单独查看 `Complete()`。
3. 库调用静态回调时会传回 `http_parser*`。包装层用 `parser->data` 找回对应的 `CHttpParser`，再调用它的成员函数。

例如，静态的 `OnHeaderValue()` 会调用同名成员函数，把新字节追加到当前请求头字段的值中。

| 成员回调 | 这段实现做什么 |
| --- | --- |
| `OnMessageBegin()` | 清空上一条消息的数据与完成标记 |
| `OnUrl()`、`OnBody()` | 按 `at` 和 `length` 追加片段 |
| `OnHeaderField()` | 追加字段名片段。若上一次在处理值，先清空旧字段名 |
| `OnHeaderValue()` | 把值片段追加到 `m_HeaderValues[m_lastField]` |
| `OnHeadersComplete()` | 返回 `0`。完成标记在下一项所述的回调中设置 |
| `OnMessageComplete()` | 把 `m_complete` 置为 `true` |

本章的 `Host` 值先追加 `local`，下一轮再追加 `host`。第三方 parser 保留了正在读取字段值的状态，项目包装器保存了字段名和已读字符。对于 [TestHttp()](../tests/components.cpp) 中带 `Content-Length: 5` 的示例，可以在读完请求头时停一下，确认还要收到请求体 `hello` 才算解析完成。 [HTTP/1.1 消息体长度规则](https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3)

## 4. 完整之后为什么还要再解析一次

`ThreadFunc()` 里的连接级 parser 用于决定**何时把请求交给业务**。它把累计的原始字节传给 `Received(client, request)`。随后 [CEdoyunPlayerServer::HttpParser()](../src/EdoyunPlayerServer.cpp) 创建一个新的局部 `CHttpParser`，用完整字节重新解析，取得方法和请求目标。

| 位置 | 接收的输入 | 用解析结果做什么 |
| --- | --- | --- |
| `ThreadFunc()` | 每次新读到的 `chunk` | 识别半包、解析错误和消息完成 |
| `Received()` 调用的 `HttpParser()` | 累计的 `state->request` | 检查 HTTP 方法、解析目标、提取登录参数 |

这是当前回调接口选择的边界。回调接收的是原始字节，第二次解析用来获得业务所需的字段。当前服务在处理后移除连接，并在响应中写入 `Connection: close`。

**上面的推演以一条请求为前提。** `OnMessageComplete()` 把完成标记设为 `true`，下一条消息触发 `OnMessageBegin()` 时又会清空上一条的字段，并把标记重置为 `false`。以两条可连续解析的 HTTP/1.1 请求为例：

- 一次传入两条完整请求，`Complete()` 为 `true`，`Url()` 保留第二条请求的目标。
- 第一条完整，第二条已开始但只读到一半，`Complete()` 会是 `false`，即使第一条已经解析完成。

`ThreadFunc()` 在本轮解析结束后只检查一次 `Complete()`，并把累计字节整体交给接收回调。这个实现没有把同一连接中的多条请求分别排队处理。 [解析回调](../src/HttpParser.cpp) · [业务接收循环](../src/EdoyunPlayerServer.cpp)

## 5. 从请求目标得到登录参数

`CHttpParser::Url()` 返回请求行中的目标。在本例中，它是 `/login?user=hello%20world&salt=a%2Bb`。业务代码在前面拼接 `http://127.0.0.1`，把结果作为完整 URL 字符串交给 [UrlParser](../src/HttpParser.cpp)。这一步只构造待解析的字符串。

```mermaid
flowchart TD
    Target["parser.Url()<br/>取出请求目标"]
    Build["拼上 http://127.0.0.1"]
    Parts["http_parser_parse_url()<br/>识别 scheme、host、path、query 等字段"]
    Route["路径去掉开头的斜杠<br/>解码后得到 login"]
    Query["查询串先按 & 分组<br/>再按每组首个等号区分键和值"]
    Values["分别解码键和值<br/>填入参数映射"]

    Target --> Build --> Parts
    Parts --> Route --> Query --> Values
```

这里的拆分顺序很重要。先按原始查询串里的 `&` 和 `=` 找到边界，再解码各个字段。这样 `%26` 还原出来的 `&` 会留在参数值中。按 [Decode()](../src/HttpParser.cpp) 的实现，对照这些输入：

| 输入 | 当前实现得到什么 |
| --- | --- |
| `user=hello%20world` | `user` 为 `hello world` |
| `salt=a%2Bb` | `salt` 为 `a+b` |
| `user=hello+world` | `user` 为 `hello world`，这是本项目的 `+` 处理规则 |
| `user=a%26b` | `user` 为 `a&b`，保留在同一个值里 |
| `user=%GG` | 解码失败。项目也拒绝截断的百分号编码和 `%00` |

从 [业务检查](../src/EdoyunPlayerServer.cpp) 继续追。当前路径要求方法是 `GET`，解码后的路由是 `login`。随后取出 `time`、`salt`、`user` 和 `sign`。读取不存在的键时，`UrlParser::operator[]` 返回空 `Buffer`。本例缺少 `time` 和 `sign`，因而在查询数据库之前返回 `-6`。 [URI 百分号编码规则](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.1)

## 6. 分清还没读完、解析失败和业务失败

| 场景 | 源码判断 | 当前路径 |
| --- | --- | --- |
| 请求仍不完整 | `Recv()` 返回非负值，累计请求字节数不超过 `1 MiB`，且 `parser.Errno() == 0`、`parser.Complete() == false` | 调用 `Modify()`。成功时重新启用事件通知，失败时移除连接 |
| 收到坏请求，或累计字节超过 `1 MiB` | `parser.Errno()` 非零，或累计长度超过上限 | 尝试发送 `MakeResponse(-1)`，然后移除连接 |
| 只读到半个请求，对端已关闭 | 读到 EOF 时，`Recv()` 返回负数 | 移除连接，不进入接收回调 |
| HTTP 消息完整，但方法、URL 或参数不符 | 接收回调进入业务检查 | 生成相应的负数业务状态，尝试发送响应并移除连接 |

完整性和错误状态要一起看。业务循环先查超限和 parser 错误，再查消息是否完成。比如本章请求的 HTTP 格式完整，但业务结果仍是 HTTP `200` 中的 JSON `status: -6`。返回码与签名细节留到阶段 7。

## 7. 练习与自测

先做 parser 层的推演。参照 [TestHttp()](../tests/components.cpp) 把本章请求分别切在 `Host` 的值和请求目标内部，记录每次调用后 `Errno()`、`Complete()` 及最后的 `Url()`。现有组件测试还把一个 POST 请求逐字节传给 parser，并验证复制一个解析尚未完成的 parser 后，副本能继续解析请求头。

再做服务层的推演。把同样的片段代入 `ThreadFunc()`，标记哪一轮只更新 parser、哪一轮调用 `Modify()`，以及哪一轮执行 `Received()`。对照 [集成测试的分段发送场景](../tests/integration.py)，它每次提交最多 7 个字节并验证最终登录成功。一次发送对应多少次读取仍由 TCP 和调度决定。运行测试的入口见 [项目 README](../README.md#测试)。

- [ ] 能区分一次 `Recv()`、一次 parser 调用和一条完整 HTTP 请求。
- [ ] 能说出 `ClientState::request` 与 `ClientState::parser` 各保存什么。
- [ ] 能从静态回调追到成员回调，解释请求头的字段名和值为何能跨片段拼接。
- [ ] 能区分半包、解析失败、断开和登录参数错误四种路径。
- [ ] 能解释为什么查询串要先拆分再解码，并从示例读出 `user` 和 `salt` 的值。

[阶段 6](06-用户查询.md) 从 `url["user"]` 接着读，跟踪解码后的用户名怎样变成查询条件，查询结果又怎样映射回 C++ 字段。
