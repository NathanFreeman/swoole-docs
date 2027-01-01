# 同步阻塞客户端

`Swoole\Client` 提供同步阻塞的 `TCP`、`UDP` 和 `Unix Socket` 客户端。创建客户端后，调用 `connect()` 连接服务器，再通过 `send()` 和 `recv()` 收发数据。

> [!WARNING]
> 同步阻塞操作会阻塞当前线程上的其他协程。在协程中请使用 [Swoole\Coroutine\Client](/zh/client/tcp_udp.html)。

## 属性

### errCode

错误码，初始值为 `0`。连接、发送或接收失败时可结合 `swoole_strerror($client->errCode)` 查看错误信息。部分参数错误只会产生警告，成功调用也不一定清除旧错误码，应先检查方法返回值。

```php
public int $errCode = 0;
```

### sock

底层套接字的文件描述符，初始值为 `-1`。关闭后该属性可能仍保留旧值，不能据此判断连接状态。

```php
public int $sock = -1;
```

### reuse

布尔值，表示本次 `connect()` 是否取到了可复用的连接，初始值为 `false`。

```php
public bool $reuse = false;
```

### reuseCount

底层连接累计被复用的次数。新建连接为 `0`，每次成功复用后加一。

```php
public int $reuseCount = 0;
```

### type

构造时传入的 `$type`，包含套接字类型和附加标志。

```php
public int $type = 0;
```

### id

构造时传入的连接池标识。省略该参数时，属性值为 `null`。

```php
public ?string $id = null;
```

### setting

`set()` 合并后的配置数组，初始值为 `null`。复用连接时，该属性只反映当前对象保存的配置。

```php
public ?array $setting = null;
```

## 方法

