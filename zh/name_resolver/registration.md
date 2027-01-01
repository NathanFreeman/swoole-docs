# 服务注册与心跳

[名字解析器](/zh/name_resolver/resolver.html) 的 `join()` 只执行一次注册。使用 `register()` 可以在协程中注册节点并定期续约。

## 方法

### register

```php
public function register(string $name, string $ip, int $port, array $options = [], float $interval = 5.0): Swoole\NameResolver\Registration
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$name` | 服务名 | 必填 |
| `$ip` | 消费者可以访问的节点 IP | 必填 |
| `$port` | 服务端口 | 必填 |
| `$options` | 解析器选项，例如权重 `weight` | `[]` |
| `$interval` | 续约间隔，单位为秒，必须大于 0 且不超过 86400 | `5.0` |

**返回值**：成功返回 `Registration`。在协程外调用、初始注册失败或无法启动续约时会抛出异常。

### heartbeat

```php
public function heartbeat(string $name, string $ip, int $port, array $options = [])
```

手动续约一次，参数与 `register()` 的前四项相同。返回值取决于后端。Consul 更新 TTL 检查，Nacos 可返回下次心跳的时间间隔。托管注册会自动调用此方法。

## Registration

| 方法 | 说明 |
|:---|:---|
| `onError(callable $handler): self` | 续约失败时通知回调，参数为 `Throwable` |
| `isRunning(): bool` | 当前进程是否仍在续约 |
| `getLastError(): ?Throwable` | 最近的错误，无错误时为 `null` |
| `getLastHeartbeat(): ?float` | 最近一次心跳的 Unix 时间戳 |
| `stopRenewal(): void` | 停止续约，保留远端注册 |
| `stop(): bool` | 在协程中停止续约并注销节点 |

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

## 随服务器启动

在 `Server::set()` 中配置服务名和解析器，内置 `ServiceRegistration` 会管理注册与退出。未指定 `service_resolver` 时，`name_resolver` 中必须恰好有一个匹配项。监听通配地址或 Unix 套接字时，显式填写可访问的 `service_address` 和端口。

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
