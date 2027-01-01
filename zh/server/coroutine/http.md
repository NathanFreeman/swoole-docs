# HTTP 协程服务器

- `Swoole\Coroutine\Http\Server` 是 `Swoole` 基于协程实现的轻量级高性能 `HTTP` 服务器。它最大的特点是：**允许开发者以同步顺序的代码风格，获得非阻塞 I/O 的高并发性能**。底层通过协程的自动挂起与恢复，在等待 I/O 时让出 CPU，从而在**单进程内即可支撑海量连接**。

## 属性

### host

服务器监听的地址。

```php
public string $host;
```

### port

实际监听端口。构造时传入 `0`，可从这里读取系统分配的端口。

```php
public int $port;
```

### fd

监听套接字的文件描述符。

```php
public int $fd;
```

### ssl

是否启用了 `SSL/TLS`。

```php
public bool $ssl;
```

### settings

通过 `set()` 传入的服务器配置。

```php
public ?array $settings;
```

### errCode

底层套接字操作失败时记录的错误码。

```php
public int $errCode;
```

### errMsg

与 `errCode` 对应的错误信息。

```php
public string $errMsg;
```

**示例**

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

## 方法

### __construct

创建一个 `HTTP` 协程服务器。

```php
public function __construct(string $host, int $port = 0, bool $ssl = false, bool $reuse_port = false)
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$host` | 监听的 IP 地址 | 必填 |
| `$port` | 监听端口，取值 `0~65535` | `0`（随机监听一个空闲端口） |
| `$ssl` | 是否启用 `SSL/TLS` 隧道加密，可填 `true` | `false` |
| `$reuse_port` | 是否启用端口复用特性，开启后多个服务可以共用一个端口，可填 `true` | `false` |

### set

设置 `HTTP` 协程服务器运行配置。

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | `HTTP` 协程服务器运行配置 | 必填 |

**返回值**：配置合并成功返回 `true`。在 `start()` 时应用配置，部分无效参数会在启动时抛出 `Swoole\Exception`。

启动前可以多次调用 `set()`，同名配置以最后一次为准。协程服务器没有 `worker_num` 或 `task_worker_num` 等进程管理选项。

#### 请求解析与上传 {#http-parsing}

协程 HTTP 服务器不读取 `upload_max_filesize`。

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#parse-http-parse-cookie -->

**示例**

```php
<?php
$server->set([
    'http_parse_post' => true,
    'http_parse_files' => true,
]);
```

#### 响应压缩 {#set-compress}

<!-- @include: @/includes/zh/settings.md#compress-http-compression -->

**示例**

```php
<?php
$server->set([
    'http_compression' => true,
    'http_compression_min_length' => 1024,
]);
```

#### 静态文件 {#static-files}

协程 HTTP 服务器从 `v6.4.0` 起支持以下静态文件配置。

<!-- @include: @/includes/zh/settings.md#static-enable-static-handler -->

**示例**

```php
<?php
$server->set([
    'enable_static_handler' => true,
    'document_root' => __DIR__ . '/public',
]);
```

#### WebSocket {#ws-server}

