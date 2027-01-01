# 同步阻塞客戶端

`Swoole\Client` 提供同步阻塞的 `TCP`、`UDP` 和 `Unix Socket` 客戶端。創建客戶端后，調用 `connect()` 連接服務器，再通過 `send()` 和 `recv()` 收發數據。

> [!WARNING]
> 同步阻塞操作會阻塞當前線程上的其他協程。在協程中請使用 [Swoole\Coroutine\Client](/zh-hant/client/tcp_udp.html)。

## 屬性

### errCode

錯誤碼，初始值為 `0`。連接、發送或接收失敗時可結合 `swoole_strerror($client->errCode)` 查看錯誤信息。部分參數錯誤只會產生警告，成功調用也不一定清除舊錯誤碼，應先檢查方法返回值。

```php
public int $errCode = 0;
```

### sock

底層套接字的文件描述符，初始值為 `-1`。關閉后該屬性可能仍保留舊值，不能據此判斷連接狀態。

```php
public int $sock = -1;
```

### reuse

布爾值，表示本次 `connect()` 是否取到了可復用的連接，初始值為 `false`。

```php
public bool $reuse = false;
```

### reuseCount

底層連接累計被復用的次數。新建連接為 `0`，每次成功復用后加一。

```php
public int $reuseCount = 0;
```

### type

構造時傳入的 `$type`，包含套接字類型和附加標志。

```php
public int $type = 0;
```

### id

構造時傳入的連接池標識。省略該參數時，屬性值為 `null`。

```php
public ?string $id = null;
```

### setting

`set()` 合并后的配置數組，初始值為 `null`。復用連接時，該屬性只反映當前對象保存的配置。

```php
public ?array $setting = null;
```

## 方法

