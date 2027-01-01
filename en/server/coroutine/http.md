# HTTP Coroutine Server

- `Swoole\Coroutine\Http\Server` is a lightweight, high-performance `HTTP` server implemented by `Swoole` on top of coroutines. Its biggest feature: **it allows developers to write synchronous, sequential code while achieving the high-concurrency performance of non-blocking I/O**. Under the hood, coroutines automatically suspend and resume, yielding the CPU while waiting for I/O, so a **single process can support massive numbers of connections**.

## Properties

### host

Address the server listens on.

```php
public string $host;
```

### port

Bound port. When the constructor receives `0`, read the port assigned by the OS here.

```php
public int $port;
```

### fd

File descriptor of the listening socket.

```php
public int $fd;
```

### ssl

Whether `SSL/TLS` is enabled.

```php
public bool $ssl;
```

### settings

Server options passed to `set()`.

```php
public ?array $settings;
```

### errCode

Error code reported by the underlying socket.

```php
public int $errCode;
```

### errMsg

Message associated with `errCode`.

```php
public string $errMsg;
```

**Example**

```php
<?php
Swoole\Coroutine\run(function () {
    $server = new Swoole\Coroutine\Http\Server('127.0.0.1', 0);
    $server->set(['http_parse_cookie' => true]);
    var_dump($server->host, $server->port, $server->fd, $server->ssl, $server->settings);
    $server->handle('/', function ($request, $response) {
        $response->end('OK');
    });
    if (!$server->start()) {
        var_dump($server->errCode, $server->errMsg);
    }
});
```

## Methods

### __construct

Create an `HTTP` coroutine server.

```php
public function __construct(string $host, int $port = 0, bool $ssl = false, bool $reuse_port = false)
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$host` | The IP address to listen on | Required |
| `$port` | The port to listen on, in the range `0~65535` | `0` (randomly listens on a free port) |
| `$ssl` | Whether to enable `SSL/TLS` tunnel encryption; can be set to `true` | `false` |
| `$reuse_port` | Whether to enable the port reuse feature; when enabled, multiple services can share one port; can be set to `true` | `false` |

### set

Set the runtime configuration of the `HTTP` coroutine server.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Runtime configuration of the `HTTP` coroutine server | Required |

**Return value** Returns `true` after merging the settings. The server applies them in `start()`, where invalid values may throw `Swoole\Exception`.

Call `set()` before startup. Later calls replace earlier values for the same key. Coroutine servers do not manage worker processes through `worker_num` or `task_worker_num`.

#### Request parsing and uploads {#http-parsing}

The coroutine HTTP server does not read `upload_max_filesize`.

| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#parse-http-parse-cookie -->

**Example**

```php
<?php
$server->set([
    'http_parse_post' => true,
    'http_parse_files' => true,
]);
```

#### Response compression {#set-compress}

<!-- @include: @/includes/en/settings.md#compress-http-compression -->

**Example**

```php
<?php
$server->set([
    'http_compression' => true,
    'http_compression_min_length' => 1024,
]);
```

#### Static files {#static-files}

The coroutine HTTP server supports these static file settings starting with `v6.4.0`.

<!-- @include: @/includes/en/settings.md#static-enable-static-handler -->

**Example**

```php
<?php
$server->set([
    'enable_static_handler' => true,
    'document_root' => __DIR__ . '/public',
]);
```

#### WebSocket {#ws-server}

