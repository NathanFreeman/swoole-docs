# HTTP Coroutine Client

- `Swoole\Coroutine\Http\Client` is the coroutine version of the `HTTP/HTTPS` client provided by `Swoole`, used to make `HTTP` and `WebSocket` requests in a coroutine environment
- Only `gzip` message compression is supported (requires the `zlib` library).

## Properties

### socket

The [`Swoole\Coroutine\Socket`](/en/client/socket.html) object corresponding to the current connection `fd`, allowing lower-level operations.

```php
public Swoole\Coroutine\Socket $socket;
```

### errCode

The error code of the most recent operation.

```php
public int $errCode = 0;
```

### errMsg

The error message of the most recent operation.

```php
public string $errMsg = '';
```

### connected

Whether the client is currently connected to the server.

```php
public bool $connected = false;
```

### host

The server address.

```php
public string $host;
```

### port

The server port.

```php
public int $port;
```

### ssl

Whether an `ssl` connection is enabled.

```php
public bool $ssl;
```

### setting

The connection settings of the current client.

```php
public array $setting;
```

### requestMethod

The request method of the current `HTTP` client.

```php
public string $requestMethod;
```

### requestHeaders

The request headers of the current `HTTP` client.

```php
public array $requestHeaders;
```

### requestBody

The request body of the current `HTTP` client.

```php
public string $requestBody;
```

### uploadFiles

The files to upload for the current `HTTP` client.

```php
public array $uploadFiles;
```

### downloadFile

The local save path of the file downloaded from the server.

```php
public string $downloadFile;
```

### downloadOffset

The offset of the file downloaded from the server.

```php
public int $downloadOffset;
```

### statusCode

The status code of the current request.

```php
public int $statusCode;
```

If a request fails, `statusCode` can be negative. Check `errCode` and `errMsg` for details.

| Constant | Value | Meaning |
|:---|:---|:---|
| `SWOOLE_HTTP_CLIENT_ESTATUS_CONNECT_FAILED` | `-1` | Connection failed |
| `SWOOLE_HTTP_CLIENT_ESTATUS_REQUEST_TIMEOUT` | `-2` | Request timed out |
| `SWOOLE_HTTP_CLIENT_ESTATUS_SERVER_RESET` | `-3` | Server reset the connection |
| `SWOOLE_HTTP_CLIENT_ESTATUS_SEND_FAILED` | `-4` | Failed to send the request |