以下示例中，未单独创建的 `$client` 沿用 [connect](#connect) 示例中已连接的 `TCP` 客户端。证书相关示例沿用 [enableSSL](#enablessl) 示例中的加密连接。使用完毕后请调用 [close](#close) 释放连接。

### __construct

创建一个 `Swoole\Client` 对象。

```php
public function __construct(int $type, bool $async = SWOOLE_SOCK_SYNC, string $id = '')
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$type` | 套接字类型，可组合 `SWOOLE_KEEP` 和 `SWOOLE_SSL` 标志 | 必填 |
| `$async` | 同步阻塞模式，只能传入 `false` | `SWOOLE_SOCK_SYNC` |
| `$id` | 长连接的连接池标识 | `''` |

**支持的类型**

| `$type` | 用途 |
|:---|:---|
| `SWOOLE_SOCK_TCP`、`SWOOLE_SOCK_TCP6` | IPv4、IPv6 的 TCP 连接 |
| `SWOOLE_SOCK_UDP`、`SWOOLE_SOCK_UDP6` | IPv4、IPv6 的 UDP 数据报 |
| `SWOOLE_SOCK_UNIX_STREAM`、`SWOOLE_SOCK_UNIX_DGRAM` | Unix 域流式套接字、数据报套接字 |

可用按位或运算符 `|` 组合标志。例如，`SWOOLE_SOCK_TCP | SWOOLE_KEEP` 启用[连接复用](#close)，`SWOOLE_SOCK_TCP | SWOOLE_SSL` 在建立 TCP 连接时启用 TLS。

> [!WARNING]
> `$async` 只能为 `false`（即 `SWOOLE_SOCK_SYNC`）。传入 `true` 会抛出 `Error`。需要事件回调时使用 `Swoole\Async\Client`。无效的套接字类型会触发 `TypeError`。

**示例**

```php
$tcp = new Swoole\Client(SWOOLE_SOCK_TCP);
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);

// 使用指定的连接池标识
$keep = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
```

### set

设置客户端参数。

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | 客户端配置数组 | 必填 |

**返回值**：配置合并成功返回 `true`。

在 `connect()` 前调用。多次调用时，同名字符串键以最后一次为准。新建连接时才会解析配置，无效配置可能在此时抛出异常。

#### 连接与缓冲区 {#sync-connection}

| 配置项 | 说明 | 示例值 |
|:---|:---|:---|
| `bind_address` | 绑定本地 IP 地址 | `'127.0.0.1'` |
| `bind_port` | 绑定本地端口，`0` 表示由系统分配 | `0` |
| `socket_buffer_size` | 设置套接字缓冲区大小，单位为字节 | `1024 * 1024` |
| `open_tcp_nodelay` | 启用 TCP_NODELAY，关闭 Nagle 算法 | `true` |

发送缓冲区的 `buffer_high_watermark` 和 `buffer_low_watermark` 用于[异步客户端](/zh/client/async.html#set)的水位事件。

#### 协议与分包 {#sync-packets}

| 配置项 | 说明 | 示例值 |
|:---|:---|:---|
| `open_eof_check` | 启用结束符检查，见[按结束符收包](#按结束符收包) | `true` |
| `open_eof_split` | 启用结束符检测并按 `package_eof` 分包。异步客户端每包触发一次 `receive` | `true` |
| `package_eof` | 指定包结束符 | `"\r\n"` |
| `open_length_check` | 启用长度检查，见[按长度收包](#按长度收包) | `true` |
| `package_length_type` | 长度字段的格式，`N` 表示网络字节序的 32 位无符号整数 | `'N'` |
| `package_length_offset` | 长度字段相对包头的偏移量，单位为字节 | `0` |
| `package_body_offset` | 正文相对包头的偏移量，单位为字节 | `4` |
| `package_length_func` | 自定义长度解析函数，接收已缓冲的字节串，返回完整包长。返回 `0` 表示还需数据，负数表示格式错误 | `$callback` |
| `package_max_length` | 协议允许的最大包长，单位为字节，包含包头或结束符 | `1024 * 1024` |
| `open_mqtt_protocol` | 按 MQTT 报文长度收包 | `true` |

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_check' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);
```

#### 代理配置 {#sync-proxy}

[代理配置](/zh/client/tcp_udp.html#proxy-options)中列出的 SOCKS5 和 HTTP 代理参数也适用于同步客户端。

**示例**

```php
<?php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'http_proxy_host' => '127.0.0.1',
    'http_proxy_port' => 8080,
    'http_proxy_user' => 'demo',
    'http_proxy_password' => getenv('PROXY_PASSWORD') ?: '',
]);
```

#### TLS 配置 {#sync-tls}

构造客户端时传入 `SWOOLE_SSL`，或在连接后调用 [enableSSL()](#enablessl)。请提前设置以下选项，具体含义见 [TLS 配置](/zh/client/socket.html#tls-options)。

| 分类 | 配置项 |
|:---|:---|
| 协议与加密 | `ssl_protocols`, `ssl_ciphers`, `ssl_compress` |
| 客户端证书 | `ssl_cert_file`, `ssl_key_file`, `ssl_passphrase` |
| 服务端验证 | `ssl_host_name`, `ssl_verify_peer`, `ssl_allow_self_signed`, `ssl_verify_depth`, `ssl_cafile`, `ssl_capath` |

**示例**

```php
<?php
$client = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_SSL);
$client->set([
    'ssl_host_name' => 'example.com',
    'ssl_verify_peer' => true,
]);
if ($client->connect('example.com', 443, 3.0)) {
    $client->close();
}
```

### connect

连接服务器。

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$host` | 服务器的 `IP` 地址、域名或 `Unix Socket` 路径 | 必填 |
| `$port` | 服务器端口，使用 `Unix Socket` 时可省略 | `0` |
| `$timeout` | 超时时间，单位为秒，支持浮点数。新建连接时也用于读写等待 | `0.5` |
| `$sock_flag` | 连接标志，具体含义见下表 | `0` |

**返回值**：同步连接成功返回 `true`，失败返回 `false`。

**连接标志**

| 协议 | `$sock_flag = 0`（默认） | `$sock_flag = 1` |
|:---|:---|:---|
| TCP | 等待连接完成 | 发起非阻塞连接。返回 `true` 时仍可能正在连接，应先用 [swoole_client_select](#swoole-client-select) 等待可写，再检查实际收发结果 |
| UDP | 记录 `send()` 的默认目标，可以接收其他来源的数据报 | 对套接字执行系统调用 `connect()`，只接收指定对端的数据报 |

UDP 没有握手过程，返回 `true` 无法证明对端服务可用。已连接或正在连接时再次调用 `connect()` 会失败。普通阻塞连接失败后可以直接重试，已有连接则应先调用 `close()`。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("连接失败，错误码 {$client->errCode}");
}
```

### recv

接收服务器发送的数据。

```php
public function recv(int $size = 65535, int $flag = 0): string|false
```

> [!NOTE]
> `v6.3.2` 的反射信息显示默认值为 `65536`，实际实现使用 `65535`。本文按运行时行为说明。

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$size` | 单次接收的最大字节数 | `65535` |
| `$flag` | 接收标志，可使用 `Swoole\Client::MSG_PEEK` 或 `Swoole\Client::MSG_WAITALL` | `0` |

**返回值**：成功返回接收到的字符串，失败返回 `false`。空字符串的含义取决于协议。

| 返回值 | 含义 |
|:---|:---|
| 非空字符串 | 收到的字节串。字符串 `"0"` 也是有效数据 |
| `false` | 读取失败，例如超时。可检查 [errCode](#errcode) |
| `''` | 普通 TCP 读取时表示对端已关闭发送方向。UDP 可以收到空数据报。按长度分包时也可能表示包格式异常或包不完整 |

请使用 `=== false` 和 `=== ''` 分别判断，避免把 `"0"` 当成失败。

未启用自动分包时，普通 TCP 读取有数据就可以返回，实际长度可能小于 `$size`。未指定 `MSG_WAITALL` 时，单次读取上限为 `65535` 字节。

普通读取可用 `Swoole\Client::MSG_PEEK` 查看数据而不取走，或用 `Swoole\Client::MSG_WAITALL` 等待指定字节数。连接提前关闭时仍应检查返回长度。当前实现将数值 `1` 特殊处理为 `MSG_WAITALL`，建议直接使用常量名。

> [!TIP]
> 启用自动分包后，`recv()` 根据协议决定读取长度和标志。此时不能用 `$size` 限制包长，应设置 `package_max_length`。结束符和长度检查同时开启时，优先按结束符读取。

**示例**

```php
// 已向 TCP 服务器发送请求，读取最多 4096 字节
$data = $client->recv(4096);
if ($data === false) {
    throw new RuntimeException("接收失败，错误码 {$client->errCode}");
}
if ($data === '') {
    echo "对端已关闭发送方向\n";
} else {
    echo $data;
}
```

### send

向服务器发送数据。

```php
public function send(string $data, int $flag = 0): int|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$data` | 要发送的非空字符串，支持二进制数据 | 必填 |
| `$flag` | 发送标志，通常使用默认值 | `0` |

**返回值**：成功返回已发送的字节数，失败返回 `false`。

发送成功仅表示本地完成了相应的写入。需要确认服务器已处理请求时，还应读取应用层回复。

**示例**

```php
$data = "hello\r\n";
$sent = $client->send($data);
if ($sent === false) {
    throw new RuntimeException("发送失败，错误码 {$client->errCode}");
}
if ($sent !== strlen($data)) {
    throw new RuntimeException("只发送了 {$sent} 字节");
}
```

### sendfile

通过流式套接字发送文件。

```php
public function sendfile(string $filename, int $offset = 0, int $length = 0): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$filename` | 文件路径 | 必填 |
| `$offset` | 起始偏移量，单位为字节，不能为负数 | `0` |
| `$length` | 发送长度，单位为字节，不能为负数。`0` 表示发送到文件末尾 | `0` |

**返回值**：成功返回 `true`，失败返回 `false`。

> [!WARNING]
> 数据报套接字不支持 `sendfile()`。

**示例**

```php
// 跳过文件开头的 16 字节，发送剩余内容
$file = __DIR__ . '/data.bin';
if (!$client->sendfile($file, 16)) {
    throw new RuntimeException('发送文件失败');
}
```

### sendto

向指定地址发送一条数据报。

```php
public function sendto(string $ip, int $port, string $data): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$ip` | 目标地址 | 必填 |
| `$port` | 目标端口 | 必填 |
| `$data` | 要发送的非空字符串 | 必填 |

**返回值**：成功返回 `true`，失败返回 `false`。

UDP 客户端可以不调用 `connect()` 直接发送。此时扩展会创建套接字，但不会执行 `connect()` 中的配置和超时设置，也不会从连接池取出连接。

**示例**

```php
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);
if (!$udp->sendto('127.0.0.1', 9502, 'ping')) {
    throw new RuntimeException("发送失败，错误码 {$udp->errCode}");
}
$udp->close();
```

### enableSSL

在已建立的 `TCP` 或 `TCP6` 明文连接上启动 `TLS` 握手。

```php
public function enableSSL(): bool
```

**返回值**：握手成功返回 `true`，握手失败会释放连接并返回 `false`。

同步客户端不接受握手完成回调。

如果服务端从连接开始就使用 TLS，请在构造时指定 `SWOOLE_SSL`，无需再次调用 `enableSSL()`。在连接前通过 `set()` 配置 `ssl_verify_peer`、`ssl_host_name`，以及需要的 `ssl_cafile` 或 `ssl_capath`。需要客户端证书时，同时提供 `ssl_cert_file` 和 `ssl_key_file`。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'ssl_host_name' => 'example.com',
    'ssl_verify_peer' => true,
]);
if (!$client->connect('example.com', 443, 3.0)) {
    throw new RuntimeException("连接失败，错误码 {$client->errCode}");
}

// 在发送应用数据前手动完成 TLS 握手
if (!$client->enableSSL()) {
    throw new RuntimeException('TLS 握手失败');
}
```

### getPeerCert

在 `TLS` 握手完成后获取服务器证书。

```php
public function getPeerCert(): string|bool
```

**返回值**：成功返回证书字符串，失败返回 `false`。

**示例**

```php
// 在 enableSSL() 成功后读取证书
$cert = $client->getPeerCert();
if ($cert === false) {
    throw new RuntimeException('获取服务器证书失败');
}
echo $cert;
```

### verifyPeerCert

检查服务器证书的验证结果。

```php
public function verifyPeerCert(bool $allow_self_signed = false): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$allow_self_signed` | 是否允许自签名证书 | `false` |

**返回值**：验证通过返回 `true`，失败返回 `false`。

**示例**

```php
// 连接前已设置 ssl_verify_peer，且 TLS 握手已完成
if (!$client->verifyPeerCert()) {
    $client->close(true);
    throw new RuntimeException('服务器证书验证失败');
}
echo "证书验证通过\n";
```

### isConnected

检查客户端的连接状态。

```php
public function isConnected(): bool
```

**返回值**：客户端处于已连接状态时返回 `true`，否则返回 `false`。

> [!TIP]
> 此方法不会主动探测对端。即使返回 `true`，下一次读写仍可能失败。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
var_dump($client->isConnected()); // bool(false)

if ($client->connect('127.0.0.1', 9501)) {
    var_dump($client->isConnected()); // bool(true)
    $client->close();
    var_dump($client->isConnected()); // bool(false)
}
```

### getsockname

获取本地地址和端口。

```php
public function getsockname(): array|false
```

**返回值**：成功返回包含 `host` 和 `port` 的数组，例如 `['host' => '127.0.0.1', 'port' => 54321]`，失败返回 `false`。

**示例**

```php
$local = $client->getsockname();
if ($local !== false) {
    echo "本地地址 {$local['host']}，本地端口 {$local['port']}\n";
}
```

### getpeername

获取对端地址和端口。

```php
public function getpeername(): array|false
```

**返回值**：成功返回包含 `host` 和 `port` 的数组，失败返回 `false`。

流式套接字返回连接对端的地址。数据报套接字返回最近一次接收数据报时记录的来源地址，应在 `recv()` 成功后读取。

**示例**

```php
$peer = $client->getpeername();
if ($peer !== false) {
    echo "服务器地址 {$peer['host']}，服务器端口 {$peer['port']}\n";
}
```

### close

释放客户端持有的连接。

```php
public function close(bool $force = false): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$force` | 是否强制关闭底层连接。设置为 `true` 时，连接不会放回连接池 | `false` |

**返回值**：成功返回 `true`，未连接或关闭失败时返回 `false`。

成功关闭后，可以在同一个对象上再次调用 `connect()`。

普通连接会直接关闭。启用 `SWOOLE_KEEP` 时，默认的 `close()` 会尝试把可复用的连接放回池中。存在未读数据、已执行 `shutdown()` 或检测到对端关闭等情况时，连接会被关闭。若请求中途失败，无法确定下一条回复属于哪次请求，请用 `close(true)` 强制关闭。

连接池按套接字类型、主机、端口和可选的 `$id` 区分连接。相同的 `$id` 不能跨地址复用连接。是否实际复用以 `$client->reuse` 为准。

> [!TIP]
> 复用时会保留原连接的超时和分包配置，不会重新应用全部 `set()` 选项。连接同一服务时，若协议、超时或登录身份不同，应分别使用不同的 `$id`。若原连接使用了 PHP 回调 `package_length_func`，每次取用前都必须通过 `set()` 重新提供该回调。

**示例**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
if ($client->connect('127.0.0.1', 9501)) {
    echo $client->reuse ? '复用了连接' : '新建了连接';
    $client->close();
}
```

### shutdown

关闭指定的通信方向。

```php
public function shutdown(int $how): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$how` | 关闭方式，支持的常量见下表 | 必填 |

**返回值**：成功返回 `true`，失败返回 `false`。

**支持的关闭方式**

| `$how` | 效果 |
|:---|:---|
| `Swoole\Client::SHUT_RD` | 停止接收 |
| `Swoole\Client::SHUT_WR` | 停止发送，仍可读取对端回复 |
| `Swoole\Client::SHUT_RDWR` | 停止收发 |

例如，服务端以 TCP 输入结束作为请求结束标志时，可以在发送完请求后调用 `$client->shutdown(Swoole\Client::SHUT_WR)`，读完回复后再调用 `close()` 释放连接。

**示例**

```php
// 假设服务器读到 EOF 后发送回复，随后关闭连接
try {
    $request = 'hello';
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException('请求未完整发送');
    }
    if (!$client->shutdown(Swoole\Client::SHUT_WR)) {
        throw new RuntimeException('关闭写入方向失败');
    }
    // 关闭写入方向后仍可接收数据
    while (($data = $client->recv()) !== '') {
        if ($data === false) {
            throw new RuntimeException("接收失败，错误码 {$client->errCode}");
        }
        echo $data;
    }
} finally {
    $client->close();
}
```

### getSocket

获取当前连接对应的 `PHP Socket` 对象，可用于调用 `socket_get_option()` 等函数。

```php
public function getSocket(): \Socket|false
```

**返回值**：成功返回 `Socket` 对象，失败返回 `false`。

> [!IMPORTANT]
> 编译 `Swoole` 时需要启用 `sockets` 支持。启用 `SWOOLE_KEEP` 的客户端不支持此方法。

**示例**

```php
$socket = $client->getSocket();
if ($socket !== false) {
    // 查询套接字的接收缓冲区大小，单位为字节
    $size = socket_get_option($socket, SOL_SOCKET, SO_RCVBUF);
    var_dump($size);
}
```

### swoole_client_select

同时等待多个连接的读写事件。`swoole_client_select()` 是全局函数。

```php
function swoole_client_select(?array &$read, ?array &$write, ?array &$except, ?float $timeout = 0.5): int|false
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$read` | 等待读取的客户端数组，按引用传递 | 必填 |
| `$write` | 等待写入的客户端数组，按引用传递 | 必填 |
| `$except` | 等待挂断事件的客户端数组，按引用传递 | 必填 |
| `$timeout` | 等待时间，单位为秒。显式传入 `0` 或 `null` 时立即返回 | `0.5` |

**返回值**：成功返回就绪的文件描述符数量，超时返回 `0`，失败返回 `false`。

不关注的事件可传入值为 `null` 的变量。至少要提供一个有效的文件描述符。同一描述符出现在多个数组中只计一次。正常返回后，数组只保留对应事件就绪的元素，并保留原键名。循环调用时应从原始列表重新生成这些数组。

**示例**

```php
// $clients 是已经发送请求、等待回复的客户端数组
$read = $clients;
$write = null;
$except = $clients;
$count = swoole_client_select($read, $write, $except, 1.0);