The coroutine server upgrades connections with `upgrade()`. It does not negotiate `websocket_subprotocol` automatically. Check the protocols offered by the client and use `header()` to set the selected `Sec-WebSocket-Protocol` before `upgrade()`. Server frames do not use `websocket_mask`.

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`websocket_compression`](/en/server/setting.html#websocket-compression) | `bool` | Negotiate WebSocket compression. Requires zlib. | `false` |
<!-- @include: @/includes/en/settings.md#ws-control-frames -->

**Example**

```php
<?php
$server->set([
    'open_websocket_close_frame' => true,
]);
```

#### Socket settings {#http-socket}

The constructor sets the listening address and port. The server parses HTTP messages. Client proxies, connect timeouts and custom framing do not apply to the listener.

| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#connection-timeout -->
<!-- @include: @/includes/en/settings.md#connection-socket-buffer-size -->
| `open_tcp_nodelay` | `bool` | Set TCP_NODELAY on the listener. Accepted sockets enable it during initialization | `true` |
| `package_max_length` | `int` | Maximum combined HTTP/1 header and body size. Also limits HTTP/2 request bodies in bytes | `2097152` |
| `open_http2_protocol` | `bool` | Set the HTTP/2 negotiation flag for TLS. Cleartext HTTP/2 is detected by its connection preface | `false` |

**Example**

```php
<?php
$server->set([
    'package_max_length' => 4 * 1024 * 1024,
]);
```

#### TLS settings {#set-tls}

`ssl_host_name` and `ssl_verify_host` are client hostname checks. Use `ssl_verify_peer` and `ssl_client_cert_file` for server-side client certificate verification.

<!-- @include: @/includes/en/settings.md#tls-coroutine-server -->

**Example**

```php
<?php
$server->set([
    'open_ssl' => true,
    'ssl_cert_file' => __DIR__ . '/server.crt',
    'ssl_key_file' => __DIR__ . '/server.key',
]);
```

#### Service registration and heartbeats {#service-registration}

With `service_name` set, the server registers the service in `start()` and stops renewal when the accept loop exits.

<!-- @include: @/includes/en/settings.md#service-registration -->

#### Usage examples {#set-examples}

```php
<?php
Swoole\Coroutine\run(function () {
    $server = new Swoole\Coroutine\Http\Server('127.0.0.1', 9501);
    $server->set([
        'http_parse_cookie' => true,
        'http_compression' => true,
        'http_compression_min_length' => 1024,
        'http_compression_types' => ['text/plain'],
    ]);
    $server->handle('/', function ($request, $response) {
        $response->header('Content-Type', 'text/plain');
        $response->end(str_repeat("Hello Swoole\n", 128));
    });
    $server->start();
});
```

### handle

Register a callback function to handle HTTP requests under the path indicated by the `$pattern` parameter.

```php
public function handle(string $pattern, callable $callback): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$pattern` | Sets the `URL` path [such as `/index.html`; note that `http://domain` cannot be passed here] | Required |
| `$callback` | Callback function | Required |

**`$callback` function signature**

```php
function (Swoole\Http\Request $request, Swoole\Http\Response $response)
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$request` | The `HTTP` request object, holding information about the `HTTP` client request, including `GET`, `POST`, `COOKIE`, `Header`, etc. | Required |
| `$response` | The `HTTP` response object; call this object's methods to send the `HTTP` response | Required |

> [!WARNING]
> - The callback function must be set before [start](/en/server/coroutine/http.html#start) is executed.
> - After the server establishes a connection, it automatically creates a coroutine to execute `$callback` and handle the `HTTP` request.
> - For a `KeepAlive` persistent connection, the child coroutine keeps looping to accept new requests without exiting. Otherwise, it stops accepting requests, exits, and closes the connection.
> - When `$pattern` is set to the same path, the new setting overrides the old one. If no handler is set for the `/` root path and the requested path matches no `$pattern`, Swoole returns a `404` error.
> - `$pattern` uses string matching; wildcards and regular expressions are not supported, and matching is case-insensitive. The matching algorithm is prefix matching — for example, the url `/test111` matches the `/test` rule; once matched, matching stops and later configurations are ignored. Setting a handler for the `/` root path is recommended.

### start

Start the `HTTP` coroutine server.

```php
public function start(): bool
```

**Return value**: Returns `true` on success and `false` on failure.

### shutdown

Shut down the `HTTP` coroutine server.

```php
public function shutdown(): void
```

## Examples

```php
<?php
use Swoole\Coroutine\Http\Server;
use Swoole\Http\Request;
use Swoole\Http\Response;
use Swoole\Process;
use Swoole\Process\Pool;
use function Swoole\Coroutine\run;

$pool = new Pool(5);
$pool->set(['enable_coroutine' => true]); // Coroutines must be enabled
$pool->on('workerStart', function (Pool $pool, $workerId) {
    // $reuse_port must be set to true; otherwise multiple processes cannot listen on the same port
    $server = new Server('127.0.0.1', 9502, false, true);
    $server->handle('/', function (Request $request, Response $response) {
        $response->end("<h1>Index</h1>");
    });
    $server->handle('/test', function (Request $request, Response $response) {
        $response->end("<h1>Test</h1>");
    });
    $server->handle('/stop', function (Request $request, Response $response) use ($server) {
        $response->end("<h1>Stop</h1>");
        $server->shutdown(); // After the coroutine server exits, the child process also exits and is restarted by the master process
    });
    $server->start();
});

$pool->start();
```

## Notes

- `Swoole\Coroutine\Http\Server` runs as a **single process** by default and cannot fully utilize multi-core CPUs. For deployment in multi-core environments, it is recommended to combine it with [`Swoole\Process\Pool`](/en/process/pool.html) for multi-process management.
- `Swoole\Coroutine\Http\Server` has built-in support for `HTTP2`; there is no need to manually specify [open_http2_protocol](/en/server/setting.html#open-http2-protocol) as with the [HTTP2 server](/en/server/http.html).