**Example**

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Http\Client('127.0.0.1', 9501);
    $client->set(['timeout' => 1.0]);
    $client->get('/');
    if ($client->statusCode === SWOOLE_HTTP_CLIENT_ESTATUS_REQUEST_TIMEOUT) {
        echo "timeout\n";
    } elseif ($client->statusCode < 0) {
        var_dump($client->errCode, $client->errMsg);
    } else {
        var_dump($client->statusCode);
    }
    $client->close();
});
```

### headers

> [!TIP]
> Since `v6.3.0`, response header keys are lowercase. For example, use `$client->headers['content-type']`.

The response headers from the `HTTP` server.

```php
public array $headers;
```

### set_cookie_headers

The raw response `cookie` headers from the `HTTP` server.

```php
public array $set_cookie_headers;
```

**Example**

```php
["set_cookie_headers"]=>
  array(4) {
    [0]=>
    string(129) "BAIDUID=CE62AAD88DC35A8ED32959FE69170AD6:FG=1; expires=Thu, 31-Dec-37 23:55:55 GMT; max-age=2147483647; path=/; domain=.baidu.com"
    [1]=>
    string(125) "BIDUPSID=CE62AAD88DC35A8ED32959FE69170AD6; expires=Thu, 31-Dec-37 23:55:55 GMT; max-age=2147483647; path=/; domain=.baidu.com"
    [2]=>
    string(99) "PSTM=1779953245; expires=Thu, 31-Dec-37 23:55:55 GMT; max-age=2147483647; path=/; domain=.baidu.com"
    [3]=>
    string(150) "BAIDUID=CE62AAD88DC35A8EC30AC4C975C8B357:FG=1; max-age=31536000; expires=Fri, 28-May-27 07:27:25 GMT; domain=.baidu.com; path=/; version=1; comment=bd"
```

### cookies

The response `cookie` values from the `HTTP` server.

```php
public array $cookies;
```

**Example**

```php
["cookies"]=>
  array(3) {
    ["BAIDUID"]=>
    string(37) "CE62AAD88DC35A8EC30AC4C975C8B357:FG=1"
    ["BIDUPSID"]=>
    string(32) "CE62AAD88DC35A8ED32959FE69170AD6"
    ["PSTM"]=>
    string(10) "1779953245"
  }
```

> [!TIP]
> The difference from `set_cookie_headers` is that `set_cookie_headers` does not convert the `cookie` into a key-value array.

### body

The body content of the `HTTP` response.

```php
public string $body = '';
```

## Methods

### __construct

Constructor. Creates an `HTTP`/`WebSocket` client.

```php
public function __construct(string $host, int $port = 0, bool $ssl = false)
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$host` | Target server host address [can be an IP or a domain name; domain resolution is performed automatically by the underlying layer. For a local UNIXSocket, use a format like `unix://tmp/your_file.sock`. For a domain name, do not include the `http://` or `https://` scheme prefix] | Required |
| `$port` | Target server port | `0` |
| `$ssl` | Whether to enable `SSL/TLS` tunnel encryption. If the target server uses https, the `$ssl` parameter must be set to `true` | `false` |

### set

Sets the runtime configuration of the `HTTP`/`WebSocket` client.

```php
public function set(array $settings): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Runtime configuration of the `HTTP`/`WebSocket` client | Required |

**Return value**: Returns `true` on success, `false` on failure.

Set the third constructor argument to `true` for HTTPS. The client handles HTTP message boundaries without custom TCP framing.

#### Connections and timeouts {#http-connection}

`connect_timeout` controls connection establishment. HTTP response reads use a nonzero `recv($timeout)` argument, then `timeout`, then the global read timeout. `read_timeout` sets the underlying socket read timeout.

<!-- @include: @/includes/en/settings.md#connection-http-client -->

**Example**

```php
<?php
$client->set([
    'connect_timeout' => 2.0,
    'timeout' => 5.0,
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

#### Requests and responses {#http-options}

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `keep_alive` | `bool` | Allow multiple requests to reuse a connection. | `true` |
| `max_retries` | `int` | Maximum retries, default `0`. Ensure the request can be repeated safely when retrying responses such as `502` or `503`. | `0` |
| `defer` | `bool` | Defer receiving the response and call `recv()` after sending the request. | `false` |
| `http_compression` | `bool` | Automatically advertise supported response encodings when no `Accept-Encoding` header was supplied. | `true` |
| `body_decompression` | `bool` | Automatically decompress incoming response bodies. | `true` |
| `write_func` | `callable` | Receive response body chunks. The callback receives the client and the current string chunk. Return `false` explicitly to stop receiving. | Unset |
| `collect_stats` | `bool` | Collect request statistics in `$client->stats`. | `false` |

**Example**

```php
<?php
$client->set([
    'keep_alive' => true,
    'collect_stats' => true,
]);
```

#### WebSocket {#ws-options}

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `package_max_length` | `int` | Receive limit in bytes for WebSocket frames. Does not limit regular HTTP response bodies | `2097152` |
| `websocket_mask` | `bool` | Mask outgoing frames. Defaults to `true` on clients. | `true` |
| `websocket_compression` | `bool` | Negotiate WebSocket compression. Requires zlib. | `false` |
| `websocket_subprotocol` | `string` | The shared parser accepts this key. Send `Sec-WebSocket-Protocol` explicitly with `setHeaders()` for the client handshake. | Unset |
| `open_websocket_ping_frame` | `bool` | Deliver Ping frames to `recv()` so the application can reply with Pong. | `false` |
| `open_websocket_pong_frame` | `bool` | Deliver Pong frames to `recv()`. | `false` |
| `open_websocket_close_frame` | `bool` | Deliver Close frames to `recv()` so the application can inspect the close code and reason. | `false` |

**Example**

```php
<?php
$client->set([
    'open_websocket_close_frame' => true,
    'package_max_length' => 4 * 1024 * 1024,
]);
```

#### Usage examples {#set-examples}

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Http\Client('127.0.0.1', 9501);
    $client->set([
        'timeout' => 3.0,
        'http_compression' => true,
        'body_decompression' => true,
        'write_func' => static function ($client, string $chunk) {
            echo $chunk;
        },
    ]);
    $client->get('/');
    $client->close();
});
```

```php
<?php
Swoole\Coroutine\run(function () {
    $client = new Swoole\Coroutine\Http\Client('127.0.0.1', 9501);
    $client->set(['open_websocket_close_frame' => true]);
    $client->setHeaders(['Sec-WebSocket-Protocol' => 'chat']);
    if ($client->upgrade('/chat')) {
        var_dump($client->recv(3.0));
    }
    $client->close();
});
```

### setDefer

Enables defer mode.

```php
public function setDefer(bool $defer = true): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$defer` | Whether to enable defer mode. Other values: `false` | `true` |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    // Create multiple clients for concurrent requests
    $clients = [];
    for ($i = 0; $i < 5; $i++) {
        $cli = new Client('127.0.0.1', 80);
        $cli->setHeaders([
            'Host' => 'localhost',
            'User-Agent' => 'Chrome/49.0.2587.3',
        ]);
        $cli->set(['timeout' => 2]);
        
        // Enable defer mode (send only, do not receive yet)
        $cli->setDefer(true);
        $cli->get('/api/user/' . $i);
        
        $clients[] = $cli;
    }
    
    // Receive responses in batch
    $results = [];
    foreach ($clients as $cli) {
        $cli->recv();      // Wait for and receive the response
        $results[] = $cli->body;
        $cli->close();
    }
});
```

> [!WARNING]
> `setDefer` splits `sending the request` and `receiving the response` into two steps; the response must be retrieved via [recv](/en/client/http_websocket.html#recv)

### getDefer

Checks whether defer mode is enabled for the current request.

```php
public function getDefer(): bool
```

**Return value**: `true` means defer mode is enabled, `false` means defer mode is disabled.

### setMethod

Sets the request method of the `HTTP` client. Only valid for the current request; the method setting is cleared immediately after the request is sent.

```php
public function setMethod(string $method): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$method` | Sets the request method | Required |

**Return value**: Returns `true` on success, `false` on failure.

### setHeaders

Sets the request headers of the `HTTP` client.

```php
public function setHeaders(array $headers): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$headers` | Sets the request headers [must be a key-value array; the underlying layer automatically maps it to the standard `HTTP` header format `$key`: `$value`] | Required |

**Return value**: Returns `true` on success, `false` on failure.

### setBasicAuth

Sets `HTTP` Basic Authentication.

```php
public function setBasicAuth(string $username, string $password): void
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$username` | Username for `HTTP Basic Auth` | Required |
| `$password` | Password for `HTTP Basic Auth` | Required |

**Return value**: No return value.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Set request headers
    $client->setHeaders([
        'Host' => 'localhost',
        'User-Agent' => 'Chrome/49.0.2587.3',
        'Accept' => 'text/html,application/xhtml+xml,application/xml',
    ]);
    
    // Set the timeout
    $client->set(['timeout' => 2]);
    
    // Set Basic Auth
    $client->setBasicAuth('user', 'pass');
    
    // Send the request
    $client->get('/user');
    
    echo $client->body;
    $client->close();
});
```

### setCookies

Sets the request `Cookie` of the `HTTP` client.

```php
public function setCookies(array $cookies): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$cookies` | Sets the `COOKIE` [must be a key-value array] | Required |

**Return value**: Returns `true` on success, `false` on failure.

**Notes**

- The `cookie` values that are set persist for the lifetime of the client object.
- Calling `setCookies` repeatedly overwrites the current `cookie` state, discarding both the `cookie` values previously issued by the server and any previously set manually.
- `cookie` values are `urlencode`-encoded. To keep the original values, set a request header named `Cookie` yourself via `setHeaders`.

### setData

Sets the `HTTP` request body `(body)` data.

```php
public function setData($data, ?int $length = null): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | Array, string or readable stream. A stream cannot be combined with `addFile()` or `addData()`. | Required |
| `$length` | Nonnegative body size in bytes. Specify only for streams. | `null` |

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    $client->setHeaders([
        'Host' => 'localhost',
        'User-Agent' => 'Chrome/49.0.2587.3',
        'Accept' => 'text/html,application/xhtml+xml,application/xml',
    ]);
    
    $client->set(['timeout' => 1]);
    
    // Set the data using an array
    $client->setData(['msg' => 'Hello', 'from' => 'Swoole']);
    
    // Execute the request (must be used together with setMethod)
    $client->setMethod('POST');
    $status = $client->execute('/index');
    
    echo $status . "\n";
    var_dump($client->body);
    
    $client->close();
});
```

**Notes**

- When `$data` is set but `$method` is not, the underlying layer automatically sets the request method to `POST`.
- If `$data` is an array and `Content-Type` is `application/x-www-form-urlencoded`, the underlying layer automatically applies `http_build_query` encoding.
- If `multipart/form-data` format is enabled via `addFile` or `addData`:
    - When `$data` is a string, it is ignored (because a string is not compatible with the `multipart/form-data` format);
    - When `$data` is an array, the underlying layer appends each field of the array to the request in `multipart/form-data` format.

### addFile

Used in the `HTTP` client to upload files, supporting file uploads in `multipart/form-data` format.

```php
public function addFile(string $path, string $name, ?string $type = null, ?string $filename = null, int $offset = 0, int $length = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | Path of the local file to upload | Required |
| `$name` | Form field name [required; corresponds to `$_FILES['name']` on the server side] | Required |
| `$type` | `MIME` type of the file [optional; the underlying layer infers it automatically from the file extension] (referred to as `$mimeType` in the original text) | `null` |
| `$filename` | File name [optional] | `basename($path)` |
| `$offset` | Offset of the file to upload [optional; allows transferring data starting from the middle of the file. This feature can be used to support resumable uploads.] | `0` |
| `$length` | Size of the data to send [optional] | Defaults to the size of the entire file |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Set request headers (Content-Type automatically becomes multipart/form-data)
    $client->setHeaders([
        'Host' => 'localhost',
    ]);
    
    // Add files to upload
    $client->addFile('/home/test/1.jpg', 'img1');           // Form field name is img1
    $client->addFile('/home/test/2.jpg', 'img2');           // Multiple files can be uploaded
    
    // Send the POST request
    $client->post('/upload.php', []);
    // Or use execute
    // $client->setMethod('POST');
    // $client->execute('/upload.php');
    
    echo $client->body;
    $client->close();
});
```

### addData

A method in the `HTTP` client for uploading in-memory data. Similar to `addFile`, but it allows uploading `string content` as a `virtual file` (supports `multipart/form-data` format)

```php
public function addData(string $data, string $name, ?string $type = null, ?string $filename = null): bool
```

> [!NOTE]
> In `v6.3.2` reflection calls the first parameter `$path`. Pass the file contents. The development branch names it `$data`.

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | WebSocket message payload | Required |
| `$name` | Form field name [required; corresponds to `$_FILES['name']` on the server side] | Required |
| `$type` | `MIME` type of the file [optional; defaults to `application/octet-stream`] (referred to as `$mimeType` in the original text) | `null` |
| `$filename` | File name [optional; defaults to `$name`] | `null` |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Prepare the in-memory data to upload (e.g. a dynamically generated image, a JSON string, etc.)
    $imageData = base64_decode('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==');
    
    // Upload the in-memory data as a file
    $client->addData($imageData, 'image_file', 'image/png', 'test.png');
    
    // Send the POST request
    $client->post('/upload.php', []);
    
    echo $client->body;
    $client->close();
});
```

