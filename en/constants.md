# Constants

These constants are grouped by use. Availability depends on the operating system and build options. Use `defined()` to check optional features. See [Error codes](/en/error_codes.html) for `SWOOLE_ERROR_*` values and descriptions.

**Example**

```php
<?php
echo SWOOLE_VERSION, PHP_EOL;
if (defined('SWOOLE_HAVE_ZLIB')) {
    var_dump(SWOOLE_HAVE_ZLIB);
}
foreach (get_defined_constants() as $name => $value) {
    if (str_starts_with($name, 'SWOOLE_TIMER_')) {
        echo $name, ' = ', $value, PHP_EOL;
    }
}
```

## Version and build

| Use | Constants |
|:---|:---|
| Version string and numeric ID | `SWOOLE_VERSION`, `SWOOLE_VERSION_ID` |
| Version components and suffix | `SWOOLE_EXTRA_VERSION`, `SWOOLE_MAJOR_VERSION`, `SWOOLE_MINOR_VERSION`, `SWOOLE_RELEASE_VERSION` |
| Debugging, short names, HTTP/2 and compression | `SWOOLE_DEBUG`, `SWOOLE_HAVE_BROTLI`, `SWOOLE_HAVE_COMPRESSION`, `SWOOLE_HAVE_ZLIB`, `SWOOLE_HAVE_ZSTD` (`v6.4.0`) |
| Debugging, short names, HTTP/2 and compression | `SWOOLE_USE_HTTP2`, `SWOOLE_USE_SHORTNAME` |

## Networking and events

| Use | Constants |
|:---|:---|
| IP socket types | `SWOOLE_SOCK_TCP`, `SWOOLE_SOCK_TCP6`, `SWOOLE_SOCK_UDP`, `SWOOLE_SOCK_UDP6` |
| Unix domain and raw sockets | `SWOOLE_SOCK_RAW`, `SWOOLE_SOCK_RAW6`, `SWOOLE_SOCK_UNIX_DGRAM`, `SWOOLE_SOCK_UNIX_STREAM` |
| Socket type aliases | `SWOOLE_RAW`, `SWOOLE_RAW6`, `SWOOLE_TCP`, `SWOOLE_TCP6` |
| Socket type aliases | `SWOOLE_UDP`, `SWOOLE_UDP6`, `SWOOLE_UNIX_DGRAM`, `SWOOLE_UNIX_STREAM` |
| Client mode and connection reuse flags | `SWOOLE_ASYNC`, `SWOOLE_KEEP`, `SWOOLE_SOCK_ASYNC`, `SWOOLE_SOCK_SYNC` |
| Client mode and connection reuse flags | `SWOOLE_SYNC` |
| Read and write readiness | `SWOOLE_EVENT_READ`, `SWOOLE_EVENT_WRITE` |
| Timer interval bounds in milliseconds or seconds | `SWOOLE_TIMER_MAX_MS`, `SWOOLE_TIMER_MAX_SEC`, `SWOOLE_TIMER_MIN_MS`, `SWOOLE_TIMER_MIN_SEC` |
| I/O ring modes and vector count limit | `SWOOLE_IOURING_DEFAULT`, `SWOOLE_IOURING_SQPOLL`, `SWOOLE_IOV_MAX` |

**Example**

```php
<?php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$events = SWOOLE_EVENT_READ | SWOOLE_EVENT_WRITE;
var_dump($client->type, $events);
```

## Servers and processes

