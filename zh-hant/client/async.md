# 異步回調客戶端

`Swoole\Async\Client` 支持 `TCP`、`UDP` 和 `Unix Socket`。使用 [on](#on) 注冊事件回調，再調用 [connect](#connect) 發起連接。連接成功后在 `connect` 回調中發送請求，在 `receive` 回調中處理返回的數據。

> [!WARNING]
> [Swoole\Client](/zh-hant/client/sync.html) 的構造方法不支持將 `$async` 設置為 `true`，請直接創建 `Swoole\Async\Client` 對象。

## 屬性

`Swoole\Async\Client` 繼承自 [Swoole\Client](/zh-hant/client/sync.html#屬性)。異步客戶端常用的屬性如下。

### errCode

連接失敗時可在 `error` 回調中讀取錯誤碼。

```php
public int $errCode = 0;
```

### sock

當前套接字的文件描述符。底層連接釋放后恢復為 `-1`。

```php
public int $sock = -1;
```

### type

構造方法傳入的套接字類型及附加標志。

```php
public int $type = 0;
```

### setting

通過 [set](#set) 保存的客戶端配置。

```php
public ?array $setting = null;
```

## 方法

以下示例中的 `$client` 為 `Swoole\Async\Client` 對象。各方法的示例可以單獨參考，完整的注冊和調用順序見[示例](#示例)。

### __construct

創建異步回調客戶端。

```php
public function __construct(int $type)
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$type` | 套接字類型。建立加密連接時可組合 `SWOOLE_SSL` 標志 | 必填 |

**支持的類型**

| 常量 | 說明 |
|:---|:---|
| `SWOOLE_SOCK_TCP`、`SWOOLE_SOCK_TCP6` | IPv4、IPv6 的 TCP 連接 |
| `SWOOLE_SOCK_UDP`、`SWOOLE_SOCK_UDP6` | IPv4、IPv6 的 UDP 數據報 |
| `SWOOLE_SOCK_UNIX_STREAM`、`SWOOLE_SOCK_UNIX_DGRAM` | Unix 域流式套接字、數據報套接字 |

**示例**

```php
use Swoole\Async\Client;

$client = new Client(SWOOLE_SOCK_TCP);
$udp = new Client(SWOOLE_SOCK_UDP);
$tls = new Client(SWOOLE_SOCK_TCP | SWOOLE_SSL);
```

### set

設置客戶端參數。該方法繼承自 [Swoole\Client::set](/zh-hant/client/sync.html#set)，應在 `connect()` 前調用。

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | 客戶端配置數組 | 必填 |

**返回值**：配置合并成功返回 `true`。建立連接時才會解析配置。

在構造時傳入 `SWOOLE_SSL` 或在連接後調用 `enableSSL()` 啟用 TLS。

#### 連接與緩沖區 {#set-connection}

<!-- @include: @/includes/zh-hant/settings.md#connection-sync -->

**示例**

```php
<?php
$client->set([
    'open_tcp_nodelay' => true,
    'socket_buffer_size' => 1048576,
]);
```

#### 發送緩沖區水位 {#async-buffers}

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `buffer_high_watermark` | `int` | 注冊 `bufferFull` 回調後，`0` 表示使用發送緩沖區的 80%（字節） | `0` |
| `buffer_low_watermark` | `int` | 緩沖區回落後觸發 `BufferEmpty` 的閾值（字節） | `0` |

**示例**

```php
<?php
$client->set([
    'buffer_high_watermark' => 524288,
    'buffer_low_watermark' => 131072,
]);
```

#### 協議與分包 {#set-packet}

按實際協議選擇結束符、長度字段或內置解析器中的一種。

<!-- @include: @/includes/zh-hant/settings.md#packet-sync -->

**示例**

```php
<?php
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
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

<!-- @include: @/includes/zh-hant/settings.md#tls-sync -->

**示例**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
]);
```

#### 使用示例 {#set-examples}

```php
<?php
$client = new Swoole\Async\Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
    'buffer_high_watermark' => 512 * 1024,
    'buffer_low_watermark' => 128 * 1024,
]);
```

### on

注冊事件回調函數。

```php
public function on(string $event, callable $callback): bool
```

> [!NOTE]
> `v6.3.2` 的反射信息將首個參數命名為 `$host`，開發分支已更正為 `$event`。跨版本調用時請使用位置參數。

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$event` | 完整的事件名稱，不區分大小寫 | 必填 |
| `$callback` | 事件觸發時執行的回調函數 | 必填 |

**返回值**：注冊成功返回 `true`。事件名稱不支持時產生警告并返回 `false`。

**支持的事件**

| 事件名稱 | 觸發時機 | 回調參數 |
|:---|:---|:---|
| `connect` | 流式連接建立成功，或數據報套接字準備就緒 | `$client` |
| `receive` | 收到數據。開啟分包后按協議交付數據包 | `$client`、`$data` |
| `error` | 連接失敗或連接超時 | `$client` |
| `close` | 已建立的連接關閉 | `$client` |
| `bufferFull` | 流式套接字的輸出緩沖區達到高水位 | `$client` |
| `bufferEmpty` | 達到高水位后，待發送的數據量降至低水位或以下 | `$client` |

> [!IMPORTANT]
> - `TCP` 和 `Unix Stream` 必須在連接前注冊 `connect`、`receive`、`error`、`close` 四個回調。缺少必需的回調會觸發致命錯誤。
> - `UDP` 和 `Unix Dgram` 必須注冊 `receive`。建議同時注冊 `connect`，以便在套接字就緒時開始監聽讀事件并發送數據。使用需要異步解析的域名時還需注冊 `error`。
> - 重復注冊同一事件會替換之前的回調。動態啟用加密時，握手完成回調由 [enableSSL](#enablessl) 單獨指定。

**示例**

```php
$client->on('connect', function ($client) {
    $client->send("hello\r\n");
});
$client->on('receive', function ($client, string $data) {
    echo $data;
    $client->close();
});
$client->on('error', function ($client) {
    echo "連接失敗，錯誤碼 {$client->errCode}\n";
});
$client->on('close', function ($client) {
    echo "連接已關閉\n";
});
```

### connect

發起異步連接。

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$host` | 服務器 IP 地址、域名或 Unix 域套接字路徑 | 必填 |
| `$port` | 服務器端口，使用 Unix 域套接字時可省略 | `0` |
| `$timeout` | 連接超時時間，單位為秒，支持浮點數 | `0.5` |
| `$sock_flag` | TCP 使用默認值即可。UDP 設置為 `1` 時只接收指定對端的數據報 | `0` |

**返回值**：成功發起連接返回 `true`，立即失敗返回 `false`。TCP 連接是否建立成功應以 `connect` 和 `error` 回調為準。

> [!TIP]
> `$timeout` 不能限制等待業務回復的時間。需要限制等待時間時，可使用 `Swoole\Timer::after()` 設置定時器，在收到回復或連接關閉時清除。

**示例**

```php
// 已通過 on() 注冊所需的事件回調
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("發起連接失敗，錯誤碼 {$client->errCode}");
}
Swoole\Event::wait();
```

### send

向服務器發送數據。該方法繼承自 [Swoole\Client::send](/zh-hant/client/sync.html#send)。

```php
public function send(string $data, int $flag = 0): int|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$data` | 待發送的非空字符串，支持二進制數據 | 必填 |
| `$flag` | 發送標志，通常使用默認值 | `0` |

**返回值**：成功返回本次接受的字節數，失敗返回 `false`。數據可能仍在輸出緩沖區中，調用后立即關閉連接可能導致數據未完整發送。

**示例**

```php
$client->on('connect', function ($client) {
    $request = "ping\r\n";
    if ($client->send($request) !== strlen($request)) {
        $client->close();
    }
});
```

### enableSSL

在已建立的 `TCP` 或 `TCP6` 連接上啟動異步 `TLS` 握手。使用 `STARTTLS` 時，應先等待服務器確認可以切換到加密通信。

```php
public function enableSSL(callable $onSslReady): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$onSslReady` | 握手成功后執行的回調函數，參數為當前客戶端對象 | 必填 |

**返回值**：成功啟動握手返回 `true`，啟動失敗返回 `false`。應在 `$onSslReady` 回調中發送加密數據。

> [!TIP]
> 如果構造時已指定 `SWOOLE_SSL`，客戶端會在握手成功后調用 `connect` 回調，無需再調用 `enableSSL()`。

**示例**

```php
// 在注冊其他回調后連接 example.com 的 443 端口，構造時未指定 SWOOLE_SSL
$client->set(['ssl_host_name' => 'example.com', 'ssl_verify_peer' => true]);
$client->on('connect', function ($client) {
    $started = $client->enableSSL(function ($client) {
        $client->send("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n");
    });
    if (!$started) {
        $client->close();
    }
});
```

### isConnected

檢查客戶端的連接狀態。

```php
public function isConnected(): bool
```

**返回值**：已連接返回 `true`，尚未建立連接或已關閉返回 `false`。

**示例**

```php
$client->on('connect', function ($client) {
    var_dump($client->isConnected()); // bool(true)
});
$client->on('close', function ($client) {
    var_dump($client->isConnected()); // bool(false)
});
```

### sleep

暫停監聽套接字的讀事件。調用后，客戶端仍可處理待寫入的數據。

```php
public function sleep(): bool
```

**返回值**：暫停成功返回 `true`，失敗返回 `false`。

**示例**

```php
// 每收到一個包就暫停讀取 100 毫秒
$client->on('receive', function ($client, string $data) {
    echo $data;
    if ($client->sleep()) {
        Swoole\Timer::after(100, function () use ($client) {
            if ($client->isConnected()) {
                $client->wakeup();
            }
        });
    }
});
```

### wakeup

恢復 [sleep](#sleep) 暫停的讀事件。請通過定時器或其他事件恢復讀取，避免在暫停后等待下一次 `receive` 回調。

```php
public function wakeup(): bool
```

**返回值**：恢復成功返回 `true`，失敗返回 `false`。

**示例**

```php
// 在定時器回調中恢復已暫停的客戶端
if ($client->isConnected() && !$client->wakeup()) {
    $client->close();
}
```

### pause

[sleep](#sleep) 的別名，暫停讀取數據。

```php
public function pause(): bool
```

**返回值**：暫停成功返回 `true`，失敗返回 `false`。

**示例**

```php
// 輸出緩沖區達到高水位時暫停讀取，配合下面的 bufferEmpty 回調使用
$client->on('bufferFull', function ($client) {
    $client->pause();
});
```

### resume

[wakeup](#wakeup) 的別名，恢復讀取數據。

```php
public function resume(): bool
```

**返回值**：恢復成功返回 `true`，失敗返回 `false`。

**示例**

```php
$client->on('bufferEmpty', function ($client) {
    $client->resume();
});
```

### close

關閉當前連接，或取消尚未完成的連接。

```php
public function close(bool $force = false): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$force` | 保留與父類一致的方法簽名。異步客戶端不使用同步客戶端的連接池，此參數不改變關閉行為 | `false` |

**返回值**：關閉成功返回 `true`，沒有可關閉的連接或關閉失敗時返回 `false`。

> [!TIP]
> 已建立的連接關閉時觸發 `close` 回調。取消仍在建立中的連接時不會觸發該回調。擴展會在 `close` 或 `error` 回調結束后釋放連接，無需在這兩個回調中再次調用 `close()`。

**示例**

```php
// 已啟用按結束符分包，收到最后一條回復后關閉連接
$client->on('receive', function ($client, string $data) {
    if ($data === "END\r\n") {
        $client->close();
    }
});
```

## 示例

### TCP 回顯客戶端

假設本機的 `9501` 端口運行著按行回顯的服務。客戶端發送兩行數據，在收到第二行后關閉連接。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;

$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);

$client->on('connect', function (Client $client) {
    $request = "hello\r\nworld\r\n";
    if ($client->send($request) !== strlen($request)) {
        $client->close();
    }
});
$client->on('receive', function (Client $client, string $data) {
    static $lines = 0;
    echo $data;
    if (++$lines === 2) {
        $client->close();
    }
});
$client->on('error', function (Client $client) {
    echo "連接失敗，錯誤碼 {$client->errCode}\n";
});
$client->on('close', function (Client $client) {
    echo "連接已關閉\n";
});

if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException('無法發起連接');
}
Event::wait();
```

### UDP 客戶端

向本機的 `9502` 端口發送一個數據報。若兩秒內沒有收到回復，定時器會關閉客戶端。使用 `$sock_flag = 1` 限定回復來源。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$client = new Client(SWOOLE_SOCK_UDP);
$timer = null;
$client->on('connect', function (Client $client) use (&$timer) {
    $timer = Timer::after(2000, function () use ($client) {
        echo "等待回復超時\n";
        $client->close();
    });
    if ($client->send('ping') === false) {
        Timer::clear($timer);
        $client->close();
    }
});
$client->on('receive', function (Client $client, string $data) use (&$timer) {
    Timer::clear($timer);
    var_dump($client->getpeername(), $data);
    $client->close();
});

if (!$client->connect('127.0.0.1', 9502, 0.5, 1)) {
    throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
}
Event::wait();
```

### 測試回調順序與分包

以下測試在同一進程內監聽本機臨時端口，無需另啟服務器。服務器一次寫入兩條帶長度字段的消息。客戶端收到第一條后暫停讀取，定時器恢復讀取后再接收第二條。回調順序和包內容都符合預期時輸出 `OK`。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException('創建測試服務器失敗');
}
stream_set_blocking($server, false);
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
Event::add($server, function ($server) {
    $peer = stream_socket_accept($server, 0);
    if (!$peer) {
        throw new RuntimeException('接受連接失敗');
    }
    Event::del($server);
    $frames = pack('N', 3) . 'one' . pack('N', 3) . 'two';
    if (fwrite($peer, $frames) !== strlen($frames)) {
        throw new RuntimeException('測試數據未完整寫入');
    }
    fclose($peer);
});

$events = [];
$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 0,
    'package_body_offset' => 4,
]);
$client->on('connect', function (Client $client) use (&$events) {
    $events[] = 'connect';
});
$client->on('receive', function (Client $client, string $data) use (&$events) {
    $events[] = $data;
    if ($data === pack('N', 3) . 'one') {
        if (!$client->sleep()) {
            throw new RuntimeException('暫停讀取失敗');
        }
        Timer::after(10, function () use ($client, &$events) {
            $events[] = 'wakeup';
            if (!$client->wakeup()) {
                throw new RuntimeException('恢復讀取失敗');
            }
        });
    } else {
        $client->close();
    }
});
$client->on('error', function (Client $client) {
    throw new RuntimeException("連接失敗，錯誤碼 {$client->errCode}");
});
$client->on('close', function (Client $client) use (&$events) {
    $events[] = 'close';
});

if (!$client->connect('127.0.0.1', $port, 2.0)) {
    throw new RuntimeException('無法發起連接');
}
Event::wait();
fclose($server);

$expected = ['connect', pack('N', 3) . 'one', 'wakeup', pack('N', 3) . 'two', 'close'];
if ($events !== $expected) {
    throw new RuntimeException('回調順序或數據包內容不符');
}
echo "OK\n";
```
