# Error codes

After a failed call, read the object's `errCode` or [swoole_last_error()](/en/functions.html#swoole-last-error), then use [swoole_strerror()](/en/functions.html#swoole-strerror) to look up the message. The tables below list extension error codes.

> [!TIP]
> Use `SWOOLE_STRERROR_SWOOLE` for extension errors and `SWOOLE_STRERROR_SYSTEM` for operating system errors. For negative HTTP client status codes see [statusCode](/en/client/http_websocket.html#statuscode).

**Example**

```php
<?php
$code = SWOOLE_ERROR_SESSION_NOT_EXIST;
echo $code, ' ', swoole_strerror($code, SWOOLE_STRERROR_SWOOLE), PHP_EOL;
```

## General errors

| Code | Constant | Meaning |
|:---|:---|:---|
| `501` | `SWOOLE_ERROR_MALLOC_FAIL` | Memory allocation failed |
| `502` | `SWOOLE_ERROR_SYSTEM_CALL_FAIL` | System call failed |
| `503` | `SWOOLE_ERROR_PHP_FATAL_ERROR` | Fatal PHP error |
| `504` | `SWOOLE_ERROR_NAME_TOO_LONG` | Name too long |
| `505` | `SWOOLE_ERROR_INVALID_PARAMS` | Invalid parameters |
| `506` | `SWOOLE_ERROR_QUEUE_FULL` | Queue full |
| `507` | `SWOOLE_ERROR_OPERATION_NOT_SUPPORT` | Unsupported operation |
| `508` | `SWOOLE_ERROR_PROTOCOL_ERROR` | Protocol error |
| `509` | `SWOOLE_ERROR_WRONG_OPERATION` | Invalid operation |
| `510` | `SWOOLE_ERROR_PHP_RUNTIME_NOTICE` | PHP runtime notice |
| `511` | `SWOOLE_ERROR_FOR_TEST` | Test error |
| `550` | `SWOOLE_ERROR_NO_PAYLOAD` | Missing payload |
| `600` | `SWOOLE_ERROR_UNDEFINED_BEHAVIOR` | Undefined behavior |
| `601` | `SWOOLE_ERROR_NOT_THREAD_SAFETY` | Operation is not thread-safe |

## Files and directories

| Code | Constant | Meaning |
|:---|:---|:---|
| `700` | `SWOOLE_ERROR_FILE_NOT_EXIST` | File not found |
| `701` | `SWOOLE_ERROR_FILE_TOO_LARGE` | File too large |
| `702` | `SWOOLE_ERROR_FILE_EMPTY` | Empty file |
| `703` | `SWOOLE_ERROR_DIR_NOT_EXIST` | Directory not found |

## DNS, addresses and signals

| Code | Constant | Meaning |
|:---|:---|:---|
| `710` | `SWOOLE_ERROR_DNSLOOKUP_DUPLICATE_REQUEST` | Duplicate DNS request |
| `711` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_FAILED` | DNS resolution failed |
| `712` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_TIMEOUT` | DNS lookup timed out |
| `713` | `SWOOLE_ERROR_DNSLOOKUP_UNSUPPORTED` | Unsupported DNS request |
| `714` | `SWOOLE_ERROR_DNSLOOKUP_NO_SERVER` | No DNS server available |
| `720` | `SWOOLE_ERROR_BAD_IPV6_ADDRESS` | Invalid IPv6 address |
| `721` | `SWOOLE_ERROR_UNREGISTERED_SIGNAL` | Unregistered signal |
| `722` | `SWOOLE_ERROR_BAD_HOST_ADDR` | Invalid host address |
| `723` | `SWOOLE_ERROR_BAD_PORT` | Invalid port |
| `724` | `SWOOLE_ERROR_BAD_SOCKET_TYPE` | Invalid socket type |

## Event loop

| Code | Constant | Meaning |
|:---|:---|:---|
| `800` | `SWOOLE_ERROR_EVENT_REMOVE_FAILED` | Failed to remove event |
| `801` | `SWOOLE_ERROR_EVENT_ADD_FAILED` | Failed to add event |
| `802` | `SWOOLE_ERROR_EVENT_UPDATE_FAILED` | Failed to update event |
| `803` | `SWOOLE_ERROR_EVENT_UNKNOWN_DATA` | Unknown event data |

## Sessions and output buffers

| Code | Constant | Meaning |
|:---|:---|:---|
| `1001` | `SWOOLE_ERROR_SESSION_CLOSED_BY_SERVER` | Server closed the connection |
| `1002` | `SWOOLE_ERROR_SESSION_CLOSED_BY_CLIENT` | Client closed the connection |
| `1003` | `SWOOLE_ERROR_SESSION_CLOSING` | Connection closing |
| `1004` | `SWOOLE_ERROR_SESSION_CLOSED` | Connection closed |
| `1005` | `SWOOLE_ERROR_SESSION_NOT_EXIST` | Session not found |
| `1006` | `SWOOLE_ERROR_SESSION_INVALID_ID` | Invalid session ID |
| `1007` | `SWOOLE_ERROR_SESSION_DISCARD_TIMEOUT_DATA` | Timed-out data discarded |
| `1008` | `SWOOLE_ERROR_SESSION_DISCARD_DATA` | Session data discarded |
| `1009` | `SWOOLE_ERROR_OUTPUT_BUFFER_OVERFLOW` | Output buffer overflow |
| `1010` | `SWOOLE_ERROR_OUTPUT_SEND_YIELD` | Send operation yielded |

## SSL/TLS

| Code | Constant | Meaning |
|:---|:---|:---|
| `1011` | `SWOOLE_ERROR_SSL_NOT_READY` | SSL not ready |
| `1012` | `SWOOLE_ERROR_SSL_CANNOT_USE_SENFILE` | sendfile unavailable on this SSL connection |
| `1013` | `SWOOLE_ERROR_SSL_EMPTY_PEER_CERTIFICATE` | Empty peer certificate |
| `1014` | `SWOOLE_ERROR_SSL_VERIFY_FAILED` | Certificate verification failed |
| `1015` | `SWOOLE_ERROR_SSL_BAD_CLIENT` | Invalid SSL client |
| `1016` | `SWOOLE_ERROR_SSL_BAD_PROTOCOL` | Invalid SSL protocol |
| `1017` | `SWOOLE_ERROR_SSL_RESET` | SSL connection reset |
| `1018` | `SWOOLE_ERROR_SSL_HANDSHAKE_FAILED` | SSL handshake failed |
| `1019` | `SWOOLE_ERROR_SSL_CREATE_CONTEXT_FAILED` | Failed to create SSL context |
| `1020` | `SWOOLE_ERROR_SSL_CREATE_SESSION_FAILED` | Failed to create SSL session |

## Packets

| Code | Constant | Meaning |
|:---|:---|:---|
| `1201` | `SWOOLE_ERROR_PACKAGE_LENGTH_TOO_LARGE` | Packet too long |
| `1202` | `SWOOLE_ERROR_PACKAGE_LENGTH_NOT_FOUND` | Packet length missing |
| `1203` | `SWOOLE_ERROR_DATA_LENGTH_TOO_LARGE` | Data too long |
| `1204` | `SWOOLE_ERROR_PACKAGE_MALFORMED_DATA` | Malformed packet |

## Tasks

| Code | Constant | Meaning |
|:---|:---|:---|
| `2001` | `SWOOLE_ERROR_TASK_PACKAGE_TOO_BIG` | Task packet too large |
| `2002` | `SWOOLE_ERROR_TASK_DISPATCH_FAIL` | Task dispatch failed |
| `2003` | `SWOOLE_ERROR_TASK_TIMEOUT` | Task timed out |

## HTTP/2

| Code | Constant | Meaning |
|:---|:---|:---|
| `3001` | `SWOOLE_ERROR_HTTP2_STREAM_ID_TOO_BIG` | Stream ID too large |
| `3002` | `SWOOLE_ERROR_HTTP2_STREAM_NO_HEADER` | Missing stream headers |
| `3003` | `SWOOLE_ERROR_HTTP2_STREAM_NOT_FOUND` | Stream not found |
| `3004` | `SWOOLE_ERROR_HTTP2_STREAM_IGNORE` | Stream ignored |
| `3005` | `SWOOLE_ERROR_HTTP2_SEND_CONTROL_FRAME_FAILED` | Failed to send control frame |
| `3006` | `SWOOLE_ERROR_HTTP2_INTERNAL_ERROR` | Internal HTTP/2 error |
| `3008` | `SWOOLE_ERROR_HTTP2_TOO_MANY_STREAMS` | Too many concurrent streams |

## Asynchronous I/O, clients and sockets

| Code | Constant | Meaning |
|:---|:---|:---|
| `4001` | `SWOOLE_ERROR_AIO_BAD_REQUEST` | Invalid asynchronous request |
| `4002` | `SWOOLE_ERROR_AIO_CANCELED` | Operation canceled |
| `4003` | `SWOOLE_ERROR_AIO_TIMEOUT` | Operation timed out |
| `5001` | `SWOOLE_ERROR_CLIENT_NO_CONNECTION` | Client not connected |
| `6001` | `SWOOLE_ERROR_SOCKET_CLOSED` | Socket closed |
| `6002` | `SWOOLE_ERROR_SOCKET_POLL_TIMEOUT` | Socket poll timed out |
| `6003` | `SWOOLE_ERROR_SOCKET_NOT_EXISTS` | Socket not found |

## SOCKS5

| Code | Constant | Meaning |
|:---|:---|:---|
| `7001` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_VERSION` | Unsupported version |
| `7002` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_METHOD` | Unsupported authentication method |
| `7003` | `SWOOLE_ERROR_SOCKS5_AUTH_FAILED` | Authentication failed |
| `7004` | `SWOOLE_ERROR_SOCKS5_SERVER_ERROR` | Proxy server error |
| `7005` | `SWOOLE_ERROR_SOCKS5_HANDSHAKE_FAILED` | Handshake failed |
| `7006` | `SWOOLE_ERROR_SOCKS5_CONNECT_FAILED` | Connection failed |

## HTTP and proxies

| Code | Constant | Meaning |
|:---|:---|:---|
| `7101` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_ERROR` | Proxy handshake error |
| `7102` | `SWOOLE_ERROR_HTTP_INVALID_PROTOCOL` | Invalid HTTP protocol |
| `7103` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_FAILED` | Proxy handshake failed |
| `7104` | `SWOOLE_ERROR_HTTP_PROXY_BAD_RESPONSE` | Invalid proxy response |
| `7105` | `SWOOLE_ERROR_HTTP_CONFLICT_HEADER` | Conflicting HTTP headers |
| `7106` | `SWOOLE_ERROR_HTTP_CONTEXT_UNAVAILABLE` | HTTP context unavailable |
| `7107` | `SWOOLE_ERROR_HTTP_COOKIE_UNAVAILABLE` | Cookie unavailable |

## WebSocket

| Code | Constant | Meaning |
|:---|:---|:---|
| `8501` | `SWOOLE_ERROR_WEBSOCKET_BAD_CLIENT` | Invalid client |
| `8502` | `SWOOLE_ERROR_WEBSOCKET_BAD_OPCODE` | Invalid opcode |
| `8503` | `SWOOLE_ERROR_WEBSOCKET_UNCONNECTED` | WebSocket not connected |
| `8504` | `SWOOLE_ERROR_WEBSOCKET_HANDSHAKE_FAILED` | Handshake failed |
| `8505` | `SWOOLE_ERROR_WEBSOCKET_PACK_FAILED` | Failed to pack frame |
| `8506` | `SWOOLE_ERROR_WEBSOCKET_UNPACK_FAILED` | Failed to unpack frame |
| `8507` | `SWOOLE_ERROR_WEBSOCKET_INCOMPLETE_PACKET` | Incomplete packet |

## Servers and workers

| Code | Constant | Meaning |
|:---|:---|:---|
| `9001` | `SWOOLE_ERROR_SERVER_MUST_CREATED_BEFORE_CLIENT` | Create the server before the client |
| `9002` | `SWOOLE_ERROR_SERVER_TOO_MANY_SOCKET` | Too many sockets |
| `9003` | `SWOOLE_ERROR_SERVER_WORKER_TERMINATED` | Worker terminated |
| `9004` | `SWOOLE_ERROR_SERVER_INVALID_LISTEN_PORT` | Invalid listening port |
| `9005` | `SWOOLE_ERROR_SERVER_TOO_MANY_LISTEN_PORT` | Too many listening ports |
| `9006` | `SWOOLE_ERROR_SERVER_PIPE_BUFFER_FULL` | Pipe buffer full |
| `9007` | `SWOOLE_ERROR_SERVER_NO_IDLE_WORKER` | No idle workers |
| `9008` | `SWOOLE_ERROR_SERVER_ONLY_START_ONE` | Only one server can start |
| `9009` | `SWOOLE_ERROR_SERVER_SEND_IN_MASTER` | Cannot send from the master process |
| `9010` | `SWOOLE_ERROR_SERVER_INVALID_REQUEST` | Invalid request |
| `9011` | `SWOOLE_ERROR_SERVER_CONNECT_FAIL` | Connection failed |
| `9012` | `SWOOLE_ERROR_SERVER_INVALID_COMMAND` | Invalid command |
| `9013` | `SWOOLE_ERROR_SERVER_IS_NOT_REGULAR_FILE` | Expected a regular file |
| `9014` | `SWOOLE_ERROR_SERVER_SEND_TO_WOKER_TIMEOUT` | Send to worker timed out |
| `9015` | `SWOOLE_ERROR_SERVER_INVALID_CALLBACK` | Invalid callback |
| `9016` | `SWOOLE_ERROR_SERVER_UNRELATED_THREAD` | Thread does not belong to this server |
| `9101` | `SWOOLE_ERROR_SERVER_WORKER_EXIT_TIMEOUT` | Worker exit timed out |
| `9102` | `SWOOLE_ERROR_SERVER_WORKER_ABNORMAL_PIPE_DATA` | Invalid worker pipe data |
| `9103` | `SWOOLE_ERROR_SERVER_WORKER_UNPROCESSED_DATA` | Worker has unprocessed data |

## Coroutines

| Code | Constant | Meaning |
|:---|:---|:---|
| `10001` | `SWOOLE_ERROR_CO_OUT_OF_COROUTINE` | Outside a coroutine |
| `10002` | `SWOOLE_ERROR_CO_HAS_BEEN_BOUND` | Resource already bound to a coroutine |
| `10003` | `SWOOLE_ERROR_CO_HAS_BEEN_DISCARDED` | Coroutine discarded |
| `10004` | `SWOOLE_ERROR_CO_MUTEX_DOUBLE_UNLOCK` | Mutex unlocked twice |
| `10005` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_LOCKED` | Blocking object locked |
| `10006` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_WAITING` | Blocking object waiting |
| `10007` | `SWOOLE_ERROR_CO_YIELD_FAILED` | Failed to yield |
| `10008` | `SWOOLE_ERROR_CO_GETCONTEXT_FAILED` | Failed to get context |
| `10009` | `SWOOLE_ERROR_CO_SWAPCONTEXT_FAILED` | Failed to switch context |
| `10010` | `SWOOLE_ERROR_CO_MAKECONTEXT_FAILED` | Failed to create context |
| `10011` | `SWOOLE_ERROR_CO_IOCPINIT_FAILED` | IOCP initialization failed |
| `10012` | `SWOOLE_ERROR_CO_PROTECT_STACK_FAILED` | Stack protection failed |
| `10013` | `SWOOLE_ERROR_CO_STD_THREAD_LINK_ERROR` | Standard thread link error |
| `10014` | `SWOOLE_ERROR_CO_DISABLED_MULTI_THREAD` | Coroutines disabled in a multithreaded context |
| `10015` | `SWOOLE_ERROR_CO_CANNOT_CANCEL` | Cannot cancel coroutine |
| `10016` | `SWOOLE_ERROR_CO_NOT_EXISTS` | Coroutine not found |
| `10017` | `SWOOLE_ERROR_CO_CANCELED` | Coroutine canceled |
| `10018` | `SWOOLE_ERROR_CO_TIMEDOUT` | Coroutine timed out |
| `10019` | `SWOOLE_ERROR_CO_SOCKET_CLOSE_WAIT` | Coroutine socket waiting to close |