| Use | Constants |
|:---|:---|
| Server modes | `SWOOLE_BASE`, `SWOOLE_PROCESS`, `SWOOLE_THREAD` |
| Results of a custom dispatch callback | `SWOOLE_DISPATCH_RESULT_CLOSE_CONNECTION`, `SWOOLE_DISPATCH_RESULT_DISCARD_PACKET`, `SWOOLE_DISPATCH_RESULT_USERFUNC_FALLBACK` |
| [Dispatch policies](/en/server/setting.html#dispatch-mode) | `SWOOLE_DISPATCH_CONCURRENT_LB`, `SWOOLE_DISPATCH_CO_CONN_LB`, `SWOOLE_DISPATCH_CO_REQ_LB`, `SWOOLE_DISPATCH_FDMOD` |
| [Dispatch policies](/en/server/setting.html#dispatch-mode) | `SWOOLE_DISPATCH_IDLE_WORKER`, `SWOOLE_DISPATCH_IPMOD`, `SWOOLE_DISPATCH_ROUND`, `SWOOLE_DISPATCH_STREAM` |
| [Dispatch policies](/en/server/setting.html#dispatch-mode) | `SWOOLE_DISPATCH_UIDMOD`, `SWOOLE_DISPATCH_USERFUNC` |
| Worker states | `SWOOLE_WORKER_BUSY`, `SWOOLE_WORKER_EXIT`, `SWOOLE_WORKER_IDLE` |
| Command targets | `SWOOLE_SERVER_COMMAND_EVENT_WORKER`, `SWOOLE_SERVER_COMMAND_MANAGER`, `SWOOLE_SERVER_COMMAND_MASTER`, `SWOOLE_SERVER_COMMAND_REACTOR_THREAD` |
| Command targets | `SWOOLE_SERVER_COMMAND_TASK_WORKER`, `SWOOLE_SERVER_COMMAND_WORKER` |
| Task flags | `SWOOLE_TASK_CALLBACK`, `SWOOLE_TASK_COROUTINE`, `SWOOLE_TASK_NONBLOCK`, `SWOOLE_TASK_NOREPLY` |
| Task flags | `SWOOLE_TASK_PEEK`, `SWOOLE_TASK_SERIALIZE`, `SWOOLE_TASK_TMPFILE`, `SWOOLE_TASK_WAITALL` |
| Interprocess communication | `SWOOLE_IPC_MSGQUEUE`, `SWOOLE_IPC_NONE`, `SWOOLE_IPC_PREEMPTIVE`, `SWOOLE_IPC_SOCKET` |
| Interprocess communication | `SWOOLE_IPC_UNIXSOCK`, `SWOOLE_IPC_UNSOCK` |
| Message queue modes | `SWOOLE_MSGQUEUE_BALANCE`, `SWOOLE_MSGQUEUE_ORIENT` |
| Lock types | `SWOOLE_MUTEX`, `SWOOLE_RWLOCK`, `SWOOLE_SPINLOCK` |

## Coroutines and channels

| Use | Constants |
|:---|:---|
| Coroutine limits | `SWOOLE_CORO_MAX_NUM_LIMIT`, `SWOOLE_DEFAULT_MAX_CORO_NUM` |
| Coroutine states | `SWOOLE_CORO_END`, `SWOOLE_CORO_INIT`, `SWOOLE_CORO_RUNNING`, `SWOOLE_CORO_WAITING` |
| Channel operation results | `SWOOLE_CHANNEL_CANCELED`, `SWOOLE_CHANNEL_CLOSED`, `SWOOLE_CHANNEL_OK`, `SWOOLE_CHANNEL_TIMEOUT` |
| Execution context at exit | `SWOOLE_EXIT_IN_COROUTINE`, `SWOOLE_EXIT_IN_SERVER` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_ALL`, `SWOOLE_HOOK_CURL`, `SWOOLE_HOOK_FILE`, `SWOOLE_HOOK_MONGODB` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_NATIVE_CURL`, `SWOOLE_HOOK_NET_FUNCTION`, `SWOOLE_HOOK_PDO_FIREBIRD`, `SWOOLE_HOOK_PDO_ODBC` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_PDO_ORACLE`, `SWOOLE_HOOK_PDO_PGSQL`, `SWOOLE_HOOK_PDO_SQLITE`, `SWOOLE_HOOK_PROC` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_SLEEP`, `SWOOLE_HOOK_SOCKETS`, `SWOOLE_HOOK_SSL`, `SWOOLE_HOOK_STDIO` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_STREAM_FUNCTION`, `SWOOLE_HOOK_STREAM_SELECT`, `SWOOLE_HOOK_TCP`, `SWOOLE_HOOK_TLS` |
| [Runtime hook](/en/coroutine/hook.html) flags | `SWOOLE_HOOK_UDG`, `SWOOLE_HOOK_UDP`, `SWOOLE_HOOK_UNIX` |

**Example**

```php
<?php
Swoole\Coroutine\run(function () {
    $channel = new Swoole\Coroutine\Channel(1);
    $channel->close();
    if ($channel->pop() === false && $channel->errCode === SWOOLE_CHANNEL_CLOSED) {
        echo "closed\n";
    }
});
```

## HTTP and WebSocket

| Use | Constants |
|:---|:---|
| [`http_compression_preferred`](/en/server/setting.html#http-compression-preferred) (`v6.4.0`) | `SWOOLE_HTTP_COMPRESS_NONE`, `SWOOLE_HTTP_COMPRESS_GZIP`, `SWOOLE_HTTP_COMPRESS_DEFLATE`, `SWOOLE_HTTP_COMPRESS_BR`, `SWOOLE_HTTP_COMPRESS_ZSTD` |
| [HTTP client failures](/en/client/http_websocket.html#statuscode) | `SWOOLE_HTTP_CLIENT_ESTATUS_CONNECT_FAILED`, `SWOOLE_HTTP_CLIENT_ESTATUS_REQUEST_TIMEOUT`, `SWOOLE_HTTP_CLIENT_ESTATUS_SEND_FAILED`, `SWOOLE_HTTP_CLIENT_ESTATUS_SERVER_RESET` |
| HTTP/2 frame types | `SWOOLE_HTTP2_TYPE_CONTINUATION`, `SWOOLE_HTTP2_TYPE_DATA`, `SWOOLE_HTTP2_TYPE_GOAWAY`, `SWOOLE_HTTP2_TYPE_HEADERS` |
| HTTP/2 frame types | `SWOOLE_HTTP2_TYPE_PING`, `SWOOLE_HTTP2_TYPE_PRIORITY`, `SWOOLE_HTTP2_TYPE_PUSH_PROMISE`, `SWOOLE_HTTP2_TYPE_RST_STREAM` |
| HTTP/2 frame types | `SWOOLE_HTTP2_TYPE_SETTINGS`, `SWOOLE_HTTP2_TYPE_WINDOW_UPDATE` |
| HTTP/2 protocol error codes | `SWOOLE_HTTP2_ERROR_CANCEL`, `SWOOLE_HTTP2_ERROR_COMPRESSION_ERROR`, `SWOOLE_HTTP2_ERROR_CONNECT_ERROR`, `SWOOLE_HTTP2_ERROR_ENHANCE_YOUR_CALM` |
| HTTP/2 protocol error codes | `SWOOLE_HTTP2_ERROR_FLOW_CONTROL_ERROR`, `SWOOLE_HTTP2_ERROR_FRAME_SIZE_ERROR`, `SWOOLE_HTTP2_ERROR_HTTP_1_1_REQUIRED`, `SWOOLE_HTTP2_ERROR_INADEQUATE_SECURITY` |
| HTTP/2 protocol error codes | `SWOOLE_HTTP2_ERROR_INTERNAL_ERROR`, `SWOOLE_HTTP2_ERROR_NO_ERROR`, `SWOOLE_HTTP2_ERROR_PROTOCOL_ERROR`, `SWOOLE_HTTP2_ERROR_REFUSED_STREAM` |
| HTTP/2 protocol error codes | `SWOOLE_HTTP2_ERROR_SETTINGS_TIMEOUT`, `SWOOLE_HTTP2_ERROR_STREAM_CLOSED` |
| Connection states | `SWOOLE_WEBSOCKET_STATUS_ACTIVE`, `SWOOLE_WEBSOCKET_STATUS_CLOSING`, `SWOOLE_WEBSOCKET_STATUS_CONNECTION`, `SWOOLE_WEBSOCKET_STATUS_HANDSHAKE` |
| Data and control opcodes | `SWOOLE_WEBSOCKET_OPCODE_BINARY`, `SWOOLE_WEBSOCKET_OPCODE_CLOSE`, `SWOOLE_WEBSOCKET_OPCODE_CONTINUATION`, `SWOOLE_WEBSOCKET_OPCODE_PING` |
| Data and control opcodes | `SWOOLE_WEBSOCKET_OPCODE_PONG`, `SWOOLE_WEBSOCKET_OPCODE_TEXT` |
| Frame flags | `SWOOLE_WEBSOCKET_FLAG_COMPRESS`, `SWOOLE_WEBSOCKET_FLAG_FIN`, `SWOOLE_WEBSOCKET_FLAG_MASK`, `SWOOLE_WEBSOCKET_FLAG_RSV1` |
| Frame flags | `SWOOLE_WEBSOCKET_FLAG_RSV2`, `SWOOLE_WEBSOCKET_FLAG_RSV3` |
| Close status codes | `SWOOLE_WEBSOCKET_CLOSE_ABNORMAL`, `SWOOLE_WEBSOCKET_CLOSE_BAD_GATEWAY`, `SWOOLE_WEBSOCKET_CLOSE_CLOSE_SERVICE_RESTART`, `SWOOLE_WEBSOCKET_CLOSE_DATA_ERROR` |
| Close status codes | `SWOOLE_WEBSOCKET_CLOSE_EXTENSION_MISSING`, `SWOOLE_WEBSOCKET_CLOSE_GOING_AWAY`, `SWOOLE_WEBSOCKET_CLOSE_MESSAGE_ERROR`, `SWOOLE_WEBSOCKET_CLOSE_MESSAGE_TOO_BIG` |
| Close status codes | `SWOOLE_WEBSOCKET_CLOSE_NORMAL`, `SWOOLE_WEBSOCKET_CLOSE_POLICY_ERROR`, `SWOOLE_WEBSOCKET_CLOSE_PROTOCOL_ERROR`, `SWOOLE_WEBSOCKET_CLOSE_SERVER_ERROR` |
| Close status codes | `SWOOLE_WEBSOCKET_CLOSE_STATUS_ERROR`, `SWOOLE_WEBSOCKET_CLOSE_TLS`, `SWOOLE_WEBSOCKET_CLOSE_TRY_AGAIN_LATER` |

## SSL/TLS

| Use | Constants |
|:---|:---|
| Encryption flags and protocol versions | `SWOOLE_SSL`, `SWOOLE_SSL_DTLS`, `SWOOLE_SSL_SSLv2`, `SWOOLE_SSL_SSLv3` |
| Encryption flags and protocol versions | `SWOOLE_SSL_TLSv1`, `SWOOLE_SSL_TLSv1_1`, `SWOOLE_SSL_TLSv1_2`, `SWOOLE_SSL_TLSv1_3` |
| Protocol methods subject to SSL library support | `SWOOLE_DTLS_CLIENT_METHOD`, `SWOOLE_DTLS_SERVER_METHOD`, `SWOOLE_SSLv23_CLIENT_METHOD`, `SWOOLE_SSLv23_METHOD` |
| Protocol methods subject to SSL library support | `SWOOLE_SSLv23_SERVER_METHOD`, `SWOOLE_SSLv3_CLIENT_METHOD`, `SWOOLE_SSLv3_METHOD`, `SWOOLE_SSLv3_SERVER_METHOD` |
| Protocol methods subject to SSL library support | `SWOOLE_TLS_CLIENT_METHOD`, `SWOOLE_TLS_METHOD`, `SWOOLE_TLS_SERVER_METHOD`, `SWOOLE_TLSv1_1_CLIENT_METHOD` |
| Protocol methods subject to SSL library support | `SWOOLE_TLSv1_1_METHOD`, `SWOOLE_TLSv1_1_SERVER_METHOD`, `SWOOLE_TLSv1_2_CLIENT_METHOD`, `SWOOLE_TLSv1_2_METHOD` |
| Protocol methods subject to SSL library support | `SWOOLE_TLSv1_2_SERVER_METHOD`, `SWOOLE_TLSv1_CLIENT_METHOD`, `SWOOLE_TLSv1_METHOD`, `SWOOLE_TLSv1_SERVER_METHOD` |

## Logging and diagnostics

| Use | Constants |
|:---|:---|
| Error message sources | `SWOOLE_STRERROR_DNS`, `SWOOLE_STRERROR_GAI`, `SWOOLE_STRERROR_SWOOLE`, `SWOOLE_STRERROR_SYSTEM` |
| Log rotation intervals | `SWOOLE_LOG_ROTATION_DAILY`, `SWOOLE_LOG_ROTATION_EVERY_MINUTE`, `SWOOLE_LOG_ROTATION_HOURLY`, `SWOOLE_LOG_ROTATION_MONTHLY` |
| Log rotation intervals | `SWOOLE_LOG_ROTATION_SINGLE` |
| Log levels | `SWOOLE_LOG_DEBUG`, `SWOOLE_LOG_ERROR`, `SWOOLE_LOG_INFO`, `SWOOLE_LOG_NONE` |
| Log levels | `SWOOLE_LOG_NOTICE`, `SWOOLE_LOG_TRACE`, `SWOOLE_LOG_WARNING` |
| Trace categories | `SWOOLE_TRACE_AIO`, `SWOOLE_TRACE_ALL`, `SWOOLE_TRACE_BUFFER`, `SWOOLE_TRACE_CARES` |
| Trace categories | `SWOOLE_TRACE_CHANNEL`, `SWOOLE_TRACE_CLIENT`, `SWOOLE_TRACE_CLOSE`, `SWOOLE_TRACE_CONN` |
| Trace categories | `SWOOLE_TRACE_CONTEXT`, `SWOOLE_TRACE_COROUTINE`, `SWOOLE_TRACE_CO_CURL`, `SWOOLE_TRACE_CO_FIREBIRD` |
| Trace categories | `SWOOLE_TRACE_CO_HTTP_SERVER`, `SWOOLE_TRACE_CO_ODBC`, `SWOOLE_TRACE_CO_ORACLE`, `SWOOLE_TRACE_CO_PGSQL` |
| Trace categories | `SWOOLE_TRACE_CO_SQLITE`, `SWOOLE_TRACE_CO_SSH2`, `SWOOLE_TRACE_EOF_PROTOCOL`, `SWOOLE_TRACE_EVENT` |
| Trace categories | `SWOOLE_TRACE_HTTP`, `SWOOLE_TRACE_HTTP2`, `SWOOLE_TRACE_HTTP_CLIENT`, `SWOOLE_TRACE_LENGTH_PROTOCOL` |
| Trace categories | `SWOOLE_TRACE_MEMORY`, `SWOOLE_TRACE_MYSQL_CLIENT`, `SWOOLE_TRACE_NORMAL`, `SWOOLE_TRACE_PHP` |
| Trace categories | `SWOOLE_TRACE_REACTOR`, `SWOOLE_TRACE_REDIS_CLIENT`, `SWOOLE_TRACE_SERVER`, `SWOOLE_TRACE_SOCKET` |
| Trace categories | `SWOOLE_TRACE_SSL`, `SWOOLE_TRACE_TABLE`, `SWOOLE_TRACE_THREAD`, `SWOOLE_TRACE_TIMER` |
| Trace categories | `SWOOLE_TRACE_WEBSOCKET`, `SWOOLE_TRACE_WORKER`, `SWOOLE_TRACE_ZLIB` |

## Class constants

| Class | Constants | Description |
|:---|:---|:---|
| `Swoole\Client`, `Swoole\Coroutine\Client` | `MSG_PEEK`, `MSG_WAITALL` | Peek at data or wait for the requested length |
| `Swoole\Client`, `Swoole\Coroutine\Client` | `MSG_OOB`, `MSG_DONTWAIT` | Out-of-band and nonblocking flags. Check platform and method support before use. |
| `Swoole\Process` | `PIPE_MASTER`, `PIPE_WORKER` | Master and worker pipe endpoints |
| `Swoole\Process` | `PIPE_READ`, `PIPE_WRITE` | Close the read or write direction of a pipe |

**Example**

```php
<?php
$constants = (new ReflectionClass(Swoole\Client::class))->getConstants();
var_dump($constants['MSG_PEEK'] ?? null);
```
