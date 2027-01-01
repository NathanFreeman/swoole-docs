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

#### Idle connections {#idle-options}

| Setting | Purpose | Default |
|:---|:---|:---|
| `heartbeat_check_interval` | Seconds between idle checks. Nonpositive values use the default | `3` |
| `heartbeat_idle_time` | Idle time with no pending requests. Nonpositive values disable automatic closure | `10` seconds |

Changes to these options after the checker starts take effect on the next connection.

**Example**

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
