# Asynchronous callback client

`Swoole\Async\Client` supports TCP, UDP and Unix sockets. Register callbacks using [on](#on), then call [connect](#connect). Send requests in `connect` and handle replies in `receive`.

> [!WARNING]
> [Swoole\Client](/en/client/sync.html) rejects `$async = true`. Instantiate `Swoole\Async\Client` directly.

## Properties

`Swoole\Async\Client` inherits from [Swoole\Client](/en/client/sync.html#properties). Common properties are listed below.

### errCode

Read this error code inside the `error` callback after a connection failure.

```php
public int $errCode = 0;
```

### sock

Socket descriptor. Resets to `-1` after release.

```php
public int $sock = -1;
```

### type

Socket type and flags passed to the constructor.

```php
public int $type = 0;
```

### setting

Settings saved through [set](#set).

```php
public ?array $setting = null;
```

## Methods

The following snippets use a `Swoole\Async\Client` instance named `$client`. For complete programs see [Examples](#examples).

### __construct

Create a callback client.

```php
public function __construct(int $type)
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$type` | Socket type. Add `SWOOLE_SSL` for TLS from the outset | Required |
 |
**Supported types**

| Constant | Purpose |
|:---|:---|
| `SWOOLE_SOCK_TCP`, `SWOOLE_SOCK_TCP6` | TCP over IPv4 or IPv6 |
| `SWOOLE_SOCK_UDP`, `SWOOLE_SOCK_UDP6` | UDP over IPv4 or IPv6 |
| `SWOOLE_SOCK_UNIX_STREAM`, `SWOOLE_SOCK_UNIX_DGRAM` | Unix domain stream or datagram socket
 |
**Example**

```php
use Swoole\Async\Client;

$client = new Client(SWOOLE_SOCK_TCP);
$udp = new Client(SWOOLE_SOCK_UDP);
$tls = new Client(SWOOLE_SOCK_TCP | SWOOLE_SSL);
```

### set

Configure options through [Swoole\Client::set](/en/client/sync.html#set) before `connect()`.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Client options | Required |
 |
**Return value** Returns `true` after merging the settings. Options are parsed at connection time.

**Common settings**

Pass `SWOOLE_SSL` to the constructor or call `enableSSL()` after connecting to enable TLS.

#### Connections and buffers {#set-connection}

<!-- @include: @/includes/en/settings.md#connection-sync -->

**Example**

```php
<?php
$client->set([
    'open_tcp_nodelay' => true,
    'socket_buffer_size' => 1048576,
]);
```

#### Send buffer watermarks {#async-buffers}

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `buffer_high_watermark` | `int` | With a `bufferFull` callback, zero selects 80% of the send buffer in bytes | `0` |
| `buffer_low_watermark` | `int` | Low threshold in bytes for `BufferEmpty` | `0` |

**Example**

```php
<?php
$client->set([
    'buffer_high_watermark' => 524288,
    'buffer_low_watermark' => 131072,
]);
```

#### Protocols and packet framing {#set-packet}

Choose one framing method to match the protocol, using a delimiter, a length field or a built-in parser.

<!-- @include: @/includes/en/settings.md#packet-sync -->

**Example**

```php
<?php
$client->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
]);
```

#### Proxy settings {#set-proxy}

For TCP, specify both the proxy host and port. SOCKS5 takes precedence if both proxies are configured.

<!-- @include: @/includes/en/settings.md#proxy-socks5-host -->

**Example**

```php
<?php
$client->set([
    'socks5_host' => '127.0.0.1',
    'socks5_port' => 1080,
]);
```

#### TLS settings {#set-tls}

<!-- @include: @/includes/en/settings.md#tls-sync -->

**Example**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
]);
```

#### Usage examples {#set-examples}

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

Register an event callback.

```php
public function on(string $event, callable $callback): bool
```

> [!NOTE]
> In `v6.3.2` reflection names the first parameter `$host`. The development branch uses `$event`. Use positional arguments across versions.

| Parameter | Description | Default |
|:---|:---|:---|
| `$event` | Full event name, case-insensitive | Required |
| `$callback` | Callback to invoke | Required |
 |
**Return value** Returns `true` on success. An unknown name emits a warning and returns `false`.

**Supported events**

| Event | Trigger | Arguments |
|:---|:---|:---|
| `connect` | Stream connected or datagram socket ready | `$client` |
| `receive` | Bytes or a complete protocol frame received | `$client`, `$data` |
| `error` | Connection failure or timeout | `$client` |
| `close` | Established connection closed | `$client` |
| `bufferFull` | Stream output buffer reaches its high watermark | `$client` |
| `bufferEmpty` | After reaching the high watermark, queued output falls to or below the low watermark | `$client` |
 |
> [!IMPORTANT]
> - TCP and Unix streams require `connect`, `receive`, `error` and `close` before connecting. Missing required callbacks can cause a fatal error.
> - UDP and Unix datagrams require `receive`. Register `connect` to enable read monitoring and send when ready. Asynchronous hostname resolution also requires `error`.
> - Registering an event again replaces its callback. Pass the TLS handshake callback separately to [enableSSL](#enablessl).

**Example**

```php
$client->on('connect', function ($client) {
    $client->send("hello\r\n");
});
$client->on('receive', function ($client, string $data) {
    echo $data;
    $client->close();
});
$client->on('error', function ($client) {
    echo "Connection failed ({$client->errCode})\n";
});
$client->on('close', function ($client) {
    echo "Connection closed\n";
});
```

### connect

Initiate an asynchronous connection.

```php
public function connect(string $host, int $port = 0, float $timeout = 0.5, int $sock_flag = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$host` | IP address, hostname or Unix socket path | Required |
| `$port` | Port, optional for Unix sockets | `0` |
| `$timeout` | Connection timeout in seconds, including fractions | `0.5` |
| `$sock_flag` | Use the default for TCP. For UDP, `1` restricts reception to the selected peer | `0` |
 |
**Return value** Returns `true` if initiated or `false` on immediate failure. Use the `connect` and `error` callbacks for the TCP connection outcome.

> [!TIP]
> `$timeout` does not limit the reply wait. Use `Swoole\Timer::after()` and clear the timer on reply or close.

**Example**

```php
// Required callbacks have been registered with on()
if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("Cannot initiate connection ({$client->errCode})");
}
Swoole\Event::wait();
```

### send

Send data using the inherited [Swoole\Client::send](/en/client/sync.html#send) method.

```php
public function send(string $data, int $flag = 0): int|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | Nonempty binary-safe string | Required |
| `$flag` | Optional send flags | `0` |
 |
**Return value** Returns the accepted byte count or `false` on failure. Closing immediately may discard queued data.

**Example**

```php
$client->on('connect', function ($client) {
    $request = "ping\r\n";
    if ($client->send($request) !== strlen($request)) {
        $client->close();
    }
});
```

### enableSSL

Start an asynchronous TLS handshake on an established TCP or TCP6 connection. For STARTTLS wait for the server to approve the upgrade first.

```php
public function enableSSL(callable $onSslReady): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$onSslReady` | Receives the current client when the handshake succeeds | Required |
 |
**Return value** Returns `true` if the handshake was initiated or `false` on failure. Send encrypted data in `$onSslReady`.

> [!TIP]
> With `SWOOLE_SSL` the `connect` callback runs after the handshake. Do not call `enableSSL()` again.

**Example**

```php
// Use a plain TCP client. Register the remaining callbacks and connect to example.com on port 443.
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

Check connection status.

```php
public function isConnected(): bool
```

**Return value** Returns `true` when connected, otherwise `false`.

**Example**

```php
$client->on('connect', function ($client) {
    var_dump($client->isConnected()); // bool(true)
});
$client->on('close', function ($client) {
    var_dump($client->isConnected()); // bool(false)
});
```

### sleep

Suspend socket read events while allowing pending writes to proceed.

```php
public function sleep(): bool
```

**Return value** Returns `true` on success or `false` on failure.

**Example**

```php
// Pause reads for 100 ms after each frame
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

Restore reading after [sleep](#sleep). Use a timer or another event to resume, as the next `receive` event may not arrive while reads are paused.

```php
public function wakeup(): bool
```

**Return value** Returns `true` on success or `false` on failure.

**Example**

```php
// Resume the paused client inside a timer callback
if ($client->isConnected() && !$client->wakeup()) {
    $client->close();
}
```

### pause

Alias for [sleep](#sleep). Pause reads.

```php
public function pause(): bool
```

**Return value** Returns `true` on success or `false` on failure.

**Example**

```php
// Pause at the high watermark and resume in bufferEmpty below
$client->on('bufferFull', function ($client) {
    $client->pause();
});
```

### resume

Alias for [wakeup](#wakeup). Resume reads.

```php
public function resume(): bool
```

**Return value** Returns `true` on success or `false` on failure.

**Example**

```php
$client->on('bufferEmpty', function ($client) {
    $client->resume();
});
```

### close

Close an active connection or cancel one in progress.

```php
public function close(bool $force = false): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$force` | Kept for compatibility with the parent signature. Async clients bypass the synchronous pool and ignore this flag | `false` |
 |
**Return value** Returns `true` on success or `false` on failure or when no connection exists.

> [!TIP]
> Closing an established connection triggers `close`. Cancelling a pending one does not. The extension releases the connection after `close` or `error` returns. Neither callback needs to close it again.

**Example**

```php
// With delimiter framing, close after the final reply
$client->on('receive', function ($client, string $data) {
    if ($data === "END\r\n") {
        $client->close();
    }
});
```

## Examples

### TCP echo client

A line-based echo service listens on local port `9501`. Send two lines and close after the second response.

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
    echo "Connection failed ({$client->errCode})\n";
});
$client->on('close', function (Client $client) {
    echo "Connection closed\n";
});

if (!$client->connect('127.0.0.1', 9501, 2.0)) {
    throw new RuntimeException("Cannot initiate connection");
}
Event::wait();
```

### UDP client

Send to local port `9502` and close after two seconds without a response. `$sock_flag = 1` restricts the source of replies.

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$client = new Client(SWOOLE_SOCK_UDP);
$timer = null;
$client->on('connect', function (Client $client) use (&$timer) {
    $timer = Timer::after(2000, function () use ($client) {
        echo "Reply timed out\n";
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
    throw new RuntimeException("Connection failed ({$client->errCode})");
}
Event::wait();
```

### Test callback order and framing

The test listens on a temporary local port in the same process. The server writes two length-prefixed messages together. The client pauses after the first frame and resumes from a timer to read the second. Correct frame contents and event order produce `OK`.

```php
<?php
use Swoole\Async\Client;
use Swoole\Event;
use Swoole\Timer;

$server = stream_socket_server('tcp://127.0.0.1:0');
if (!$server) {
    throw new RuntimeException("Cannot create server");
}
stream_set_blocking($server, false);
$port = (int) explode(':', stream_socket_get_name($server, false))[1];
Event::add($server, function ($server) {
    $peer = stream_socket_accept($server, 0);
    if (!$peer) {
        throw new RuntimeException("Accept failed");
    }
    Event::del($server);
    $frames = pack('N', 3) . 'one' . pack('N', 3) . 'two';
    if (fwrite($peer, $frames) !== strlen($frames)) {
        throw new RuntimeException("Incomplete write");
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
            throw new RuntimeException("Cannot pause reading");
        }
        Timer::after(10, function () use ($client, &$events) {
            $events[] = 'wakeup';
            if (!$client->wakeup()) {
                throw new RuntimeException("Cannot resume reading");
            }
        });
    } else {
        $client->close();
    }
});
$client->on('error', function (Client $client) {
    throw new RuntimeException("Connection failed ({$client->errCode})");
});
$client->on('close', function (Client $client) use (&$events) {
    $events[] = 'close';
});

if (!$client->connect('127.0.0.1', $port, 2.0)) {
    throw new RuntimeException("Cannot initiate connection");
}
Event::wait();
fclose($server);

$expected = ['connect', pack('N', 3) . 'one', 'wakeup', pack('N', 3) . 'two', 'close'];
if ($events !== $expected) {
    throw new RuntimeException("Unexpected frames or callback order");
}
echo "OK\n";
```
