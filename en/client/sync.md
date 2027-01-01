# Synchronous blocking client

`Swoole\Client` supports blocking TCP, UDP and Unix domain sockets. Use `connect()` to connect, then `send()` and `recv()` to exchange data.

> [!WARNING]
> Blocking calls stall all coroutines on the same thread. Use the [coroutine TCP/UDP client](/en/client/tcp_udp.html) inside coroutines.

## Properties

### errCode

Error code, initially `0`. After a failed call, use `swoole_strerror($client->errCode)` for details. Some invalid arguments only emit warnings and successful calls may leave an older code intact. Check the return value first.

```php
public int $errCode = 0;
```

### sock

Socket file descriptor, initially `-1`. This value can remain stale after closing. Do not use it to check connection status.

```php
public int $sock = -1;
```

### reuse

Whether the last `connect()` reused a connection. Initially `false`.

```php
public bool $reuse = false;
```

### reuseCount

Number of times the underlying connection has been reused. A new connection starts at `0`.

```php
public int $reuseCount = 0;
```

### type

Socket type and flags passed to the constructor.

```php
public int $type = 0;
```

### id

Pool identifier or `null` when omitted.

```php
public ?string $id = null;
```

### setting

Merged `set()` options, initially `null`. For pooled connections this reflects only the settings stored on this object.

```php
public ?array $setting = null;
```

## Methods

