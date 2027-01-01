# 错误码

调用失败后，先读取对象的 `errCode` 或 [swoole_last_error()](/zh/functions.html#swoole-last-error)，再用 [swoole_strerror()](/zh/functions.html#swoole-strerror) 查询错误信息。以下列出 `Swoole` 扩展的错误码。

> [!TIP]
> 查询扩展错误时指定 `SWOOLE_STRERROR_SWOOLE`。系统错误使用 `SWOOLE_STRERROR_SYSTEM`。HTTP 客户端的负数状态码见 [statusCode](/zh/client/http_websocket.html#statuscode)。

**示例**

```php
<?php
$code = SWOOLE_ERROR_SESSION_NOT_EXIST;
echo $code, ' ', swoole_strerror($code, SWOOLE_STRERROR_SWOOLE), PHP_EOL;
```

## 通用错误

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `501` | `SWOOLE_ERROR_MALLOC_FAIL` | 内存分配失败 |
| `502` | `SWOOLE_ERROR_SYSTEM_CALL_FAIL` | 系统调用失败 |
| `503` | `SWOOLE_ERROR_PHP_FATAL_ERROR` | PHP 致命错误 |
| `504` | `SWOOLE_ERROR_NAME_TOO_LONG` | 名称过长 |
| `505` | `SWOOLE_ERROR_INVALID_PARAMS` | 参数无效 |
| `506` | `SWOOLE_ERROR_QUEUE_FULL` | 队列已满 |
| `507` | `SWOOLE_ERROR_OPERATION_NOT_SUPPORT` | 不支持该操作 |
| `508` | `SWOOLE_ERROR_PROTOCOL_ERROR` | 协议错误 |
| `509` | `SWOOLE_ERROR_WRONG_OPERATION` | 操作错误 |
| `510` | `SWOOLE_ERROR_PHP_RUNTIME_NOTICE` | PHP 运行时提示 |
| `511` | `SWOOLE_ERROR_FOR_TEST` | 测试用错误 |
| `550` | `SWOOLE_ERROR_NO_PAYLOAD` | 缺少载荷 |
| `600` | `SWOOLE_ERROR_UNDEFINED_BEHAVIOR` | 未定义行为 |
| `601` | `SWOOLE_ERROR_NOT_THREAD_SAFETY` | 操作不具备线程安全性 |

## 文件与目录

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `700` | `SWOOLE_ERROR_FILE_NOT_EXIST` | 文件不存在 |
| `701` | `SWOOLE_ERROR_FILE_TOO_LARGE` | 文件过大 |
| `702` | `SWOOLE_ERROR_FILE_EMPTY` | 文件为空 |
| `703` | `SWOOLE_ERROR_DIR_NOT_EXIST` | 目录不存在 |

## 域名、地址与信号

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `710` | `SWOOLE_ERROR_DNSLOOKUP_DUPLICATE_REQUEST` | 重复的 DNS 查询 |
| `711` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_FAILED` | 域名解析失败 |
| `712` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_TIMEOUT` | 域名解析超时 |
| `713` | `SWOOLE_ERROR_DNSLOOKUP_UNSUPPORTED` | 不支持该查询 |
| `714` | `SWOOLE_ERROR_DNSLOOKUP_NO_SERVER` | 没有可用的 DNS 服务器 |
| `720` | `SWOOLE_ERROR_BAD_IPV6_ADDRESS` | IPv6 地址无效 |
| `721` | `SWOOLE_ERROR_UNREGISTERED_SIGNAL` | 信号未注册 |
| `722` | `SWOOLE_ERROR_BAD_HOST_ADDR` | 主机地址无效 |
| `723` | `SWOOLE_ERROR_BAD_PORT` | 端口无效 |
| `724` | `SWOOLE_ERROR_BAD_SOCKET_TYPE` | 套接字类型无效 |

## 事件循环

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `800` | `SWOOLE_ERROR_EVENT_REMOVE_FAILED` | 移除事件失败 |
| `801` | `SWOOLE_ERROR_EVENT_ADD_FAILED` | 添加事件失败 |
| `802` | `SWOOLE_ERROR_EVENT_UPDATE_FAILED` | 更新事件失败 |
| `803` | `SWOOLE_ERROR_EVENT_UNKNOWN_DATA` | 无法识别事件数据 |

## 会话与发送缓冲区

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `1001` | `SWOOLE_ERROR_SESSION_CLOSED_BY_SERVER` | 服务器已关闭连接 |
| `1002` | `SWOOLE_ERROR_SESSION_CLOSED_BY_CLIENT` | 客户端已关闭连接 |
| `1003` | `SWOOLE_ERROR_SESSION_CLOSING` | 连接正在关闭 |
| `1004` | `SWOOLE_ERROR_SESSION_CLOSED` | 连接已关闭 |
| `1005` | `SWOOLE_ERROR_SESSION_NOT_EXIST` | 会话不存在 |
| `1006` | `SWOOLE_ERROR_SESSION_INVALID_ID` | 会话编号无效 |
| `1007` | `SWOOLE_ERROR_SESSION_DISCARD_TIMEOUT_DATA` | 丢弃超时数据 |
| `1008` | `SWOOLE_ERROR_SESSION_DISCARD_DATA` | 丢弃会话数据 |
| `1009` | `SWOOLE_ERROR_OUTPUT_BUFFER_OVERFLOW` | 输出缓冲区溢出 |
| `1010` | `SWOOLE_ERROR_OUTPUT_SEND_YIELD` | 发送操作让出执行权 |

## SSL/TLS

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `1011` | `SWOOLE_ERROR_SSL_NOT_READY` | SSL 尚未就绪 |
| `1012` | `SWOOLE_ERROR_SSL_CANNOT_USE_SENFILE` | 当前 SSL 连接无法使用 sendfile |
| `1013` | `SWOOLE_ERROR_SSL_EMPTY_PEER_CERTIFICATE` | 对端证书为空 |
| `1014` | `SWOOLE_ERROR_SSL_VERIFY_FAILED` | 证书验证失败 |
| `1015` | `SWOOLE_ERROR_SSL_BAD_CLIENT` | 无效的 SSL 客户端 |
| `1016` | `SWOOLE_ERROR_SSL_BAD_PROTOCOL` | SSL 协议错误 |
| `1017` | `SWOOLE_ERROR_SSL_RESET` | SSL 连接被重置 |
| `1018` | `SWOOLE_ERROR_SSL_HANDSHAKE_FAILED` | SSL 握手失败 |
| `1019` | `SWOOLE_ERROR_SSL_CREATE_CONTEXT_FAILED` | 创建 SSL 上下文失败 |
| `1020` | `SWOOLE_ERROR_SSL_CREATE_SESSION_FAILED` | 创建 SSL 会话失败 |

## 数据包

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `1201` | `SWOOLE_ERROR_PACKAGE_LENGTH_TOO_LARGE` | 数据包长度超出限制 |
| `1202` | `SWOOLE_ERROR_PACKAGE_LENGTH_NOT_FOUND` | 未找到包长度 |
| `1203` | `SWOOLE_ERROR_DATA_LENGTH_TOO_LARGE` | 数据长度超出限制 |
| `1204` | `SWOOLE_ERROR_PACKAGE_MALFORMED_DATA` | 数据包格式错误 |

## 异步任务

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `2001` | `SWOOLE_ERROR_TASK_PACKAGE_TOO_BIG` | 任务数据包过大 |
| `2002` | `SWOOLE_ERROR_TASK_DISPATCH_FAIL` | 投递任务失败 |
| `2003` | `SWOOLE_ERROR_TASK_TIMEOUT` | 任务超时 |

## HTTP/2

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `3001` | `SWOOLE_ERROR_HTTP2_STREAM_ID_TOO_BIG` | 流编号超出限制 |
| `3002` | `SWOOLE_ERROR_HTTP2_STREAM_NO_HEADER` | 流缺少头部 |
| `3003` | `SWOOLE_ERROR_HTTP2_STREAM_NOT_FOUND` | 找不到指定的流 |
| `3004` | `SWOOLE_ERROR_HTTP2_STREAM_IGNORE` | 忽略该流 |
| `3005` | `SWOOLE_ERROR_HTTP2_SEND_CONTROL_FRAME_FAILED` | 发送控制帧失败 |
| `3006` | `SWOOLE_ERROR_HTTP2_INTERNAL_ERROR` | HTTP/2 内部错误 |
| `3008` | `SWOOLE_ERROR_HTTP2_TOO_MANY_STREAMS` | 并发流过多 |

## 异步 I/O、客户端与套接字

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `4001` | `SWOOLE_ERROR_AIO_BAD_REQUEST` | 无效的异步 I/O 请求 |
| `4002` | `SWOOLE_ERROR_AIO_CANCELED` | 异步操作已取消 |
| `4003` | `SWOOLE_ERROR_AIO_TIMEOUT` | 异步操作超时 |
| `5001` | `SWOOLE_ERROR_CLIENT_NO_CONNECTION` | 客户端尚未连接 |
| `6001` | `SWOOLE_ERROR_SOCKET_CLOSED` | 套接字已关闭 |
| `6002` | `SWOOLE_ERROR_SOCKET_POLL_TIMEOUT` | 等待套接字事件超时 |
| `6003` | `SWOOLE_ERROR_SOCKET_NOT_EXISTS` | 套接字不存在 |

## SOCKS5

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `7001` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_VERSION` | 不支持该版本 |
| `7002` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_METHOD` | 不支持该认证方式 |
| `7003` | `SWOOLE_ERROR_SOCKS5_AUTH_FAILED` | 认证失败 |
| `7004` | `SWOOLE_ERROR_SOCKS5_SERVER_ERROR` | 代理服务器出错 |
| `7005` | `SWOOLE_ERROR_SOCKS5_HANDSHAKE_FAILED` | 握手失败 |
| `7006` | `SWOOLE_ERROR_SOCKS5_CONNECT_FAILED` | 连接失败 |

## HTTP 与代理

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `7101` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_ERROR` | 代理握手出错 |
| `7102` | `SWOOLE_ERROR_HTTP_INVALID_PROTOCOL` | HTTP 协议无效 |
| `7103` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_FAILED` | 代理握手失败 |
| `7104` | `SWOOLE_ERROR_HTTP_PROXY_BAD_RESPONSE` | 代理响应无效 |
| `7105` | `SWOOLE_ERROR_HTTP_CONFLICT_HEADER` | HTTP 头部冲突 |
| `7106` | `SWOOLE_ERROR_HTTP_CONTEXT_UNAVAILABLE` | HTTP 上下文不可用 |
| `7107` | `SWOOLE_ERROR_HTTP_COOKIE_UNAVAILABLE` | Cookie 不可用 |

## WebSocket

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `8501` | `SWOOLE_ERROR_WEBSOCKET_BAD_CLIENT` | 客户端无效 |
| `8502` | `SWOOLE_ERROR_WEBSOCKET_BAD_OPCODE` | 操作码无效 |
| `8503` | `SWOOLE_ERROR_WEBSOCKET_UNCONNECTED` | 未建立 WebSocket 连接 |
| `8504` | `SWOOLE_ERROR_WEBSOCKET_HANDSHAKE_FAILED` | 握手失败 |
| `8505` | `SWOOLE_ERROR_WEBSOCKET_PACK_FAILED` | 帧打包失败 |
| `8506` | `SWOOLE_ERROR_WEBSOCKET_UNPACK_FAILED` | 帧解包失败 |
| `8507` | `SWOOLE_ERROR_WEBSOCKET_INCOMPLETE_PACKET` | 数据包不完整 |

## 服务器与工作进程

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `9001` | `SWOOLE_ERROR_SERVER_MUST_CREATED_BEFORE_CLIENT` | 需先于客户端创建服务器 |
| `9002` | `SWOOLE_ERROR_SERVER_TOO_MANY_SOCKET` | 套接字数量过多 |
| `9003` | `SWOOLE_ERROR_SERVER_WORKER_TERMINATED` | 工作进程已终止 |
| `9004` | `SWOOLE_ERROR_SERVER_INVALID_LISTEN_PORT` | 监听端口无效 |
| `9005` | `SWOOLE_ERROR_SERVER_TOO_MANY_LISTEN_PORT` | 监听端口过多 |
| `9006` | `SWOOLE_ERROR_SERVER_PIPE_BUFFER_FULL` | 管道缓冲区已满 |
| `9007` | `SWOOLE_ERROR_SERVER_NO_IDLE_WORKER` | 没有空闲工作进程 |
| `9008` | `SWOOLE_ERROR_SERVER_ONLY_START_ONE` | 只能启动一个服务器 |
| `9009` | `SWOOLE_ERROR_SERVER_SEND_IN_MASTER` | 主进程不能执行该发送操作 |
| `9010` | `SWOOLE_ERROR_SERVER_INVALID_REQUEST` | 请求无效 |
| `9011` | `SWOOLE_ERROR_SERVER_CONNECT_FAIL` | 连接失败 |
| `9012` | `SWOOLE_ERROR_SERVER_INVALID_COMMAND` | 命令无效 |
| `9013` | `SWOOLE_ERROR_SERVER_IS_NOT_REGULAR_FILE` | 目标不是普通文件 |
| `9014` | `SWOOLE_ERROR_SERVER_SEND_TO_WOKER_TIMEOUT` | 向工作进程发送数据超时 |
| `9015` | `SWOOLE_ERROR_SERVER_INVALID_CALLBACK` | 回调函数无效 |
| `9016` | `SWOOLE_ERROR_SERVER_UNRELATED_THREAD` | 当前线程不属于该服务器 |
| `9101` | `SWOOLE_ERROR_SERVER_WORKER_EXIT_TIMEOUT` | 工作进程退出超时 |
| `9102` | `SWOOLE_ERROR_SERVER_WORKER_ABNORMAL_PIPE_DATA` | 工作进程管道数据异常 |
| `9103` | `SWOOLE_ERROR_SERVER_WORKER_UNPROCESSED_DATA` | 工作进程仍有未处理的数据 |

## 协程

| 错误码 | 常量 | 说明 |
|:---|:---|:---|
| `10001` | `SWOOLE_ERROR_CO_OUT_OF_COROUTINE` | 当前不在协程内 |
| `10002` | `SWOOLE_ERROR_CO_HAS_BEEN_BOUND` | 资源已绑定协程 |
| `10003` | `SWOOLE_ERROR_CO_HAS_BEEN_DISCARDED` | 协程已被丢弃 |
| `10004` | `SWOOLE_ERROR_CO_MUTEX_DOUBLE_UNLOCK` | 重复释放互斥锁 |
| `10005` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_LOCKED` | 阻塞对象已锁定 |
| `10006` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_WAITING` | 阻塞对象正在等待 |
| `10007` | `SWOOLE_ERROR_CO_YIELD_FAILED` | 挂起协程失败 |
| `10008` | `SWOOLE_ERROR_CO_GETCONTEXT_FAILED` | 获取上下文失败 |
| `10009` | `SWOOLE_ERROR_CO_SWAPCONTEXT_FAILED` | 切换上下文失败 |
| `10010` | `SWOOLE_ERROR_CO_MAKECONTEXT_FAILED` | 创建上下文失败 |
| `10011` | `SWOOLE_ERROR_CO_IOCPINIT_FAILED` | 初始化 IOCP 失败 |
| `10012` | `SWOOLE_ERROR_CO_PROTECT_STACK_FAILED` | 设置栈保护失败 |
| `10013` | `SWOOLE_ERROR_CO_STD_THREAD_LINK_ERROR` | 标准线程链接错误 |
| `10014` | `SWOOLE_ERROR_CO_DISABLED_MULTI_THREAD` | 多线程环境下禁用协程 |
| `10015` | `SWOOLE_ERROR_CO_CANNOT_CANCEL` | 无法取消协程 |
| `10016` | `SWOOLE_ERROR_CO_NOT_EXISTS` | 协程不存在 |
| `10017` | `SWOOLE_ERROR_CO_CANCELED` | 协程已取消 |
| `10018` | `SWOOLE_ERROR_CO_TIMEDOUT` | 协程超时 |
| `10019` | `SWOOLE_ERROR_CO_SOCKET_CLOSE_WAIT` | 协程套接字等待关闭 |
