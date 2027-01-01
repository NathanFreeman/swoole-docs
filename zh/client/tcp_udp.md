# TCP/UDP客户端

`Swoole\Coroutine\Client` 是对底层 `Socket` 的协程化封装，旨在为 `TCP`、`UDP` 及 `Unix Socket` 协议提供统一的客户端编程接口。使用时，创建 `Swoole\Coroutine\Client` 对象即可开始构建网络请求。

## 属性

### type

创建客户端时指定的套接字类型。

```php
public int $type;
```

### setting

通过 `set()` 设置的客户端配置。

```php
public ?array $setting;
```

### fd

底层套接字的文件描述符，初始值为 `-1`。

```php
public int $fd;
```

### socket

连接使用的协程套接字。套接字释放后为 `null`。

```php
public ?\Swoole\Coroutine\Socket $socket;
```

### connected

客户端记录的连接状态。对端是否仍可读写，以实际收发结果为准。

```php
public bool $connected;
```

### errCode

操作失败时的错误码。

```php
public int $errCode;
```

### errMsg

与错误码对应的错误信息。

```php
public string $errMsg;
```

**示例**

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Client(SWOOLE_SOCK_TCP);
    $client->set(['read_timeout' => 2.0]);
    if (!$client->connect('127.0.0.1', 9501, 1.0)) {
        var_dump($client->errCode, $client->errMsg);
        return;
    }
    var_dump($client->connected, $client->fd, $client->socket);
    $client->close();
});
```

## 方法

### __construct

构造函数

```php
public function __construct(int $type)
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$type` | 表示连接的类型。 | 必填 |

**支持的类型**

| 常量                        | 协议族         | 传输协议    | 套接字类型           | 通信范围         | 主要特点与适用场景                                                        |
|:--------------------------|:------------|:--------|:----------------|:-------------|:-----------------------------------------------------------------|
| **`SWOOLE_SOCK_TCP`**     | IPv4        | TCP     | 流式（SOCK_STREAM） | 跨网络（局域网/互联网） | **最常用**。面向连接、可靠、有序。适用于 HTTP、HTTPS、MySQL、Redis 等绝大多数网络服务。         |
| **`SWOOLE_SOCK_TCP6`**    | IPv6        | TCP     | 流式（SOCK_STREAM） | 跨网络（IPv6 网络） | 功能与 TCP 相同，但使用 IPv6 地址。适用于需要 IPv6 支持的现代网络环境。                     |
| **`SWOOLE_SOCK_UDP`**     | IPv4        | UDP     | 数据报（SOCK_DGRAM） | 跨网络（局域网/互联网） | 无连接、不可靠但速度快。适用于 DNS 查询、音视频流、实时游戏、物联网设备等场景。                       |
| **`SWOOLE_SOCK_UDP6`**    | IPv6        | UDP     | 数据报（SOCK_DGRAM） | 跨网络（IPv6 网络） | 功能与 UDP 相同，但使用 IPv6 地址。                                          |
| **`SWOOLE_UNIX_STREAM`**  | Unix Domain | 本地进程间通信 | 流式（SOCK_STREAM） | **仅限本机**     | 面向连接、可靠的本地 IPC。速度极快，不经过网络栈。常用于同一机器上高性能服务间的通信（如 Nginx 与 PHP-FPM）。 |
| **`SWOOLE_UNIX_DGRAM`**   | Unix Domain | 本地进程间通信 | 数据报（SOCK_DGRAM） | **仅限本机**     | 无连接的本地 IPC。同样高速，适用于本机内对可靠性要求不高的快速数据交换。                           |

> [!TIP]
> `SWOOLE_UNIX_STREAM` / `SWOOLE_UNIX_DGRAM` 与 [`SWOOLE_SOCK_UNIX_STREAM` / `SWOOLE_SOCK_UNIX_DGRAM`](/zh/server/properties.html#type) 是同一组常量的两种写法，值相同，可互换使用。

### set

设置客户端参数。

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | 客户端配置 | 必填 |

**返回值**：执行成功返回 `true`，操作失败返回 `false`。

#### 连接与超时 {#connection-options}

以下参数也适用于协程 HTTP 和 HTTP/2 客户端。超时单位为秒，单项超时优先于 `timeout`。

| 配置项 | 说明 |
|:---|:---|
| `timeout` | 统一设置连接、读取和写入超时。 |
| `connect_timeout` | 连接超时。 |
| `read_timeout` | 读取超时。 |
| `write_timeout` | 写入超时。 |
| `bind_address` / `bind_port` | 绑定本地地址和端口。指定地址后，端口可省略或设为 `0`，由系统分配。 |
| `socket_buffer_size` | 设置套接字收发缓冲区，单位为字节，必须大于 `0`。 |
| `open_tcp_nodelay` | 启用 `TCP_NODELAY`，禁用 Nagle 算法。 |

#### 代理配置 {#proxy-options}

仅适用于 TCP。配置代理地址时必须提供对应的端口。两种代理同时配置时优先使用 SOCKS5。

| 配置项 | 说明 |
|:---|:---|
| `socks5_host` / `socks5_port` | SOCKS5 代理地址和端口。 |
| `socks5_username` / `socks5_password` | SOCKS5 认证用户名和密码。 |
| `http_proxy_host` / `http_proxy_port` | HTTP 代理地址和端口。 |
| `http_proxy_username` / `http_proxy_user` | HTTP 代理用户名，同时设置时优先使用 `http_proxy_username`。 |
| `http_proxy_password` | HTTP 代理密码。 |

**示例**

```php
<?php
$client = new Swoole\Coroutine\Client(SWOOLE_SOCK_TCP);
$client->set([
    'http_proxy_host' => '127.0.0.1',
    'http_proxy_port' => 8080,
    'http_proxy_user' => 'demo',
    'http_proxy_password' => getenv('PROXY_PASSWORD') ?: '',
]);
```

#### 分包与加密 {#client-protocol}

| 分类 | 配置说明 |
|:---|:---|
| 结束符、长度字段、MQTT 与 FastCGI | [协议与分包](/zh/client/socket.html#packet-options) |
| `open_ssl`、证书与验证 | [TLS 配置](/zh/client/socket.html#tls-options) |

**示例**

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Client(SWOOLE_SOCK_TCP);
    $client->set([
        'read_timeout' => 2.0,
        'open_eof_split' => true,
        'package_eof' => "\r\n",
    ]);
    if ($client->connect('127.0.0.1', 9501, 1.0)) {
        $client->send("hello\r\n");
        var_dump($client->recv());
        $client->close();
    }
});
```