### execute

The core method for executing an `HTTP` request.

```php
public function execute(string $path): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | Request path | Required |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Set request headers
    $client->setHeaders([
        'Host' => 'localhost',
        'User-Agent' => 'Chrome/49.0.2587.3',
    ]);
    
    // Set the timeout
    $client->set(['timeout' => 5]);
    
    // Execute a GET request
    $client->setMethod('GET');
    $client->execute('/api/users');
    
    // Check the result
    if ($client->statusCode == 200) {
        echo $client->body;
    } else {
        echo "Error: " . $client->statusCode;
    }
    
    $client->close();
});
```

### getsockname

Gets the local `Socket` address information of the client.

```php
public function getsockname(): array|false
```

**Return value**: Returns an array containing the client information on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('www.baidu.com', 80);
    
    // Send the request
    $client->get('/');
    
    // Get the local Socket address information
    $localAddr = $client->getsockname();
    
    if ($localAddr) {
        echo "Local IP: " . $localAddr['address'] . "\n";
        echo "Local port: " . $localAddr['port'] . "\n";
    }
    
    $client->close();
});
```

| key     | Meaning      |
|---------|---------|
| address | Client address   |
| port    | Client listening port |

### getpeername

A method for getting the remote server `Socket` address information.

```php
public function getpeername(): array|false
```

**Return value**: Returns an array containing the server information on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('www.baidu.com', 80);
    
    // Send the request
    $client->get('/');
    
    // Get the remote Socket address information
    $remoteAddr = $client->getpeername();
    
    if ($remoteAddr) {
        echo "Remote IP: " . $remoteAddr['address'] . "\n";
        echo "Remote port: " . $remoteAddr['port'] . "\n";
    }
    
    $client->close();
});
```

