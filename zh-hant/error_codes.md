# 錯誤碼

調用失敗後，先讀取對象的 `errCode` 或 [swoole_last_error()](/zh-hant/functions.html#swoole-last-error)，再用 [swoole_strerror()](/zh-hant/functions.html#swoole-strerror) 查詢錯誤信息。以下列出 `Swoole` 擴展的錯誤碼。

> [!TIP]
> 查詢擴展錯誤時指定 `SWOOLE_STRERROR_SWOOLE`。系統錯誤使用 `SWOOLE_STRERROR_SYSTEM`。HTTP 客戶端的負數狀態碼見 [statusCode](/zh-hant/client/http_websocket.html#statuscode)。

**示例**

```php
<?php
$code = SWOOLE_ERROR_SESSION_NOT_EXIST;
echo $code, ' ', swoole_strerror($code, SWOOLE_STRERROR_SWOOLE), PHP_EOL;
```

## 通用錯誤

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `501` | `SWOOLE_ERROR_MALLOC_FAIL` | 內存分配失敗 |
| `502` | `SWOOLE_ERROR_SYSTEM_CALL_FAIL` | 系統調用失敗 |
| `503` | `SWOOLE_ERROR_PHP_FATAL_ERROR` | PHP 致命錯誤 |
| `504` | `SWOOLE_ERROR_NAME_TOO_LONG` | 名稱過長 |
| `505` | `SWOOLE_ERROR_INVALID_PARAMS` | 參數無效 |
| `506` | `SWOOLE_ERROR_QUEUE_FULL` | 隊列已滿 |
| `507` | `SWOOLE_ERROR_OPERATION_NOT_SUPPORT` | 不支持該操作 |
| `508` | `SWOOLE_ERROR_PROTOCOL_ERROR` | 協議錯誤 |
| `509` | `SWOOLE_ERROR_WRONG_OPERATION` | 操作錯誤 |
| `510` | `SWOOLE_ERROR_PHP_RUNTIME_NOTICE` | PHP 運行時提示 |
| `511` | `SWOOLE_ERROR_FOR_TEST` | 測試用錯誤 |
| `550` | `SWOOLE_ERROR_NO_PAYLOAD` | 缺少載荷 |
| `600` | `SWOOLE_ERROR_UNDEFINED_BEHAVIOR` | 未定義行為 |
| `601` | `SWOOLE_ERROR_NOT_THREAD_SAFETY` | 操作不具備線程安全性 |

## 文件與目錄

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `700` | `SWOOLE_ERROR_FILE_NOT_EXIST` | 文件不存在 |
| `701` | `SWOOLE_ERROR_FILE_TOO_LARGE` | 文件過大 |
| `702` | `SWOOLE_ERROR_FILE_EMPTY` | 文件為空 |
| `703` | `SWOOLE_ERROR_DIR_NOT_EXIST` | 目錄不存在 |

## 域名、地址與信號

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `710` | `SWOOLE_ERROR_DNSLOOKUP_DUPLICATE_REQUEST` | 重復的 DNS 查詢 |
| `711` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_FAILED` | 域名解析失敗 |
| `712` | `SWOOLE_ERROR_DNSLOOKUP_RESOLVE_TIMEOUT` | 域名解析超時 |
| `713` | `SWOOLE_ERROR_DNSLOOKUP_UNSUPPORTED` | 不支持該查詢 |
| `714` | `SWOOLE_ERROR_DNSLOOKUP_NO_SERVER` | 沒有可用的 DNS 服務器 |
| `720` | `SWOOLE_ERROR_BAD_IPV6_ADDRESS` | IPv6 地址無效 |
| `721` | `SWOOLE_ERROR_UNREGISTERED_SIGNAL` | 信號未注冊 |
| `722` | `SWOOLE_ERROR_BAD_HOST_ADDR` | 主機地址無效 |
| `723` | `SWOOLE_ERROR_BAD_PORT` | 端口無效 |
| `724` | `SWOOLE_ERROR_BAD_SOCKET_TYPE` | 套接字類型無效 |

## 事件循環

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `800` | `SWOOLE_ERROR_EVENT_REMOVE_FAILED` | 移除事件失敗 |
| `801` | `SWOOLE_ERROR_EVENT_ADD_FAILED` | 添加事件失敗 |
| `802` | `SWOOLE_ERROR_EVENT_UPDATE_FAILED` | 更新事件失敗 |
| `803` | `SWOOLE_ERROR_EVENT_UNKNOWN_DATA` | 無法識別事件數據 |

## 會話與發送緩沖區

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `1001` | `SWOOLE_ERROR_SESSION_CLOSED_BY_SERVER` | 服務器已關閉連接 |
| `1002` | `SWOOLE_ERROR_SESSION_CLOSED_BY_CLIENT` | 客戶端已關閉連接 |
| `1003` | `SWOOLE_ERROR_SESSION_CLOSING` | 連接正在關閉 |
| `1004` | `SWOOLE_ERROR_SESSION_CLOSED` | 連接已關閉 |
| `1005` | `SWOOLE_ERROR_SESSION_NOT_EXIST` | 會話不存在 |
| `1006` | `SWOOLE_ERROR_SESSION_INVALID_ID` | 會話編號無效 |
| `1007` | `SWOOLE_ERROR_SESSION_DISCARD_TIMEOUT_DATA` | 丟棄超時數據 |
| `1008` | `SWOOLE_ERROR_SESSION_DISCARD_DATA` | 丟棄會話數據 |
| `1009` | `SWOOLE_ERROR_OUTPUT_BUFFER_OVERFLOW` | 輸出緩沖區溢出 |
| `1010` | `SWOOLE_ERROR_OUTPUT_SEND_YIELD` | 發送操作讓出執行權 |

## SSL/TLS

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `1011` | `SWOOLE_ERROR_SSL_NOT_READY` | SSL 尚未就緒 |
| `1012` | `SWOOLE_ERROR_SSL_CANNOT_USE_SENFILE` | 當前 SSL 連接無法使用 sendfile |
| `1013` | `SWOOLE_ERROR_SSL_EMPTY_PEER_CERTIFICATE` | 對端證書為空 |
| `1014` | `SWOOLE_ERROR_SSL_VERIFY_FAILED` | 證書驗證失敗 |
| `1015` | `SWOOLE_ERROR_SSL_BAD_CLIENT` | 無效的 SSL 客戶端 |
| `1016` | `SWOOLE_ERROR_SSL_BAD_PROTOCOL` | SSL 協議錯誤 |
| `1017` | `SWOOLE_ERROR_SSL_RESET` | SSL 連接被重置 |
| `1018` | `SWOOLE_ERROR_SSL_HANDSHAKE_FAILED` | SSL 握手失敗 |
| `1019` | `SWOOLE_ERROR_SSL_CREATE_CONTEXT_FAILED` | 創建 SSL 上下文失敗 |
| `1020` | `SWOOLE_ERROR_SSL_CREATE_SESSION_FAILED` | 創建 SSL 會話失敗 |

## 數據包

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `1201` | `SWOOLE_ERROR_PACKAGE_LENGTH_TOO_LARGE` | 數據包長度超出限制 |
| `1202` | `SWOOLE_ERROR_PACKAGE_LENGTH_NOT_FOUND` | 未找到包長度 |
| `1203` | `SWOOLE_ERROR_DATA_LENGTH_TOO_LARGE` | 數據長度超出限制 |
| `1204` | `SWOOLE_ERROR_PACKAGE_MALFORMED_DATA` | 數據包格式錯誤 |

## 異步任務

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `2001` | `SWOOLE_ERROR_TASK_PACKAGE_TOO_BIG` | 任務數據包過大 |
| `2002` | `SWOOLE_ERROR_TASK_DISPATCH_FAIL` | 投遞任務失敗 |
| `2003` | `SWOOLE_ERROR_TASK_TIMEOUT` | 任務超時 |

## HTTP/2

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `3001` | `SWOOLE_ERROR_HTTP2_STREAM_ID_TOO_BIG` | 流編號超出限制 |
| `3002` | `SWOOLE_ERROR_HTTP2_STREAM_NO_HEADER` | 流缺少頭部 |
| `3003` | `SWOOLE_ERROR_HTTP2_STREAM_NOT_FOUND` | 找不到指定的流 |
| `3004` | `SWOOLE_ERROR_HTTP2_STREAM_IGNORE` | 忽略該流 |
| `3005` | `SWOOLE_ERROR_HTTP2_SEND_CONTROL_FRAME_FAILED` | 發送控制幀失敗 |
| `3006` | `SWOOLE_ERROR_HTTP2_INTERNAL_ERROR` | HTTP/2 內部錯誤 |
| `3008` | `SWOOLE_ERROR_HTTP2_TOO_MANY_STREAMS` | 並發流過多 |

## 異步 I/O、客戶端與套接字

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `4001` | `SWOOLE_ERROR_AIO_BAD_REQUEST` | 無效的異步 I/O 請求 |
| `4002` | `SWOOLE_ERROR_AIO_CANCELED` | 異步操作已取消 |
| `4003` | `SWOOLE_ERROR_AIO_TIMEOUT` | 異步操作超時 |
| `5001` | `SWOOLE_ERROR_CLIENT_NO_CONNECTION` | 客戶端尚未連接 |
| `6001` | `SWOOLE_ERROR_SOCKET_CLOSED` | 套接字已關閉 |
| `6002` | `SWOOLE_ERROR_SOCKET_POLL_TIMEOUT` | 等待套接字事件超時 |
| `6003` | `SWOOLE_ERROR_SOCKET_NOT_EXISTS` | 套接字不存在 |

## SOCKS5

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `7001` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_VERSION` | 不支持該版本 |
| `7002` | `SWOOLE_ERROR_SOCKS5_UNSUPPORT_METHOD` | 不支持該認證方式 |
| `7003` | `SWOOLE_ERROR_SOCKS5_AUTH_FAILED` | 認證失敗 |
| `7004` | `SWOOLE_ERROR_SOCKS5_SERVER_ERROR` | 代理服務器出錯 |
| `7005` | `SWOOLE_ERROR_SOCKS5_HANDSHAKE_FAILED` | 握手失敗 |
| `7006` | `SWOOLE_ERROR_SOCKS5_CONNECT_FAILED` | 連接失敗 |

## HTTP 與代理

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `7101` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_ERROR` | 代理握手出錯 |
| `7102` | `SWOOLE_ERROR_HTTP_INVALID_PROTOCOL` | HTTP 協議無效 |
| `7103` | `SWOOLE_ERROR_HTTP_PROXY_HANDSHAKE_FAILED` | 代理握手失敗 |
| `7104` | `SWOOLE_ERROR_HTTP_PROXY_BAD_RESPONSE` | 代理響應無效 |
| `7105` | `SWOOLE_ERROR_HTTP_CONFLICT_HEADER` | HTTP 頭部沖突 |
| `7106` | `SWOOLE_ERROR_HTTP_CONTEXT_UNAVAILABLE` | HTTP 上下文不可用 |
| `7107` | `SWOOLE_ERROR_HTTP_COOKIE_UNAVAILABLE` | Cookie 不可用 |

## WebSocket

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `8501` | `SWOOLE_ERROR_WEBSOCKET_BAD_CLIENT` | 客戶端無效 |
| `8502` | `SWOOLE_ERROR_WEBSOCKET_BAD_OPCODE` | 操作碼無效 |
| `8503` | `SWOOLE_ERROR_WEBSOCKET_UNCONNECTED` | 未建立 WebSocket 連接 |
| `8504` | `SWOOLE_ERROR_WEBSOCKET_HANDSHAKE_FAILED` | 握手失敗 |
| `8505` | `SWOOLE_ERROR_WEBSOCKET_PACK_FAILED` | 幀打包失敗 |
| `8506` | `SWOOLE_ERROR_WEBSOCKET_UNPACK_FAILED` | 幀解包失敗 |
| `8507` | `SWOOLE_ERROR_WEBSOCKET_INCOMPLETE_PACKET` | 數據包不完整 |

## 服務器與工作進程

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `9001` | `SWOOLE_ERROR_SERVER_MUST_CREATED_BEFORE_CLIENT` | 需先於客戶端創建服務器 |
| `9002` | `SWOOLE_ERROR_SERVER_TOO_MANY_SOCKET` | 套接字數量過多 |
| `9003` | `SWOOLE_ERROR_SERVER_WORKER_TERMINATED` | 工作進程已終止 |
| `9004` | `SWOOLE_ERROR_SERVER_INVALID_LISTEN_PORT` | 監聽端口無效 |
| `9005` | `SWOOLE_ERROR_SERVER_TOO_MANY_LISTEN_PORT` | 監聽端口過多 |
| `9006` | `SWOOLE_ERROR_SERVER_PIPE_BUFFER_FULL` | 管道緩沖區已滿 |
| `9007` | `SWOOLE_ERROR_SERVER_NO_IDLE_WORKER` | 沒有空閑工作進程 |
| `9008` | `SWOOLE_ERROR_SERVER_ONLY_START_ONE` | 只能啟動一個服務器 |
| `9009` | `SWOOLE_ERROR_SERVER_SEND_IN_MASTER` | 主進程不能執行該發送操作 |
| `9010` | `SWOOLE_ERROR_SERVER_INVALID_REQUEST` | 請求無效 |
| `9011` | `SWOOLE_ERROR_SERVER_CONNECT_FAIL` | 連接失敗 |
| `9012` | `SWOOLE_ERROR_SERVER_INVALID_COMMAND` | 命令無效 |
| `9013` | `SWOOLE_ERROR_SERVER_IS_NOT_REGULAR_FILE` | 目標不是普通文件 |
| `9014` | `SWOOLE_ERROR_SERVER_SEND_TO_WOKER_TIMEOUT` | 向工作進程發送數據超時 |
| `9015` | `SWOOLE_ERROR_SERVER_INVALID_CALLBACK` | 回調函數無效 |
| `9016` | `SWOOLE_ERROR_SERVER_UNRELATED_THREAD` | 當前線程不屬於該服務器 |
| `9101` | `SWOOLE_ERROR_SERVER_WORKER_EXIT_TIMEOUT` | 工作進程退出超時 |
| `9102` | `SWOOLE_ERROR_SERVER_WORKER_ABNORMAL_PIPE_DATA` | 工作進程管道數據異常 |
| `9103` | `SWOOLE_ERROR_SERVER_WORKER_UNPROCESSED_DATA` | 工作進程仍有未處理的數據 |

## 協程

| 錯誤碼 | 常量 | 說明 |
|:---|:---|:---|
| `10001` | `SWOOLE_ERROR_CO_OUT_OF_COROUTINE` | 當前不在協程內 |
| `10002` | `SWOOLE_ERROR_CO_HAS_BEEN_BOUND` | 資源已綁定協程 |
| `10003` | `SWOOLE_ERROR_CO_HAS_BEEN_DISCARDED` | 協程已被丟棄 |
| `10004` | `SWOOLE_ERROR_CO_MUTEX_DOUBLE_UNLOCK` | 重復釋放互斥鎖 |
| `10005` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_LOCKED` | 阻塞對象已鎖定 |
| `10006` | `SWOOLE_ERROR_CO_BLOCK_OBJECT_WAITING` | 阻塞對象正在等待 |
| `10007` | `SWOOLE_ERROR_CO_YIELD_FAILED` | 掛起協程失敗 |
| `10008` | `SWOOLE_ERROR_CO_GETCONTEXT_FAILED` | 獲取上下文失敗 |
| `10009` | `SWOOLE_ERROR_CO_SWAPCONTEXT_FAILED` | 切換上下文失敗 |
| `10010` | `SWOOLE_ERROR_CO_MAKECONTEXT_FAILED` | 創建上下文失敗 |
| `10011` | `SWOOLE_ERROR_CO_IOCPINIT_FAILED` | 初始化 IOCP 失敗 |
| `10012` | `SWOOLE_ERROR_CO_PROTECT_STACK_FAILED` | 設置棧保護失敗 |
| `10013` | `SWOOLE_ERROR_CO_STD_THREAD_LINK_ERROR` | 標準線程鏈接錯誤 |
| `10014` | `SWOOLE_ERROR_CO_DISABLED_MULTI_THREAD` | 多線程環境下禁用協程 |
| `10015` | `SWOOLE_ERROR_CO_CANNOT_CANCEL` | 無法取消協程 |
| `10016` | `SWOOLE_ERROR_CO_NOT_EXISTS` | 協程不存在 |
| `10017` | `SWOOLE_ERROR_CO_CANCELED` | 協程已取消 |
| `10018` | `SWOOLE_ERROR_CO_TIMEDOUT` | 協程超時 |
| `10019` | `SWOOLE_ERROR_CO_SOCKET_CLOSE_WAIT` | 協程套接字等待關閉 |
