# Swoole\Server\Port

如果你已經閱讀過[多端口監聽](/zh-hant/server/port.html)，會發現 `Swoole\Server\Port` 是 `Swoole` 服務器中實現單機多端口混合協議的核心類。它讓你可以爲一個異步服務器主服務添加多個額外的監聽端口，併爲每個端口獨立設置協議解析規則和事件回調函數。

你不能直接 `new` 這個對象，而是通過主服務器的 [listen](/zh-hant/server/methods.html#listen) 方法來創建。

## 屬性

### host

該端口綁定的地址。

```php
public string $host;
```

### port

監聽端口號。

```php
public int $port;
```

### type

監聽套接字的類型。

```php
public int $type;
```

### sock

監聽套接字的文件描述符。

```php
public int $sock;
```

### ssl

該端口是否啟用了 `SSL/TLS`。

```php
public bool $ssl;
```

### setting

該端口的配置。

```php
public ?array $setting;
```

### connections

只遍歷當前端口的連接。用法見 [Server::$connections](/zh-hant/server/properties.html#connections)。

```php
public \Swoole\Connection\Iterator $connections;
```

**示例**

```php
<?php
$server = new Swoole\Server('127.0.0.1', 9501);
$port = $server->listen('127.0.0.1', 9502, SWOOLE_SOCK_TCP);
if ($port === false) {
    exit(1);
}
$server->on('receive', function ($server, $fd, $reactorId, $data) use ($port) {
    var_dump($port->host, $port->port, $port->sock, count($port->connections));
    $server->send($fd, $data);
});
$server->start();
```

## 方法

### on

爲額外端口綁定專屬的回調函數。這樣，同一個 [worker](/zh-hant/server/process_thread.html) 進程在處理不同端口的連接時，會執行不同的業務代碼。

```php
public function on(string $event_name, callable $callback): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$event_name` | 事件名稱 | 必填 |
| `$callback` | 設置事件回調函數 | 必填 |

| 該方法支持設置的事件 | 說明 |
| :--- | :--- |
| [connect](/zh-hant/server/events.html#connect) | 客戶端連接建立時觸發 |
| [close](/zh-hant/server/events.html#close) | 客戶端連接關閉時觸發 |
| [disconnect](/zh-hant/server/events.html#disconnect) | WebSocket 連接斷開時觸發 |
| [receive](/zh-hant/server/events.html#receive) | 接收 TCP 數據流時觸發 |
| [packet](/zh-hant/server/events.html#packet) | 接收 UDP 數據包時觸發 |
| [message](/zh-hant/server/events.html#message) | 接收 WebSocket 消息時觸發 |
| [request](/zh-hant/server/events.html#request) | 接收到 HTTP 請求時觸發 |
| [handshake](/zh-hant/server/events.html#handshake) | WebSocket 握手時觸發 |
| [beforeHandshakeResponse](/zh-hant/server/events.html#beforehandshakeresponse) | 發送 WebSocket 握手響應前觸發 |
| [open](/zh-hant/server/events.html#open) | WebSocket 握手成功後連接開啓時觸發 |

### set

爲主端口和額外端口配置不同的通信協議。例如，主端口處理 `WebSocket`，額外端口處理 `TCP` 流式處理

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | 設置服務器運行時的配置 | 必填 |

**返回值**：成功返回 `true`，失敗返回 `false`。

端口只接收與監聽、協議和加密相關的配置。進程數、任務和日志等選項請用 [Server::set()](/zh-hant/server/methods.html#set) 設置。

#### 監聽與連接 {#port-network}

<!-- @include: @/includes/zh-hant/settings.md#network-backlog -->

**示例**

```php
<?php
$port->set([
    'backlog' => 1024,
    'open_tcp_nodelay' => true,
]);
```

#### 發送緩沖區水位 {#set-buffers}

水位必須滿足 `0 <= buffer_low_watermark < buffer_high_watermark <= socket_buffer_size`，其中高水位按實際生效值計算。

<!-- @include: @/includes/zh-hant/settings.md#buffers-buffer-high-watermark -->

**示例**

```php
<?php
$port->set([
    'buffer_high_watermark' => 524288,
    'buffer_low_watermark' => 131072,
]);
```

#### 應用層協議 {#set-protocol}

<!-- @include: @/includes/zh-hant/settings.md#protocol-open-http-protocol -->

**示例**

```php
<?php
$port->set([
    'open_http_protocol' => true,
]);
```

#### 協議與分包 {#port-protocol}

按實際協議選擇結束符、長度字段或內置解析器中的一種。

<!-- @include: @/includes/zh-hant/settings.md#packet-methods -->

**示例**

```php
<?php
$port->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
]);
```

#### WebSocket {#set-ws}

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`websocket_subprotocol`](/zh-hant/server/setting.html#websocket-subprotocol) | `string` | 握手時協商的子協議 | 未設置 |
<!-- @include: @/includes/zh-hant/settings.md#ws-control-frames -->

**示例**

```php
<?php
$port->set([
    'open_websocket_close_frame' => true,
]);
```

#### TLS 配置 {#port-tls}

監聽端口需啟用 `SWOOLE_SSL`。

<!-- @include: @/includes/zh-hant/settings.md#tls-methods -->

**示例**

```php
<?php
$port->set([
    'ssl_cert_file' => __DIR__ . '/server.crt',
    'ssl_key_file' => __DIR__ . '/server.key',
]);
```

#### 使用示例 {#set-examples}

```php
<?php
$server = new Swoole\Server('127.0.0.1', 9501);
$port = $server->listen('127.0.0.1', 9502, SWOOLE_SOCK_TCP);
if ($port === false) {
    exit(1);
}
$port->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);
$server->on('receive', function ($server, $fd, $reactorId, $data) {
    $server->send($fd, $data);
});
$server->start();
```

### getCallback

根據事件名，獲取對應的回調函數。

```php
public function getCallback(string $event_name): object|array|string|null
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$event_name` | 事件回調名 | 必填 |

### getSocket

將端口的監聽 `socket` 導出爲 `sockets` 擴展的 `\Socket` 對象，用於對監聽 `socket` 執行原生 `sockets` 操作。

```php
public function getSocket(): \Socket|false
```

**返回值**：成功返回 `\Socket` 對象，失敗返回 `false`。

> [!NOTE]
> 需要編譯 `Swoole` 時啓用 `sockets` 擴展支持（[--enable-sockets](/zh-hant/start/install.html#特殊與調試選項)）。自 `v6.1.2` 起底層通過 `dup()` 複製文件描述符後導出，關閉導出對象不會影響 `Swoole` 自身的監聽 `socket`。

## 示例

```php
<?php
use Swoole\Server;

$server = new Server('127.0.0.1', 9501);

// 1. 主端口配置：假設用於處理某種定長包
$server->set([
    'open_length_check' => true,
    'package_length_type' => 'C',
    'package_length_offset' => 100, // 假設第100字節是包長度的值
    'package_max_length' => 1000,  // 發送到9501端口的數據一定不會超過1000字節
]);

// 主端口接收事件
$server->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "9501 端口收到數據\n";
});

// 2. 監聽子端口 9502
$port = $server->listen("127.0.0.1", 9502, SWOOLE_SOCK_TCP);

// 【關鍵】必須重寫配置，否則 9502 也會使用上面的 package_length_type=C，package_length_offset=100和package_max_length=1000
$port->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 200, // 假設第200字節是包長度的值
    'package_max_length' => 800000, // 發送到9502端口的數據一定不會超過800000字節
]);

// 【關鍵】必須爲子端口單獨綁定事件，否則還是觸發主端口的receive事件
$port->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "9502 端口收到數據，使用不同的解析規則\n";
});

$server->start();
```
