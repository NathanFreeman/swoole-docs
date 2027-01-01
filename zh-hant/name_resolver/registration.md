# 服務注冊與心跳

[名字解析器](/zh-hant/name_resolver/resolver.html) 的 `join()` 只執行一次注冊。使用 `register()` 可以在協程中注冊節點并定期續約。

## 方法

### register

```php
public function register(string $name, string $ip, int $port, array $options = [], float $interval = 5.0): Swoole\NameResolver\Registration
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$name` | 服務名 | 必填 |
| `$ip` | 消費者可以訪問的節點 IP | 必填 |
| `$port` | 服務端口 | 必填 |
| `$options` | 解析器選項，例如權重 `weight` | `[]` |
| `$interval` | 續約間隔，單位為秒，必須大于 0 且不超過 86400 | `5.0` |

**返回值**：成功返回 `Registration`。在協程外調用、初始注冊失敗或無法啟動續約時會拋出異常。

### heartbeat

```php
public function heartbeat(string $name, string $ip, int $port, array $options = [])
```

手動續約一次，參數與 `register()` 的前四項相同。返回值取決于后端。Consul 更新 TTL 檢查，Nacos 可返回下次心跳的時間間隔。托管注冊會自動調用此方法。

## Registration

| 方法 | 說明 |
|:---|:---|
| `onError(callable $handler): self` | 續約失敗時通知回調，參數為 `Throwable` |
| `isRunning(): bool` | 當前進程是否仍在續約 |
| `getLastError(): ?Throwable` | 最近的錯誤，無錯誤時為 `null` |
| `getLastHeartbeat(): ?float` | 最近一次心跳的 Unix 時間戳 |
| `stopRenewal(): void` | 停止續約，保留遠端注冊 |
| `stop(): bool` | 在協程中停止續約并注銷節點 |

**示例**

```php
<?php
use Swoole\Coroutine;
use Swoole\NameResolver\Redis;

Swoole\Coroutine\run(function () {
    $resolver = new Redis('redis://127.0.0.1:6379');
    $registration = $resolver->withTimeout(1.0)->register('orders', '127.0.0.1', 9501);
    try {
        $registration->onError(function (Throwable $error) {
            error_log($error->getMessage());
        });
        Coroutine::sleep(6);
        var_dump($registration->isRunning(), $registration->getLastHeartbeat());
    } finally {
        $registration->stop();
    }
});
```

## 隨服務器啟動

在 `Server::set()` 中配置服務名和解析器，內置 `ServiceRegistration` 會管理注冊與退出。未指定 `service_resolver` 時，`name_resolver` 中必須恰好有一個匹配項。監聽通配地址或 Unix 套接字時，顯式填寫可訪問的 `service_address` 和端口。

```php
$server->set([
    'service_name' => 'orders',
    'service_resolver' => new Swoole\NameResolver\Redis('redis://127.0.0.1:6379'),
    'service_address' => '127.0.0.1',
    'service_port' => 9501,
    'service_options' => ['weight' => 100],
    'service_heartbeat_interval' => 5.0,
]);
```