| key     | Meaning      |
|---------|---------|
| address | Server address   |
| port    | Server listening port |

### get

Makes a `GET` request with the `HTTP` client.

```php
public function get(string $path): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | Request path | Required |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    
    // Set common request headers
    $client->setHeaders([
        'User-Agent' => 'Swoole Client',
    ]);
    
    // Send a GET request
    $success = $client->get('/get?a=1&b=2');
    
    if ($success) {
        echo "HTTP Status: " . $client->statusCode . "\n";
        echo "Response Body: " . $client->body . "\n";
    } else {
        echo "Request failed. Error code: " . $client->errCode . "\n";
    }
    
    $client->close();
}); 
```

### post

Makes a `POST` request with the `HTTP` client.

```php
public function post(string $path, mixed $data): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | Request path | Required |
| `$data` | Data to submit | Required |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    
    // Set common request headers
    $client->setHeaders([
        'Content-Type' => 'application/json',
        'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:151.0) Gecko/20100101 Firefox/151.0',
    ]);
    
    $data = ['name' => 'John', 'age' => 25];
    $success = $client->post('/post', json_encode($data));
    
    if ($success) {
        echo "HTTP Status: " . $client->statusCode . "\n";
        echo "Response Body: " . $client->body . "\n";
    } else {
        echo "Request failed. Error code: " . $client->errCode . "\n";
    }
    
    $client->close();
});
```