### connect

连接服务器。

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $flag = 0): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$host` | 服务器地址【支持自动异步解析域名，`$host` 可直接传入域名】 | 必填 |
| `$port` | 服务器端口 | `0` |
| `$timeout` | 设置超时时间；值单位：秒【支持浮点型，如 `1.5` 表示 `1s`+`500ms`】 | `0.5` |
| `$flag` | `UDP客户端` 设置 `$flag = 1` 时，连接会被“绑定”到 `connect` 方法中指定的 `$host` 和 `$port`。此后，它将只接收来自这个特定 IP 和端口的数据包，并丢弃所有其他来源的数据。这可以让你在 UDP 这种 `无连接` 协议上，模拟出一个类似“连接”的行为。<br>`TCP客户端` 设置 `$flag = 1` 时，表示设置为非阻塞模式，之后此 `fd` 会变成异步 IO，`connect` 会立即返回。 | `0` |

**返回值**：成功返回 `true`。失败返回 `false`，请检查 `errCode` 属性获取失败原因。

### recv

从服务器端接收数据。

```php
public function recv(float $timeout = 0): string|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$timeout` | 设置超时时间；值单位：秒【支持浮点型，如 `1.5` 表示 `1s`+`500ms`】 | `0` |

**返回值**：操作成功返回字符串，连接已关闭返回空字符串，返回 `false` 表示操作失败，请检查 `$client->errCode`。

### peek

从内核接收缓冲区中读取数据，但并不从缓冲区中移除这些数据。

```php
public function peek(int $length = 65535): string|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$length` | 获取的数据长度 | `65535` |

**返回值**：操作成功返回字符串，连接已被关闭 `peek` 会返回空字符串，缓存区为空时返回 `false`，请检查 `$client->errCode`。

> [!WARNING]
> `peek` 方法是非阻塞的，它会立即返回。
> 你可以把它理解成一次“偷看”或“预览”，这让你可以在不消费数据的情况下，先检查一下缓冲区里有什么内容。

### send

发送数据。

```php
public function send(string $data, float $timeout = 0): int|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$data` | 为发送的数据，必须为字符串类型，支持二进制数据 | 必填 |
| `$timeout` | 超时时间，单位：秒。 | `0` |

**返回值**：发送成功返回写入 `Socket` 缓存区的字节数，底层会尽可能地将所有数据发出。如果返回的字节数与传入的 `$data` 长度不同，可能是 `Socket` 已被对端关闭，在下一次调用 `send` 或 `recv` 时将返回对应的错误码。发送失败返回 false，可以使用 `$client->errCode` 获取错误原因。

### sendfile

将客户端上的一个文件直接发送给已连接的 `TCP` 服务端

```php
public function sendfile(string $filename, int $offset = 0, int $length = 0): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$filename` | 指定要发送文件的路径 | 必填 |
| `$offset` | 上传文件的偏移量【可以指定从文件的中间部分开始传输数据。此特性可用于支持断点续传。】 | `0` |
| `$length` | 发送数据的尺寸【默认为整个文件的尺寸】 | `0` |

**返回值**：执行成功返回 `true`，如果传入的文件不存在，将返回 `false`。

### sendto

专门为 `UDP` 协议设计的方法，用于向指定的 `IP` 和 `端口` 发送数据。

```php
public function sendto(string $address, int $port, string $data): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$address` | 目标地址。 | 必填 |
| `$port` | 目标端口。 | 必填 |
| `$data` | 需要发送的数据。 | 必填 |

**返回值**：成功时返回 `true`。失败时返回 `false`，可以通过 `$client->errCode` 获取错误码。

### recvfrom

专门为 `UDP` 协议准备的方法，用来接收数据并“顺便”获取发送方的地址信息。

```php
public function recvfrom(int $length, mixed &$address, mixed &$port = 0): false|string
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$length` | 接收的数据长度 | 必填 |
| `&$address` | 这是一个引用参数，调用后会被赋值为发送方的 IP 地址。 | 必填 |
| `&$port` | 这也是一个引用参数，调用后会被赋值为发送方的端口。 | `0` |

**返回值**：操作成功时返回接收到的数据字符串。如果服务器关闭了连接，返回空字符串。如果发生错误（如超时），返回 `false`，此时可以通过 `$client->errCode` 获取具体的错误码。

### enableSSL

动态开启 SSL 隧道加密。

```php
public function enableSSL(): bool
```

**返回值**：执行成功返回 `true`，否则返回 `false`

> [!IMPORTANT]
> 只有在编译 `swoole` 时开启了 [--enable-openssl](/zh/start/install.html#编译选项详解) 才能使用该函数。但是 `Swoole 6.2.0` 已经默认支持 `openssl`。

### getPeerCert

获取服务器端证书信息。

```php
public function getPeerCert(): string|false
```

**返回值**：成功返回一个 `X509` 证书字符串信息，失败返回 `false`。

> [!IMPORTANT]
> 只有在编译 `swoole` 时开启了 `--enable-openssl` 才能使用该函数。但是 `Swoole 6.2.0` 已经默认支持 `openssl`。

### verifyPeerCert

验证服务器端证书。

```php
public function verifyPeerCert(bool $allow_self_signed = false): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$allow_self_signed` | 是否允许自签名证书；其它值：`true` | `false` 不允许自签名证书 |

**返回值**：操作成功返回 `true`，发送失败返回 `false`。

> [!IMPORTANT]
> 只有在编译 `swoole` 时开启了 `--enable-openssl` 才能使用该函数。但是 `Swoole 6.2.0` 已经默认支持 `openssl`。

### exportSocket

将当前连接导出为 [`Swoole\Coroutine\Socket`](/zh/client/socket.html) 对象，可调用更底层的方法。

```php
public function exportSocket(): \Swoole\Coroutine\Socket|false
```

**返回值**：成功返回协程套接字，失败返回 `false`。

### isConnected

返回客户端的连接状态。

```php
public function isConnected(): bool
```

**返回值**：返回 `true`，表示当前已连接到服务器，返回 `false`，表示当前未连接到服务器。

### getsockname

方法用于获取本地的 IP 地址和端口。

```php
public function getsockname(): false|array
```

**返回值**：调用成功返回，包含 `address` 和 `port` 的数组；调用失败返回 `false`，并设置 `errCode` 属性

### getpeername

用于获取连接的对端（即远程端）的 IP 地址和端口。

```php
public function getpeername(): false|array
```

**返回值**：调用成功返回，包含 `address` 和 `port` 的数组；调用失败返回 `false`，并设置 `errCode` 属性

### close

关闭客户端。

```php
public function close(): bool
```

**返回值**：操作成功返回 `true`，否则返回 `false`。
