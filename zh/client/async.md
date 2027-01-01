# 异步回调客户端

`Swoole\Async\Client` 支持 `TCP`、`UDP` 和 `Unix Socket`。使用 [on](#on) 注册事件回调，再调用 [connect](#connect) 发起连接。连接成功后在 `connect` 回调中发送请求，在 `receive` 回调中处理返回的数据。

> [!WARNING]
> [Swoole\Client](/zh/client/sync.html) 的构造方法不支持将 `$async` 设置为 `true`，请直接创建 `Swoole\Async\Client` 对象。

## 属性

`Swoole\Async\Client` 继承自 [Swoole\Client](/zh/client/sync.html#属性)。异步客户端常用的属性如下。

### errCode

连接失败时可在 `error` 回调中读取错误码。

```php
public int $errCode = 0;
```

### sock

当前套接字的文件描述符。底层连接释放后恢复为 `-1`。

```php
public int $sock = -1;
```

### type

构造方法传入的套接字类型及附加标志。

```php
public int $type = 0;
```

### setting

通过 [set](#set) 保存的客户端配置。

```php
public ?array $setting = null;
```

## 方法

以下示例中的 `$client` 为 `Swoole\Async\Client` 对象。各方法的示例可以单独参考，完整的注册和调用顺序见[示例](#示例)。

### __construct

创建异步回调客户端。

```php
public function __construct(int $type)
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$type` | 套接字类型。建立加密连接时可组合 `SWOOLE_SSL` 标志 | 必填 |

**支持的类型**

| 常量 | 说明 |
|:---|:---|
| `SWOOLE_SOCK_TCP`、`SWOOLE_SOCK_TCP6` | IPv4、IPv6 的 TCP 连接 |
| `SWOOLE_SOCK_UDP`、`SWOOLE_SOCK_UDP6` | IPv4、IPv6 的 UDP 数据报 |
| `SWOOLE_SOCK_UNIX_STREAM`、`SWOOLE_SOCK_UNIX_DGRAM` | Unix 域流式套接字、数据报套接字 |

**示例**

```php
use Swoole\Async\Client;

$client = new Client(SWOOLE_SOCK_TCP);
$udp = new Client(SWOOLE_SOCK_UDP);
$tls = new Client(SWOOLE_SOCK_TCP | SWOOLE_SSL);
```

### set

设置客户端参数。该方法继承自 [Swoole\Client::set](/zh/client/sync.html#set)，应在 `connect()` 前调用。

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | 客户端配置数组 | 必填 |

**返回值**：配置合并成功返回 `true`。建立连接时才会解析配置。

在构造时传入 `SWOOLE_SSL` 或在连接后调用 `enableSSL()` 启用 TLS。

#### 连接与缓冲区 {#set-connection}

<!-- @include: @/includes/zh/settings.md#connection-sync -->

**示例**

```php
<?php
$client->set([
    'open_tcp_nodelay' => true,
    'socket_buffer_size' => 1048576,
]);
```

#### 发送缓冲区水位 {#async-buffers}

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `buffer_high_watermark` | `int` | 注册 `bufferFull` 回调后，`0` 表示使用发送缓冲区的 80%（字节） | `0` |
| `buffer_low_watermark` | `int` | 缓冲区回落后触发 `BufferEmpty` 的阈值（字节） | `0` |

**示例**

```php
<?php
$client->set([
    'buffer_high_watermark' => 524288,
    'buffer_low_watermark' => 131072,
]);
```

#### 协议与分包 {#set-packet}

按实际协议选择结束符、长度字段或内置解析器中的一种。

<!-- @include: @/includes/zh/settings.md#packet-sync -->

**示例**

```php
<?php
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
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

<!-- @include: @/includes/zh/settings.md#tls-sync -->

**示例**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
]);
```

#### 使用示例 {#set-examples}

```php
<?php
$client = new Swoole\Async\Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
    'buffer_high_watermark' => 512 * 1024,
    'buffer_low_watermark' => 128 * 1024,
]);
```

### on

注册事件回调函数。

```php
public function on(string $event, callable $callback): bool
```

> [!NOTE]
> `v6.3.2` 的反射信息将首个参数命名为 `$host`，开发分支已更正为 `$event`。跨版本调用时请使用位置参数。

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$event` | 完整的事件名称，不区分大小写 | 必填 |
| `$callback` | 事件触发时执行的回调函数 | 必填 |

**返回值**：注册成功返回 `true`。事件名称不支持时产生警告并返回 `false`。

**支持的事件**

| 事件名称 | 触发时机 | 回调参数 |
|:---|:---|:---|
| `connect` | 流式连接建立成功，或数据报套接字准备就绪 | `$client` |
| `receive` | 收到数据。开启分包后按协议交付数据包 | `$client`、`$data` |
| `error` | 连接失败或连接超时 | `$client` |
| `close` | 已建立的连接关闭 | `$client` |
| `bufferFull` | 流式套接字的输出缓冲区达到高水位 | `$client` |
| `bufferEmpty` | 达到高水位后，待发送的数据量降至低水位或以下 | `$client` |

> [!IMPORTANT]
> - `TCP` 和 `Unix Stream` 必须在连接前注册 `connect`、`receive`、`error`、`close` 四个回调。缺少必需的回调会触发致命错误。
> - `UDP` 和 `Unix Dgram` 必须注册 `receive`。建议同时注册 `connect`，以便在套接字就绪时开始监听读事件并发送数据。使用需要异步解析的域名时还需注册 `error`。
> - 重复注册同一事件会替换之前的回调。动态启用加密时，握手完成回调由 [enableSSL](#enablessl) 单独指定。

**示例**

```php
$client->on('connect', function ($client) {
    $client->send("hello\r\n");
});
$client->on('receive', function ($client, string $data) {
    echo $data;
    $client->close();
});
$client->on('error', function ($client) {
    echo "连接失败，错误码 {$client->errCode}\n";
});
$client->on('close', function ($client) {
    echo "连接已关闭\n";
});
```

### connect

发起异步连接。

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$host` | 服务器 IP 地址、域名或 Unix 域套接字路径 | 必填 |
| `$port` | 服务器端口，使用 Unix 域套接字时可省略 | `0` |
| `$timeout` | 连接超时时间，单位为秒，支持浮点数 | `0.5` |
| `$sock_flag` | TCP 使用默认值即可。UDP 设置为 `1` 时只接收指定对端的数据报 | `0` |

**返回值**：成功发起连接返回 `true`，立即失败返回 `false`。TCP 连接是否建立成功应以 `connect` 和 `error` 回调为准。

> [!TIP]
> `$timeout` 不能限制等待业务回复的时间。需要限制等待时间时，可使用 `Swoole\Timer::after()` 设置定时器，在收到回复或连接关闭时清除。

**示例**

```php
// 已通过 on() 注册所需的事件回调
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("发起连接失败，错误码 {$client->errCode}");
}
Swoole\Event::wait();
```

### send

向服务器发送数据。该方法继承自 [Swoole\Client::send](/zh/client/sync.html#send)。

```php
public function send(string $data, int $flag = 0): int|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$data` | 待发送的非空字符串，支持二进制数据 | 必填 |
| `$flag` | 发送标志，通常使用默认值 | `0` |

**返回值**：成功返回本次接受的字节数，失败返回 `false`。数据可能仍在输出缓冲区中，调用后立即关闭连接可能导致数据未完整发送。

**示例**

```php
$client->on('connect', function ($client) {
    $request = "ping\r\n";
    if ($client->send($request) !== strlen($request)) {
        $client->close();
    }
});
```

### enableSSL

在已建立的 `TCP` 或 `TCP6` 连接上启动异步 `TLS` 握手。使用 `STARTTLS` 时，应先等待服务器确认可以切换到加密通信。

```php
public function enableSSL(callable $onSslReady): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$onSslReady` | 握手成功后执行的回调函数，参数为当前客户端对象 | 必填 |

**返回值**：成功启动握手返回 `true`，启动失败返回 `false`。应在 `$onSslReady` 回调中发送加密数据。

> [!TIP]
> 如果构造时已指定 `SWOOLE_SSL`，客户端会在握手成功后调用 `connect` 回调，无需再调用 `enableSSL()`。

**示例**

```php
// 在注册其他回调后连接 example.com 的 443 端口，构造时未指定 SWOOLE_SSL
$client->set(['ssl_host_name' => 'example.com', 'ssl_verify_peer' => true]);
$client->on('connect', function ($client) {
    $started = $client->enableSSL(function ($client) {
        $client->send("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n");
    });
    if (!$started) {
        $client->close();
    }
});
```

### isConnected

检查客户端的连接状态。

```php
public function isConnected(): bool
```

**返回值**：已连接返回 `true`，尚未建立连接或已关闭返回 `false`。

**示例**

```php
$client->on('connect', function ($client) {
    var_dump($client->isConnected()); // bool(true)
});
$client->on('close', function ($client) {
    var_dump($client->isConnected()); // bool(false)
});
```

### sleep

暂停监听套接字的读事件。调用后，客户端仍可处理待写入的数据。

```php
public function sleep(): bool
```

**返回值**：暂停成功返回 `true`，失败返回 `false`。

**示例**

```php
// 每收到一个包就暂停读取 100 毫秒
$client->on('receive', function ($client, string $data) {
    echo $data;
    if ($client->sleep()) {
        Swoole\Timer::after(100, function () use ($client) {
            if ($client->isConnected()) {
                $client->wakeup();
            }
        });
    }
});
```

### wakeup

恢复 [sleep](#sleep) 暂停的读事件。请通过定时器或其他事件恢复读取，避免在暂停后等待下一次 `receive` 回调。

```php
public function wakeup(): bool
```

**返回值**：恢复成功返回 `true`，失败返回 `false`。

**示例**

```php
// 在定时器回调中恢复已暂停的客户端
if ($client->isConnected() && !$client->wakeup()) {
    $client->close();
}
```

### pause

[sleep](#sleep) 的别名，暂停读取数据。

```php
public function pause(): bool
```

**返回值**：暂停成功返回 `true`，失败返回 `false`。

**示例**

```php
// 输出缓冲区达到高水位时暂停读取，配合下面的 bufferEmpty 回调使用
$client->on('bufferFull', function ($client) {
    $client->pause();
});
```

### resume

[wakeup](#wakeup) 的别名，恢复读取数据。

```php
public function resume(): bool
```

**返回值**：恢复成功返回 `true`，失败返回 `false`。

**示例**

```php
$client->on('bufferEmpty', function ($client) {
    $client->resume();
});
```

### close

关闭当前连接，或取消尚未完成的连接。

```php
public function close(bool $force = false): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$force` | 保留与父类一致的方法签名。异步客户端不使用同步客户端的连接池，此参数不改变关闭行为 | `false` |

**返回值**：关闭成功返回 `true`，没有可关闭的连接或关闭失败时返回 `false`。

> [!TIP]
> 已建立的连接关闭时触发 `close` 回调。取消仍在建立中的连接时不会触发该回调。扩展会在 `close` 或 `error` 回调结束后释放连接，无需在这两个回调中再次调用 `close()`。

**示例**

```php
// 已启用按结束符分包，收到最后一条回复后关闭连接
$client->on('receive', function ($client, string $data) {
    if ($data === "END\r\n") {
        $client->close();
    }
});
```

## 示例

### TCP 回显客户端

假设本机的 `9501` 端口运行着按行回显的服务。客户端发送两行数据，在收到第二行后关闭连接。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;

$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);

$client->on('connect', function (Client $client) {
    $request = "hello\r\nworld\r\n";
    if ($client->send($request) !== strlen($request)) {
        $client->close();
    }
});
$client->on('receive', function (Client $client, string $data) {
    static $lines = 0;
    echo $data;
    if (++$lines === 2) {
        $client->close();
    }
});
$client->on('error', function (Client $client) {
    echo "连接失败，错误码 {$client->errCode}\n";
});
$client->on('close', function (Client $client) {
    echo "连接已关闭\n";
});

if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException('无法发起连接');
}
Event::wait();
```

### UDP 客户端

向本机的 `9502` 端口发送一个数据报。若两秒内没有收到回复，定时器会关闭客户端。使用 `$sock_flag = 1` 限定回复来源。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$client = new Client(SWOOLE_SOCK_UDP);
$timer = null;
$client->on('connect', function (Client $client) use (&$timer) {
    $timer = Timer::after(2000, function () use ($client) {
        echo "等待回复超时\n";
        $client->close();
    });
    if ($client->send('ping') === false) {
        Timer::clear($timer);
        $client->close();
    }
});
$client->on('receive', function (Client $client, string $data) use (&$timer) {
    Timer::clear($timer);
    var_dump($client->getpeername(), $data);
    $client->close();
});

if (!$client->connect('127.0.0.1', 9502, 0.5, 1)) {
    throw new RuntimeException("连接失败，错误码 {$client->errCode}");
}
Event::wait();
```

### 测试回调顺序与分包

以下测试在同一进程内监听本机临时端口，无需另启服务器。服务器一次写入两条带长度字段的消息。客户端收到第一条后暂停读取，定时器恢复读取后再接收第二条。回调顺序和包内容都符合预期时输出 `OK`。

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException('创建测试服务器失败');
}
stream_set_blocking($server, false);
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
Event::add($server, function ($server) {
    $peer = stream_socket_accept($server, 0);
    if (!$peer) {
        throw new RuntimeException('接受连接失败');
    }
    Event::del($server);
    $frames = pack('N', 3) . 'one' . pack('N', 3) . 'two';
    if (fwrite($peer, $frames) !== strlen($frames)) {
        throw new RuntimeException('测试数据未完整写入');
    }
    fclose($peer);
});

$events = [];
$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 0,
    'package_body_offset' => 4,
]);
$client->on('connect', function (Client $client) use (&$events) {
    $events[] = 'connect';
});
$client->on('receive', function (Client $client, string $data) use (&$events) {
    $events[] = $data;
    if ($data === pack('N', 3) . 'one') {
        if (!$client->sleep()) {
            throw new RuntimeException('暂停读取失败');
        }
        Timer::after(10, function () use ($client, &$events) {
            $events[] = 'wakeup';
            if (!$client->wakeup()) {
                throw new RuntimeException('恢复读取失败');
            }
        });
    } else {
        $client->close();
    }
});
$client->on('error', function (Client $client) {
    throw new RuntimeException("连接失败，错误码 {$client->errCode}");
});
$client->on('close', function (Client $client) use (&$events) {
    $events[] = 'close';
});

if (!$client->connect('127.0.0.1', $port, 2.0)) {
    throw new RuntimeException('无法发起连接');
}
Event::wait();
fclose($server);

$expected = ['connect', pack('N', 3) . 'one', 'wakeup', pack('N', 3) . 'two', 'close'];
if ($events !== $expected) {
    throw new RuntimeException('回调顺序或数据包内容不符');
}
echo "OK\n";
```
