# Swoole\Server\Port

If you have already read [Multi-Port Listening](/en/server/port.html), you will find that `Swoole\Server\Port` is the core class that implements mixed protocols on multiple ports of a single machine in a `Swoole` server. It lets you add multiple extra listening ports to an async server's main service, and independently configure protocol parsing rules and event callbacks for each port.

You cannot `new` this object directly; instead, it is created through the main server's [listen](/en/server/methods.html#listen) method.

## Properties

### host

Address bound to this listener.

```php
public string $host;
```

### port

Listening port number.

```php
public int $port;
```

### type

Type of the listening socket.

```php
public int $type;
```

### sock

File descriptor of the listening socket.

```php
public int $sock;
```

### ssl

Whether this port uses `SSL/TLS`.

```php
public bool $ssl;
```

### setting

Options for this listener.

```php
public ?array $setting;
```

### connections

Iterates over connections on this port only. See [Server::$connections](/en/server/properties.html#connections).

```php
public \Swoole\Connection\Iterator $connections;
```

**Example**

```php
<?php
$server = new Swoole\Server('127.0.0.1', 9501);
$port = $server->listen('127.0.0.1', 9502, SWOOLE_SOCK_TCP);
if ($port === false) {
    exit(1);
}
$server->on('receive', function ($server, $fd, $reactorId, $data) use ($port) {
    var_dump($port->host, $port->port, $port->sock, count($port->connections));
    $server->send($fd, $data);
});
$server->start();
```

## Methods

### on

Binds dedicated callbacks for an extra port. This way, the same [worker](/en/server/process_thread.html) process executes different business code when handling connections on different ports.

```php
public function on(string $event_name, callable $callback): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$event_name` | Event name | Required |
| `$callback` | Sets the event callback | Required |

| Events supported by this method | Description |
| :--- | :--- |
| [connect](/en/server/events.html#connect) | Triggered when a client connection is established |
| [close](/en/server/events.html#close) | Triggered when a client connection is closed |
| [disconnect](/en/server/events.html#disconnect) | Triggered when a WebSocket connection is disconnected |
| [receive](/en/server/events.html#receive) | Triggered when a TCP data stream is received |
| [packet](/en/server/events.html#packet) | Triggered when a UDP packet is received |
| [message](/en/server/events.html#message) | Triggered when a WebSocket message is received |
| [request](/en/server/events.html#request) | Triggered when an HTTP request is received |
| [handshake](/en/server/events.html#handshake) | Triggered during the WebSocket handshake |
| [beforeHandshakeResponse](/en/server/events.html#beforehandshakeresponse) | Triggered before sending the WebSocket handshake response |
| [open](/en/server/events.html#open) | Triggered when the connection opens after a successful WebSocket handshake |

### set

Configures different communication protocols for the main port and extra ports. For example, the main port handles `WebSocket` while an extra port handles `TCP` stream processing.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Sets the server's runtime configuration | Required |

**Return value** Returns `true` on success or `false` on failure.

Use port settings for the listener, protocols and encryption. Configure workers, tasks and logging through [Server::set()](/en/server/methods.html#set).

#### Listening and connections {#port-network}

<!-- @include: @/includes/en/settings.md#network-backlog -->

**Example**

```php
<?php
$port->set([
    'backlog' => 1024,
    'open_tcp_nodelay' => true,
]);
```

#### Send buffer watermarks {#set-buffers}

The effective thresholds must satisfy `0 <= buffer_low_watermark < buffer_high_watermark <= socket_buffer_size`.

<!-- @include: @/includes/en/settings.md#buffers-buffer-high-watermark -->

**Example**

```php
<?php
$port->set([
    'buffer_high_watermark' => 524288,
    'buffer_low_watermark' => 131072,
]);
```

#### Application protocols {#set-protocol}

<!-- @include: @/includes/en/settings.md#protocol-open-http-protocol -->

**Example**

```php
<?php
$port->set([
    'open_http_protocol' => true,
]);
```

#### Protocols and packet framing {#port-protocol}

Choose one framing method to match the protocol, using a delimiter, a length field or a built-in parser.

<!-- @include: @/includes/en/settings.md#packet-methods -->

**Example**

```php
<?php
$port->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
]);
```

#### WebSocket {#set-ws}

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`websocket_subprotocol`](/en/server/setting.html#websocket-subprotocol) | `string` | Subprotocol negotiated during the handshake | Unset |
<!-- @include: @/includes/en/settings.md#ws-control-frames -->

**Example**

```php
<?php
$port->set([
    'open_websocket_close_frame' => true,
]);
```

#### TLS settings {#port-tls}

Enable `SWOOLE_SSL` on the listening port.

<!-- @include: @/includes/en/settings.md#tls-methods -->

**Example**

```php
<?php
$port->set([
    'ssl_cert_file' => __DIR__ . '/server.crt',
    'ssl_key_file' => __DIR__ . '/server.key',
]);
```

#### Usage examples {#set-examples}

```php
<?php
$server = new Swoole\Server('127.0.0.1', 9501);
$port = $server->listen('127.0.0.1', 9502, SWOOLE_SOCK_TCP);
if ($port === false) {
    exit(1);
}
$port->set([
    'open_eof_split' => true,
    'package_eof' => "\r\n",
    'package_max_length' => 8192,
]);
$server->on('receive', function ($server, $fd, $reactorId, $data) {
    $server->send($fd, $data);
});
$server->start();
```

### getCallback

Gets the callback for a given event name.

```php
public function getCallback(string $event_name): object|array|string|null
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$event_name` | Event callback name | Required |

### getSocket

Exports the port's listening `socket` as a `\Socket` object of the `sockets` extension, for performing native `sockets` operations on the listening socket.

```php
public function getSocket(): \Socket|false
```

**Return value**: Returns a `\Socket` object on success, `false` on failure.

> [!NOTE]
> Requires `sockets` extension support to be enabled when compiling `Swoole` ([--enable-sockets](/en/start/install.html#special-and-debug-options)). Since `v6.1.2`, the file descriptor is duplicated with `dup()` before export, so closing the exported object does not affect `Swoole`'s own listening socket.

## Examples

```php
<?php
use Swoole\Server;

$server = new Server('127.0.0.1', 9501);

// 1. Main port configuration: assume it handles some fixed-length packets
$server->set([
    'open_length_check' => true,
    'package_length_type' => 'C',
    'package_length_offset' => 100, // Assume byte 100 holds the packet length value
    'package_max_length' => 1000,  // Data sent to port 9501 will never exceed 1000 bytes
]);

// Main port receive event
$server->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "Port 9501 received data\n";
});

// 2. Listen on sub-port 9502
$port = $server->listen("127.0.0.1", 9502, SWOOLE_SOCK_TCP);

// [Key] The configuration must be overridden; otherwise 9502 would also use package_length_type=C, package_length_offset=100 and package_max_length=1000 above
$port->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 200, // Assume byte 200 holds the packet length value
    'package_max_length' => 800000, // Data sent to port 9502 will never exceed 800000 bytes
]);

// [Key] Events must be bound separately for the sub-port; otherwise the main port's receive event would still be triggered
$port->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "Port 9502 received data, using different parsing rules\n";
});

$server->start();
```
