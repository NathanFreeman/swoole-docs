# TCP/UDP Client

`Swoole\Coroutine\Client` is a coroutineized wrapper around the underlying `Socket`, designed to provide a unified client programming interface for the `TCP`, `UDP`, and `Unix Socket` protocols. To use it, simply create a `Swoole\Coroutine\Client` object and start building network requests.

## Properties

### type

Socket type passed to the constructor.

```php
public int $type;
```

### setting

Client options supplied to `set()`.

```php
public ?array $setting;
```

### fd

File descriptor of the underlying socket. Initially `-1`.

```php
public int $fd;
```

### socket

Coroutine socket for this connection. It becomes `null` when released.

```php
public ?\Swoole\Coroutine\Socket $socket;
```

### connected

Local connection state. Check the result of each I/O operation to detect a peer disconnect.

```php
public bool $connected;
```

### errCode

Error code after a failed operation.

```php
public int $errCode;
```

### errMsg

Message for the reported error.

```php
public string $errMsg;
```

**Example**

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

## Methods

### __construct

Constructor

```php
public function __construct(int $type)
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$type` | The connection type. | Required |

**Supported types**

| Constant                        | Protocol family         | Transport protocol    | Socket type           | Communication scope         | Key characteristics and use cases                                                        |
|:--------------------------|:------------|:--------|:----------------|:-------------|:-----------------------------------------------------------------|
| **`SWOOLE_SOCK_TCP`**     | IPv4        | TCP     | Stream (SOCK_STREAM) | Across networks (LAN/Internet) | **Most commonly used**. Connection-oriented, reliable, ordered. Suitable for the vast majority of network services such as HTTP, HTTPS, MySQL, and Redis.         |
| **`SWOOLE_SOCK_TCP6`**    | IPv6        | TCP     | Stream (SOCK_STREAM) | Across networks (IPv6 networks) | Same functionality as TCP, but uses IPv6 addresses. Suitable for modern network environments that require IPv6 support.                     |
| **`SWOOLE_SOCK_UDP`**     | IPv4        | UDP     | Datagram (SOCK_DGRAM) | Across networks (LAN/Internet) | Connectionless and unreliable, but fast. Suitable for DNS queries, audio/video streaming, real-time games, IoT devices, and similar scenarios.                       |
| **`SWOOLE_SOCK_UDP6`**    | IPv6        | UDP     | Datagram (SOCK_DGRAM) | Across networks (IPv6 networks) | Same functionality as UDP, but uses IPv6 addresses.                                          |
| **`SWOOLE_UNIX_STREAM`**  | Unix Domain | Local inter-process communication | Stream (SOCK_STREAM) | **Local machine only**     | Connection-oriented, reliable local IPC. Extremely fast, bypassing the network stack. Commonly used for communication between high-performance services on the same machine (e.g. Nginx and PHP-FPM). |
| **`SWOOLE_UNIX_DGRAM`**   | Unix Domain | Local inter-process communication | Datagram (SOCK_DGRAM) | **Local machine only**     | Connectionless local IPC. Equally fast; suitable for quick data exchange on the local machine where reliability requirements are low.                           |

