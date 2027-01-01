# HTTP 協程服務器

- `Swoole\Coroutine\Http\Server` 是 `Swoole` 基於協程實現的輕量級高性能 `HTTP` 服務器。它最大的特點是：**允許開發者以同步順序的代碼風格，獲得非阻塞 I/O 的高併發性能**。底層通過協程的自動掛起與恢復，在等待 I/O 時讓出 CPU，從而在**單進程內即可支撐海量連接**。

## 屬性

### host

服務器監聽的地址。

```php
public string $host;
```

### port

實際監聽端口。構造時傳入 `0`，可從這里讀取系統分配的端口。

```php
public int $port;
```

### fd

監聽套接字的文件描述符。

```php
public int $fd;
```

### ssl

是否啟用了 `SSL/TLS`。

```php
public bool $ssl;
```

### settings

通過 `set()` 傳入的服務器配置。

```php
public ?array $settings;
```

### errCode

底層套接字操作失敗時記錄的錯誤碼。

```php
public int $errCode;
```

### errMsg

與 `errCode` 對應的錯誤信息。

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

創建一個 `HTTP` 協程服務器。

```php
public function __construct(string $host, int $port = 0, bool $ssl = false, bool $reuse_port = false)
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$host` | 監聽的 IP 地址 | 必填 |
| `$port` | 監聽端口，取值 `0~65535` | `0`（隨機監聽一個空閒端口） |
| `$ssl` | 是否啓用 `SSL/TLS` 隧道加密，可填 `true` | `false` |
| `$reuse_port` | 是否啓用端口複用特性，開啓後多個服務可以共用一個端口，可填 `true` | `false` |

### set

設置 `HTTP` 協程服務器運行配置。

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | `HTTP` 協程服務器運行配置 | 必填 |

**返回值**：配置合並成功返回 `true`。在 `start()` 時應用配置，部分無效參數會在啟動時拋出 `Swoole\Exception`。

啟動前可以多次調用 `set()`，同名配置以最後一次為準。協程服務器沒有 `worker_num` 或 `task_worker_num` 等進程管理選項。

#### 請求解析與上傳 {#http-parsing}

協程 HTTP 服務器不讀取 `upload_max_filesize`。

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#parse-http-parse-cookie -->

**示例**

```php
<?php
$server->set([
    'http_parse_post' => true,
    'http_parse_files' => true,
]);
```

#### 響應壓縮 {#set-compress}

<!-- @include: @/includes/zh-hant/settings.md#compress-http-compression -->

**示例**

```php
<?php
$server->set([
    'http_compression' => true,
    'http_compression_min_length' => 1024,
]);
```

#### 靜態文件 {#static-files}

協程 HTTP 服務器從 `v6.4.0` 起支持以下靜態文件配置。

<!-- @include: @/includes/zh-hant/settings.md#static-enable-static-handler -->

**示例**

```php
<?php
$server->set([
    'enable_static_handler' => true,
    'document_root' => __DIR__ . '/public',
]);
```

#### WebSocket {#ws-server}

