# 內置解析器

Swoole 內置了 `Redis`、`Nacos`、`Consul` 三種名字解析器，均繼承 [Swoole\NameResolver](/zh-hant/name_resolver/resolver.html)。

> [!NOTE]
> 構造參數 `$url` 必須包含 scheme 和 host；host 不是合法 `IP` 時會在構造時解析爲 `IP`。`$prefix` 會拼接到服務名前。

## Redis

```php
public function __construct(string $url, string $prefix = 'swoole:service:')
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$url` | `Redis` 地址，支持 `tcp`/`redis`/`rediss` 協議；未指定端口時默認 `6379` | 必填 |
| `$prefix` | 服務名前綴 | `'swoole:service:'` |

Redis 使用集合存儲節點。新寫入的成員包含 `host`、`port`、`weight` 和 `expires`。需要安裝 `phpredis`。使用 `withTtl(float $seconds)` 設置有效期，`withTlsOptions(array $options)` 設置 TLS 選項。托管注冊的 TTL 必須大于心跳間隔與注冊中心請求超時之和。

| 方法 | 說明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 通過 `sAdd` 寫入節點 |
| `leave(string $name, string $ip, int $port): bool` | 通過 `sRem` 移除節點 |
| `getCluster(string $name): ?Cluster` | 通過 `sMembers` 讀取節點並構造 [Cluster](/zh-hant/name_resolver/cluster.html) |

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

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$url` | `Nacos` 地址，例如 `http://127.0.0.1:8848` | 必填 |
| `$prefix` | 服務名前綴 | `'swoole_service_'` |

通過 `Nacos` 的 `/nacos/v1/ns/instance` 接口註冊、摘除和查詢節點。

| 方法 | 說明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 使用 `weight`、`enabled`、`metadata` 配置節點。命名空間通過 `withNamespace()` 指定 |
| `leave(string $name, string $ip, int $port): bool` | 摘除節點 |
| `getCluster(string $name): ?Cluster` | 查詢實例列表並構造 [Cluster](/zh-hant/name_resolver/cluster.html) |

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

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$url` | `Consul` 地址，例如 `http://127.0.0.1:8500` | 必填 |
| `$prefix` | 服務名前綴 | `'swoole_service_'` |

通過 `Consul` 的 `/v1/agent/service/register`、`/v1/agent/service/deregister` 和 `/v1/health/service` 接口操作節點。

| 方法 | 說明 |
|:---|:---|
| `join(string $name, string $ip, int $port, array $options = []): bool` | 註冊節點；`$options` 支持 `weight`（默認 `100`） |
| `leave(string $name, string $ip, int $port): bool` | 摘除節點 |
| `enableMaintenanceMode(string $name, string $ip, int $port, bool $enable = true, string $reason = ''): bool` | 將節點置爲維護模式 |
| `getCluster(string $name): ?Cluster` | 查詢服務目錄並構造 [Cluster](/zh-hant/name_resolver/cluster.html) |

**示例**

```php
<?php
$resolver = new Swoole\NameResolver\Consul('http://127.0.0.1:8500');
swoole_name_resolver_add($resolver);
```

## 節點配置與健康檢查

以下方法返回當前解析器，可在注冊或查詢前連續調用。`withTimeout(float $seconds)` 設置請求超時，單位為秒，必須大于零。自動續約見[服務注冊與心跳](/zh-hant/name_resolver/registration.html)。

| 解析器 | 方法 | 說明 |
|:---|:---|:---|
| Nacos | `withNamespace(string $namespace)` | 設置命名空間，`public` 使用默認空間 |
| Nacos | `withGroup(string $group)` | 設置非空分組名 |
| Nacos | `withCluster(string $cluster)` | 設置非空集群名 |
| Nacos | `withEphemeral(bool $ephemeral)` | 選擇臨時或持久實例 |
| Nacos | `withAccessToken(string $token)` | 設置訪問令牌 |
| Consul | `withToken(string $token)` | 設置 ACL 令牌 |
| Consul | `withDatacenter(string $datacenter)` | 指定數據中心 |
| Consul | `withNamespace(string $namespace)` | 指定命名空間 |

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

在協程中更新已有的 Consul 檢查項。`$checkId` 為檢查編號，狀態只接受 `passing`、`warning`、`critical`。成功返回 `true`，檢查編號為空或狀態非法會拋出異常。

```php
$consul->updateHealth('service:orders-1', 'passing', 'ready');
```