> [!TIP]
> `SWOOLE_UNIX_STREAM` / `SWOOLE_UNIX_DGRAM` and [`SWOOLE_SOCK_UNIX_STREAM` / `SWOOLE_SOCK_UNIX_DGRAM`](/en/server/properties.html#type) are two spellings of the same set of constants; their values are identical and they can be used interchangeably.

### set

Sets client parameters.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Client configuration | Required |

**Return value**: Returns `true` on success, `false` on failure.

#### Connections and timeouts {#connection-options}

These settings also apply to coroutine HTTP and HTTP/2 clients. Timeouts are in seconds. Individual timeouts override `timeout`.

| Option | Description |
|:---|:---|
| `timeout` | Set the connect, read and write timeouts together. |
| `connect_timeout` | Connection timeout. |
| `read_timeout` | Read timeout. |
| `write_timeout` | Write timeout. |
| `bind_address` / `bind_port` | Bind a local address and port. With an address specified, omit the port or set it to `0` for automatic allocation. |
| `socket_buffer_size` | Set the socket receive and send buffers in bytes. Must be positive. |
| `open_tcp_nodelay` | Enable `TCP_NODELAY` to disable Nagle’s algorithm. |

#### Proxy options {#proxy-options}

TCP only. Provide the corresponding port with the proxy host. SOCKS5 takes precedence if both proxy types are configured.

| Option | Description |
|:---|:---|
| `socks5_host` / `socks5_port` | SOCKS5 proxy address and port. |
| `socks5_username` / `socks5_password` | SOCKS5 username and password. |
| `http_proxy_host` / `http_proxy_port` | HTTP proxy address and port. |
| `http_proxy_username` / `http_proxy_user` | HTTP proxy username. `http_proxy_username` takes precedence. |
| `http_proxy_password` | HTTP proxy password. |

**Example**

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

#### Framing and encryption {#client-protocol}

| Category | Reference |
|:---|:---|
| Delimiters, length fields, MQTT and FastCGI | [Protocols and framing](/en/client/socket.html#packet-options) |
| `open_ssl`, certificates and verification | [TLS options](/en/client/socket.html#tls-options) |

**Example**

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

Connects to the server.

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $flag = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$host` | Server address [supports automatic async domain name resolution; `$host` can be a domain name directly] | Required |
| `$port` | Server port | `0` |
| `$timeout` | Sets the timeout; unit: seconds [supports floating point, e.g. `1.5` means `1s`+`500ms`] | `0.5` |
| `$flag` | For a `UDP client`, setting `$flag = 1` "binds" the connection to the `$host` and `$port` specified in the `connect` method. From then on it only receives packets from this specific IP and port and discards data from all other sources. This lets you simulate "connection"-like behavior on UDP, a `connectionless` protocol.<br>For a `TCP client`, setting `$flag = 1` enables non-blocking mode, after which this `fd` becomes async IO and `connect` returns immediately. | `0` |

**Return value**: Returns `true` on success. Returns `false` on failure — check the `errCode` property for the failure reason.

### recv

Receives data from the server.

```php
public function recv(float $timeout = 0): string|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$timeout` | Sets the timeout; unit: seconds [supports floating point, e.g. `1.5` means `1s`+`500ms`] | `0` |

**Return value**: Returns a string on success; returns an empty string if the connection has been closed; returning `false` means the operation failed — check `$client->errCode`.

### peek

Reads data from the kernel receive buffer without removing it from the buffer.

```php
public function peek(int $length = 65535): string|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$length` | Length of the data to fetch | `65535` |

**Return value**: Returns a string on success; if the connection has been closed, `peek` returns an empty string; returns `false` when the buffer is empty — check `$client->errCode`.

> [!WARNING]
> The `peek` method is non-blocking and returns immediately.
> You can think of it as a "sneak peek" or "preview" that lets you check what is in the buffer without consuming the data.

### send

Sends data.

```php
public function send(string $data, float $timeout = 0): int|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | The data to send; must be a string, supports binary data | Required |
| `$timeout` | Timeout; unit: seconds. | `0` |

**Return value**: On success, returns the number of bytes written to the `Socket` buffer; the underlying layer sends out as much of the data as possible. If the returned byte count differs from the length of the passed `$data`, the `Socket` may have been closed by the peer, and the next call to `send` or `recv` will return the corresponding error code. Returns false on failure; use `$client->errCode` to get the failure reason.

### sendfile

Sends a file on the client directly to the connected `TCP` server.

```php
public function sendfile(string $filename, int $offset = 0, int $length = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$filename` | Path of the file to send | Required |
| `$offset` | Offset of the uploaded file [you can start transferring data from the middle of the file. This feature can be used to support resumable transfers.] | `0` |
| `$length` | Size of the data to send [defaults to the size of the entire file] | `0` |

**Return value**: Returns `true` on success; returns `false` if the given file does not exist.

### sendto

A method designed specifically for the `UDP` protocol, used to send data to a specified `IP` and `port`.

```php
public function sendto(string $address, int $port, string $data): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$address` | Target address. | Required |
| `$port` | Target port. | Required |
| `$data` | The data to send. | Required |

**Return value**: Returns `true` on success. Returns `false` on failure; use `$client->errCode` to get the error code.

### recvfrom

A method prepared specifically for the `UDP` protocol, used to receive data and "incidentally" obtain the sender's address information.

```php
public function recvfrom(int $length, mixed &$address, mixed &$port = 0): false|string
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$length` | Length of the data to receive | Required |
| `&$address` | A reference parameter; after the call it is set to the sender's IP address. | Required |
| `&$port` | Also a reference parameter; after the call it is set to the sender's port. | `0` |

**Return value**: Returns the received data string on success. Returns an empty string if the server closed the connection. Returns `false` if an error occurs (such as a timeout); in that case use `$client->errCode` to get the specific error code.

### enableSSL

Dynamically enables SSL tunnel encryption.

```php
public function enableSSL(): bool
```

**Return value**: Returns `true` on success, otherwise `false`.

> [!IMPORTANT]
> This function can only be used if `swoole` was compiled with [--enable-openssl](/en/start/install.html#build-options). However, `Swoole 6.2.0` supports `openssl` by default.

### getPeerCert

Gets the server's certificate information.

```php
public function getPeerCert(): string|false
```

**Return value**: On success, returns an `X509` certificate string; returns `false` on failure.

> [!IMPORTANT]
> This function can only be used if `swoole` was compiled with `--enable-openssl`. However, `Swoole 6.2.0` supports `openssl` by default.

### verifyPeerCert

Verifies the server's certificate.

```php
public function verifyPeerCert(bool $allow_self_signed = false): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$allow_self_signed` | Whether to allow self-signed certificates; other values: `true` | `false`, self-signed certificates not allowed |

**Return value**: Returns `true` on success; returns `false` on failure.

> [!IMPORTANT]
> This function can only be used if `swoole` was compiled with `--enable-openssl`. However, `Swoole 6.2.0` supports `openssl` by default.

### exportSocket

Exports the current connection as a [`Swoole\Coroutine\Socket`](/en/client/socket.html) object, allowing lower-level methods to be called.

```php
public function exportSocket(): \Swoole\Coroutine\Socket|false
```

**Return value** Returns the coroutine socket or `false` on failure.

### isConnected

Returns the client's connection status.

```php
public function isConnected(): bool
```

**Return value**: Returns `true` if currently connected to the server, `false` if not connected.

### getsockname

Used to get the local IP address and port.

```php
public function getsockname(): false|array
```

**Return value**: On success, returns an array containing `address` and `port`; on failure, returns `false` and sets the `errCode` property.

### getpeername

Used to get the IP address and port of the connection's peer (i.e. the remote end).

```php
public function getpeername(): false|array
```

**Return value**: On success, returns an array containing `address` and `port`; on failure, returns `false` and sets the `errCode` property.

### close

Closes the client.

```php
public function close(): bool
```

**Return value**: Returns `true` on success, otherwise `false`.
