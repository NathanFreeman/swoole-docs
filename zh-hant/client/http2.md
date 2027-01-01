# HTTP2協程客戶端

`Swoole\Coroutine\Http2\Client` 是 `Swoole` 擴展提供的一個高性能、協程驅動的 `HTTP/2` 客戶端。它讓你能在 `PHP` 中通過協程，以非阻塞、同步代碼的方式連接 `HTTP/2` 服務器。

多個協程共享一條連接時，請使用 [MultiplexClient](/zh-hant/client/http2_multiplex.html)。

## 屬性

### errCode

最後一次操作的錯誤碼。成功時爲 0，失敗時爲具體的錯誤代碼。

```php
public int $errCode = 0;
```

### errMsg

最後一次操作的錯誤信息。

```php
public string $errMsg = '';
```

### sock

`Socket` 文件描述符。未連接時值爲 `-1`，連接成功後爲實際的 `socket fd`。

```php
public int $sock = -1;
```

### type

客戶端類型標識

```php
public int $type = 0;
```

### setting

通過 [set](/zh-hant/client/http2.html#set) 方法設置的客戶端配置選項只讀數組。未設置任何配置時爲 `null`。

```php
public ?array $setting = null;
```

### socket

`Socket` 資源對象。允許直接操作底層的 `socket` 資源。

```php
public ?\Socket $socket = null;
```

### connected

連接狀態。`true` 表示當前已連接到服務器，`false` 表示未連接。

```php
public bool $connected = false;
```

### host

遠程服務器的主機地址。在構造函數中設置的 IP 地址或域名。

```php
public ?string $host = null;
```

### port

遠程服務器的端口號。構造函數中設置的端口。

```php
public int $port = 0;
```

### ssl

`SSL/TLS` 加密標誌。`true` 表示啓用了 `SSL` 連接，`false` 表示未啓用。

```php
public bool $ssl = false;
```

### serverLastStreamId

服務器端最後使用的 `Stream ID`。用於跟蹤 `HTTP/2` 連接中服務器端發起的最後一個流標識符，在處理服務器推送或檢測連接狀態時有用

```php
public int $serverLastStreamId = 0;
```

## 方法

### __construct

構造函數。

```php
public function __construct(string $host, int $port = 80, bool $open_ssl = false)
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$host` | 目標主機的 IP 地址【`$host` 如果爲域名底層需要進行一次 `DNS` 查詢】 | 必填 |
| `$port` | 目標端口【`Http` 一般爲 `80` 端口，`Https` 一般爲 `443` 端口】 | `80` |
| `$open_ssl` | 是否開啓 `TLS/SSL` 隧道加密【`https` 網站必須設置爲 `true`】；其它值：`true` | `false` |

### set

設置 HTTP/2 客戶端參數。

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | 客戶端配置 | 必填 |

**返回值**：執行成功返回 `true`，操作失敗返回 `false`。

HTTPS 連接請將構造函數的第三個參數設為 `true`。客戶端自行處理 HTTP 消息邊界，無需配置 TCP 分包。

#### 連接與超時 {#http2-connection}

單項超時優先於 `timeout`。未設置時沿用全局套接字配置，下表列出初始值。

<!-- @include: @/includes/zh-hant/settings.md#connection-tcp-udp -->

**示例**

```php
<?php
$client->set([
    'connect_timeout' => 2.0,
    'read_timeout' => 5.0,
]);
```

#### 代理配置 {#set-proxy}

僅支持 TCP。請同時設置代理地址和端口。兩種代理同時配置時優先使用 SOCKS5。

<!-- @include: @/includes/zh-hant/settings.md#proxy-socks5-host -->

**示例**

```php
<?php
$client->set([
    'socks5_host' => '127.0.0.1',
    'socks5_port' => 1080,
]);
```

#### TLS 配置 {#set-tls}

`ssl_client_cert_file` 用於服務端驗證客戶端。客戶端需要提供自己的證書時，請設置 `ssl_cert_file` 和 `ssl_key_file`。

<!-- @include: @/includes/zh-hant/settings.md#tls-http -->

**示例**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
    'ssl_verify_host' => true,
]);
```

#### 響應緩沖區 {#http2-buffer}

單位為字節。

<!-- @include: @/includes/zh-hant/settings.md#h2-http2-max-buffered-response-bytes -->

**示例**

```php
<?php
$client->set([
    'http2_max_buffered_response_bytes' => 16777216,
]);
```

#### HTTP/2 全局配置 {#http2-global}

`http2_max_concurrent_streams` 等屬於全局配置，請在創建客戶端前調用 `Swoole\Coroutine::set()`。

<!-- @include: @/includes/zh-hant/settings.md#http2-coroutine-api -->

**示例**

```php
<?php
Swoole\Coroutine::set(['http2_max_concurrent_streams' => 64]);
```

#### 使用示例 {#set-examples}

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Http2\Client('127.0.0.1', 9501);
    $client->set([
        'connect_timeout' => 2.0,
        'http2_max_buffered_response_bytes' => 8 * 1024 * 1024,
    ]);
    if ($client->connect()) {
        var_dump($client->stats());
        $client->close();
    }
});
```