> [!TIP]
> If `$data` is an array, the underlying layer automatically sets `Content-Type` to `application/x-www-form-urlencoded`.

### download

Downloads a file from a remote server.

```php
public function download(string $path, string $filename, int $offset = 0): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | The requested `URL` path | Required |
| `$filename` | Specifies the file path to write the downloaded content to [automatically written to the `downloadFile` property] | Required |
| `$offset` | Specifies the offset for writing to the file [this option can be used to support resumable downloads, in combination with the `HTTP` header `Range:bytes=$offset`] | `0` |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Set common request headers
    $client->setHeaders([
        'User-Agent' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:151.0) Gecko/20100101 Firefox/151.0',
    ]);
    
    $client->download('/images/swoole.svg', '/home/swoole.svg');
    $client->close();
});
```

> [!IMPORTANT]
> When `$offset` is `0` and the file already exists, the underlying layer automatically truncates the file.

### getBody

Gets the body content of the `HTTP` response.

```php
public function getBody(): false|string
```

**Return value**: Returns the `response body content` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    
    // Set common request headers
    $client->setHeaders([
        'User-Agent' => 'Swoole Client',
    ]);
    
    // Send a GET request
    $success = $client->get('/get?a=1&b=2');
    
    if ($success) {
        echo "HTTP Status: " . $client->statusCode . "\n";
        echo "Response Body: " . $client->getBody() . "\n";
    } else {
        echo "Request failed. Error code: " . $client->errCode . "\n";
    }
    
    $client->close();
}); 
```

### getHeaders

Returns the header information of the `HTTP` response.

```php
public function getHeaders(): null|array|false
```

**Return value**: Returns an array containing the `HTTP` response header information on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    
    // Send a GET request
    $client->get('/get');
    
    // Get the response headers
    $headers = $client->getHeaders();
    
    if ($headers) {
        echo "=== Response Headers ===\n";
        foreach ($headers as $key => $value) {
            echo "$key: $value\n";
        }
    } else {
        echo "Failed to get response headers\n";
    }
    
    $client->close();
});
```

