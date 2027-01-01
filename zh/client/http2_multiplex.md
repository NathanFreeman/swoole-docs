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

#### 空闲连接检测 {#idle-options}

| 配置项 | 说明 | 默认值 |
|:---|:---|:---|
| `heartbeat_check_interval` | 检查空闲连接的间隔，单位为秒。非正值使用默认值 | `3` |
| `heartbeat_idle_time` | 无在途请求时的空闲关闭时间，非正值禁用自动关闭 | `10` 秒 |

检查协程启动后修改这两项，要到连接关闭并重新建立时生效。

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
