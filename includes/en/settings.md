<!-- #region coro-max-coroutine -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`max_coroutine` / `max_coro_num`](/en/server/setting.html#max-coroutine-max-coro-num) | `int` | Maximum number of live coroutines | `100000` |
| [`c_stack_size` / `stack_size`](/en/server/setting.html#c-stack-size-stack-size) | `int` | C stack size per coroutine in bytes | `2097152` |
| [`enable_deadlock_check`](/en/server/setting.html#enable-deadlock-check) | `bool` | Check for coroutine deadlocks at shutdown | `true` |
| [`enable_preemptive_scheduler`](/en/server/setting.html#enable-preemptive-scheduler) | `bool` | Enable preemptive scheduling | `false` |
| [`hook_flags`](/en/server/setting.html#hook-flags) | `int` | Bitmask of blocking APIs to hook | `0` |
| [`name_resolver`](/en/server/setting.html#name-resolver) | `array` | Ordered array of name resolver objects | `[]` |
<!-- #endregion coro-max-coroutine -->

<!-- #region network-backlog -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`backlog`](/en/server/setting.html#backlog) | `int` | Pending connection queue length | `512` |
| [`open_tcp_nodelay`](/en/server/setting.html#open-tcp-nodelay) | `bool` | Disable Nagle’s algorithm | `false` |
| [`open_tcp_keepalive`](/en/server/setting.html#open-tcp-keepalive) | `bool` | Enable TCP keepalive probes | `false` |
| [`tcp_keepidle`](/en/server/setting.html#tcp-keepidle) | `int` | Idle seconds before the first probe | `3600` |
| [`tcp_keepinterval`](/en/server/setting.html#tcp-keepinterval) | `int` | Seconds between probes | `60` |
| [`tcp_keepcount`](/en/server/setting.html#tcp-keepcount) | `int` | Probe count before disconnection | `5` |
| [`tcp_defer_accept`](/en/server/setting.html#tcp-defer-accept) | `int` | Defer accepting connections for this many seconds | `0` |
| [`tcp_user_timeout`](/en/server/setting.html#tcp-user-timeout) | `int` | Timeout for unacknowledged data in milliseconds | `0` |
| [`tcp_fastopen`](/en/server/setting.html#tcp-fastopen) | `bool` | Enable TCP Fast Open | `false` |
| [`heartbeat_idle_time`](/en/server/setting.html#heartbeat-idle-time) | `int` | Maximum seconds without inbound data. Defaults to twice the heartbeat interval when only the interval is set | `0` |
| [`max_idle_time`](/en/server/setting.html#max-idle-time) | `float` | Connection I/O idle timeout in seconds. Fractions are allowed. Omit to leave timers disabled | `0` |
| [`kernel_socket_recv_buffer_size`](/en/server/setting.html#kernel-socket-recv-buffer-size) | `int` | Kernel receive buffer in bytes | System default |
| [`kernel_socket_send_buffer_size`](/en/server/setting.html#kernel-socket-send-buffer-size) | `int` | Kernel send buffer in bytes | System default |
| [`socket_buffer_size`](/en/server/setting.html#socket-buffer-size) | `int` | Socket buffer size in bytes | `8388608` |
<!-- #endregion network-backlog -->

<!-- #region buffers-buffer-high-watermark -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`buffer_high_watermark`](/en/server/setting.html#buffer-high-watermark) | `int` | Bytes that trigger `BufferFull`. Zero selects 80% of the send buffer | `0` |
| [`buffer_low_watermark`](/en/server/setting.html#buffer-low-watermark) | `int` | Low threshold in bytes for `BufferEmpty` | `0` |
<!-- #endregion buffers-buffer-high-watermark -->

<!-- #region protocol-open-http-protocol -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`open_http_protocol`](/en/server/setting.html#open-http-protocol) | `bool` | Parse HTTP requests | Server type |
| [`open_websocket_protocol`](/en/server/setting.html#open-websocket-protocol) | `bool` | Handle WebSocket upgrades and frames | Server type |
| [`open_redis_protocol`](/en/server/setting.html#open-redis-protocol) | `bool` | Parse Redis messages | Server type |
<!-- #endregion protocol-open-http-protocol -->

<!-- #region packet-open-eof-check -->
| [`open_eof_check`](/en/server/setting.html#open-eof-check) | `bool` | Check whether the received data ends with `package_eof` | `false` |
| [`open_eof_split`](/en/server/setting.html#open-eof-split) | `bool` | Split consecutive packets at each delimiter | `false` |
<!-- #endregion packet-open-eof-check -->

<!-- #region packet-package-eof -->
| [`package_eof`](/en/server/setting.html#package-eof) | `string` | Frame delimiter | `"\r\n\r\n"` |
<!-- #endregion packet-package-eof -->

<!-- #region packet-open-length-check -->
| [`open_length_check`](/en/server/setting.html#open-length-check) | `bool` | Use the length field to detect complete packets | `false` |
| [`package_length_type`](/en/server/setting.html#package-length-type) | `string` | Length field format. `N` is an unsigned 32-bit integer in network byte order | `'N'` |
| [`package_length_offset`](/en/server/setting.html#package-length-offset) | `int` | Byte offset of the length field | `0` |
<!-- #endregion packet-open-length-check -->

<!-- #region packet-package-body-offset -->
| [`package_body_offset` / `package_body_start`](/en/server/setting.html#package-body-offset-package-body-start) | `int` | Byte offset of the body | `4` |
<!-- #endregion packet-package-body-offset -->

<!-- #region packet-package-length-func -->
| [`package_length_func`](/en/server/setting.html#package-length-func) | `callable` | Callback receiving buffered bytes. Return the full frame length, zero for more data or a negative value for malformed input | Unset |
| [`package_max_length`](/en/server/setting.html#package-max-length) | `int` | Maximum frame length in bytes including header or delimiter | `2097152` |
| [`open_mqtt_protocol`](/en/server/setting.html#open-mqtt-protocol) | `bool` | Parse MQTT frames | `false` |
<!-- #endregion packet-package-length-func -->

<!-- #region packet-open-http2-protocol -->
| [`open_http2_protocol`](/en/server/setting.html#open-http2-protocol) | `bool` | Parse HTTP/2 requests | Server type |
<!-- #endregion packet-open-http2-protocol -->

<!-- #region tls-ssl-protocols -->
| [`ssl_protocols`](/en/server/setting.html#ssl-protocols) | `int` | Allowed protocol version mask, for example `SWOOLE_SSL_TLSv1_2`. | `0` |
| [`ssl_cert_file`](/en/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | Local certificate file, paired with the private key | Unset |
| [`ssl_key_file`](/en/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | Local private key file | Unset |
| [`ssl_verify_peer`](/en/server/setting.html#ssl-verify-peer) | `bool` | Verify the peer certificate. | `false` |
<!-- #endregion tls-ssl-protocols -->

<!-- #region tls-ssl-client-cert-file -->
| [`ssl_client_cert_file`](/en/server/setting.html#ssl-client-cert-file) | `string` | CA file for server-side verification of client certificates. A client supplies its own certificate with `ssl_cert_file`. | Unset |
<!-- #endregion tls-ssl-client-cert-file -->

<!-- #region tls-ssl-cafile -->
| [`ssl_cafile`](/en/server/setting.html#ssl-cafile) | `string` | CA file for peer verification | Unset |
| [`ssl_capath`](/en/server/setting.html#ssl-capath) | `string` | Hashed CA certificate directory | Unset |
| [`ssl_verify_depth`](/en/server/setting.html#ssl-verify-depth) | `int` | Maximum certificate chain verification depth. | Library default |
| [`ssl_allow_self_signed`](/en/server/setting.html#ssl-allow-self-signed) | `bool` | Whether to allow self-signed certificates. | `false` |
| [`ssl_ciphers`](/en/server/setting.html#ssl-ciphers) | `string` | TLS cipher list | Library default |
<!-- #endregion tls-ssl-cafile -->

<!-- #region tls-ssl-ecdh-curve -->
| [`ssl_ecdh_curve`](/en/server/setting.html#ssl-ecdh-curve) | `string` | ECDH curve name | Library default |
<!-- #endregion tls-ssl-ecdh-curve -->

<!-- #region tls-ssl-compress -->
| [`ssl_compress`](/en/server/setting.html#ssl-compress) | `bool` | Enable TLS compression, use `false` to disable it | `false` |
| [`ssl_dhparam`](/en/server/setting.html#ssl-dhparam) | `string` | DH parameter file | Unset |
| [`ssl_prefer_server_ciphers`](/en/server/setting.html#ssl-prefer-server-ciphers) | `bool` | Prefer the server cipher order | `true` |
| [`ssl_sni_certs`](/en/server/setting.html#ssl-sni-certs) | `array` | Select certificate and key by SNI hostname | `[]` |
<!-- #endregion tls-ssl-compress -->

<!-- #region parse-http-parse-cookie -->
| [`http_parse_cookie`](/en/server/setting.html#http-parse-cookie) | `bool` | Parse cookies | `true` |
| [`http_parse_post`](/en/server/setting.html#http-parse-post) | `bool` | Parse form data | `true` |
| [`http_parse_files`](/en/server/setting.html#http-parse-files) | `bool` | Parse array fields in file uploads | `false` |
| [`upload_tmp_dir`](/en/server/setting.html#upload-tmp-dir) | `string` | Temporary directory for uploads | `'/tmp'` |
<!-- #endregion parse-http-parse-cookie -->

<!-- #region compress-http-compression -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`http_compression`](/en/server/setting.html#http-compression) | `bool` | Compress HTTP responses when supported by the build | `true` |
| [`http_compression_preferred`](/en/server/setting.html#http-compression-preferred) | `int` | Break ties between encodings of equal client preference (`v6.4.0`) | `SWOOLE_HTTP_COMPRESS_NONE` |
| [`http_compression_level` / `compression_level` / `http_gzip_level`](/en/server/setting.html#http-compression-level-compression-level-http-gzip-level) | `int` | Compression level | `1` |
| [`http_compression_min_length` / `compression_min_length`](/en/server/setting.html#http-compression-min-length-compression-min-length) | `int` | Minimum response size for compression in bytes | `20` |
| [`http_compression_types` / `compression_types`](/en/server/setting.html#http-compression-types-compression-types) | `array` | Limit compression to these MIME types | Unset |
<!-- #endregion compress-http-compression -->

<!-- #region static-enable-static-handler -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`enable_static_handler`](/en/server/setting.html#enable-static-handler) | `bool` | Serve static files | `false` |
| [`document_root`](/en/server/setting.html#document-root) | `string` | Absolute document root | Unset |
| [`static_handler_locations`](/en/server/setting.html#static-handler-locations) | `array` | URL prefixes for static resources | `[]` |
| [`url_rewrite_rules`](/en/server/setting.html#url-rewrite-rules) | `array` | URL rewrite rules | `[]` |
| [`http_autoindex`](/en/server/setting.html#http-autoindex) | `bool` | Allow directory listings | `false` |
| [`http_index_files`](/en/server/setting.html#http-index-files) | `array` | Index filenames in lookup order | `[]` |
<!-- #endregion static-enable-static-handler -->

<!-- #region ws-control-frames -->
| [`open_websocket_ping_frame`](/en/server/setting.html#open-websocket-ping-frame) | `bool` | Deliver Ping frames to the application | `false` |
| [`open_websocket_pong_frame`](/en/server/setting.html#open-websocket-pong-frame) | `bool` | Deliver Pong frames to the application | `false` |
| [`open_websocket_close_frame`](/en/server/setting.html#open-websocket-close-frame) | `bool` | Deliver Close frames to the application | `false` |
<!-- #endregion ws-control-frames -->

<!-- #region global-dns-server -->
| [`dns_server`](/en/server/setting.html#dns-server) | `string` | DNS server address | System default |
| [`dns_edns`](/en/server/setting.html#dns-edns) | `bool` | Enable EDNS with c-ares (`v6.4.0`) | Library default |
| [`socket_dns_timeout`](/en/server/setting.html#socket-dns-timeout) | `float` | DNS lookup timeout in seconds | `60` |
| [`socket_connect_timeout`](/en/server/setting.html#socket-connect-timeout) | `float` | Connect timeout in seconds | `10` |
| [`socket_timeout`](/en/server/setting.html#socket-timeout) | `float` | Override both individual I/O timeouts in seconds | Unset |
| [`socket_read_timeout` / `socket_recv_timeout`](/en/server/setting.html#socket-read-timeout-socket-recv-timeout) | `float` | Read timeout in seconds | `60` |
| [`socket_write_timeout` / `socket_send_timeout`](/en/server/setting.html#socket-write-timeout-socket-send-timeout) | `float` | Write timeout in seconds | `60` |
<!-- #endregion global-dns-server -->

<!-- #region http2-http2-max-headers -->
| [`http2_max_headers`](/en/server/setting.html#http2-max-headers) | `int` | Maximum header count | `1000` |
| [`http2_header_table_size`](/en/server/setting.html#http2-header-table-size) | `int` | HPACK dynamic table size in bytes | `4096` |
| [`http2_enable_push`](/en/server/setting.html#http2-enable-push) | `int` | HTTP/2 push setting, `0` to disable or `1` to enable | `0` |
| [`http2_max_concurrent_streams`](/en/server/setting.html#http2-max-concurrent-streams) | `int` | Maximum concurrent streams per connection | `128` |
| [`http2_init_window_size`](/en/server/setting.html#http2-init-window-size) | `int` | Initial stream window in bytes | `65535` |
| [`http2_max_frame_size`](/en/server/setting.html#http2-max-frame-size) | `int` | Maximum frame payload in bytes | `16384` |
| [`http2_max_header_list_size`](/en/server/setting.html#http2-max-header-list-size) | `int` | Maximum header list size in bytes | `4294967295` |
<!-- #endregion http2-http2-max-headers -->

<!-- #region logs-log-file -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`log_file`](/en/server/setting.html#log-file) | `string` | Log file path | Unset |
| [`log_level`](/en/server/setting.html#log-level) | `int` | Minimum severity to log | `SWOOLE_LOG_INFO` |
| [`log_date_format`](/en/server/setting.html#log-date-format) | `string` | Log timestamps in `strftime` format | `'%F %T'` |
| [`log_date_with_microseconds`](/en/server/setting.html#log-date-with-microseconds) | `bool` | Include microseconds in timestamps | `false` |
| [`log_rotation`](/en/server/setting.html#log-rotation) | `int` | Log rotation interval | `SWOOLE_LOG_ROTATION_SINGLE` |
| [`display_errors`](/en/server/setting.html#display-errors) | `bool` | Display errors | `true` |
| [`print_backtrace_on_error`](/en/server/setting.html#print-backtrace-on-error) | `bool` | Print a backtrace on errors | `false` |
| [`debug_mode`](/en/server/setting.html#debug-mode) | `bool` | Enable debug logging | `false` |
| [`trace_flags`](/en/server/setting.html#trace-flags) | `int` | Bitmask of trace categories | `0` |
<!-- #endregion logs-log-file -->

<!-- #region events-enable-signalfd -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`enable_signalfd`](/en/server/setting.html#enable-signalfd) | `bool` | Handle signals via signalfd where available | `true` where supported |
| [`enable_kqueue`](/en/server/setting.html#enable-kqueue) | `bool` | Use kqueue where available | `false` |
<!-- #endregion events-enable-signalfd -->

<!-- #region aio-aio-max-wait-time -->
| [`aio_max_wait_time`](/en/server/setting.html#aio-max-wait-time) | `float` | Queue delay before adding threads in seconds | `0.001` |
| [`aio_max_idle_time`](/en/server/setting.html#aio-max-idle-time) | `float` | Idle thread lifetime in seconds | `1` |
<!-- #endregion aio-aio-max-wait-time -->

<!-- #region uring-iouring-entries -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| [`iouring_entries`](/en/server/setting.html#iouring-entries) | `int` | Submission queue size, requires `--enable-iouring` | `8192` |
| [`iouring_workers`](/en/server/setting.html#iouring-workers) | `int` | Worker count, 0 for the system default | `0` |
| [`iouring_flag`](/en/server/setting.html#iouring-flag) | `int` | Queue creation flags | `0` |
<!-- #endregion uring-iouring-entries -->

<!-- #region connection-timeout -->
| `timeout` | `float` | Set both I/O timeouts in seconds. Individual settings take precedence | Unset |
<!-- @include: @/includes/en/settings.md#connection-read-timeout -->
<!-- #endregion connection-timeout -->

<!-- #region connection-socket-buffer-size -->
| `socket_buffer_size` | `int` | Requested kernel send and receive buffer sizes in bytes. Must be positive | System default (TCP) |
<!-- #endregion connection-socket-buffer-size -->

<!-- #region tls-open-ssl -->
| `open_ssl` | `bool` | Enable TLS. Certificate and other TLS settings are read only when TLS is enabled | `false` |
<!-- #endregion tls-open-ssl -->

<!-- #region tls-ssl-protocols-http -->
| [`ssl_protocols`](/en/server/setting.html#ssl-protocols) | `int` | Allowed protocol version mask, for example `SWOOLE_SSL_TLSv1_2`. | `0` |
| [`ssl_cert_file`](/en/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | Local certificate file, paired with the private key | Unset |
| [`ssl_key_file`](/en/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | Local private key file | Unset |
<!-- #endregion tls-ssl-protocols-http -->

<!-- #region tls-ssl-passphrase -->
<!-- @include: @/includes/en/settings.md#tls-key-password -->
| `ssl_host_name` | `string` | Server name for the client TLS handshake. | Unset |
<!-- #endregion tls-ssl-passphrase -->

<!-- #region tls-ssl-verify-peer -->
| [`ssl_verify_peer`](/en/server/setting.html#ssl-verify-peer) | `bool` | Verify the peer certificate. | `false` |
<!-- #endregion tls-ssl-verify-peer -->

<!-- #region tls-ssl-verify-host -->
| `ssl_verify_host` | `bool` | Check the certificate hostname on the client with `ssl_verify_peer` and `ssl_host_name`. | Unset |
<!-- #endregion tls-ssl-verify-host -->

<!-- #region tls-ssl-compress-http -->
| `ssl_compress` / `ssl_disable_compression` | `bool` | Enable TLS compression, use `false` to disable it. Both keys have the same meaning. `ssl_compress` takes precedence. | `false` |
| `ssl_grease` | `int` | BoringSSL only. Set to `1` to enable TLS GREASE | `0` |
<!-- #endregion tls-ssl-compress-http -->

<!-- #region packet-package-eof-tcp_udp -->
| [`package_eof`](/en/server/setting.html#package-eof) | `string` | Frame delimiter | Unset |
<!-- #endregion packet-package-eof-tcp_udp -->

<!-- #region packet-package-body-offset-tcp_udp -->
| [`package_body_offset`](/en/server/setting.html#package-body-offset-package-body-start) | `int` | Byte offset of the body | `0` |
<!-- #endregion packet-package-body-offset-tcp_udp -->

<!-- #region packet-open-fastcgi-protocol -->
| `open_fastcgi_protocol` | `bool` | Read the record length from the FastCGI header. | `false` |
| [`open_http2_protocol`](/en/server/setting.html#open-http2-protocol) | `bool` | Set the socket’s HTTP/2 flag. Use the [HTTP/2 client](/en/client/http2.html) to send HTTP/2 requests. | `false` |
<!-- #endregion packet-open-fastcgi-protocol -->

<!-- #region connection-bind-address -->
| `bind_address` | `string` | Local IP address to bind | Unset |
| `bind_port` | `int` | Local port, 0 for automatic allocation | `0` |
<!-- #endregion connection-bind-address -->

<!-- #region tcp-nodelay -->
| `open_tcp_nodelay` | `bool` | Disable the Nagle algorithm | `true` |
<!-- #endregion tcp-nodelay -->

<!-- #region proxy-socks5-host -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `socks5_host` | `string` | SOCKS5 proxy host | Unset |
| `socks5_port` | `int` | SOCKS5 proxy port | Unset |
| `socks5_username` | `string` | SOCKS5 username | Unset |
| `socks5_password` | `string` | SOCKS5 password | Unset |
| `http_proxy_host` | `string` | HTTP proxy host | Unset |
| `http_proxy_port` | `int` | HTTP proxy port | Unset |
| `http_proxy_username` / `http_proxy_user` | `string` | HTTP proxy user, with `http_proxy_username` taking precedence | Unset |
| `http_proxy_password` | `string` | HTTP proxy password. | Unset |
<!-- #endregion proxy-socks5-host -->

<!-- #region tls-ssl-verify-peer-sync -->
| [`ssl_verify_peer`](/en/server/setting.html#ssl-verify-peer) | `bool` | Verify the peer certificate. | `false` |
| [`ssl_cafile`](/en/server/setting.html#ssl-cafile) | `string` | CA file for peer verification | Unset |
| [`ssl_capath`](/en/server/setting.html#ssl-capath) | `string` | Hashed CA certificate directory | Unset |
| [`ssl_verify_depth`](/en/server/setting.html#ssl-verify-depth) | `int` | Maximum certificate chain verification depth. | Library default |
| [`ssl_allow_self_signed`](/en/server/setting.html#ssl-allow-self-signed) | `bool` | Whether to allow self-signed certificates. | `false` |
| [`ssl_ciphers`](/en/server/setting.html#ssl-ciphers) | `string` | TLS cipher list | Library default |
<!-- #endregion tls-ssl-verify-peer-sync -->

<!-- #region tls-ssl-compress-sync -->
| `ssl_compress` | `bool` | Enable TLS compression, use `false` to disable it | `false` |
<!-- #endregion tls-ssl-compress-sync -->

<!-- #region connection-timeout-tcp_udp -->
| `timeout` | `float` | Set DNS, connect, read and write timeouts in seconds. Zero leaves socket timeouts unchanged | Unset |
<!-- #endregion connection-timeout-tcp_udp -->

<!-- #region connection-connect-timeout -->
| `connect_timeout` | `float` | Connection timeout in seconds | `10` |
<!-- #endregion connection-connect-timeout -->

<!-- #region connection-read-timeout -->
| `read_timeout` | `float` | Read timeout in seconds | `60` |
| `write_timeout` | `float` | Write timeout in seconds | `60` |
<!-- #endregion connection-read-timeout -->

<!-- #region h2-http2-max-buffered-response-bytes -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `http2_max_buffered_response_bytes` | `int` | Maximum response bytes buffered while uploading the request body. Must be positive | `67108864` |
| `package_max_length` | `int` | Socket receive limit per HTTP/2 frame in bytes, including the 9-byte frame header | `2097152` |
<!-- #endregion h2-http2-max-buffered-response-bytes -->

<!-- #region scheduler-dns-cache-expire -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `dns_cache_expire` | `int` | DNS cache lifetime in seconds. | `60` |
| `dns_cache_capacity` | `int` | Maximum number of cached DNS entries. Set to `0` to disable caching. | `1000` |
| `exit_condition` | `callable` | Callback with no arguments. Once the default exit conditions are met, returning `false` keeps the event loop running. | Unset |
<!-- #endregion scheduler-dns-cache-expire -->

<!-- #region global-socket-buffer-size -->
| [`socket_buffer_size`](/en/server/setting.html#socket-buffer-size) | `int` | Default socket buffer size in bytes | `8388608` |
<!-- #endregion global-socket-buffer-size -->

<!-- #region packet-methods -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/en/settings.md#packet-package-eof -->
<!-- @include: @/includes/en/settings.md#packet-open-length-check -->
<!-- @include: @/includes/en/settings.md#packet-package-body-offset -->
<!-- @include: @/includes/en/settings.md#packet-package-length-func -->
<!-- @include: @/includes/en/settings.md#packet-open-http2-protocol -->
<!-- #endregion packet-methods -->

<!-- #region tls-methods -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#tls-ssl-protocols -->
<!-- @include: @/includes/en/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/en/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/en/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/en/settings.md#tls-ssl-compress -->
<!-- #endregion tls-methods -->

<!-- #region tls-http -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#tls-open-ssl -->
<!-- @include: @/includes/en/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/en/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/en/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/en/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/en/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-http -->

<!-- #region packet-tcp-udp -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/en/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/en/settings.md#packet-open-length-check -->
<!-- @include: @/includes/en/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/en/settings.md#packet-package-length-func -->
<!-- @include: @/includes/en/settings.md#packet-open-fastcgi-protocol -->
<!-- #endregion packet-tcp-udp -->

<!-- #region connection-sync -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#connection-bind-address -->
<!-- @include: @/includes/en/settings.md#connection-classic-buffer -->
<!-- @include: @/includes/en/settings.md#tcp-nodelay -->
<!-- #endregion connection-sync -->

<!-- #region packet-sync -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/en/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/en/settings.md#packet-open-length-check -->
<!-- @include: @/includes/en/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/en/settings.md#packet-package-length-func -->
<!-- #endregion packet-sync -->

<!-- #region tls-sync -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/en/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-peer-sync -->
<!-- @include: @/includes/en/settings.md#tls-ssl-compress-sync -->
<!-- #endregion tls-sync -->

<!-- #region connection-tcp-udp -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#connection-timeout-tcp_udp -->
<!-- @include: @/includes/en/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/en/settings.md#connection-read-timeout -->
<!-- @include: @/includes/en/settings.md#connection-bind-address -->
<!-- @include: @/includes/en/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/en/settings.md#tcp-nodelay -->
<!-- #endregion connection-tcp-udp -->

<!-- #region global-coroutine-api -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#global-dns-server -->
<!-- @include: @/includes/en/settings.md#global-socket-buffer-size -->
<!-- #endregion global-coroutine-api -->

<!-- #region http2-coroutine-api -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#http2-http2-max-headers -->
<!-- #endregion http2-coroutine-api -->

<!-- #region connection-classic-buffer -->
| `socket_buffer_size` | `int` | Socket buffer in bytes, configurable globally | `8388608` |
<!-- #endregion connection-classic-buffer -->

<!-- #region connection-http-client -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `timeout` | `float` | HTTP response timeout in seconds. Also sets underlying socket timeouts | Unset |
<!-- @include: @/includes/en/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/en/settings.md#connection-read-timeout -->
<!-- @include: @/includes/en/settings.md#connection-bind-address -->
<!-- @include: @/includes/en/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/en/settings.md#tcp-nodelay -->
<!-- #endregion connection-http-client -->

<!-- #region tls-key-password -->
| `ssl_passphrase` | `string` | Passphrase for the encrypted private key. | Unset |
<!-- #endregion tls-key-password -->

<!-- #region tls-coroutine-server -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#tls-open-ssl -->
<!-- @include: @/includes/en/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/en/settings.md#tls-key-password -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/en/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/en/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/en/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/en/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-coroutine-server -->

<!-- #region tls-socket -->
| Option | Type | Description | Default |
|:---|:---|:---|:---|
<!-- @include: @/includes/en/settings.md#tls-open-ssl -->
<!-- @include: @/includes/en/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/en/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/en/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/en/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/en/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/en/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/en/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-socket -->

<!-- #region service-registration -->
For wildcard listeners, specify a reachable address. See [Service registration and heartbeats](/en/name_resolver/registration.html).

| Option | Type | Description | Default |
|:---|:---|:---|:---|
| `service_name` | `string` | Nonempty service name. Enables registration when set | Unset |
| `service_resolver` | `Swoole\NameResolver` | Resolver to use. If omitted, exactly one entry in `name_resolver` must match | Unset |
| `name_resolver` | `array` | Candidate resolvers when `service_resolver` is omitted | Coroutine settings |
| `service_address` | `string` | Client-accessible address | Listener value |
| `service_port` | `int` | Advertised port from `1` to `65535` | Listening port |
| `service_options` | `array` | Registration options passed to the resolver | `[]` |
| `service_heartbeat_interval` | `float` | Renewal interval in seconds, greater than `0` and at most `86400` | `5.0` |

**Example**

```php
<?php
$server->set([
    'service_name' => 'orders',
    'service_resolver' => new Swoole\NameResolver\Redis('redis://127.0.0.1:6379'),
    'service_address' => '127.0.0.1',
    'service_port' => 9501,
    'service_heartbeat_interval' => 5.0,
]);
```
<!-- #endregion service-registration -->
