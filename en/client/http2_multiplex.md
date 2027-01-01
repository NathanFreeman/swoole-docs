# Multiplexed HTTP/2 client

`Swoole\Coroutine\Http2\MultiplexClient` extends the [HTTP2 client](/en/client/http2.html). Multiple coroutines can share an instance. It connects on demand and uses a single reader coroutine to route responses to callers by stream ID. Enable HTTP/2 and the bundled library.

## Methods

### request

```php
public function request(Swoole\Http2\Request $request, float $timeout = -1): Swoole\Http2\Response|false
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$request` | Use a separate request object for each concurrent call | Required |
| `$timeout` | Response wait in seconds. Nonpositive values use the client `timeout` or wait indefinitely if unset | `-1` |

**Return value** Returns a response object or `false` on connection or send failure, timeout, cancellation or disconnect. Read the shared `errCode` and `errMsg` immediately after failure.

> [!WARNING]
> Calling `send()`, `recv()`, `read()`, `write()` or `goaway()` throws an exception. Use the parent class for manual stream handling.

### set

Inherits [HTTP/2 Client::set()](/en/client/http2.html#set). When `request()` receives no positive timeout, it uses `timeout`.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Client settings | Required |

Set the third constructor argument to `true` for HTTPS. The client handles HTTP message boundaries without custom TCP framing.

#### Connections and timeouts {#set-connection}

Individual timeouts override `timeout`. Omitted values inherit global socket settings. The table shows their initial values.

<!-- @include: @/includes/en/settings.md#connection-tcp-udp -->

**Example**

```php
<?php
$client->set([
    'connect_timeout' => 2.0,
    'read_timeout' => 5.0,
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

`ssl_client_cert_file` is for server-side verification. To present a client certificate, set `ssl_cert_file` and `ssl_key_file`.

<!-- @include: @/includes/en/settings.md#tls-http -->

**Example**

```php
<?php
$client->set([
    'ssl_verify_peer' => true,
    'ssl_host_name' => 'example.com',
    'ssl_verify_host' => true,
]);
```

#### Response buffer {#set-h2}

Sizes are in bytes.

<!-- @include: @/includes/en/settings.md#h2-http2-max-buffered-response-bytes -->

**Example**

```php
<?php
$client->set([
    'http2_max_buffered_response_bytes' => 16777216,
]);
```

#### Idle connection checks {#idle-options}

If `request()` has no positive timeout and `timeout` is unset, the response wait is unbounded.

After the heartbeat coroutine starts, changes take effect on reconnection.

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `heartbeat_check_interval` | `float` | Seconds between idle checks. Nonpositive values use the default | `3` |
| `heartbeat_idle_time` | `float` | Idle time with no pending requests. Nonpositive values disable automatic closure | `10` |

**Example**

```php
<?php
$client->set([
    'heartbeat_check_interval' => 5,
    'heartbeat_idle_time' => 30,
]);
```

#### Global HTTP/2 settings {#http2-global}

Options such as `http2_max_concurrent_streams` are global. Call `Swoole\Coroutine::set()` before creating the client.

<!-- @include: @/includes/en/settings.md#http2-coroutine-api -->

**Example**

```php
<?php
Swoole\Coroutine::set(['http2_max_concurrent_streams' => 64]);
```

#### Usage examples {#set-examples}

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

Call `close()` after all requests finish to release the connection and end the reader and checker coroutines. Closing early fails pending requests.

## Example

This example expects a cleartext HTTP/2 server on local port `9501`.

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