if ($count === false) {
    throw new RuntimeException('等待连接事件失败');
}
if ($count === 0) {
    echo "等待超时\n";
}
foreach ($read as $key => $client) {
    $data = $client->recv();
    var_dump($key, $data);
}
foreach ($except as $client) {
    $client->close(true);
}
```

> [!TIP]
> 可读只表示底层套接字有读取事件。启用自动分包时，`recv()` 仍可能等待剩余字节。反过来，已保存在客户端分包缓冲区中的下一条消息也不会让底层套接字产生新的可读事件。

`swoole_select()` 是 `swoole_client_select()` 的别名，参数和返回值相同。仅适用于非 Windows 平台。

```php
$read = [$client];
$write = $except = [];
$count = swoole_select($read, $write, $except, 1.0);
```

## 示例

### 按结束符收包

假设本机的 TCP 服务监听 `9501` 端口，每收到一行就原样返回，并保留行尾的 `\r\n`。下面的客户端发送两行，再分别读取两条回复。

```php
<?php
use Swoole\Client;

$client = new Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_check' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);

if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("连接失败，错误码 {$client->errCode}");
}

try {
    $request = "hello\r\nworld\r\n";
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException('请求未完整发送');
    }

    for ($i = 0; $i < 2; $i++) {
        $line = $client->recv();
        if ($line === false) {
            throw new RuntimeException("接收失败，错误码 {$client->errCode}");
        }
        if ($line === '') {
            throw new RuntimeException('对端在回复完成前关闭了连接');
        }
        echo $line;
    }
} finally {
    $client->close();
}
```

TCP 只保证字节顺序。即使两行回复一起到达，第一次 `recv()` 也只返回 `"hello\r\n"`，第二行留在客户端缓冲区，供下一次 `recv()` 读取。这里的分包规则只影响接收，发送时仍要自己加上行尾。

### 按长度收包

假设协议用前 4 字节表示正文长度，采用网络字节序，后面紧跟正文。将上一个示例的 `set()` 配置替换为以下内容。

```php
$client->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 0,
    'package_body_offset' => 4,
    'package_max_length' => 1024 * 1024,
]);
```

长度字段从偏移量 `0` 开始，正文从偏移量 `4` 开始，因此完整包长等于长度字段的值加 `4`。如果服务端按同一协议回显，可将示例中 `try` 内的收发代码替换为以下内容。

```php
$body = 'hello';
$packet = pack('N', strlen($body)) . $body;
if ($client->send($packet) !== strlen($packet)) {
    throw new RuntimeException('请求未完整发送');
}

