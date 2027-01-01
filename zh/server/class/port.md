# Swoole\Server\Port

如果你已经阅读过[多端口监听](/zh/server/port.html)，会发现 `Swoole\Server\Port` 是 `Swoole` 服务器中实现单机多端口混合协议的核心类。它让你可以为一个异步服务器主服务添加多个额外的监听端口，并为每个端口独立设置协议解析规则和事件回调函数。

你不能直接 `new` 这个对象，而是通过主服务器的 [listen](/zh/server/methods.html#listen) 方法来创建。

## 属性

### host

该端口绑定的地址。

```php
public string $host;
```

### port

监听端口号。

```php
public int $port;
```

### type

监听套接字的类型。

```php
public int $type;
```

### sock

监听套接字的文件描述符。

```php
public int $sock;
```

### ssl

该端口是否启用了 `SSL/TLS`。

```php
public bool $ssl;
```

### setting

该端口的配置。

```php
public ?array $setting;
```

### connections

只遍历当前端口的连接。用法见 [Server::$connections](/zh/server/properties.html#connections)。

```php
public \Swoole\Connection\Iterator $connections;
```

**示例**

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

## 方法

### on

为额外端口绑定专属的回调函数。这样，同一个 [worker](/zh/server/process_thread.html) 进程在处理不同端口的连接时，会执行不同的业务代码。

```php
public function on(string $event_name, callable $callback): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$event_name` | 事件名称 | 必填 |
| `$callback` | 设置事件回调函数 | 必填 |

| 该方法支持设置的事件 | 说明 |
| :--- | :--- |
| [connect](/zh/server/events.html#connect) | 客户端连接建立时触发 |
| [close](/zh/server/events.html#close) | 客户端连接关闭时触发 |
| [disconnect](/zh/server/events.html#disconnect) | WebSocket 连接断开时触发 |
| [receive](/zh/server/events.html#receive) | 接收 TCP 数据流时触发 |
| [packet](/zh/server/events.html#packet) | 接收 UDP 数据包时触发 |
| [message](/zh/server/events.html#message) | 接收 WebSocket 消息时触发 |
| [request](/zh/server/events.html#request) | 接收到 HTTP 请求时触发 |
| [handshake](/zh/server/events.html#handshake) | WebSocket 握手时触发 |
| [beforeHandshakeResponse](/zh/server/events.html#beforehandshakeresponse) | 发送 WebSocket 握手响应前触发 |
| [open](/zh/server/events.html#open) | WebSocket 握手成功后连接开启时触发 |

### set

为主端口和额外端口配置不同的通信协议。例如，主端口处理 `WebSocket`，额外端口处理 `TCP` 流式处理

```php
public function set(array $settings): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$settings` | 设置服务器运行时的配置 | 必填 |

**返回值**：成功返回 `true`，失败返回 `false`。

端口只接收与监听、协议和加密相关的配置。进程数、任务和日志等选项请用 [Server::set()](/zh/server/methods.html#set) 设置。

#### 监听与连接 {#port-network}

| 分类 | 配置项 |
|:---|:---|
| 连接队列与空闲检测 | [`backlog`](/zh/server/setting.html#backlog), [`max_idle_time`](/zh/server/setting.html#max-idle-time), [`heartbeat_idle_time`](/zh/server/setting.html#heartbeat-idle-time) |
| 内核缓冲区 | [`kernel_socket_recv_buffer_size`](/zh/server/setting.html#kernel-socket-recv-buffer-size), [`kernel_socket_send_buffer_size`](/zh/server/setting.html#kernel-socket-send-buffer-size) |
| 发送缓冲区 | [`socket_buffer_size`](/zh/server/setting.html#socket-buffer-size), [`buffer_low_watermark`](/zh/server/setting.html#buffer-low-watermark), [`buffer_high_watermark`](/zh/server/setting.html#buffer-high-watermark) |
| TCP | [`open_tcp_nodelay`](/zh/server/setting.html#open-tcp-nodelay), [`tcp_defer_accept`](/zh/server/setting.html#tcp-defer-accept), [`tcp_fastopen`](/zh/server/setting.html#tcp-fastopen), [`tcp_user_timeout`](/zh/server/setting.html#tcp-user-timeout) |
| TCP 保活 | [`open_tcp_keepalive`](/zh/server/setting.html#open-tcp-keepalive), [`tcp_keepidle`](/zh/server/setting.html#tcp-keepidle), [`tcp_keepinterval`](/zh/server/setting.html#tcp-keepinterval), [`tcp_keepcount`](/zh/server/setting.html#tcp-keepcount) |

#### 协议与分包 {#port-protocol}

| 分类 | 配置项 |
|:---|:---|
| 协议开关 | [`open_http_protocol`](/zh/server/setting.html#open-http-protocol), [`open_http2_protocol`](/zh/server/setting.html#open-http2-protocol), [`open_websocket_protocol`](/zh/server/setting.html#open-websocket-protocol), [`open_mqtt_protocol`](/zh/server/setting.html#open-mqtt-protocol), [`open_redis_protocol`](/zh/server/setting.html#open-redis-protocol) |
| WebSocket 握手与帧 | [`websocket_subprotocol`](/zh/server/setting.html#websocket-subprotocol), [`websocket_compression`](/zh/server/setting.html#websocket-compression), [`websocket_mask`](/zh/server/setting.html#websocket-mask) |
| 控制帧 | [`open_websocket_ping_frame`](/zh/server/setting.html#open-websocket-ping-frame), [`open_websocket_pong_frame`](/zh/server/setting.html#open-websocket-pong-frame), [`open_websocket_close_frame`](/zh/server/setting.html#open-websocket-close-frame) |
| 结束符 | [`open_eof_check`](/zh/server/setting.html#open-eof-check), [`open_eof_split`](/zh/server/setting.html#open-eof-split), [`package_eof`](/zh/server/setting.html#package-eof) |
| 长度字段 | [`open_length_check`](/zh/server/setting.html#open-length-check), [`package_length_type`](/zh/server/setting.html#package-length-type), [`package_length_offset`](/zh/server/setting.html#package-length-offset), [`package_body_offset / package_body_start`](/zh/server/setting.html#package-body-offset-package-body-start) |
| 自定义分包与长度上限 | [`package_length_func`](/zh/server/setting.html#package-length-func), [`package_max_length`](/zh/server/setting.html#package-max-length) |

#### 证书与加密 {#port-tls}

| 分类 | 配置项 |
|:---|:---|
| 证书与私钥 | [`ssl_cert_file / ssl_key_file`](/zh/server/setting.html#ssl-cert-file-ssl-key-file), [`ssl_sni_certs`](/zh/server/setting.html#ssl-sni-certs) |
| 对端验证 | [`ssl_verify_peer`](/zh/server/setting.html#ssl-verify-peer), [`ssl_client_cert_file`](/zh/server/setting.html#ssl-client-cert-file), [`ssl_allow_self_signed`](/zh/server/setting.html#ssl-allow-self-signed), [`ssl_verify_depth`](/zh/server/setting.html#ssl-verify-depth), [`ssl_cafile`](/zh/server/setting.html#ssl-cafile), [`ssl_capath`](/zh/server/setting.html#ssl-capath) |
| 协议与算法 | [`ssl_protocols`](/zh/server/setting.html#ssl-protocols), [`ssl_compress`](/zh/server/setting.html#ssl-compress), [`ssl_prefer_server_ciphers`](/zh/server/setting.html#ssl-prefer-server-ciphers), [`ssl_ciphers`](/zh/server/setting.html#ssl-ciphers), [`ssl_ecdh_curve`](/zh/server/setting.html#ssl-ecdh-curve), [`ssl_dhparam`](/zh/server/setting.html#ssl-dhparam) |

**示例**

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

根据事件名，获取对应的回调函数。

```php
public function getCallback(string $event_name): object|array|string|null
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$event_name` | 事件回调名 | 必填 |

### getSocket

将端口的监听 `socket` 导出为 `sockets` 扩展的 `\Socket` 对象，用于对监听 `socket` 执行原生 `sockets` 操作。

```php
public function getSocket(): \Socket|false
```

**返回值**：成功返回 `\Socket` 对象，失败返回 `false`。

> [!NOTE]
> 需要编译 `Swoole` 时启用 `sockets` 扩展支持（[--enable-sockets](/zh/start/install.html#特殊与调试选项)）。自 `v6.1.2` 起底层通过 `dup()` 复制文件描述符后导出，关闭导出对象不会影响 `Swoole` 自身的监听 `socket`。

## 示例

```php
<?php
use Swoole\Server;

$server = new Server('127.0.0.1', 9501);

// 1. 主端口配置：假设用于处理某种定长包
$server->set([
    'open_length_check' => true,
    'package_length_type' => 'C',
    'package_length_offset' => 100, // 假设第100字节是包长度的值
    'package_max_length' => 1000,  // 发送到9501端口的数据一定不会超过1000字节
]);

// 主端口接收事件
$server->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "9501 端口收到数据\n";
});

// 2. 监听子端口 9502
$port = $server->listen("127.0.0.1", 9502, SWOOLE_SOCK_TCP);

// 【关键】必须重写配置，否则 9502 也会使用上面的 package_length_type=C，package_length_offset=100和package_max_length=1000
$port->set([
    'open_length_check' => true,
    'package_length_type' => 'N',
    'package_length_offset' => 200, // 假设第200字节是包长度的值
    'package_max_length' => 800000, // 发送到9502端口的数据一定不会超过800000字节
]);

// 【关键】必须为子端口单独绑定事件，否则还是触发主端口的receive事件
$port->on('receive', function(Server $server, int $fd, int $reactorId, string $data) {
    echo "9502 端口收到数据，使用不同的解析规则\n";
});

$server->start();
```