Examples without a constructor use the TCP connection from [connect](#connect). Certificate examples use the TLS session from [enableSSL](#enablessl). Call [close](#close) when finished.

### __construct

Create a `Swoole\Client` instance.

```php
public function __construct(int $type, bool $async = SWOOLE_SOCK_SYNC, string $id = '')
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$type` | Socket type with optional `SWOOLE_KEEP` and `SWOOLE_SSL` flags | Required |
| `$async` | Blocking mode. Must be `false` | `SWOOLE_SOCK_SYNC` |
| `$id` | Persistent connection pool ID | `''` |
 |
**Supported types**

| `$type` | Purpose |
|:---|:---|
| `SWOOLE_SOCK_TCP`, `SWOOLE_SOCK_TCP6` | TCP over IPv4 or IPv6 |
| `SWOOLE_SOCK_UDP`, `SWOOLE_SOCK_UDP6` | UDP over IPv4 or IPv6 |
| `SWOOLE_SOCK_UNIX_STREAM`, `SWOOLE_SOCK_UNIX_DGRAM` | Unix domain stream or datagram socket
 |
Combine flags with bitwise OR. `SWOOLE_SOCK_TCP | SWOOLE_KEEP` enables [connection reuse](#close). `SWOOLE_SOCK_TCP | SWOOLE_SSL` starts TLS at connect time.

> [!WARNING]
> Passing `true` for `$async` throws `Error`. Use `Swoole\Async\Client` for callbacks. Invalid socket types raise `TypeError`.

**Example**

```php
$tcp = new Swoole\Client(SWOOLE_SOCK_TCP);
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);

// Select a named pool
$keep = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
```

### set

Configure the client.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Client options | Required |
 |
**Return value** Returns `true` after merging the settings.

Call before `connect()`. Later calls replace earlier values for the same string keys. Options are parsed when a new connection is established and invalid options can raise exceptions at that point.

#### Connections and buffers {#sync-connection}

| Option | Description | Example |
|:---|:---|:---|
| `bind_address` | Local IP address | `'127.0.0.1'` |
| `bind_port` | Local port. Zero lets the OS choose | `0` |
| `socket_buffer_size` | Socket buffer size in bytes | `1024 * 1024` |
| `open_tcp_nodelay` | Disable the Nagle algorithm | `true` |

The send buffer options `buffer_high_watermark` and `buffer_low_watermark` are for [asynchronous client](/en/client/async.html#set) watermark events.

#### Protocols and framing {#sync-packets}

| Option | Description | Example |
|:---|:---|:---|
| `open_eof_check` | Enable [delimiter framing](#delimiter-framing) | `true` |
| `open_eof_split` | Enable delimiter detection and split at `package_eof`. Async clients receive one `receive` event per packet. | `true` |
| `package_eof` | Frame delimiter | `"\r\n"` |
| `open_length_check` | Enable [length framing](#length-framing) | `true` |
| `package_length_type` | Length field format. `N` is an unsigned 32-bit integer in network byte order | `'N'` |
| `package_length_offset` | Byte offset of the length field | `0` |
| `package_body_offset` | Byte offset of the body | `4` |
| `package_length_func` | Callback receiving buffered bytes. Return the full frame length, zero for more data or a negative value for malformed input | `$callback` |
| `package_max_length` | Maximum frame length in bytes including header or delimiter | `1024 * 1024` |
| `open_mqtt_protocol` | Parse MQTT frames | `true` |

**Example**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'open_eof_check' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);
```

#### Proxy options {#sync-proxy}

For SOCKS5 and HTTP proxy settings, see [Proxy options](/en/client/tcp_udp.html#proxy-options).

**Example**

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

#### TLS options {#sync-tls}

Pass `SWOOLE_SSL` to the constructor or call [enableSSL()](#enablessl) after connecting. Configure the following subset in advance. See [TLS options](/en/client/socket.html#tls-options) for details.

| Category | Options |
|:---|:---|
| Protocols and encryption | `ssl_protocols`, `ssl_ciphers`, `ssl_compress` |
| Client certificate | `ssl_cert_file`, `ssl_key_file`, `ssl_passphrase` |
| Server verification | `ssl_host_name`, `ssl_verify_peer`, `ssl_allow_self_signed`, `ssl_verify_depth`, `ssl_cafile`, `ssl_capath` |

**Example**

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

Connect to a server.

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$host` | IP address, hostname or Unix socket path | Required |
| `$port` | Port, optional for Unix sockets | `0` |
| `$timeout` | Seconds, including fractions. Also applies to reads and writes on new connections | `0.5` |
| `$sock_flag` | Connection flag, described below | `0` |
 |
**Return value** Blocking connections return `true` on success and `false` on failure.

**Connection flags**

| Protocol | `$sock_flag = 0` (default) | `$sock_flag = 1` |
|:---|:---|:---|
| TCP | Wait for connection | Initiate a nonblocking connection. A `true` result can still mean pending. Wait for writability with [swoole_client_select](#swoole-client-select) and check I/O results |
| UDP | Set the default destination for `send()` and accept datagrams from any source | Connect the socket to accept datagrams only from that peer |
 |
UDP has no handshake. Success does not guarantee a running peer. A second `connect()` fails while connected or connecting. Retry a failed blocking connection directly. Close an existing one first.

**Example**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("Connection failed ({$client->errCode})");
}
```

### recv

Receive server data.

```php
public function recv(int $size = 65535, int $flag = 0): string|false
```

> [!NOTE]
> Reflection in `v6.3.2` reports `65536`, while the runtime uses `65535`. This page describes runtime behavior.

| Parameter | Description | Default |
|:---|:---|:---|
| `$size` | Maximum bytes per read | `65535` |
| `$flag` | Receive flags such as `Swoole\Client::MSG_PEEK` and `Swoole\Client::MSG_WAITALL` | `0` |
 |
**Return value** Returns a string on success or `false` on failure. Empty strings depend on the protocol.

| Result | Meaning |
|:---|:---|
| Nonempty string | Received bytes, including the valid string `"0"` |
| `false` | Read failure such as a timeout. Check [errCode](#errcode) |
| `''` | TCP peer finished sending, empty UDP datagram or invalid or incomplete length-framed packet |
 |
Use `=== false` and `=== ''` to distinguish failures and EOF from `"0"`.

Without framing, TCP reads can return less than `$size`. Without `MSG_WAITALL` each read is capped at `65535` bytes.

`MSG_PEEK` inspects data without consuming it. `MSG_WAITALL` waits for the requested byte count. Check the length in case of early closure. The implementation treats numeric `1` as `MSG_WAITALL`. Use named constants.

> [!TIP]
> When framing is enabled the protocol controls read lengths and flags. Use `package_max_length` to limit frame size. Delimiter checks take precedence over length checks.

**Example**

```php
// After sending a TCP request, read up to 4096 bytes
$data = $client->recv(4096);
if ($data === false) {
    throw new RuntimeException("Receive failed ({$client->errCode})");
}
if ($data === '') {
    echo "Peer finished sending\n";
} else {
    echo $data;
}
```

### send

Send data to the server.

```php
public function send(string $data, int $flag = 0): int|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | Nonempty binary-safe string | Required |
| `$flag` | Send flags. Usually left at the default | `0` |
 |
**Return value** Returns the number of bytes sent or `false` on failure.

Successful local writes do not confirm server processing. Read the application reply for confirmation.

**Example**

```php
$data = "hello\r\n";
$sent = $client->send($data);
if ($sent === false) {
    throw new RuntimeException("Send failed ({$client->errCode})");
}
if ($sent !== strlen($data)) {
    throw new RuntimeException("Only {$sent} bytes sent");
}
```

### sendfile

Send a file over a stream socket.

```php
public function sendfile(string $filename, int $offset = 0, int $length = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$filename` | File path | Required |
| `$offset` | Nonnegative starting offset in bytes | `0` |
| `$length` | Nonnegative byte count. Zero sends through the end of the file | `0` |
 |
**Return value** Returns `true` on success or `false` on failure.

> [!WARNING]
> Datagram sockets do not support `sendfile()`.

**Example**

```php
// Skip the first 16 bytes and send the remainder
$file = __DIR__ . '/data.bin';
if (!$client->sendfile($file, 16)) {
    throw new RuntimeException("File transfer failed");
}
```

### sendto

Send a datagram to a specific address.

```php
public function sendto(string $ip, int $port, string $data): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$ip` | Destination address | Required |
| `$port` | Destination port | Required |
| `$data` | Nonempty string | Required |
 |
**Return value** Returns `true` on success or `false` on failure.

UDP can send directly without `connect()`. This creates a socket without applying connection settings or timeouts and bypasses the connection pool.

**Example**

```php
$udp = new Swoole\Client(SWOOLE_SOCK_UDP);
if (!$udp->sendto('127.0.0.1', 9502, 'ping')) {
    throw new RuntimeException("Send failed ({$udp->errCode})");
}
$udp->close();
```

### enableSSL

Start TLS on an established plaintext TCP or TCP6 connection.

```php
public function enableSSL(): bool
```

**Return value** Returns `true` after a successful handshake. A failed handshake releases the connection and returns `false`.

Synchronous clients do not accept a handshake callback.

For TLS from the outset use `SWOOLE_SSL` and skip `enableSSL()`. Set `ssl_verify_peer`, `ssl_host_name` and any `ssl_cafile` or `ssl_capath` before connecting. For client authentication supply both `ssl_cert_file` and `ssl_key_file`.

**Example**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP);
$client->set([
    'ssl_host_name' => 'example.com',
    'ssl_verify_peer' => true,
]);
if (!$client->connect('example.com', 443, 3.0)) {
    throw new RuntimeException("Connection failed ({$client->errCode})");
}

// Complete TLS before sending application data
if (!$client->enableSSL()) {
    throw new RuntimeException("TLS handshake failed");
}
```

### getPeerCert

Read the peer certificate after the TLS handshake.

```php
public function getPeerCert(): string|bool
```

**Return value** Returns the certificate string or `false` on failure.

**Example**

```php
// After enableSSL() succeeds
$cert = $client->getPeerCert();
if ($cert === false) {
    throw new RuntimeException("Cannot read peer certificate");
}
echo $cert;
```

### verifyPeerCert

Check the peer certificate verification result.

```php
public function verifyPeerCert(bool $allow_self_signed = false): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$allow_self_signed` | Allow self-signed certificates | `false` |
 |
**Return value** Returns `true` if verification succeeds or `false` otherwise.

**Example**

```php
// ssl_verify_peer was set before connecting and the handshake has completed
if (!$client->verifyPeerCert()) {
    $client->close(true);
    throw new RuntimeException("Peer verification failed");
}
echo "Certificate verified\n";
```

### isConnected

Check connection status.

```php
public function isConnected(): bool
```

**Return value** Returns `true` when connected and `false` otherwise.

> [!TIP]
> This checks local state without probing the peer. The next operation can still fail.

**Example**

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

Get the local address and port.

```php
public function getsockname(): array|false
```

**Return value** Returns an array such as `['host' => '127.0.0.1', 'port' => 54321]` or `false` on failure.

**Example**

```php
$local = $client->getsockname();
if ($local !== false) {
    echo "Local {$local['host']} port {$local['port']}\n";
}
```

### getpeername

Get the remote address and port.

```php
public function getpeername(): array|false
```

**Return value** Returns an array containing `host` and `port` or `false` on failure.

Stream sockets report the peer. Datagram sockets report the source of the last datagram. Read it after a successful `recv()`.

**Example**

```php
$peer = $client->getpeername();
if ($peer !== false) {
    echo "Peer {$peer['host']} port {$peer['port']}\n";
}
```

### close

Release the connection.

```php
public function close(bool $force = false): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$force` | Force a physical close and bypass the pool | `false` |
 |
**Return value** Returns `true` on success or `false` when disconnected or on failure.

After closing successfully you can call `connect()` again on the same object.

Ordinary connections close immediately. With `SWOOLE_KEEP`, `close()` returns eligible connections to the pool. Unread data, shutdown or peer closure disqualifies a connection. Use `close(true)` after incomplete exchanges if the next reply might belong to an earlier request.

The pool key includes socket type, host, port and optional `$id`. Identical IDs do not share connections across addresses. Check `$client->reuse` to confirm reuse.

> [!TIP]
> A reused connection retains its timeouts and framing. Use different IDs for different protocols, timeout policies or identities. Supply any PHP `package_length_func` callback again through `set()` before checkout.

**Example**

```php
$client = new Swoole\Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'echo-v1');
if ($client->connect('127.0.0.1', 9501)) {
    echo $client->reuse ? 'Reused connection' : 'New connection';
    $client->close();
}
```

### shutdown

Shut down one or both directions.

```php
public function shutdown(int $how): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$how` | Direction to shut down | Required |
 |
**Return value** Returns `true` on success or `false` on failure.

**Shutdown modes**

| `$how` | Effect |
|:---|:---|
| `Swoole\Client::SHUT_RD` | Stop reading |
| `Swoole\Client::SHUT_WR` | Stop writing but continue reading |
| `Swoole\Client::SHUT_RDWR` | Stop reading and writing
 |
If the server expects TCP EOF to mark the end of a request, call `$client->shutdown(Swoole\Client::SHUT_WR)` after sending, then read the reply and call `close()`.

**Example**

```php
// The server replies after EOF and then closes the connection
try {
    $request = 'hello';
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException("Incomplete request");
    }
    if (!$client->shutdown(Swoole\Client::SHUT_WR)) {
        throw new RuntimeException("Cannot shut down writes");
    }
    // Reads remain possible after shutting down writes
    while (($data = $client->recv()) !== '') {
        if ($data === false) {
            throw new RuntimeException("Receive failed ({$client->errCode})");
        }
        echo $data;
    }
} finally {
    $client->close();
}
```

### getSocket

Obtain a PHP `Socket` for use with functions such as `socket_get_option()`.

```php
public function getSocket(): \Socket|false
```

**Return value** Returns a `Socket` or `false` on failure.

> [!IMPORTANT]
> Requires PHP sockets support when building Swoole. Persistent connections are unsupported.

**Example**

```php
$socket = $client->getSocket();
if ($socket !== false) {
    // Receive buffer size in bytes
    $size = socket_get_option($socket, SOL_SOCKET, SO_RCVBUF);
    var_dump($size);
}
```

### swoole_client_select

Wait on multiple connections using the global function `swoole_client_select()`.

```php
function swoole_client_select(?array &$read, ?array &$write, ?array &$except, ?float $timeout = 0.5): int|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$read` | Clients to monitor for reads, by reference | Required |
| `$write` | Clients to monitor for writes, by reference | Required |
| `$except` | Clients to monitor for hangups, by reference | Required |
| `$timeout` | Seconds to wait. Zero or explicit `null` polls immediately | `0.5` |
 |
**Return value** Returns the ready descriptor count, `0` on timeout or `false` on failure.

Pass a variable set to `null` for unused sets. Supply at least one valid descriptor. Each descriptor counts once across sets. The function filters the input arrays in place and preserves keys. Rebuild them before each iteration.

**Example**

```php
// $clients contains clients awaiting replies
$read = $clients;
$write = null;
$except = $clients;
$count = swoole_client_select($read, $write, $except, 1.0);

if ($count === false) {
    throw new RuntimeException("Polling failed");
}
if ($count === 0) {
    echo "Timed out\n";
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
> Readability concerns the underlying socket. Framed reads may still wait for a complete packet. Data already in the framing buffer may not trigger a new socket event.

`swoole_select()` is an alias of `swoole_client_select()` with the same parameters and return value. Available on non-Windows platforms only.

```php
$read = [$client];
$write = $except = [];
$count = swoole_select($read, $write, $except, 1.0);
```

## Examples

### Delimiter framing

A local TCP echo service on port `9501` returns each line including its trailing `\r\n`. Send two lines and read two replies.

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
    throw new RuntimeException("Connection failed ({$client->errCode})");
}

try {
    $request = "hello\r\nworld\r\n";
    if ($client->send($request) !== strlen($request)) {
        throw new RuntimeException("Incomplete request");
    }

    for ($i = 0; $i < 2; $i++) {
        $line = $client->recv();
        if ($line === false) {
            throw new RuntimeException("Receive failed ({$client->errCode})");
        }
        if ($line === '') {
            throw new RuntimeException("Peer closed before replying");
        }
        echo $line;
    }
} finally {
    $client->close();
}
```

TCP preserves byte order. Even if both replies arrive together, the first `recv()` returns `"hello\r\n"` and the next reads the buffered second line. Framing applies to reads. Include delimiters when sending.

### Length framing

For a four-byte network-order body length followed by the payload, replace the previous `set()` call with the following.

```php
$client->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 0,
    'package_body_offset' => 4,
    'package_max_length' => 1024 * 1024,
]);
```

The length field starts at byte zero and the body at byte four. Total length is the field value plus four. For a server echoing this format, replace the body of the previous `try` block as follows.

```php
$body = 'hello';
$packet = pack('N', strlen($body)) . $body;
if ($client->send($packet) !== strlen($packet)) {
    throw new RuntimeException("Incomplete request");
}