協程服務器通過 `upgrade()` 升級連接。`websocket_subprotocol` 不會自動協商子協議。請先檢查客戶端提供的協議，再在 `upgrade()` 前通過 `header()` 返回選定的 `Sec-WebSocket-Protocol`。服務端發送幀不使用 `websocket_mask`。

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`websocket_compression`](/zh-hant/server/setting.html#websocket-compression) | `bool` | 協商 WebSocket 消息壓縮，需編譯啟用 zlib。 | `false` |
<!-- @include: @/includes/zh-hant/settings.md#ws-control-frames -->

**示例**

```php
<?php
$server->set([
    'open_websocket_close_frame' => true,
]);
```

#### 套接字 {#http-socket}

監聽地址和端口由構造函數指定。服務器自行解析 HTTP 消息，客戶端代理、連接超時和自定義分包設置不適用於監聽端口。

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#connection-timeout -->
<!-- @include: @/includes/zh-hant/settings.md#connection-socket-buffer-size -->
| `open_tcp_nodelay` | `bool` | 設置監聽套接字的 TCP_NODELAY，新連接初始化時會啟用此選項 | `true` |
| `package_max_length` | `int` | HTTP/1 請求頭與請求體的總長度上限，也用於限制 HTTP/2 請求體（字節） | `2097152` |
| `open_http2_protocol` | `bool` | 啟用 TLS 時設置 HTTP/2 協商標志。明文連接通過 HTTP/2 前言識別 | `false` |

**示例**

```php
<?php
$server->set([
    'package_max_length' => 4 * 1024 * 1024,
]);
```

#### TLS 配置 {#set-tls}

`ssl_host_name` 和 `ssl_verify_host` 用於客戶端校驗服務器主機名。服務端驗證客戶端證書時使用 `ssl_verify_peer` 和 `ssl_client_cert_file`。

<!-- @include: @/includes/zh-hant/settings.md#tls-coroutine-server -->

**示例**

```php
<?php
$server->set([
    'open_ssl' => true,
    'ssl_cert_file' => __DIR__ . '/server.crt',
    'ssl_key_file' => __DIR__ . '/server.key',
]);
```

#### 服務注冊與心跳 {#service-registration}

設置 `service_name` 後，服務器在 `start()` 時注冊服務，在退出監聽循環時停止續約。

<!-- @include: @/includes/zh-hant/settings.md#service-registration -->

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

註冊回調函數以處理參數 `$pattern` 所指示路徑下的 HTTP 請求。

```php
public function handle(string $pattern, callable $callback): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$pattern` | 設置 `URL` 路徑【如 `/index.html`，注意這裏不能傳入 `http://domain`】 | 必填 |
| `$callback` | 回調函數 | 必填 |

**`$callback` 函數簽名**

```php
function (Swoole\Http\Request $request, Swoole\Http\Response $response)
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$request` | `HTTP` 請求對象，保存了 `HTTP` 客戶端請求的相關信息，包括 `GET`、`POST`、`COOKIE`、`Header` 等 | 必填 |
| `$response` | `HTTP` 響應對象，通過調用此對象的函數，實現 `HTTP` 響應發送 | 必填 |

> [!WARNING]
> - 必須要在 [start](/zh-hant/server/coroutine/http.html#start) 執行前，設置好回調函數。
> - 服務器建立連接後，會自動創建協程執行 `$callback` 處理 `HTTP` 請求。
> - 如果是長鏈接 `KeepAlive`，子協程會循環繼續接受新的請求，而不退出。否則會停止接受請求，並且退出和關閉連接。
> - `$pattern` 設置相同路徑時，新的設置會覆蓋舊的設置。未設置 `/` 根路徑處理函數並且請求的路徑沒有找到任何匹配的 `$pattern`，Swoole 將返回 `404` 錯誤。
> - `$pattern` 使用字符串匹配的方法，不支持通配符和正則，不區分大小寫，匹配算法是前綴匹配，例如：url 是 `/test111` 會匹配到 `/test` 這個規則，匹配到即跳出匹配忽略後面的配置；推薦設置 `/` 根路徑處理函數。

### start

啓動 `HTTP` 協程服務器。

```php
public function start(): bool
```

**返回值**：操作成功返回 `true`，操作失敗返回 `false`。

### shutdown

關閉 `HTTP` 協程服務器。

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
$pool->set(['enable_coroutine' => true]); // 必須開啓協程
$pool->on('workerStart', function (Pool $pool, $workerId) {
    // $reuse_port 必須設置成true，否則無法實現多進程監聽同一個端口
    $server = new Server('127.0.0.1', 9502, false, true);
    $server->handle('/', function (Request $request, Response $response) {
        $response->end("<h1>Index</h1>");
    });
    $server->handle('/test', function (Request $request, Response $response) {
        $response->end("<h1>Test</h1>");
    });
    $server->handle('/stop', function (Request $request, Response $response) use ($server) {
        $response->end("<h1>Stop</h1>");
        $server->shutdown(); // 協程服務器退出後，子進程也會退出，會被主進程重新拉起
    });
    $server->start();
});

$pool->start();
```

## 注意

- `Swoole\Coroutine\Http\Server` 默認是**單進程**運行，無法充分利用多核 CPU。如需在多核環境下部署，建議配合 [`Swoole\Process\Pool`](/zh-hant/process/pool.html) 實現多進程管理。
- `Swoole\Coroutine\Http\Server` 自帶對 `HTTP2` 的支持，不需要像 [HTTP2 服務器](/zh-hant/server/http.html) 那樣手動指定 [open_http2_protocol](/zh-hant/server/setting.html#open-http2-protocol)。