$reply = $client->recv();
if ($reply === false || $reply === '') {
    throw new RuntimeException('未收到完整的数据包');
}
echo substr($reply, 4); // hello
```

`recv()` 返回的包包含包头。长度字段非法或包长超过 `package_max_length` 时，长度检查可能返回空字符串。此时应关闭连接，避免把剩余字节当成下一个包头。

### 测试连接复用

以下测试使用本机临时端口，无需单独启动服务器。第一次调用 `close()` 后应能复用连接，调用 `close(true)` 后应建立新连接。

```php
<?php
use Swoole\Client;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException('创建测试服务器失败');
}
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
$client = new Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'test');

foreach ([false, true, false] as $index => $expected) {
    if (!$client->connect('127.0.0.1', $port, 2.0)) {
        throw new RuntimeException("连接失败，错误码 {$client->errCode}");
    }
    if ($client->reuse !== $expected || $client->reuseCount !== (int) $expected) {
        throw new RuntimeException("第 " . ($index + 1) . " 次连接的复用状态不符");
    }
    if (!$expected) {
        $peer = stream_socket_accept($server, 2.0);
        if (!$peer) {
            throw new RuntimeException('未收到新连接');
        }
    }

    $force = $index > 0;
    if (!$client->close($force)) {
        throw new RuntimeException('关闭连接失败');
    }
    if ($force) {
        fclose($peer);
    }
}
fclose($server);
echo "OK\n";
```