### connect

連接到目標服務器。

```php
public function connect(): bool
```

**返回值**：連接成功，返回 `true`；連接失敗，返回 `false`，請檢查 `errCode` 屬性獲取錯誤碼。

### stats

獲取流狀態。

```php
public function stats(string $key = ''): array|int|null
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$key` | 指定的 key | `''` |

**返回值**：省略鍵名時返回全部統計。`local_settings` 和 `remote_settings` 返回數組，流編號及數量返回整數，未知鍵返回 `null`。

### isStreamExist

判斷指定的流是否存在。

```php
public function isStreamExist(int $stream_id): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$stream_id` | 指定的流 id。 | 必填 |

**返回值**：流存在返回 `true`，不存在返回 `false`。

### send

向服務器發送請求，底層會自動建立一個 `Http2` 的 `stream`。可以同時發起多個請求。

```php
public function send(\Swoole\Http2\Request $request): int|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$request` | 發送 [Swoole\Http2\Request](/zh-hant/client/request.html) 對象 | 必填 |

**返回值**：成功返回流的編號，編號爲從 `1` 開始自增的奇數；失敗返回 `false`。

### write

向服務器發送更多數據幀，可以多次調用向同一個 `stream` 寫入數據幀。

```php
public function write(int $stream_id, mixed $data, bool $end_stream = false): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$stream_id` | 流編號，由 `send` 方法返回 | 必填 |
| `$data` | 數據幀的內容，可以爲字符串或數組 | 必填 |
| `$end_stream` | 是否關閉流；其它值：`true` | `false` |

**返回值**：執行成功返回 `true`，操作失敗返回 `false`。