### getCookies

Gets the `Cookie` information returned by the server.

```php
public function getCookies(): null|array|false
```

**Return value**: Returns an array containing the `Cookie` key-value pairs returned by the server on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('example.com', 80);
    
    // Send the request
    $client->get('/login');
    
    // Get the cookies returned by the server
    $cookies = $client->getCookies();
    
    if ($cookies) {
        echo "=== Cookies returned by the server ===\n";
        foreach ($cookies as $name => $value) {
            echo "$name = $value\n";
        }
    } else {
        echo "No cookies received\n";
    }
    
    $client->close();
});
```

### getStatusCode

Gets the `HTTP` status code of the server response.

```php
public function getStatusCode(): false|int
```

**Return value**: Returns the `HTTP` status code of the response on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    
    $client->get('/get');
    
    // Get the status code
    $statusCode = $client->getStatusCode();
    
    if ($statusCode === 200) {
        echo "Request succeeded\n";
        echo "Response body: " . $client->body . "\n";
    } else {
        echo "Request failed, status code: $statusCode\n";
    }
    
    $client->close();
});
```

### getHeaderOut

Gets the raw request headers (`Raw Request Headers`) actually sent to the `server`.

```php
public function getHeaderOut(): false|string
```

**Return value**: Returns the raw request headers on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('httpbin.org', 80);
    $client->setHeaders([
        'Host' => 'localhost',
        'User-Agent' => 'Chrome/49.0.2587.3',
        'Accept' => 'text/html,application/xhtml+xml,application/xml',
        'Accept-Encoding' => 'gzip',
    ]);
    $client->get('/get');
    
    // Get the status code
    $statusCode = $client->getStatusCode();
    
    // Get the raw request headers
    var_dump($client->getHeaderOut());
    
    $client->close();
});
```

### getPeerCert

Gets the server's `SSL/TLS` certificate information.

```php
public function getPeerCert(): false|string
```

**Return value**: Returns the `X.509` certificate information on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    // Set the third parameter to true to enable SSL/TLS
    $client = new Client('www.baidu.com', 443, true);
    
    $client->setHeaders([
        'Host' => 'www.baidu.com',
        'User-Agent' => 'Swoole Client',
    ]);
    
    $client->set(['timeout' => 10]);
    
    $client->get('/');
    
    // Get the server certificate information
    $cert = $client->getPeerCert();
    
    if ($cert !== false) {
        echo "Certificate retrieved successfully\n";
        
        // The openssl extension is required to parse the certificate content
        $certInfo = openssl_x509_parse($cert);
        print_r($certInfo);
    } else {
        echo "Failed to get certificate\n";
    }
    
    $client->close();
});
```

### upgrade

Upgrades the `HTTP` connection to a `WebSocket` connection.

