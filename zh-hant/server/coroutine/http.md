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

#### 請求解析與響應壓縮 {#http-parsing}

| 分類 | 配置項 |
|:---|:---|
| 請求解析 | [`http_parse_cookie`](/zh-hant/server/setting.html#http-parse-cookie), [`http_parse_post`](/zh-hant/server/setting.html#http-parse-post), [`http_parse_files`](/zh-hant/server/setting.html#http-parse-files) |
| 上傳臨時目錄 | [`upload_tmp_dir`](/zh-hant/server/setting.html#upload-tmp-dir) |
| 壓縮開關與首選算法 | [`http_compression`](/zh-hant/server/setting.html#http-compression), [`http_compression_preferred`](/zh-hant/server/setting.html#http-compression-preferred) |
| 壓縮等級與閾值 | [`http_compression_level / compression_level / http_gzip_level`](/zh-hant/server/setting.html#http-compression-level-compression-level-http-gzip-level), [`http_compression_min_length / compression_min_length`](/zh-hant/server/setting.html#http-compression-min-length-compression-min-length) |
| 響應類型 | [`http_compression_types / compression_types`](/zh-hant/server/setting.html#http-compression-types-compression-types) |

`http_compression_preferred` 從 `v6.4.0` 起可用。`upload_max_filesize` 由異步服務器解析，協程 HTTP 服務器未讀取此項。

#### 靜態文件 {#static-files}

| 分類 | 配置項 |
|:---|:---|
| 目錄與路徑 | [`enable_static_handler`](/zh-hant/server/setting.html#enable-static-handler), [`document_root`](/zh-hant/server/setting.html#document-root), [`static_handler_locations`](/zh-hant/server/setting.html#static-handler-locations) |
| 索引與重寫 | [`http_index_files`](/zh-hant/server/setting.html#http-index-files), [`http_autoindex`](/zh-hant/server/setting.html#http-autoindex), [`url_rewrite_rules`](/zh-hant/server/setting.html#url-rewrite-rules) |

#### WebSocket {#ws-server}

| 分類 | 配置項 |
|:---|:---|
| 消息與握手 | [`websocket_compression`](/zh-hant/server/setting.html#websocket-compression), [`websocket_subprotocol`](/zh-hant/server/setting.html#websocket-subprotocol), [`websocket_mask`](/zh-hant/server/setting.html#websocket-mask) |
| 控制幀 | [`open_websocket_ping_frame`](/zh-hant/server/setting.html#open-websocket-ping-frame), [`open_websocket_pong_frame`](/zh-hant/server/setting.html#open-websocket-pong-frame), [`open_websocket_close_frame`](/zh-hant/server/setting.html#open-websocket-close-frame) |

上述參數由共用的 WebSocket 解析器讀取。協程服務器通過 `upgrade()` 升級連接，發送幀時保持服務端默認的無掩碼行為。

#### 套接字與 TLS {#http-socket}

| 分類 | 配置說明 |
|:---|:---|
| 套接字緩沖區與 `TCP_NODELAY` | [連接與超時](/zh-hant/client/tcp_udp.html#connection-options) |
| 協議標志與證書 | [協議與分包](/zh-hant/client/socket.html#packet-options), [TLS 配置](/zh-hant/client/socket.html#tls-options) |
| 客戶端專用參數 | [代理配置](/zh-hant/client/tcp_udp.html#proxy-options) 僅用於出站連接 |

傳給底層套接字的參數與協程客戶端共用解析代碼。監聽地址和端口由構造函數指定，HTTP 消息由服務器解析。無需配置客戶端代理、連接超時或自定義分包規則。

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
