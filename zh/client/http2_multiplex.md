# HTTP/2 多路复用客户端

`Swoole\Coroutine\Http2\MultiplexClient` 继承自 [HTTP2 客户端](/zh/client/http2.html)。多个协程可共享一个实例。客户端在首次请求时建立连接，由一个接收协程按流 ID 将响应交给发起请求的协程。请确保已启用 HTTP/2 和内置类库。

## 方法

### request

```php
public function request(Swoole\Http2\Request $request, float $timeout = -1): Swoole\Http2\Response|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$request` | 每个并发请求使用一个独立的请求对象 | 必填 |
| `$timeout` | 等待响应的秒数。非正值使用客户端 `timeout`，未配置时无限等待 | `-1` |

**返回值**：成功返回响应对象。连接或发送失败、超时、取消、连接中断时返回 `false`。多个协程共享 `errCode` 和 `errMsg`，失败后应立即读取。

> [!WARNING]
> `send()`、`recv()`、`read()`、`write()` 和 `goaway()` 会抛出异常。需要自行操作流时请使用父类。

### set

继承 [HTTP/2 客户端的 set()](/zh/client/http2.html#set)。`request()` 未设置正超时时间时使用 `timeout`。

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | 客户端配置数组 | 必填 |

HTTPS 连接请将构造函数的第三个参数设为 `true`。客户端自行处理 HTTP 消息边界，无需配置 TCP 分包。

#### 连接与超时 {#set-connection}

单项超时优先于 `timeout`。未设置时沿用全局套接字配置，下表列出初始值。

<!-- @include: @/includes/zh/settings.md#connection-tcp-udp -->

**示例**

```php
<?php
$client->set([
    'connect_timeout' => 2.0,
    'read_timeout' => 5.0,
]);
```

#### 代理配置 {#set-proxy}

仅支持 TCP。请同时设置代理地址和端口。两种代理同时配置时优先使用 SOCKS5。

<!-- @include: @/includes/zh/settings.md#proxy-socks5-host -->

**示例**

```php
<?php
$client->set([
    'socks5_host' => '127.0.0.1',
    'socks5_port' => 1080,
]);
```

#### TLS 配置 {#set-tls}

`ssl_client_cert_file` 用于服务端验证客户端。客户端需要提供自己的证书时，请设置 `ssl_cert_file` 和 `ssl_key_file`。

<!-- @include: @/includes/zh/settings.md#tls-http -->

**示例**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
    'ssl_verify_host' => true,
]);
```

#### 响应缓冲区 {#set-h2}

单位为字节。

<!-- @include: @/includes/zh/settings.md#h2-http2-max-buffered-response-bytes -->

**示例**

```php
<?php
$client->set([
    'http2_max_buffered_response_bytes' => 16777216,
]);
```

#### 空闲连接检测 {#idle-options}

`request()` 未指定正超时且未配置 `timeout` 时，等待响应没有时间上限。

检查协程启动后修改这两项，需要重新连接才会生效。

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `heartbeat_check_interval` | `float` | 检查空闲连接的间隔，单位为秒。非正值使用默认值 | `3` |
| `heartbeat_idle_time` | `float` | 无在途请求时的空闲关闭时间，非正值禁用自动关闭 | `10` |

**示例**

```php
<?php
$client->set([
    'heartbeat_check_interval' => 5,
    'heartbeat_idle_time' => 30,
]);
```

#### HTTP/2 全局配置 {#http2-global}

`http2_max_concurrent_streams` 等属于全局配置，请在创建客户端前调用 `Swoole\Coroutine::set()`。

<!-- @include: @/includes/zh/settings.md#http2-coroutine-api -->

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

全部请求结束后调用 `close()`，释放连接并结束接收和检查协程。提前关闭会导致还在等待的请求失败。

## 示例

以下示例使用本机 `9501` 端口的明文 HTTP/2 服务。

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