协程服务器通过 `upgrade()` 升级连接。`websocket_subprotocol` 不会自动协商子协议。请先检查客户端提供的协议，再在 `upgrade()` 前通过 `header()` 返回选定的 `Sec-WebSocket-Protocol`。服务端发送帧不使用 `websocket_mask`。

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`websocket_compression`](/zh/server/setting.html#websocket-compression) | `bool` | 协商 WebSocket 消息压缩，需编译启用 zlib。 | `false` |
<!-- @include: @/includes/zh/settings.md#ws-control-frames -->

**示例**

```php
<?php
$server->set([
    'open_websocket_close_frame' => true,
]);
```

#### 套接字 {#http-socket}

监听地址和端口由构造函数指定。服务器自行解析 HTTP 消息，客户端代理、连接超时和自定义分包设置不适用于监听端口。

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#connection-timeout -->
<!-- @include: @/includes/zh/settings.md#connection-socket-buffer-size -->
| `open_tcp_nodelay` | `bool` | 设置监听套接字的 TCP_NODELAY，新连接初始化时会启用此选项 | `true` |
| `package_max_length` | `int` | HTTP/1 请求头与请求体的总长度上限，也用于限制 HTTP/2 请求体（字节） | `2097152` |
| `open_http2_protocol` | `bool` | 启用 TLS 时设置 HTTP/2 协商标志。明文连接通过 HTTP/2 前言识别 | `false` |

**示例**

```php
<?php
$server->set([
    'package_max_length' => 4 * 1024 * 1024,
]);
```

#### TLS 配置 {#set-tls}

`ssl_host_name` 和 `ssl_verify_host` 用于客户端校验服务器主机名。服务端验证客户端证书时使用 `ssl_verify_peer` 和 `ssl_client_cert_file`。

<!-- @include: @/includes/zh/settings.md#tls-coroutine-server -->

**示例**

```php
<?php
$server->set([
    'open_ssl' => true,
    'ssl_cert_file' => __DIR__ . '/server.crt',
    'ssl_key_file' => __DIR__ . '/server.key',
]);
```

#### 服务注册与心跳 {#service-registration}

设置 `service_name` 后，服务器在 `start()` 时注册服务，在退出监听循环时停止续约。

<!-- @include: @/includes/zh/settings.md#service-registration -->

#### 使用示例 {#set-examples}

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

注册回调函数以处理参数 `$pattern` 所指示路径下的 HTTP 请求。

```php
public function handle(string $pattern, callable $callback): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$pattern` | 设置 `URL` 路径【如 `/index.html`，注意这里不能传入 `http://domain`】 | 必填 |
| `$callback` | 回调函数 | 必填 |

**`$callback` 函数签名**

```php
function (Swoole\Http\Request $request, Swoole\Http\Response $response)
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$request` | `HTTP` 请求对象，保存了 `HTTP` 客户端请求的相关信息，包括 `GET`、`POST`、`COOKIE`、`Header` 等 | 必填 |
| `$response` | `HTTP` 响应对象，通过调用此对象的函数，实现 `HTTP` 响应发送 | 必填 |

> [!WARNING]
> - 必须要在 [start](/zh/server/coroutine/http.html#start) 执行前，设置好回调函数。
> - 服务器建立连接后，会自动创建协程执行 `$callback` 处理 `HTTP` 请求。
> - 如果是长链接 `KeepAlive`，子协程会循环继续接受新的请求，而不退出。否则会停止接受请求，并且退出和关闭连接。
> - `$pattern` 设置相同路径时，新的设置会覆盖旧的设置。未设置 `/` 根路径处理函数并且请求的路径没有找到任何匹配的 `$pattern`，Swoole 将返回 `404` 错误。
> - `$pattern` 使用字符串匹配的方法，不支持通配符和正则，不区分大小写，匹配算法是前缀匹配，例如：url 是 `/test111` 会匹配到 `/test` 这个规则，匹配到即跳出匹配忽略后面的配置；推荐设置 `/` 根路径处理函数。

### start

启动 `HTTP` 协程服务器。

```php
public function start(): bool
```

**返回值**：操作成功返回 `true`，操作失败返回 `false`。

### shutdown

关闭 `HTTP` 协程服务器。

```php
public function shutdown(): void
```

## 示例

```php
<?php
use Swoole\Coroutine\Http\Server;
use Swoole\Http\Request;
use Swoole\Http\Response;
use Swoole\Process;
use Swoole\Process\Pool;
use function Swoole\Coroutine\run;

$pool = new Pool(5);
$pool->set(['enable_coroutine' => true]); // 必须开启协程
$pool->on('workerStart', function (Pool $pool, $workerId) {
    // $reuse_port 必须设置成true，否则无法实现多进程监听同一个端口
    $server = new Server('127.0.0.1', 9502, false, true);
    $server->handle('/', function (Request $request, Response $response) {
        $response->end("<h1>Index</h1>");
    });
    $server->handle('/test', function (Request $request, Response $response) {
        $response->end("<h1>Test</h1>");
    });
    $server->handle('/stop', function (Request $request, Response $response) use ($server) {
        $response->end("<h1>Stop</h1>");
        $server->shutdown(); // 协程服务器退出后，子进程也会退出，会被主进程重新拉起
    });
    $server->start();
});

$pool->start();
```

## 注意

- `Swoole\Coroutine\Http\Server` 默认是**单进程**运行，无法充分利用多核 CPU。如需在多核环境下部署，建议配合 [`Swoole\Process\Pool`](/zh/process/pool.html) 实现多进程管理。
- `Swoole\Coroutine\Http\Server` 自带对 `HTTP2` 的支持，不需要像 [HTTP2 服务器](/zh/server/http.html) 那样手动指定 [open_http2_protocol](/zh/server/setting.html#open-http2-protocol)。
