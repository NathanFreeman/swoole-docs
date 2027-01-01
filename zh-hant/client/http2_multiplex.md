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

#### 空閑連接檢測 {#idle-options}

| 配置項 | 說明 | 默認值 |
|:---|:---|:---|
| `heartbeat_check_interval` | 檢查空閑連接的間隔，單位為秒。非正值使用默認值 | `3` |
| `heartbeat_idle_time` | 無在途請求時的空閑關閉時間，非正值禁用自動關閉 | `10` 秒 |

檢查協程啟動后修改這兩項，要到連接關閉并重新建立時生效。

**示例**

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