以下示例中，未單獨創建的 `$client` 沿用 [connect](#connect) 示例中已連接的 `TCP` 客戶端。證書相關示例沿用 [enableSSL](#enablessl) 示例中的加密連接。使用完畢后請調用 [close](#close) 釋放連接。

### __construct

創建一個 `Swoole\Client` 對象。

```php
public function __construct(int $type, bool $async = SWOOLE_SOCK_SYNC, string $id = '')
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$type` | 套接字類型，可組合 `SWOOLE_KEEP` 和 `SWOOLE_SSL` 標志 | 必填 |
| `$async` | 同步阻塞模式，只能傳入 `false` | `SWOOLE_SOCK_SYNC` |
| `$id` | 長連接的連接池標識 | `''` |

**支持的類型**

| `$type` | 用途 |
|:---|:---|
| `SWOOLE_SOCK_TCP`、`SWOOLE_SOCK_TCP6` | IPv4、IPv6 的 TCP 連接 |
| `SWOOLE_SOCK_UDP`、`SWOOLE_SOCK_UDP6` | IPv4、IPv6 的 UDP 數據報 |
| `SWOOLE_SOCK_UNIX_STREAM`、`SWOOLE_SOCK_UNIX_DGRAM` | Unix 域流式套接字、數據報套接字 |

可用按位或運算符 `|` 組合標志。例如，`SWOOLE_SOCK_TCP | SWOOLE_KEEP` 啟用[連接復用](#close)，`SWOOLE_SOCK_TCP | SWOOLE_SSL` 在建立 TCP 連接時啟用 TLS。

> [!WARNING]
> `$async` 只能為 `false`（即 `SWOOLE_SOCK_SYNC`）。傳入 `true` 會拋出 `Error`。需要事件回調時使用 `Swoole\Async\Client`。無效的套接字類型會觸發 `TypeError`。

**示例**

```php
$tcp = new Swoole\Client(SWOOLE_SOCK_TCP);
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);

// 使用指定的連接池標識
$keep = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
```

### set

設置客戶端參數。

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | 客戶端配置數組 | 必填 |

**返回值**：配置合并成功返回 `true`。

在 `connect()` 前調用。多次調用時，同名字符串鍵以最后一次為準。新建連接時才會解析配置，無效配置可能在此時拋出異常。

#### 連接與緩沖區 {#sync-connection}

| 配置項 | 說明 | 示例值 |
|:---|:---|:---|
| `bind_address` | 綁定本地 IP 地址 | `'127.0.0.1'` |
| `bind_port` | 綁定本地端口，`0` 表示由系統分配 | `0` |
| `socket_buffer_size` | 設置套接字緩沖區大小，單位為字節 | `1024 * 1024` |
| `open_tcp_nodelay` | 啟用 TCP_NODELAY，關閉 Nagle 算法 | `true` |

發送緩沖區的 `buffer_high_watermark` 和 `buffer_low_watermark` 用於[異步客戶端](/zh-hant/client/async.html#set)的水位事件。

#### 協議與分包 {#sync-packets}

| 配置項 | 說明 | 示例值 |
|:---|:---|:---|
| `open_eof_check` | 啟用結束符檢查，見[按結束符收包](#按結束符收包) | `true` |
| `open_eof_split` | 啟用結束符檢測並按 `package_eof` 分包。異步客戶端每包觸發一次 `receive` | `true` |
| `package_eof` | 指定包結束符 | `"\r\n"` |
| `open_length_check` | 啟用長度檢查，見[按長度收包](#按長度收包) | `true` |
| `package_length_type` | 長度字段的格式，`N` 表示網絡字節序的 32 位無符號整數 | `'N'` |
| `package_length_offset` | 長度字段相對包頭的偏移量，單位為字節 | `0` |
| `package_body_offset` | 正文相對包頭的偏移量，單位為字節 | `4` |
| `package_length_func` | 自定義長度解析函數，接收已緩沖的字節串，返回完整包長。返回 `0` 表示還需數據，負數表示格式錯誤 | `$callback` |
| `package_max_length` | 協議允許的最大包長，單位為字節，包含包頭或結束符 | `1024 * 1024` |
| `open_mqtt_protocol` | 按 MQTT 報文長度收包 | `true` |

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_check' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);
```

#### 代理配置 {#sync-proxy}

[代理配置](/zh-hant/client/tcp_udp.html#proxy-options)中列出的 SOCKS5 和 HTTP 代理參數也適用於同步客戶端。

**示例**

```php
<?php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'http_proxy_host' => '127.0.0.1',
    'http_proxy_port' => 8080,
    'http_proxy_user' => 'demo',
    'http_proxy_password' => getenv('PROXY_PASSWORD') ?: '',
]);
```

#### TLS 配置 {#sync-tls}

構造客戶端時傳入 `SWOOLE_SSL`，或在連接後調用 [enableSSL()](#enablessl)。請提前設置以下選項，具體含義見 [TLS 配置](/zh-hant/client/socket.html#tls-options)。

| 分類 | 配置項 |
|:---|:---|
| 協議與加密 | `ssl_protocols`, `ssl_ciphers`, `ssl_compress` |
| 客戶端證書 | `ssl_cert_file`, `ssl_key_file`, `ssl_passphrase` |
| 服務端驗證 | `ssl_host_name`, `ssl_verify_peer`, `ssl_allow_self_signed`, `ssl_verify_depth`, `ssl_cafile`, `ssl_capath` |

**示例**

```php
<?php
$client = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_SSL);
$client->set([
    'ssl_host_name' => 'example.com',
    'ssl_verify_peer' => true,
]);
if ($client->connect('example.com', 443, 3.0)) {
    $client->close();
}
```

### connect

連接服務器。

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$host` | 服務器的 `IP` 地址、域名或 `Unix Socket` 路徑 | 必填 |
| `$port` | 服務器端口，使用 `Unix Socket` 時可省略 | `0` |
| `$timeout` | 超時時間，單位為秒，支持浮點數。新建連接時也用于讀寫等待 | `0.5` |
| `$sock_flag` | 連接標志，具體含義見下表 | `0` |

**返回值**：同步連接成功返回 `true`，失敗返回 `false`。

**連接標志**

| 協議 | `$sock_flag = 0`（默認） | `$sock_flag = 1` |
|:---|:---|:---|
| TCP | 等待連接完成 | 發起非阻塞連接。返回 `true` 時仍可能正在連接，應先用 [swoole_client_select](#swoole-client-select) 等待可寫，再檢查實際收發結果 |
| UDP | 記錄 `send()` 的默認目標，可以接收其他來源的數據報 | 對套接字執行系統調用 `connect()`，只接收指定對端的數據報 |

UDP 沒有握手過程，返回 `true` 無法證明對端服務可用。已連接或正在連接時再次調用 `connect()` 會失敗。普通阻塞連接失敗后可以直接重試，已有連接則應先調用 `close()`。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
}
```

### recv

接收服務器發送的數據。

```php
public function recv(int $size = 65535, int $flag = 0): string|false
```

> [!NOTE]
> `v6.3.2` 的反射信息顯示默認值為 `65536`，實際實現使用 `65535`。本文按運行時行為說明。

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$size` | 單次接收的最大字節數 | `65535` |
| `$flag` | 接收標志，可使用 `Swoole\Client::MSG_PEEK` 或 `Swoole\Client::MSG_WAITALL` | `0` |

**返回值**：成功返回接收到的字符串，失敗返回 `false`。空字符串的含義取決于協議。

| 返回值 | 含義 |
|:---|:---|
| 非空字符串 | 收到的字節串。字符串 `"0"` 也是有效數據 |
| `false` | 讀取失敗，例如超時。可檢查 [errCode](#errcode) |
| `''` | 普通 TCP 讀取時表示對端已關閉發送方向。UDP 可以收到空數據報。按長度分包時也可能表示包格式異常或包不完整 |

請使用 `=== false` 和 `=== ''` 分別判斷，避免把 `"0"` 當成失敗。

未啟用自動分包時，普通 TCP 讀取有數據就可以返回，實際長度可能小于 `$size`。未指定 `MSG_WAITALL` 時，單次讀取上限為 `65535` 字節。

普通讀取可用 `Swoole\Client::MSG_PEEK` 查看數據而不取走，或用 `Swoole\Client::MSG_WAITALL` 等待指定字節數。連接提前關閉時仍應檢查返回長度。當前實現將數值 `1` 特殊處理為 `MSG_WAITALL`，建議直接使用常量名。

> [!TIP]
> 啟用自動分包后，`recv()` 根據協議決定讀取長度和標志。此時不能用 `$size` 限制包長，應設置 `package_max_length`。結束符和長度檢查同時開啟時，優先按結束符讀取。

**示例**

```php
// 已向 TCP 服務器發送請求，讀取最多 4096 字節
$data = $client->recv(4096);
if ($data === false) {
    throw new RuntimeException("接收失敗，錯誤碼 {$client->errCode}");
}
if ($data === '') {
    echo "對端已關閉發送方向\n";
} else {
    echo $data;
}
```

### send

向服務器發送數據。

```php
public function send(string $data, int $flag = 0): int|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$data` | 要發送的非空字符串，支持二進制數據 | 必填 |
| `$flag` | 發送標志，通常使用默認值 | `0` |

**返回值**：成功返回已發送的字節數，失敗返回 `false`。

發送成功僅表示本地完成了相應的寫入。需要確認服務器已處理請求時，還應讀取應用層回復。

**示例**

```php
$data = "hello\r\n";
$sent = $client->send($data);
if ($sent === false) {
    throw new RuntimeException("發送失敗，錯誤碼 {$client->errCode}");
}
if ($sent !== strlen($data)) {
    throw new RuntimeException("只發送了 {$sent} 字節");
}
```

### sendfile

通過流式套接字發送文件。

```php
public function sendfile(string $filename, int $offset = 0, int $length = 0): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$filename` | 文件路徑 | 必填 |
| `$offset` | 起始偏移量，單位為字節，不能為負數 | `0` |
| `$length` | 發送長度，單位為字節，不能為負數。`0` 表示發送到文件末尾 | `0` |

**返回值**：成功返回 `true`，失敗返回 `false`。

> [!WARNING]
> 數據報套接字不支持 `sendfile()`。

**示例**

```php
// 跳過文件開頭的 16 字節，發送剩余內容
$file = __DIR__ . '/data.bin';
if (!$client->sendfile($file, 16)) {
    throw new RuntimeException('發送文件失敗');
}
```

### sendto

向指定地址發送一條數據報。

```php
public function sendto(string $ip, int $port, string $data): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$ip` | 目標地址 | 必填 |
| `$port` | 目標端口 | 必填 |
| `$data` | 要發送的非空字符串 | 必填 |

**返回值**：成功返回 `true`，失敗返回 `false`。

UDP 客戶端可以不調用 `connect()` 直接發送。此時擴展會創建套接字，但不會執行 `connect()` 中的配置和超時設置，也不會從連接池取出連接。

**示例**

```php
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);
if (!$udp->sendto('127.0.0.1', 9502, 'ping')) {
    throw new RuntimeException("發送失敗，錯誤碼 {$udp->errCode}");
}
$udp->close();
```

### enableSSL

在已建立的 `TCP` 或 `TCP6` 明文連接上啟動 `TLS` 握手。

```php
public function enableSSL(): bool
```

**返回值**：握手成功返回 `true`，握手失敗會釋放連接并返回 `false`。

同步客戶端不接受握手完成回調。

如果服務端從連接開始就使用 TLS，請在構造時指定 `SWOOLE_SSL`，無需再次調用 `enableSSL()`。在連接前通過 `set()` 配置 `ssl_verify_peer`、`ssl_host_name`，以及需要的 `ssl_cafile` 或 `ssl_capath`。需要客戶端證書時，同時提供 `ssl_cert_file` 和 `ssl_key_file`。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'ssl_host_name' => 'example.com',
    'ssl_verify_peer' => true,
]);
if (!$client->connect('example.com', 443, 3.0)) {
    throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
}

// 在發送應用數據前手動完成 TLS 握手
if (!$client->enableSSL()) {
    throw new RuntimeException('TLS 握手失敗');
}
```

### getPeerCert

在 `TLS` 握手完成后獲取服務器證書。

```php
public function getPeerCert(): string|bool
```

**返回值**：成功返回證書字符串，失敗返回 `false`。

**示例**

```php
// 在 enableSSL() 成功后讀取證書
$cert = $client->getPeerCert();
if ($cert === false) {
    throw new RuntimeException('獲取服務器證書失敗');
}
echo $cert;
```

### verifyPeerCert

檢查服務器證書的驗證結果。

```php
public function verifyPeerCert(bool $allow_self_signed = false): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$allow_self_signed` | 是否允許自簽名證書 | `false` |

**返回值**：驗證通過返回 `true`，失敗返回 `false`。

**示例**

```php
// 連接前已設置 ssl_verify_peer，且 TLS 握手已完成
if (!$client->verifyPeerCert()) {
    $client->close(true);
    throw new RuntimeException('服務器證書驗證失敗');
}
echo "證書驗證通過\n";
```

### isConnected

檢查客戶端的連接狀態。

```php
public function isConnected(): bool
```

**返回值**：客戶端處于已連接狀態時返回 `true`，否則返回 `false`。

> [!TIP]
> 此方法不會主動探測對端。即使返回 `true`，下一次讀寫仍可能失敗。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
var_dump($client->isConnected()); // bool(false)

if ($client->connect('127.0.0.1', 9501)) {
    var_dump($client->isConnected()); // bool(true)
    $client->close();
    var_dump($client->isConnected()); // bool(false)
}
```

### getsockname

獲取本地地址和端口。

```php
public function getsockname(): array|false
```

**返回值**：成功返回包含 `host` 和 `port` 的數組，例如 `['host' => '127.0.0.1', 'port' => 54321]`，失敗返回 `false`。

**示例**

```php
$local = $client->getsockname();
if ($local !== false) {
    echo "本地地址 {$local['host']}，本地端口 {$local['port']}\n";
}
```

### getpeername

獲取對端地址和端口。

```php
public function getpeername(): array|false
```

**返回值**：成功返回包含 `host` 和 `port` 的數組，失敗返回 `false`。

流式套接字返回連接對端的地址。數據報套接字返回最近一次接收數據報時記錄的來源地址，應在 `recv()` 成功后讀取。

**示例**

```php
$peer = $client->getpeername();
if ($peer !== false) {
    echo "服務器地址 {$peer['host']}，服務器端口 {$peer['port']}\n";
}
```

### close

釋放客戶端持有的連接。

```php
public function close(bool $force = false): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$force` | 是否強制關閉底層連接。設置為 `true` 時，連接不會放回連接池 | `false` |

**返回值**：成功返回 `true`，未連接或關閉失敗時返回 `false`。

成功關閉后，可以在同一個對象上再次調用 `connect()`。

普通連接會直接關閉。啟用 `SWOOLE_KEEP` 時，默認的 `close()` 會嘗試把可復用的連接放回池中。存在未讀數據、已執行 `shutdown()` 或檢測到對端關閉等情況時，連接會被關閉。若請求中途失敗，無法確定下一條回復屬于哪次請求，請用 `close(true)` 強制關閉。

連接池按套接字類型、主機、端口和可選的 `$id` 區分連接。相同的 `$id` 不能跨地址復用連接。是否實際復用以 `$client->reuse` 為準。

> [!TIP]
> 復用時會保留原連接的超時和分包配置，不會重新應用全部 `set()` 選項。連接同一服務時，若協議、超時或登錄身份不同，應分別使用不同的 `$id`。若原連接使用了 PHP 回調 `package_length_func`，每次取用前都必須通過 `set()` 重新提供該回調。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
if ($client->connect('127.0.0.1', 9501)) {
    echo $client->reuse ? '復用了連接' : '新建了連接';
    $client->close();
}
```

### shutdown

關閉指定的通信方向。

```php
public function shutdown(int $how): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$how` | 關閉方式，支持的常量見下表 | 必填 |

**返回值**：成功返回 `true`，失敗返回 `false`。

**支持的關閉方式**

| `$how` | 效果 |
|:---|:---|
| `Swoole\Client::SHUT_RD` | 停止接收 |
| `Swoole\Client::SHUT_WR` | 停止發送，仍可讀取對端回復 |
| `Swoole\Client::SHUT_RDWR` | 停止收發 |

例如，服務端以 TCP 輸入結束作為請求結束標志時，可以在發送完請求后調用 `$client->shutdown(Swoole\Client::SHUT_WR)`，讀完回復后再調用 `close()` 釋放連接。

**示例**

```php
// 假設服務器讀到 EOF 后發送回復，隨后關閉連接
try {
    $request = 'hello';
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException('請求未完整發送');
    }
    if (!$client->shutdown(Swoole\Client::SHUT_WR)) {
        throw new RuntimeException('關閉寫入方向失敗');
    }
    // 關閉寫入方向后仍可接收數據
    while (($data = $client->recv()) !== '') {
        if ($data === false) {
            throw new RuntimeException("接收失敗，錯誤碼 {$client->errCode}");
        }
        echo $data;
    }
} finally {
    $client->close();
}
```

### getSocket

獲取當前連接對應的 `PHP Socket` 對象，可用于調用 `socket_get_option()` 等函數。

```php
public function getSocket(): \Socket|false
```

**返回值**：成功返回 `Socket` 對象，失敗返回 `false`。

> [!IMPORTANT]
> 編譯 `Swoole` 時需要啟用 `sockets` 支持。啟用 `SWOOLE_KEEP` 的客戶端不支持此方法。

**示例**

```php
$socket = $client->getSocket();
if ($socket !== false) {
    // 查詢套接字的接收緩沖區大小，單位為字節
    $size = socket_get_option($socket, SOL_SOCKET, SO_RCVBUF);
    var_dump($size);
}
```

### swoole_client_select

同時等待多個連接的讀寫事件。`swoole_client_select()` 是全局函數。

```php
function swoole_client_select(?array &$read, ?array &$write, ?array &$except, ?float $timeout = 0.5): int|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$read` | 等待讀取的客戶端數組，按引用傳遞 | 必填 |
| `$write` | 等待寫入的客戶端數組，按引用傳遞 | 必填 |
| `$except` | 等待掛斷事件的客戶端數組，按引用傳遞 | 必填 |
| `$timeout` | 等待時間，單位為秒。顯式傳入 `0` 或 `null` 時立即返回 | `0.5` |

**返回值**：成功返回就緒的文件描述符數量，超時返回 `0`，失敗返回 `false`。

不關注的事件可傳入值為 `null` 的變量。至少要提供一個有效的文件描述符。同一描述符出現在多個數組中只計一次。正常返回后，數組只保留對應事件就緒的元素，并保留原鍵名。循環調用時應從原始列表重新生成這些數組。

**示例**

```php
// $clients 是已經發送請求、等待回復的客戶端數組
$read = $clients;
$write = null;
$except = $clients;
$count = swoole_client_select($read, $write, $except, 1.0);