```php
public function upgrade(string $path): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$path` | Sets the `URL` path [such as `/`; note that `http://domain` cannot be passed here] | Required |

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    // Create an HTTP client
    $client = new Client('127.0.0.1', 9501);
    
    // Upgrade to a WebSocket connection
    $ret = $client->upgrade('/websocket');
    
    if (!$ret) {
        echo "WebSocket handshake failed, HTTP status code: " . $client->statusCode . "\n";
        $client->close();
        return;
    }
    
    echo "WebSocket connected!\n";
    
    // Send a message
    $client->push("Hello WebSocket!");
    
    // Receive a message
    $response = $client->recv();
    if ($response && $response->data) {
        echo "Received: " . $response->data . "\n";
    }
    
    // Close gracefully
    $client->disconnect();
});
```

> [!WARNING]
> In some cases the request succeeds and `upgrade` returns `true`, but the server did not set the `HTTP` status code to `101` — it is `200` or `403` instead, which means the server rejected the handshake request.

### push

Pushes a message to the `WebSocket` server.

```php
public function push(mixed $data, int $opcode = SWOOLE_WEBSOCKET_OPCODE_TEXT, int $flags = SWOOLE_WEBSOCKET_FLAG_FIN): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | The data content to send [defaults to `UTF-8` text format; for other encodings or binary data, use [`SWOOLE_WEBSOCKET_OPCODE_BINARY`](/en/server/methods.html#push)] | Required |
| `$opcode` | Opcode; other values: `SWOOLE_WEBSOCKET_OPCODE_BINARY` | `SWOOLE_WEBSOCKET_OPCODE_TEXT` |
| `$flags` | Operation type | `SWOOLE_WEBSOCKET_FLAG_FIN` |

**Return value**: Returns `true` when the send succeeds; returns `false` when the send fails because the connection does not exist, is already closed, or the `WebSocket` handshake has not completed.

### recv

Receives a message from the `HTTP` or `WebSocket` server.

```php
public function recv(float $timeout = 0): Swoole\WebSocket\Frame|string|bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$timeout` | Sets the timeout. Unit: seconds [supports floating-point values, e.g. `1.5` means `1s`+`500ms`] | `0` |

**Return value**:

- `WebSocket` client: returns a [`Swoole\WebSocket\Frame`](/en/server/class/frame.html) object on success, an empty string when the connection is closed, and `false` on failure.
- `HTTP` client: returns `true` on success, an empty string when the connection is closed, and `false` on failure.

**Example**

- `HTTP` client.

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    // Create multiple clients for concurrent requests
    $clients = [];
    for ($i = 0; $i < 5; $i++) {
        $cli = new Client('127.0.0.1', 80);
        $cli->setHeaders([
            'Host' => 'localhost',
            'User-Agent' => 'Chrome/49.0.2587.3',
        ]);
        $cli->set(['timeout' => 2]);
        
        // Enable defer mode (send only, do not receive yet)
        $cli->setDefer(true);
        $cli->get('/api/user/' . $i);
        
        $clients[] = $cli;
    }
    
    // Receive responses in batch
    $results = [];
    foreach ($clients as $cli) {
        $cli->recv();      // Wait for and receive the response
        $results[] = $cli->body;
        $cli->close();
    }
});
```

- `WebSocket` client.

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    // Create an HTTP client
    $client = new Client('127.0.0.1', 9501);
    
    // Upgrade to a WebSocket connection
    $ret = $client->upgrade('/websocket');
    
    if (!$ret) {
        echo "WebSocket handshake failed, HTTP status code: " . $client->statusCode . "\n";
        $client->close();
        return;
    }
    
    echo "WebSocket connected!\n";
    
    // Send a message
    $client->push("Hello WebSocket!");
    
    // Receive a message
    $response = $client->recv();
    if ($response && $response->data) {
        echo "Received: " . $response->data . "\n";
    }
    
    // Close gracefully
    $client->disconnect();
});
```

**Notes**

