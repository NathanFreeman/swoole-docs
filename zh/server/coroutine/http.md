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

#### 请求解析与响应压缩 {#http-parsing}

| 分类 | 配置项 |
|:---|:---|
| 请求解析 | [`http_parse_cookie`](/zh/server/setting.html#http-parse-cookie), [`http_parse_post`](/zh/server/setting.html#http-parse-post), [`http_parse_files`](/zh/server/setting.html#http-parse-files) |
| 上传临时目录 | [`upload_tmp_dir`](/zh/server/setting.html#upload-tmp-dir) |
| 压缩开关与首选算法 | [`http_compression`](/zh/server/setting.html#http-compression), [`http_compression_preferred`](/zh/server/setting.html#http-compression-preferred) |
| 压缩等级与阈值 | [`http_compression_level / compression_level / http_gzip_level`](/zh/server/setting.html#http-compression-level-compression-level-http-gzip-level), [`http_compression_min_length / compression_min_length`](/zh/server/setting.html#http-compression-min-length-compression-min-length) |
| 响应类型 | [`http_compression_types / compression_types`](/zh/server/setting.html#http-compression-types-compression-types) |

`http_compression_preferred` 从 `v6.4.0` 起可用。`upload_max_filesize` 由异步服务器解析，协程 HTTP 服务器未读取此项。

#### 静态文件 {#static-files}

| 分类 | 配置项 |
|:---|:---|
| 目录与路径 | [`enable_static_handler`](/zh/server/setting.html#enable-static-handler), [`document_root`](/zh/server/setting.html#document-root), [`static_handler_locations`](/zh/server/setting.html#static-handler-locations) |
| 索引与重写 | [`http_index_files`](/zh/server/setting.html#http-index-files), [`http_autoindex`](/zh/server/setting.html#http-autoindex), [`url_rewrite_rules`](/zh/server/setting.html#url-rewrite-rules) |

#### WebSocket {#ws-server}

| 分类 | 配置项 |
|:---|:---|
| 消息与握手 | [`websocket_compression`](/zh/server/setting.html#websocket-compression), [`websocket_subprotocol`](/zh/server/setting.html#websocket-subprotocol), [`websocket_mask`](/zh/server/setting.html#websocket-mask) |
| 控制帧 | [`open_websocket_ping_frame`](/zh/server/setting.html#open-websocket-ping-frame), [`open_websocket_pong_frame`](/zh/server/setting.html#open-websocket-pong-frame), [`open_websocket_close_frame`](/zh/server/setting.html#open-websocket-close-frame) |

上述参数由共用的 WebSocket 解析器读取。协程服务器通过 `upgrade()` 升级连接，发送帧时保持服务端默认的无掩码行为。

#### 套接字与 TLS {#http-socket}

| 分类 | 配置说明 |
|:---|:---|
| 套接字缓冲区与 `TCP_NODELAY` | [连接与超时](/zh/client/tcp_udp.html#connection-options) |
| 协议标志与证书 | [协议与分包](/zh/client/socket.html#packet-options), [TLS 配置](/zh/client/socket.html#tls-options) |
| 客户端专用参数 | [代理配置](/zh/client/tcp_udp.html#proxy-options) 仅用于出站连接 |

传给底层套接字的参数与协程客户端共用解析代码。监听地址和端口由构造函数指定，HTTP 消息由服务器解析。无需配置客户端代理、连接超时或自定义分包规则。

**示例**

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