if ($count === false) {
    throw new RuntimeException('等待連接事件失敗');
}
if ($count === 0) {
    echo "等待超時\n";
}
foreach ($read as $key => $client) {
    $data = $client->recv();
    var_dump($key, $data);
}
foreach ($except as $client) {
    $client->close(true);
}
```

> [!TIP]
> 可讀只表示底層套接字有讀取事件。啟用自動分包時，`recv()` 仍可能等待剩余字節。反過來，已保存在客戶端分包緩沖區中的下一條消息也不會讓底層套接字產生新的可讀事件。

`swoole_select()` 是 `swoole_client_select()` 的別名，參數和返回值相同。僅適用於非 Windows 平臺。

```php
$read = [$client];
$write = $except = [];
$count = swoole_select($read, $write, $except, 1.0);
```

## 示例

### 按結束符收包

假設本機的 TCP 服務監聽 `9501` 端口，每收到一行就原樣返回，并保留行尾的 `\r\n`。下面的客戶端發送兩行，再分別讀取兩條回復。

```php
<?php
use Swoole\Client;

$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_check' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);

if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
}

try {
    $request = "hello\r\nworld\r\n";
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException('請求未完整發送');
    }

    for ($i = 0; $i < 2; $i++) {
        $line = $client->recv();
        if ($line === false) {
            throw new RuntimeException("接收失敗，錯誤碼 {$client->errCode}");
        }
        if ($line === '') {
            throw new RuntimeException('對端在回復完成前關閉了連接');
        }
        echo $line;
    }
} finally {
    $client->close();
}
```

TCP 只保證字節順序。即使兩行回復一起到達，第一次 `recv()` 也只返回 `"hello\r\n"`，第二行留在客戶端緩沖區，供下一次 `recv()` 讀取。這里的分包規則只影響接收，發送時仍要自己加上行尾。

### 按長度收包

假設協議用前 4 字節表示正文長度，采用網絡字節序，后面緊跟正文。將上一個示例的 `set()` 配置替換為以下內容。

```php
$client->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 0,
    'package_body_offset' => 4,
    'package_max_length' => 1024 * 1024,
]);
```

長度字段從偏移量 `0` 開始，正文從偏移量 `4` 開始，因此完整包長等于長度字段的值加 `4`。如果服務端按同一協議回顯，可將示例中 `try` 內的收發代碼替換為以下內容。

```php
$body = 'hello';
$packet = pack('N', strlen($body)) . $body;
if ($client->send($packet) !== strlen($packet)) {
    throw new RuntimeException('請求未完整發送');
}