- The `HTTP` client must be used together with [setDefer](/en/client/http_websocket.html#setdefer); `recv` can only receive server data when `setDefer` has been set.
- After the `HTTP` client executes `recv` successfully, the response body is stored in the current [body](/en/client/http_websocket.html#body) property and can be retrieved via the [body](/en/client/http_websocket.html#body) property or the [getBody](/en/client/http_websocket.html#getbody) method.

### close

Closes the connection.

```php
public function close(): bool
```

**Return value**: Returns `true` on success, `false` on failure.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use function Swoole\Coroutine\run;

run(function() {
    $client = new Client('127.0.0.1', 80);
    
    // Set request headers
    $client->setHeaders([
        'Host' => 'localhost',
        'User-Agent' => 'Chrome/49.0.2587.3',
    ]);
    
    // Set the timeout
    $client->set(['timeout' => 5]);
    
    // Execute a GET request
    $client->setMethod('GET');
    $client->execute('/api/users');
    
    // Check the result
    if ($client->statusCode == 200) {
        echo $client->body;
    } else {
        echo "Error: " . $client->statusCode;
    }
    
    $client->close();
});
```

### ping

Sends a `WebSocket` heartbeat packet.

```php
public function ping(string $data = ""): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$data` | Heartbeat packet data content | Empty string |

**Return value**: Returns `true` when the send succeeds; returns `false` when the send fails because the connection does not exist, is already closed, or the `WebSocket` handshake has not completed.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use Swoole\WebSocket\Frame;
use function Swoole\Coroutine\run;

run(function () {
    $client = new Client('127.0.0.1', 9501);
    $client->upgrade('/');  // Upgrade to a WebSocket connection first

    // Send a Ping
    $client->ping('Hello');
    $client->disconnect();
    $client->close();
});
```

> [!WARNING]
> The underlying layer automatically handles `pong` control frames sent by the server. To handle `pong` control frames manually, set `open_websocket_pong_frame` to `true` via the [set](/en/client/http_websocket.html#set) method.

### disconnect

Closes the current `WebSocket` connection.

```php
public function disconnect(int $code = SWOOLE_WEBSOCKET_CLOSE_NORMAL, string $reason = ""): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$code` | Error code | [`SWOOLE_WEBSOCKET_CLOSE_NORMAL`](/en/server/methods.html#disconnect) |
| `$reason` | Close reason | Empty string |

**Return value**: Returns `true` when the close succeeds; returns `false` when the close fails because the connection does not exist, is already closed, or the `WebSocket` handshake has not completed.

**Example**

```php
<?php
use Swoole\Coroutine\Http\Client;
use Swoole\Coroutine;
use function Swoole\Coroutine\run;

run(function() {
    // Create a client and connect to the WebSocket server
    $client = new Client('127.0.0.1', 9501);
    
    // Upgrade to a WebSocket connection
    $ret = $client->upgrade('/');
    
    if (!$ret) {
        echo "WebSocket handshake failed\n";
        return;
    }
    
    echo "WebSocket connected!\n";
    
    // Send a message
    $client->push("Hello WebSocket!");
    echo "Sent: Hello WebSocket!\n";
    
    // Receive the reply
    $response = $client->recv();
    if ($response && $response->data) {
        echo "Received reply: {$response->data}\n";
    }
    
    // Send a few more messages
    for ($i = 1; $i <= 3; $i++) {
        $msg = "Message #{$i}";
        $client->push($msg);
        echo "Sent: {$msg}\n";
        
        $resp = $client->recv();
        if ($resp && $resp->data) {
            echo "Received reply: {$resp->data}\n";
        }
        
        Coroutine::sleep(1);
    }
    
    // ===== Key: use disconnect() to close the connection gracefully =====
    echo "\nPreparing to disconnect gracefully...\n";
    $client->disconnect();
    echo "disconnect() called, close frame sent\n";
    
    // Verify the connection state
    if ($client->isConnected()) {
        echo "Connection still exists\n";
    } else {
        echo "Connection closed\n";
    }
});
```

> [!WARNING]
> Unlike [close](/en/client/http_websocket.html#close), `disconnect` sends a `WebSocket` close frame to the `WebSocket` server to close the connection gracefully.
