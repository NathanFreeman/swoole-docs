# HTTP/2 多路復用客戶端

`Swoole\Coroutine\Http2\MultiplexClient` 繼承自 [HTTP2 客戶端](/zh-hant/client/http2.html)。多個協程可共享一個實例。客戶端在首次請求時建立連接，由一個接收協程按流 ID 將響應交給發起請求的協程。請確保已啟用 HTTP/2 和內置類庫。

## 方法

### request

```php
public function request(Swoole\Http2\Request $request, float $timeout = -1): Swoole\Http2\Response|false
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$request` | 每個并發請求使用一個獨立的請求對象 | 必填 |
| `$timeout` | 等待響應的秒數。非正值使用客戶端 `timeout`，未配置時無限等待 | `-1` |

**返回值**：成功返回響應對象。連接或發送失敗、超時、取消、連接中斷時返回 `false`。多個協程共享 `errCode` 和 `errMsg`，失敗后應立即讀取。

> [!WARNING]
> `send()`、`recv()`、`read()`、`write()` 和 `goaway()` 會拋出異常。需要自行操作流時請使用父類。

### set

繼承 [HTTP/2 客戶端的 set()](/zh-hant/client/http2.html#set)。`request()` 未設置正超時時間時使用 `timeout`。

```php
public function set(array $settings): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$settings` | 客戶端配置數組 | 必填 |

HTTPS 連接請將構造函數的第三個參數設為 `true`。客戶端自行處理 HTTP 消息邊界，無需配置 TCP 分包。

#### 連接與超時 {#set-connection}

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

#### 響應緩沖區 {#set-h2}

單位為字節。

<!-- @include: @/includes/zh-hant/settings.md#h2-http2-max-buffered-response-bytes -->

**示例**

```php
<?php
$client->set([
    'http2_max_buffered_response_bytes' => 16777216,
]);
```

#### 空閑連接檢測 {#idle-options}

`request()` 未指定正超時且未配置 `timeout` 時，等待響應沒有時間上限。

檢查協程啟動後修改這兩項，需要重新連接才會生效。

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `heartbeat_check_interval` | `float` | 檢查空閑連接的間隔，單位為秒。非正值使用默認值 | `3` |
| `heartbeat_idle_time` | `float` | 無在途請求時的空閑關閉時間，非正值禁用自動關閉 | `10` |

**示例**

```php
<?php
$client->set([
    'heartbeat_check_interval' => 5,
    'heartbeat_idle_time' => 30,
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
    $client = new Swoole\Coroutine\Http2\MultiplexClient('127.0.0.1', 9501);
    $client->set([
        'timeout' => 3.0,
        'heartbeat_check_interval' => 2,
        'heartbeat_idle_time' => 15,
    ]);
    var_dump($client->request(new Swoole\Http2\Request()));
    $client->close();
});
```

### close

全部請求結束后調用 `close()`，釋放連接并結束接收和檢查協程。提前關閉會導致還在等待的請求失敗。

## 示例

以下示例使用本機 `9501` 端口的明文 HTTP/2 服務。

```php
<?php
use Swoole\Coroutine;
use Swoole\Coroutine\Http2\MultiplexClient;
use Swoole\Coroutine\WaitGroup;
use Swoole\Http2\Request;

Swoole\Coroutine\run(function () {
    $client = new MultiplexClient('127.0.0.1', 9501);
    $client->set(['timeout' => 3, 'heartbeat_idle_time' => 10]);
    $group = new WaitGroup();
    foreach (['/a', '/b'] as $path) {
        $group->add();
        Coroutine::create(function () use ($group, $client, $path) {
            try {
                $request = new Request();
                $request->path = $path;
                $response = $client->request($request, 2.0);
                var_dump($path, $response === false ? $client->errMsg : $response->statusCode);
            } finally {
                $group->done();
            }
        });
    }
    $group->wait();
    $client->close();
});
```