> [!WARNING]
> 如果要使用 `write` 分段發送數據幀，必須在 `send` 請求時將 [`$request->pipeline`](/zh-hant/client/request.html#pipeline) 設置爲 `true`。
> 當發送 `end` 爲 `true` 的數據幀之後，流將關閉，之後不能再調用 `write` 向此 `stream` 發送數據。

### recv

接收請求。

```php
public function recv(float $timeout = 0): \Swoole\Http2\Response|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$timeout` | 設置超時時間；值單位：秒【支持浮點型，如 `1.5` 表示 `1s`+`500ms`】 | `0` |

**返回值**：成功後返回 [Swoole\Http2\Response](/zh-hant/client/response.html) 對象。

### read

和 `recv()` 基本一致, 區別在於對於 `pipeline` 類型的響應, `read` 可以分多次讀取, 每次讀取到部分的內容以節省內存或是儘快地接收到推送信息，而 `recv` 總是將所有幀拼接成一個完整響應後纔會返回。

```php
public function read(float $timeout = 0): \Swoole\Http2\Response|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$timeout` | 設置超時時間，參考客戶端超時規則；值單位：秒【支持浮點型，如 `1.5` 表示 `1s`+`500ms`】 | `0` |

**返回值**：成功後返回 [Swoole\Http2\Response](/zh-hant/client/response.html) 對象。

### ping

用於測量來自發送方的最小往返時間，以及確定空閒連接是否仍然有效。

```php
public function ping(): bool
```

**返回值**：執行成功返回 `true`，操作失敗返回 `false`。

### goaway

向服務端發送 `GOAWAY` 幀，通知服務端連接即將關閉，並允許優雅地處理完已存在的請求。

```php
public function goaway(int $error_code = SWOOLE_HTTP2_ERROR_NO_ERROR, string $debug_data = ''): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$error_code` | `HTTP/2` 錯誤碼，用於說明關閉連接的原因 | `SWOOLE_HTTP2_ERROR_NO_ERROR` |
| `$debug_data` | 可選的調試數據，會包含在發送的 `GOAWAY` 數據包中 | `''` |

**返回值**：發送成功返回 `true`，發送失敗返回 `false`。

| 常量名                                    | 中文定義                                  |
|:---------------------------------------|:--------------------------------------|
| SWOOLE_HTTP2_ERROR_NO_ERROR            | 沒有錯誤（通常用於優雅地關閉連接）                     |
| SWOOLE_HTTP2_ERROR_PROTOCOL_ERROR      | 協議錯誤（檢測到未特別指定的協議錯誤）                   |
| SWOOLE_HTTP2_ERROR_INTERNAL_ERROR      | 內部錯誤（端點遇到意外的內部錯誤）                     |
| SWOOLE_HTTP2_ERROR_FLOW_CONTROL_ERROR  | 流量控制錯誤（對端違反了流量控制協議）                   |
| SWOOLE_HTTP2_ERROR_SETTINGS_TIMEOUT    | 設置超時（發送了 SETTINGS 幀但未及時收到響應）          |
| SWOOLE_HTTP2_ERROR_STREAM_CLOSED       | 流關閉（在流半關閉之後收到了一個幀）                    |
| SWOOLE_HTTP2_ERROR_FRAME_SIZE_ERROR    | 幀大小錯誤（收到的幀的大小無效或超過最大尺寸）               |
| SWOOLE_HTTP2_ERROR_REFUSED_STREAM      | 被拒絕的流（在執行任何應用處理之前拒絕了該流）               |
| SWOOLE_HTTP2_ERROR_CANCEL              | 取消（表明不再需要指定的流）                        |
| SWOOLE_HTTP2_ERROR_COMPRESSION_ERROR   | 壓縮錯誤（無法爲連接維護報頭壓縮的上下文）                 |
| SWOOLE_HTTP2_ERROR_CONNECT_ERROR       | 連接錯誤（爲某個連接請求建立的連接被重置或異常關閉）            |
| SWOOLE_HTTP2_ERROR_ENHANCE_YOUR_CALM   | 提高你的穩定性（檢測到遠端表現出可能產生過大負載的行爲）          |
| SWOOLE_HTTP2_ERROR_INADEQUATE_SECURITY | 安全性不夠（底層傳輸存在不滿足最低安全需求的屬性）             |
| SWOOLE_HTTP2_ERROR_HTTP_1_1_REQUIRED   | 需要 HTTP/1.1（要求使用 HTTP/1.1 而不是 HTTP/2） |

### close

關閉連接。

```php
public function close(): bool
```

**返回值**：執行成功返回 `true`，操作失敗返回 `false`。

## 示例

```php
<?php
use Swoole\Http2\Request;
use Swoole\Coroutine\Http2\Client;
use function Swoole\Coroutine\run;

run(function () {
    $domain = 'www.zhihu.com';
    $cli = new Client($domain, 443, true);
    $cli->set([
        'timeout' => -1,
        'ssl_host_name' => $domain
    ]);
    $cli->connect();
    $req = new Request();
    $req->method = 'POST';
    $req->path = '/api/v4/answers/300000000/voters';
    $req->headers = [
        'host' => $domain,
        'user-agent' => 'Chrome/49.0.2587.3',
        'accept' => 'text/html,application/xhtml+xml,application/xml',
        'accept-encoding' => 'gzip'
    ];
    $req->data = '{"type":"up"}';
    $cli->send($req);
    $response = $cli->recv();
    var_dump(assert(json_decode($response->data)->error->code === 10002));
    $cli->close();
});
```
