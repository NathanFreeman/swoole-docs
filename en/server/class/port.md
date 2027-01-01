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

| Category | Options |
|:---|:---|
| Backlog and idle time | [`backlog`](/en/server/setting.html#backlog), [`max_idle_time`](/en/server/setting.html#max-idle-time), [`heartbeat_idle_time`](/en/server/setting.html#heartbeat-idle-time) |
| Kernel buffers | [`kernel_socket_recv_buffer_size`](/en/server/setting.html#kernel-socket-recv-buffer-size), [`kernel_socket_send_buffer_size`](/en/server/setting.html#kernel-socket-send-buffer-size) |
| Send buffer | [`socket_buffer_size`](/en/server/setting.html#socket-buffer-size), [`buffer_low_watermark`](/en/server/setting.html#buffer-low-watermark), [`buffer_high_watermark`](/en/server/setting.html#buffer-high-watermark) |
| TCP | [`open_tcp_nodelay`](/en/server/setting.html#open-tcp-nodelay), [`tcp_defer_accept`](/en/server/setting.html#tcp-defer-accept), [`tcp_fastopen`](/en/server/setting.html#tcp-fastopen), [`tcp_user_timeout`](/en/server/setting.html#tcp-user-timeout) |
| TCP keepalive | [`open_tcp_keepalive`](/en/server/setting.html#open-tcp-keepalive), [`tcp_keepidle`](/en/server/setting.html#tcp-keepidle), [`tcp_keepinterval`](/en/server/setting.html#tcp-keepinterval), [`tcp_keepcount`](/en/server/setting.html#tcp-keepcount) |

#### Protocols and framing {#port-protocol}

| Category | Options |
|:---|:---|
| Protocols | [`open_http_protocol`](/en/server/setting.html#open-http-protocol), [`open_http2_protocol`](/en/server/setting.html#open-http2-protocol), [`open_websocket_protocol`](/en/server/setting.html#open-websocket-protocol), [`open_mqtt_protocol`](/en/server/setting.html#open-mqtt-protocol), [`open_redis_protocol`](/en/server/setting.html#open-redis-protocol) |
| WebSocket handshake and frames | [`websocket_subprotocol`](/en/server/setting.html#websocket-subprotocol), [`websocket_compression`](/en/server/setting.html#websocket-compression), [`websocket_mask`](/en/server/setting.html#websocket-mask) |
| Control frames | [`open_websocket_ping_frame`](/en/server/setting.html#open-websocket-ping-frame), [`open_websocket_pong_frame`](/en/server/setting.html#open-websocket-pong-frame), [`open_websocket_close_frame`](/en/server/setting.html#open-websocket-close-frame) |
| Delimiters | [`open_eof_check`](/en/server/setting.html#open-eof-check), [`open_eof_split`](/en/server/setting.html#open-eof-split), [`package_eof`](/en/server/setting.html#package-eof) |
| Length field | [`open_length_check`](/en/server/setting.html#open-length-check), [`package_length_type`](/en/server/setting.html#package-length-type), [`package_length_offset`](/en/server/setting.html#package-length-offset), [`package_body_offset / package_body_start`](/en/server/setting.html#package-body-offset-package-body-start) |
| Custom framing and limits | [`package_length_func`](/en/server/setting.html#package-length-func), [`package_max_length`](/en/server/setting.html#package-max-length) |

#### Certificates and encryption {#port-tls}

| Category | Options |
|:---|:---|
| Certificate and key | [`ssl_cert_file / ssl_key_file`](/en/server/setting.html#ssl-cert-file-ssl-key-file), [`ssl_sni_certs`](/en/server/setting.html#ssl-sni-certs) |
| Peer verification | [`ssl_verify_peer`](/en/server/setting.html#ssl-verify-peer), [`ssl_client_cert_file`](/en/server/setting.html#ssl-client-cert-file), [`ssl_allow_self_signed`](/en/server/setting.html#ssl-allow-self-signed), [`ssl_verify_depth`](/en/server/setting.html#ssl-verify-depth), [`ssl_cafile`](/en/server/setting.html#ssl-cafile), [`ssl_capath`](/en/server/setting.html#ssl-capath) |
| Protocols and algorithms | [`ssl_protocols`](/en/server/setting.html#ssl-protocols), [`ssl_compress`](/en/server/setting.html#ssl-compress), [`ssl_prefer_server_ciphers`](/en/server/setting.html#ssl-prefer-server-ciphers), [`ssl_ciphers`](/en/server/setting.html#ssl-ciphers), [`ssl_ecdh_curve`](/en/server/setting.html#ssl-ecdh-curve), [`ssl_dhparam`](/en/server/setting.html#ssl-dhparam) |

**Example**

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
