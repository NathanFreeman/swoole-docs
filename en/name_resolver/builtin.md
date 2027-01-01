# Built-in Resolvers

Swoole provides three built-in name resolvers — `Redis`, `Nacos`, and `Consul` — all extending [Swoole\NameResolver](/en/name_resolver/resolver.html).

> [!NOTE]
> The constructor parameter `$url` must contain a scheme and host; if the host is not a valid `IP`, it is resolved to an `IP` at construction time. `$prefix` is prepended to service names.

## Redis

```php
public function __construct(string $url, string $prefix = 'swoole:service:')
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$url` | The `Redis` URL, supporting the `tcp`/`redis`/`rediss` schemes; defaults to port `6379` when no port is given | Required |
| `$prefix` | The service name prefix | `'swoole:service:'` |

Redis stores nodes in a set. New members include `host`, `port`, `weight` and `expires`. Install `phpredis`. Use `withTtl(float $seconds)` to set the lifetime and `withTlsOptions(array $options)` for TLS. For managed registration, the TTL must exceed the heartbeat interval plus the registry request timeout.

| Method | Description |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | Writes the node via `sAdd` |
| `leave(string $name, string $ip, int $port): bool` | Removes the node via `sRem` |
| `getCluster(string $name): ?Cluster` | Reads nodes via `sMembers` and builds a [Cluster](/en/name_resolver/cluster.html) |

**Example**

```php
<?php
$resolver = new Swoole\NameResolver\Redis('redis://127.0.0.1:6379');
swoole_name_resolver_add($resolver);
```

## Nacos

```php
public function __construct(string $url, string $prefix = 'swoole_service_')
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$url` | The `Nacos` URL, e.g. `http://127.0.0.1:8848` | Required |
| `$prefix` | The service name prefix | `'swoole_service_'` |

Nodes are registered, removed, and queried through the `Nacos` `/nacos/v1/ns/instance` API.

| Method | Description |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | Set `weight`, `enabled` and `metadata`. Select the namespace with `withNamespace()` |
| `leave(string $name, string $ip, int $port): bool` | Removes a node |
| `getCluster(string $name): ?Cluster` | Queries the instance list and builds a [Cluster](/en/name_resolver/cluster.html) |

**Example**

```php
<?php
$resolver = new Swoole\NameResolver\Nacos('http://127.0.0.1:8848');
swoole_name_resolver_add($resolver);
```

## Consul

```php
public function __construct(string $url, string $prefix = 'swoole_service_')
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$url` | The `Consul` URL, e.g. `http://127.0.0.1:8500` | Required |
| `$prefix` | The service name prefix | `'swoole_service_'` |

Nodes are managed through the `Consul` `/v1/agent/service/register`, `/v1/agent/service/deregister`, and `/v1/health/service` APIs.

| Method | Description |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | Registers a node; `$options` supports `weight` (default `100`) |
| `leave(string $name, string $ip, int $port): bool` | Removes a node |
| `enableMaintenanceMode(string $name, string $ip, int $port, bool $enable = true, string $reason = ''): bool` | Puts a node into maintenance mode |
| `getCluster(string $name): ?Cluster` | Queries the service catalog and builds a [Cluster](/en/name_resolver/cluster.html) |

**Example**

```php
<?php
$resolver = new Swoole\NameResolver\Consul('http://127.0.0.1:8500');
swoole_name_resolver_add($resolver);
```

## Node settings and health checks

The following setters return the resolver and can be chained before registration or lookup. `withTimeout(float $seconds)` sets a positive request timeout in seconds. See [service registration and heartbeats](/en/name_resolver/registration.html) for automatic renewal.

| Resolver | Method | Purpose |
|:---|:---|:---|
| Nacos | `withNamespace(string $namespace)` | Select a namespace. `public` uses the default |
| Nacos | `withGroup(string $group)` | Set a nonempty group |
| Nacos | `withCluster(string $cluster)` | Set a nonempty cluster |
| Nacos | `withEphemeral(bool $ephemeral)` | Select ephemeral or persistent instances |
| Nacos | `withAccessToken(string $token)` | Set an access token |
| Consul | `withToken(string $token)` | Set an ACL token |
| Consul | `withDatacenter(string $datacenter)` | Select a datacenter |
| Consul | `withNamespace(string $namespace)` | Select a namespace |

**Example**

```php
$nacos = new Swoole\NameResolver\Nacos('http://127.0.0.1:8848');
$nacos->withNamespace('public')->withGroup('DEFAULT_GROUP')
    ->withCluster('DEFAULT')->withEphemeral(true);
$consul = new Swoole\NameResolver\Consul('http://127.0.0.1:8500');
$consul->withDatacenter('dc1')->withTimeout(2.0);
```

### updateHealth

```php
public function updateHealth(string $checkId, string $status, string $output = ''): bool
```

Update an existing Consul check inside a coroutine. Supply a check ID and one of `passing`, `warning` or `critical`. Returns `true` on success. An empty ID or invalid status raises an exception.

```php
$consul->updateHealth('service:orders-1', 'passing', 'ready');
```