$reply = $client->recv();
if ($reply === false || $reply === '') {
    throw new RuntimeException('未收到完整的數據包');
}
echo substr($reply, 4); // hello
```

`recv()` 返回的包包含包頭。長度字段非法或包長超過 `package_max_length` 時，長度檢查可能返回空字符串。此時應關閉連接，避免把剩余字節當成下一個包頭。

### 測試連接復用

以下測試使用本機臨時端口，無需單獨啟動服務器。第一次調用 `close()` 后應能復用連接，調用 `close(true)` 后應建立新連接。

```php
<?php
use Swoole\Client;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException('創建測試服務器失敗');
}
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
$client = new Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'test');

foreach ([false, true, false] as $index => $expected) {
    if (!$client->connect('127.0.0.1', $port, 2.0)) {
        throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
    }
    if ($client->reuse !== $expected || $client->reuseCount !== (int) $expected) {
        throw new RuntimeException("第 " . ($index + 1) . " 次連接的復用狀態不符");
    }
    if (!$expected) {
        $peer = stream_socket_accept($server, 2.0);
        if (!$peer) {
            throw new RuntimeException('未收到新連接');
        }
    }

    $force = $index > 0;
    if (!$client->close($force)) {
        throw new RuntimeException('關閉連接失敗');
    }
    if ($force) {
        fclose($peer);
    }
}
fclose($server);
echo "OK\n";
```
