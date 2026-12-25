# EPlayerServer

EPlayerServer 是一个 Linux C++17 HTTP 登录服务。主进程接收 TCP 连接，业务子进程接管连接并处理登录，日志子进程把日志写入 `log/`。项目提供登录校验接口。

- `inc/` 和 `src/` 保存服务实现，`third_party/` 包含 http-parser、JsonCpp 和 SQLite。
- `tests/` 包含组件测试和 MySQL 集成测试，`examples/fd_demo.cpp` 是文件描述符传递示例。
- 阅读[项目架构与设计](docs/项目架构与设计.md)，了解一次登录经过哪些进程和线程。按阶段学习源码可参考[学习总计划](docs/学习总计划.md)。

## 构建

在 Linux 或 WSL 的项目根目录执行。以 Ubuntu 22.04 为例，项目需要支持 C++17 的编译器、CMake 3.22 或更新版本、OpenSSL 和 MySQL 客户端开发库。

```bash
sudo apt install build-essential cmake libssl-dev libmysqlclient-dev
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug &&
    cmake --build build -j2
```

示例使用 VS Code 工作区当前配置的生成器。CMake 会检查 `~/.local/opt/eplayer-mysql-deps/usr`。使用自定义 MySQL 客户端安装位置时，在配置命令中追加 `-DEPLAYER_MYSQL_ROOT=/安装前缀`。

## VS Code 与 clangd

在 Windows 的 VS Code 中安装 WSL 扩展，通过 **WSL: Reopen Folder in WSL** 打开项目，并将 clangd 扩展安装到 WSL。Ubuntu 中可通过 `sudo apt install clangd` 安装服务端。工作区从 WSL 的 PATH 查找 `clangd`。

CMake 在**配置**阶段就会生成 `compile_commands.json`。只需要代码跳转时，可直接运行 **CMake: Configure**，或执行 [构建](#构建)中的 `cmake -S . -B build ...` 配置命令。若要用单独的目录生成索引参数，可在安装 Ninja（Ubuntu 包名 `ninja-build`）后执行：

```bash
cmake -S . -B build/clangd -G Ninja -DCMAKE_BUILD_TYPE=Debug &&
    cp build/clangd/compile_commands.json build/compile_commands.json
```

[.clangd](.clangd) 从 `build/compile_commands.json` 读取参数。项目搬迁或新增源文件后，重新配置，再运行 `clangd --check=src/main.cpp` 验证解析。VS Code 中可执行 **clangd: Restart language server** 刷新索引。

若 CMake 报告 `CMakeCache.txt` 或 `CMakeLists.txt` 的路径来自旧工作区，先把旧的 `build/` 重命名到一个未使用的 `build-*` 备份目录，再用当前 Linux 路径重新配置。若仅 clangd 跳转异常，检查 `build/compile_commands.json` 中的 `file` 是否指向当前源码，`directory` 是否为本次配置所用的构建目录。

## 本机数据库和启动

默认连接 `127.0.0.1:3306`，数据库为 `edoyun`。先在 MySQL 中创建数据库，并给应用账号授予连接、建表和查询所需的权限。

```sql
CREATE DATABASE IF NOT EXISTS edoyun CHARACTER SET utf8mb4;
```

将 `.env.example` 复制为 `.env`，填写 `EPLAYER_DB_USER` 和 `EPLAYER_DB_PASSWORD`，按需调整主机、端口和数据库名。本机已有 `.env` 时直接编辑。该文件已被 Git 忽略，含空格或 shell 特殊字符的值用单引号包围。

在项目根目录启动。若使用其他构建目录，将 `server_bin` 改为对应的可执行文件路径。日志路径以启动目录为准。

```bash
(
    server_bin=./build/EPlayerServer
    set -a
    source ./.env || exit 1
    set +a
    exec "$server_bin" --host 127.0.0.1 --port 9999 --workers 4
)
```

不传参数时，服务监听 `0.0.0.0:9999`，业务线程数为 `4`。可用 `--help` 查看参数。数据库连接成功后，服务会自动创建缺失的 `edoyunLogin_user_mysql` 表，账号数据需要自行导入。按 Ctrl+C 停止服务。

## 启动检查

服务启动后，可在另一个终端检查进程、监听端口和 HTTP 响应。使用其他端口时，同步修改下面的端口。

```bash
ps -C EPlayerServer -o pid,ppid,nlwp,stat,args
ss -ltnp 'sport = :9999'
curl -i --max-time 5 'http://127.0.0.1:9999/login'
```

正常启动后，进程列表中应能看到主进程及其两个直接子进程。不带参数的 `GET /login` 预期返回 HTTP `200` 和 JSON `status: -6`，用于确认 HTTP 处理路径。要验证成功登录，使用下节的请求参数和测试账号。

若服务在监听前退出，先看启动错误。日志初始化失败时检查当前目录下 `log/` 的权限和 `server.sock` 是否被另一实例占用。业务初始化失败时检查 MySQL 配置和建表权限。如果子进程已就绪，再检查监听地址和端口。

## 登录接口

请求格式为 `GET /login?time=时间戳&salt=随机值&user=用户名&sign=签名`，参数需要 URL 编码。签名按项目协议计算 `MD5(time + key + user_password + salt)`，结果为 32 位十六进制字符串。`key` 可通过 `EPLAYER_SIGN_KEY` 设置。

响应使用 HTTP `200`。JSON 的 `status` 为 `0` 表示成功，`message` 为 `success`。业务失败时 `status` 为负数。

## 调试与格式化

在 VS Code 中选择 **EPlayerServer (GDB)** 并按 F5。调试配置会构建 Debug 目标并加载 `.env`。默认跟踪主进程。要调试登录处理，可以在业务进程启动后附加到它，或在 GDB 中跳过第一次日志进程的 fork，再用 `follow-fork-mode child` 跟踪业务子进程。

格式遵循 [.clang-format](.clang-format)，由工作区配置的 clangd 提供保存格式化。

## 测试

构建后运行组件测试：

```bash
ctest --test-dir build --output-on-failure
```

组件测试覆盖 HTTP 分段解析、URL 解码、MD5、FD 传递、socket、epoll、线程池、日志和 SQLite。未设置 `EPLAYER_TEST_MYSQL_PORT` 时，组件测试会跳过 MySQL 用例。

安装 `mysql` 和 `mysqld` 后可运行集成测试。若使用其他构建目录，传入对应的服务二进制文件。

```bash
python3 tests/integration.py build/EPlayerServer
```

默认情况下，脚本在临时目录启动专用 MySQL 实例，并验证 MySQL 增删改查和事务、登录成功与失败、中文用户名、SQL 转义、分段 HTTP、并发登录和子进程退出。临时测试数据在脚本退出时清理。