$reply = $client->recv();
if ($reply === false || $reply === '') {
    throw new RuntimeException("Incomplete frame");
}
echo substr($reply, 4); // hello
```

The returned packet includes the header. Invalid or oversized lengths can produce an empty string. Close the connection to avoid reading leftover bytes as another header.

### Testing connection reuse

This test listens on a temporary local port. Expect reuse after `close()` and a new connection after `close(true)`.

```php
<?php
use Swoole\Client;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException("Cannot create test server");
}
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
$client = new Client(SWOOLE_SOCK_TCP | SWOOLE_KEEP, false, 'test');

foreach ([false, true, false] as $index => $expected) {
    if (!$client->connect('127.0.0.1', $port, 2.0)) {
        throw new RuntimeException("Connection failed ({$client->errCode})");
    }
    if ($client->reuse !== $expected || $client->reuseCount !== (int) $expected) {
        throw new RuntimeException("Unexpected reuse state at index {$index}");
    }
    if (!$expected) {
        $peer = stream_socket_accept($server, 2.0);
        if (!$peer) {
            throw new RuntimeException("Missing new connection");
        }
    }

    $force = $index > 0;
    if (!$client->close($force)) {
        throw new RuntimeException("Close failed");
    }
    if ($force) {
        fclose($peer);
    }
}
fclose($server);
echo "OK\n";
```
