# Service registration and heartbeats

The [resolver](/en/name_resolver/resolver.html) performs a single registration with `join()`. Use `register()` in a coroutine to register a node and renew it periodically.

## Methods

### register

```php
public function register(string $name, string $ip, int $port, array $options = [], float $interval = 5.0): Swoole\NameResolver\Registration
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$name` | Service name | Required |
| `$ip` | Node IP reachable by clients | Required |
| `$port` | Service port | Required |
| `$options` | Resolver options such as `weight` | `[]` |
| `$interval` | Renewal interval in seconds, greater than 0 and at most 86400 | `5.0` |

**Return value** Returns a `Registration`. Calling outside a coroutine, failed registration or failure to start renewal raises an exception.

### heartbeat

```php
public function heartbeat(string $name, string $ip, int $port, array $options = [])
```

Renew once using the first four arguments of `register()`. Results depend on the backend. Consul updates a TTL check and Nacos can return the next heartbeat interval. Managed registration calls this method automatically.

## Registration

| Method | Purpose |
|:---|:---|
| `onError(callable $handler): self` | Pass a renewal failure to the callback as a `Throwable` |
| `isRunning(): bool` | Check whether renewal runs in this process |
| `getLastError(): ?Throwable` | Get the last error or `null` |
| `getLastHeartbeat(): ?float` | Read the most recent heartbeat timestamp |
| `stopRenewal(): void` | Stop renewal without deregistering |
| `stop(): bool` | Stop renewal and deregister inside a coroutine |

**Example**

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

## Register on server startup

Set the service name and resolver in `Server::set()`. The built-in `ServiceRegistration` manages registration and shutdown. Without `service_resolver`, exactly one entry in `name_resolver` must match. For wildcard addresses or Unix sockets, supply a reachable `service_address` and port.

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
