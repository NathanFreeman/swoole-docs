# 内置解析器

Swoole 内置了 `Redis`、`Nacos`、`Consul` 三种名字解析器，均继承 [Swoole\NameResolver](/zh/name_resolver/resolver.html)。

> [!NOTE]
> 构造参数 `$url` 必须包含 scheme 和 host；host 不是合法 `IP` 时会在构造时解析为 `IP`。`$prefix` 会拼接到服务名前。

## Redis

```php
public function __construct(string $url, string $prefix = 'swoole:service:')
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$url` | `Redis` 地址，支持 `tcp`/`redis`/`rediss` 协议；未指定端口时默认 `6379` | 必填 |
| `$prefix` | 服务名前缀 | `'swoole:service:'` |

Redis 使用集合存储节点。新写入的成员包含 `host`、`port`、`weight` 和 `expires`。需要安装 `phpredis`。使用 `withTtl(float $seconds)` 设置有效期，`withTlsOptions(array $options)` 设置 TLS 选项。托管注册的 TTL 必须大于心跳间隔与注册中心请求超时之和。

| 方法 | 说明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 通过 `sAdd` 写入节点 |
| `leave(string $name, string $ip, int $port): bool` | 通过 `sRem` 移除节点 |
| `getCluster(string $name): ?Cluster` | 通过 `sMembers` 读取节点并构造 [Cluster](/zh/name_resolver/cluster.html) |

**示例**

```php
<?php
$resolver = new Swoole\NameResolver\Redis('redis://127.0.0.1:6379');
swoole_name_resolver_add($resolver);
```

## Nacos

```php
public function __construct(string $url, string $prefix = 'swoole_service_')
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$url` | `Nacos` 地址，例如 `http://127.0.0.1:8848` | 必填 |
| `$prefix` | 服务名前缀 | `'swoole_service_'` |

通过 `Nacos` 的 `/nacos/v1/ns/instance` 接口注册、摘除和查询节点。

| 方法 | 说明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 使用 `weight`、`enabled`、`metadata` 配置节点。命名空间通过 `withNamespace()` 指定 |
| `leave(string $name, string $ip, int $port): bool` | 摘除节点 |
| `getCluster(string $name): ?Cluster` | 查询实例列表并构造 [Cluster](/zh/name_resolver/cluster.html) |

**示例**

```php
<?php
$resolver = new Swoole\NameResolver\Nacos('http://127.0.0.1:8848');
swoole_name_resolver_add($resolver);
```

## Consul

```php
public function __construct(string $url, string $prefix = 'swoole_service_')
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$url` | `Consul` 地址，例如 `http://127.0.0.1:8500` | 必填 |
| `$prefix` | 服务名前缀 | `'swoole_service_'` |

通过 `Consul` 的 `/v1/agent/service/register`、`/v1/agent/service/deregister` 和 `/v1/health/service` 接口操作节点。

| 方法 | 说明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 注册节点；`$options` 支持 `weight`（默认 `100`） |
| `leave(string $name, string $ip, int $port): bool` | 摘除节点 |
| `enableMaintenanceMode(string $name, string $ip, int $port, bool $enable = true, string $reason = ''): bool` | 将节点置为维护模式 |
| `getCluster(string $name): ?Cluster` | 查询服务目录并构造 [Cluster](/zh/name_resolver/cluster.html) |

**示例**

```php
<?php
$resolver = new Swoole\NameResolver\Consul('http://127.0.0.1:8500');
swoole_name_resolver_add($resolver);
```

## 节点配置与健康检查

以下方法返回当前解析器，可在注册或查询前连续调用。`withTimeout(float $seconds)` 设置请求超时，单位为秒，必须大于零。自动续约见[服务注册与心跳](/zh/name_resolver/registration.html)。

| 解析器 | 方法 | 说明 |
|:---|:---|:---|
| Nacos | `withNamespace(string $namespace)` | 设置命名空间，`public` 使用默认空间 |
| Nacos | `withGroup(string $group)` | 设置非空分组名 |
| Nacos | `withCluster(string $cluster)` | 设置非空集群名 |
| Nacos | `withEphemeral(bool $ephemeral)` | 选择临时或持久实例 |
| Nacos | `withAccessToken(string $token)` | 设置访问令牌 |
| Consul | `withToken(string $token)` | 设置 ACL 令牌 |
| Consul | `withDatacenter(string $datacenter)` | 指定数据中心 |
| Consul | `withNamespace(string $namespace)` | 指定命名空间 |

**示例**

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

在协程中更新已有的 Consul 检查项。`$checkId` 为检查编号，状态只接受 `passing`、`warning`、`critical`。成功返回 `true`，检查编号为空或状态非法会抛出异常。

```php
$consul->updateHealth('service:orders-1', 'passing', 'ready');
```
