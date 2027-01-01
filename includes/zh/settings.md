<!-- #region coro-max-coroutine -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`max_coroutine` / `max_coro_num`](/zh/server/setting.html#max-coroutine-max-coro-num) | `int` | 同时存在的协程数上限 | `100000` |
| [`c_stack_size` / `stack_size`](/zh/server/setting.html#c-stack-size-stack-size) | `int` | 每个协程的 C 栈大小（字节） | `2097152` |
| [`enable_deadlock_check`](/zh/server/setting.html#enable-deadlock-check) | `bool` | 退出时检测协程死锁 | `true` |
| [`enable_preemptive_scheduler`](/zh/server/setting.html#enable-preemptive-scheduler) | `bool` | 启用抢占式调度 | `false` |
| [`hook_flags`](/zh/server/setting.html#hook-flags) | `int` | 需要协程化的阻塞函数类别掩码 | `0` |
| [`name_resolver`](/zh/server/setting.html#name-resolver) | `array` | 按顺序尝试的名字解析器对象数组 | `[]` |
<!-- #endregion coro-max-coroutine -->

<!-- #region network-backlog -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`backlog`](/zh/server/setting.html#backlog) | `int` | 等待接受的连接队列长度 | `512` |
| [`open_tcp_nodelay`](/zh/server/setting.html#open-tcp-nodelay) | `bool` | 禁用 Nagle 算法 | `false` |
| [`open_tcp_keepalive`](/zh/server/setting.html#open-tcp-keepalive) | `bool` | 启用 TCP 保活探测 | `false` |
| [`tcp_keepidle`](/zh/server/setting.html#tcp-keepidle) | `int` | 开始保活探测前的空闲秒数 | `3600` |
| [`tcp_keepinterval`](/zh/server/setting.html#tcp-keepinterval) | `int` | 保活探测间隔（秒） | `60` |
| [`tcp_keepcount`](/zh/server/setting.html#tcp-keepcount) | `int` | 断开连接前的探测次数 | `5` |
| [`tcp_defer_accept`](/zh/server/setting.html#tcp-defer-accept) | `int` | 延迟接受连接的秒数 | `0` |
| [`tcp_user_timeout`](/zh/server/setting.html#tcp-user-timeout) | `int` | 数据未确认时的超时（毫秒） | `0` |
| [`tcp_fastopen`](/zh/server/setting.html#tcp-fastopen) | `bool` | 启用 TCP Fast Open | `false` |
| [`heartbeat_idle_time`](/zh/server/setting.html#heartbeat-idle-time) | `int` | 心跳检查允许的最长未收包时间（秒）。只设置检查间隔时取间隔的两倍 | `0` |
| [`max_idle_time`](/zh/server/setting.html#max-idle-time) | `float` | 连接读写空闲超时（秒），支持小数。省略时不启动计时器 | `0` |
| [`kernel_socket_recv_buffer_size`](/zh/server/setting.html#kernel-socket-recv-buffer-size) | `int` | 内核接收缓冲区大小（字节） | 系统默认 |
| [`kernel_socket_send_buffer_size`](/zh/server/setting.html#kernel-socket-send-buffer-size) | `int` | 内核发送缓冲区大小（字节） | 系统默认 |
| [`socket_buffer_size`](/zh/server/setting.html#socket-buffer-size) | `int` | 套接字缓冲区大小（字节） | `8388608` |
<!-- #endregion network-backlog -->

<!-- #region buffers-buffer-high-watermark -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`buffer_high_watermark`](/zh/server/setting.html#buffer-high-watermark) | `int` | 触发 `BufferFull` 的字节数。设为 `0` 时取发送缓冲区的 80% | `0` |
| [`buffer_low_watermark`](/zh/server/setting.html#buffer-low-watermark) | `int` | 缓冲区回落后触发 `BufferEmpty` 的阈值（字节） | `0` |
<!-- #endregion buffers-buffer-high-watermark -->

<!-- #region protocol-open-http-protocol -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`open_http_protocol`](/zh/server/setting.html#open-http-protocol) | `bool` | 解析 HTTP 请求 | 按服务器类型 |
| [`open_websocket_protocol`](/zh/server/setting.html#open-websocket-protocol) | `bool` | 处理 WebSocket 握手和数据帧 | 按服务器类型 |
| [`open_redis_protocol`](/zh/server/setting.html#open-redis-protocol) | `bool` | 解析 Redis 协议 | 按服务器类型 |
<!-- #endregion protocol-open-http-protocol -->

<!-- #region packet-open-eof-check -->
| [`open_eof_check`](/zh/server/setting.html#open-eof-check) | `bool` | 检查收到的数据是否以 `package_eof` 结尾 | `false` |
| [`open_eof_split`](/zh/server/setting.html#open-eof-split) | `bool` | 根据结束符拆分连续的数据包 | `false` |
<!-- #endregion packet-open-eof-check -->

<!-- #region packet-package-eof -->
| [`package_eof`](/zh/server/setting.html#package-eof) | `string` | 指定包结束符 | `"\r\n\r\n"` |
<!-- #endregion packet-package-eof -->

<!-- #region packet-open-length-check -->
| [`open_length_check`](/zh/server/setting.html#open-length-check) | `bool` | 根据长度字段判断数据包是否完整 | `false` |
| [`package_length_type`](/zh/server/setting.html#package-length-type) | `string` | 长度字段的格式，`N` 表示网络字节序的 32 位无符号整数 | `'N'` |
| [`package_length_offset`](/zh/server/setting.html#package-length-offset) | `int` | 长度字段相对包头的偏移量，单位为字节 | `0` |
<!-- #endregion packet-open-length-check -->

<!-- #region packet-package-body-offset -->
| [`package_body_offset` / `package_body_start`](/zh/server/setting.html#package-body-offset-package-body-start) | `int` | 正文相对包头的偏移量，单位为字节 | `4` |
<!-- #endregion packet-package-body-offset -->

<!-- #region packet-package-length-func -->
| [`package_length_func`](/zh/server/setting.html#package-length-func) | `callable` | 自定义长度解析函数，接收已缓冲的字节串，返回完整包长。返回 `0` 表示还需数据，负数表示格式错误 | 未设置 |
| [`package_max_length`](/zh/server/setting.html#package-max-length) | `int` | 协议允许的最大包长，单位为字节，包含包头或结束符 | `2097152` |
| [`open_mqtt_protocol`](/zh/server/setting.html#open-mqtt-protocol) | `bool` | 按 MQTT 报文长度收包 | `false` |
<!-- #endregion packet-package-length-func -->

<!-- #region packet-open-http2-protocol -->
| [`open_http2_protocol`](/zh/server/setting.html#open-http2-protocol) | `bool` | 解析 HTTP/2 请求 | 按服务器类型 |
<!-- #endregion packet-open-http2-protocol -->

<!-- #region tls-ssl-protocols -->
| [`ssl_protocols`](/zh/server/setting.html#ssl-protocols) | `int` | 允许的协议版本掩码，例如 `SWOOLE_SSL_TLSv1_2`。 | `0` |
| [`ssl_cert_file`](/zh/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端证书文件，与私钥配对使用 | 未设置 |
| [`ssl_key_file`](/zh/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端私钥文件 | 未设置 |
| [`ssl_verify_peer`](/zh/server/setting.html#ssl-verify-peer) | `bool` | 验证对端证书。 | `false` |
<!-- #endregion tls-ssl-protocols -->

<!-- #region tls-ssl-client-cert-file -->
| [`ssl_client_cert_file`](/zh/server/setting.html#ssl-client-cert-file) | `string` | 服务端验证客户端证书时使用的 CA 文件。客户端提供自身证书请用 `ssl_cert_file`。 | 未设置 |
<!-- #endregion tls-ssl-client-cert-file -->

<!-- #region tls-ssl-cafile -->
| [`ssl_cafile`](/zh/server/setting.html#ssl-cafile) | `string` | 验证对端证书的 CA 文件 | 未设置 |
| [`ssl_capath`](/zh/server/setting.html#ssl-capath) | `string` | 存放 CA 证书的哈希目录 | 未设置 |
| [`ssl_verify_depth`](/zh/server/setting.html#ssl-verify-depth) | `int` | 证书链的最大验证深度。 | 依赖库默认值 |
| [`ssl_allow_self_signed`](/zh/server/setting.html#ssl-allow-self-signed) | `bool` | 是否允许自签名证书。 | `false` |
| [`ssl_ciphers`](/zh/server/setting.html#ssl-ciphers) | `string` | TLS 密码套件列表 | 依赖库默认值 |
<!-- #endregion tls-ssl-cafile -->

<!-- #region tls-ssl-ecdh-curve -->
| [`ssl_ecdh_curve`](/zh/server/setting.html#ssl-ecdh-curve) | `string` | ECDH 曲线名称 | 依赖库默认值 |
<!-- #endregion tls-ssl-ecdh-curve -->

<!-- #region tls-ssl-compress -->
| [`ssl_compress`](/zh/server/setting.html#ssl-compress) | `bool` | 启用 TLS 压缩，设为 `false` 关闭 | `false` |
| [`ssl_dhparam`](/zh/server/setting.html#ssl-dhparam) | `string` | DH 参数文件 | 未设置 |
| [`ssl_prefer_server_ciphers`](/zh/server/setting.html#ssl-prefer-server-ciphers) | `bool` | 优先采用服务端的密码套件顺序 | `true` |
| [`ssl_sni_certs`](/zh/server/setting.html#ssl-sni-certs) | `array` | 按 SNI 主机名选择证书和私钥 | `[]` |
<!-- #endregion tls-ssl-compress -->

<!-- #region parse-http-parse-cookie -->
| [`http_parse_cookie`](/zh/server/setting.html#http-parse-cookie) | `bool` | 解析 Cookie | `true` |
| [`http_parse_post`](/zh/server/setting.html#http-parse-post) | `bool` | 解析表单数据 | `true` |
| [`http_parse_files`](/zh/server/setting.html#http-parse-files) | `bool` | 解析上传文件的数组字段 | `false` |
| [`upload_tmp_dir`](/zh/server/setting.html#upload-tmp-dir) | `string` | 上传文件临时目录 | `'/tmp'` |
<!-- #endregion parse-http-parse-cookie -->

<!-- #region compress-http-compression -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`http_compression`](/zh/server/setting.html#http-compression) | `bool` | 编译支持时压缩 HTTP 响应 | `true` |
| [`http_compression_preferred`](/zh/server/setting.html#http-compression-preferred) | `int` | 客户端给出相同权重时优先使用的压缩方式（`v6.4.0`） | `SWOOLE_HTTP_COMPRESS_NONE` |
| [`http_compression_level` / `compression_level` / `http_gzip_level`](/zh/server/setting.html#http-compression-level-compression-level-http-gzip-level) | `int` | 压缩级别 | `1` |
| [`http_compression_min_length` / `compression_min_length`](/zh/server/setting.html#http-compression-min-length-compression-min-length) | `int` | 启用压缩的最小响应长度（字节） | `20` |
| [`http_compression_types` / `compression_types`](/zh/server/setting.html#http-compression-types-compression-types) | `array` | 限定可压缩的 MIME 类型 | 未设置 |
<!-- #endregion compress-http-compression -->

<!-- #region static-enable-static-handler -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`enable_static_handler`](/zh/server/setting.html#enable-static-handler) | `bool` | 启用静态文件服务 | `false` |
| [`document_root`](/zh/server/setting.html#document-root) | `string` | 静态文件根目录的绝对路径 | 未设置 |
| [`static_handler_locations`](/zh/server/setting.html#static-handler-locations) | `array` | 静态资源 URL 前缀列表 | `[]` |
| [`url_rewrite_rules`](/zh/server/setting.html#url-rewrite-rules) | `array` | URL 重写规则 | `[]` |
| [`http_autoindex`](/zh/server/setting.html#http-autoindex) | `bool` | 允许显示目录列表 | `false` |
| [`http_index_files`](/zh/server/setting.html#http-index-files) | `array` | 按顺序查找的目录首页文件名 | `[]` |
<!-- #endregion static-enable-static-handler -->

<!-- #region ws-control-frames -->
| [`open_websocket_ping_frame`](/zh/server/setting.html#open-websocket-ping-frame) | `bool` | 将 Ping 帧交给应用处理 | `false` |
| [`open_websocket_pong_frame`](/zh/server/setting.html#open-websocket-pong-frame) | `bool` | 将 Pong 帧交给应用处理 | `false` |
| [`open_websocket_close_frame`](/zh/server/setting.html#open-websocket-close-frame) | `bool` | 将 Close 帧交给应用处理 | `false` |
<!-- #endregion ws-control-frames -->

<!-- #region global-dns-server -->
| [`dns_server`](/zh/server/setting.html#dns-server) | `string` | DNS 服务器地址 | 系统默认 |
| [`dns_edns`](/zh/server/setting.html#dns-edns) | `bool` | 是否启用 EDNS（c-ares，`v6.4.0`） | 依赖库默认值 |
| [`socket_dns_timeout`](/zh/server/setting.html#socket-dns-timeout) | `float` | 域名解析超时（秒） | `60` |
| [`socket_connect_timeout`](/zh/server/setting.html#socket-connect-timeout) | `float` | 连接超时（秒） | `10` |
| [`socket_timeout`](/zh/server/setting.html#socket-timeout) | `float` | 统一设置读写超时（秒），优先于单项设置 | 未设置 |
| [`socket_read_timeout` / `socket_recv_timeout`](/zh/server/setting.html#socket-read-timeout-socket-recv-timeout) | `float` | 读取超时（秒） | `60` |
| [`socket_write_timeout` / `socket_send_timeout`](/zh/server/setting.html#socket-write-timeout-socket-send-timeout) | `float` | 写入超时（秒） | `60` |
<!-- #endregion global-dns-server -->

<!-- #region http2-http2-max-headers -->
| [`http2_max_headers`](/zh/server/setting.html#http2-max-headers) | `int` | 头字段数量上限 | `1000` |
| [`http2_header_table_size`](/zh/server/setting.html#http2-header-table-size) | `int` | HPACK 动态表大小（字节） | `4096` |
| [`http2_enable_push`](/zh/server/setting.html#http2-enable-push) | `int` | HTTP/2 推送设置，`0` 禁用，`1` 启用 | `0` |
| [`http2_max_concurrent_streams`](/zh/server/setting.html#http2-max-concurrent-streams) | `int` | 每个连接的并发流数量上限 | `128` |
| [`http2_init_window_size`](/zh/server/setting.html#http2-init-window-size) | `int` | 流的初始窗口大小（字节） | `65535` |
| [`http2_max_frame_size`](/zh/server/setting.html#http2-max-frame-size) | `int` | 单帧载荷上限（字节） | `16384` |
| [`http2_max_header_list_size`](/zh/server/setting.html#http2-max-header-list-size) | `int` | 头列表大小上限（字节） | `4294967295` |
<!-- #endregion http2-http2-max-headers -->

<!-- #region logs-log-file -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`log_file`](/zh/server/setting.html#log-file) | `string` | 日志文件路径 | 未设置 |
| [`log_level`](/zh/server/setting.html#log-level) | `int` | 记录日志的最低级别 | `SWOOLE_LOG_INFO` |
| [`log_date_format`](/zh/server/setting.html#log-date-format) | `string` | 日志时间格式，遵循 `strftime` | `'%F %T'` |
| [`log_date_with_microseconds`](/zh/server/setting.html#log-date-with-microseconds) | `bool` | 在时间中附加微秒 | `false` |
| [`log_rotation`](/zh/server/setting.html#log-rotation) | `int` | 日志轮转周期 | `SWOOLE_LOG_ROTATION_SINGLE` |
| [`display_errors`](/zh/server/setting.html#display-errors) | `bool` | 显示错误信息 | `true` |
| [`print_backtrace_on_error`](/zh/server/setting.html#print-backtrace-on-error) | `bool` | 出错时打印调用栈 | `false` |
| [`debug_mode`](/zh/server/setting.html#debug-mode) | `bool` | 启用调试日志 | `false` |
| [`trace_flags`](/zh/server/setting.html#trace-flags) | `int` | 选择跟踪日志类别的位掩码 | `0` |
<!-- #endregion logs-log-file -->

<!-- #region events-enable-signalfd -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`enable_signalfd`](/zh/server/setting.html#enable-signalfd) | `bool` | 在支持的平台使用 signalfd 处理信号 | 支持时为 `true` |
| [`enable_kqueue`](/zh/server/setting.html#enable-kqueue) | `bool` | 在支持的平台使用 kqueue | `false` |
<!-- #endregion events-enable-signalfd -->

<!-- #region aio-aio-max-wait-time -->
| [`aio_max_wait_time`](/zh/server/setting.html#aio-max-wait-time) | `float` | 触发扩容的任务等待时间（秒） | `0.001` |
| [`aio_max_idle_time`](/zh/server/setting.html#aio-max-idle-time) | `float` | 空闲线程回收时间（秒） | `1` |
<!-- #endregion aio-aio-max-wait-time -->

<!-- #region uring-iouring-entries -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| [`iouring_entries`](/zh/server/setting.html#iouring-entries) | `int` | 提交队列容量，需编译启用 `--enable-iouring` | `8192` |
| [`iouring_workers`](/zh/server/setting.html#iouring-workers) | `int` | 工作线程数，0 使用系统默认值 | `0` |
| [`iouring_flag`](/zh/server/setting.html#iouring-flag) | `int` | 创建队列时使用的标志 | `0` |
<!-- #endregion uring-iouring-entries -->

<!-- #region connection-timeout -->
| `timeout` | `float` | 统一设置连接的读写超时（秒），单项设置优先 | 未设置 |
<!-- @include: @/includes/zh/settings.md#connection-read-timeout -->
<!-- #endregion connection-timeout -->

<!-- #region connection-socket-buffer-size -->
| `socket_buffer_size` | `int` | 请求设置内核收发缓冲区大小（字节），必须大于 `0` | 系统默认（TCP） |
<!-- #endregion connection-socket-buffer-size -->

<!-- #region tls-open-ssl -->
| `open_ssl` | `bool` | 启用 TLS。只有启用后才读取证书等 TLS 配置 | `false` |
<!-- #endregion tls-open-ssl -->

<!-- #region tls-ssl-protocols-http -->
| [`ssl_protocols`](/zh/server/setting.html#ssl-protocols) | `int` | 允许的协议版本掩码，例如 `SWOOLE_SSL_TLSv1_2`。 | `0` |
| [`ssl_cert_file`](/zh/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端证书文件，与私钥配对使用 | 未设置 |
| [`ssl_key_file`](/zh/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端私钥文件 | 未设置 |
<!-- #endregion tls-ssl-protocols-http -->

<!-- #region tls-ssl-passphrase -->
<!-- @include: @/includes/zh/settings.md#tls-key-password -->
| `ssl_host_name` | `string` | 客户端握手时使用的服务器主机名。 | 未设置 |
<!-- #endregion tls-ssl-passphrase -->

<!-- #region tls-ssl-verify-peer -->
| [`ssl_verify_peer`](/zh/server/setting.html#ssl-verify-peer) | `bool` | 验证对端证书。 | `false` |
<!-- #endregion tls-ssl-verify-peer -->

<!-- #region tls-ssl-verify-host -->
| `ssl_verify_host` | `bool` | 客户端校验证书中的主机名，配合 `ssl_verify_peer` 和 `ssl_host_name` 使用。 | 未设置 |
<!-- #endregion tls-ssl-verify-host -->

<!-- #region tls-ssl-compress-http -->
| `ssl_compress` / `ssl_disable_compression` | `bool` | 启用 TLS 压缩，设为 `false` 关闭。两个键含义相同，优先读取 `ssl_compress`。 | `false` |
| `ssl_grease` | `int` | 仅 BoringSSL 支持，`1` 启用 TLS GREASE | `0` |
<!-- #endregion tls-ssl-compress-http -->

<!-- #region packet-package-eof-tcp_udp -->
| [`package_eof`](/zh/server/setting.html#package-eof) | `string` | 指定包结束符 | 未设置 |
<!-- #endregion packet-package-eof-tcp_udp -->

<!-- #region packet-package-body-offset-tcp_udp -->
| [`package_body_offset`](/zh/server/setting.html#package-body-offset-package-body-start) | `int` | 正文相对包头的偏移量，单位为字节 | `0` |
<!-- #endregion packet-package-body-offset-tcp_udp -->

<!-- #region packet-open-fastcgi-protocol -->
| `open_fastcgi_protocol` | `bool` | 按 FastCGI 记录头解析包长。 | `false` |
| [`open_http2_protocol`](/zh/server/setting.html#open-http2-protocol) | `bool` | 设置底层套接字的 HTTP/2 标志。需要发送 HTTP/2 请求时请使用 [HTTP/2 客户端](/zh/client/http2.html)。 | `false` |
<!-- #endregion packet-open-fastcgi-protocol -->

<!-- #region connection-bind-address -->
| `bind_address` | `string` | 绑定本地 IP 地址 | 未设置 |
| `bind_port` | `int` | 本地端口，0 表示由系统分配 | `0` |
<!-- #endregion connection-bind-address -->

<!-- #region tcp-nodelay -->
| `open_tcp_nodelay` | `bool` | 启用 TCP_NODELAY，关闭 Nagle 算法 | `true` |
<!-- #endregion tcp-nodelay -->

<!-- #region proxy-socks5-host -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `socks5_host` | `string` | SOCKS5 代理地址 | 未设置 |
| `socks5_port` | `int` | SOCKS5 代理端口 | 未设置 |
| `socks5_username` | `string` | SOCKS5 用户名 | 未设置 |
| `socks5_password` | `string` | SOCKS5 密码 | 未设置 |
| `http_proxy_host` | `string` | HTTP 代理地址 | 未设置 |
| `http_proxy_port` | `int` | HTTP 代理端口 | 未设置 |
| `http_proxy_username` / `http_proxy_user` | `string` | HTTP 代理用户名，优先使用 `http_proxy_username` | 未设置 |
| `http_proxy_password` | `string` | HTTP 代理密码。 | 未设置 |
<!-- #endregion proxy-socks5-host -->

<!-- #region tls-ssl-verify-peer-sync -->
| [`ssl_verify_peer`](/zh/server/setting.html#ssl-verify-peer) | `bool` | 验证对端证书。 | `false` |
| [`ssl_cafile`](/zh/server/setting.html#ssl-cafile) | `string` | 验证对端证书的 CA 文件 | 未设置 |
| [`ssl_capath`](/zh/server/setting.html#ssl-capath) | `string` | 存放 CA 证书的哈希目录 | 未设置 |
| [`ssl_verify_depth`](/zh/server/setting.html#ssl-verify-depth) | `int` | 证书链的最大验证深度。 | 依赖库默认值 |
| [`ssl_allow_self_signed`](/zh/server/setting.html#ssl-allow-self-signed) | `bool` | 是否允许自签名证书。 | `false` |
| [`ssl_ciphers`](/zh/server/setting.html#ssl-ciphers) | `string` | TLS 密码套件列表 | 依赖库默认值 |
<!-- #endregion tls-ssl-verify-peer-sync -->

<!-- #region tls-ssl-compress-sync -->
| `ssl_compress` | `bool` | 启用 TLS 压缩，设为 `false` 关闭 | `false` |
<!-- #endregion tls-ssl-compress-sync -->

<!-- #region connection-timeout-tcp_udp -->
| `timeout` | `float` | 统一设置 DNS、连接、读写超时（秒），`0` 不修改套接字超时 | 未设置 |
<!-- #endregion connection-timeout-tcp_udp -->

<!-- #region connection-connect-timeout -->
| `connect_timeout` | `float` | 连接超时（秒） | `10` |
<!-- #endregion connection-connect-timeout -->

<!-- #region connection-read-timeout -->
| `read_timeout` | `float` | 读取超时（秒） | `60` |
| `write_timeout` | `float` | 写入超时（秒） | `60` |
<!-- #endregion connection-read-timeout -->

<!-- #region h2-http2-max-buffered-response-bytes -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `http2_max_buffered_response_bytes` | `int` | 上传请求体期间可暂存的响应字节数上限，必须大于 `0` | `67108864` |
| `package_max_length` | `int` | 底层接收单个 HTTP/2 帧的长度上限（字节），包含 9 字节帧头 | `2097152` |
<!-- #endregion h2-http2-max-buffered-response-bytes -->

<!-- #region scheduler-dns-cache-expire -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `dns_cache_expire` | `int` | DNS 缓存有效期，单位为秒。 | `60` |
| `dns_cache_capacity` | `int` | DNS 缓存容量，设为 `0` 可禁用缓存。 | `1000` |
| `exit_condition` | `callable` | 无参数回调。事件循环满足默认退出条件后调用，返回 `false` 可阻止本次退出。 | 未设置 |
<!-- #endregion scheduler-dns-cache-expire -->

<!-- #region global-socket-buffer-size -->
| [`socket_buffer_size`](/zh/server/setting.html#socket-buffer-size) | `int` | 默认套接字缓冲区大小（字节） | `8388608` |
<!-- #endregion global-socket-buffer-size -->

<!-- #region packet-methods -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-eof -->
<!-- @include: @/includes/zh/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-body-offset -->
<!-- @include: @/includes/zh/settings.md#packet-package-length-func -->
<!-- @include: @/includes/zh/settings.md#packet-open-http2-protocol -->
<!-- #endregion packet-methods -->

<!-- #region tls-methods -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#tls-ssl-protocols -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-compress -->
<!-- #endregion tls-methods -->

<!-- #region tls-http -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-http -->

<!-- #region packet-tcp-udp -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/zh/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/zh/settings.md#packet-package-length-func -->
<!-- @include: @/includes/zh/settings.md#packet-open-fastcgi-protocol -->
<!-- #endregion packet-tcp-udp -->

<!-- #region connection-sync -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh/settings.md#connection-classic-buffer -->
<!-- @include: @/includes/zh/settings.md#tcp-nodelay -->
<!-- #endregion connection-sync -->

<!-- #region packet-sync -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/zh/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/zh/settings.md#packet-package-length-func -->
<!-- #endregion packet-sync -->

<!-- #region tls-sync -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-peer-sync -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-compress-sync -->
<!-- #endregion tls-sync -->

<!-- #region connection-tcp-udp -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#connection-timeout-tcp_udp -->
<!-- @include: @/includes/zh/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/zh/settings.md#connection-read-timeout -->
<!-- @include: @/includes/zh/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/zh/settings.md#tcp-nodelay -->
<!-- #endregion connection-tcp-udp -->

<!-- #region global-coroutine-api -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#global-dns-server -->
<!-- @include: @/includes/zh/settings.md#global-socket-buffer-size -->
<!-- #endregion global-coroutine-api -->

<!-- #region http2-coroutine-api -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#http2-http2-max-headers -->
<!-- #endregion http2-coroutine-api -->

<!-- #region connection-classic-buffer -->
| `socket_buffer_size` | `int` | 套接字缓冲区大小（字节），可通过全局配置修改 | `8388608` |
<!-- #endregion connection-classic-buffer -->

<!-- #region connection-http-client -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `timeout` | `float` | HTTP 响应等待时间（秒），同时设置底层套接字超时 | 未设置 |
<!-- @include: @/includes/zh/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/zh/settings.md#connection-read-timeout -->
<!-- @include: @/includes/zh/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/zh/settings.md#tcp-nodelay -->
<!-- #endregion connection-http-client -->

<!-- #region tls-key-password -->
| `ssl_passphrase` | `string` | 解密私钥使用的口令。 | 未设置 |
<!-- #endregion tls-key-password -->

<!-- #region tls-coroutine-server -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh/settings.md#tls-key-password -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-coroutine-server -->

<!-- #region tls-socket -->
| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-socket -->

<!-- #region service-registration -->
监听通配地址时请指定可访问的地址。详见[服务注册与心跳](/zh/name_resolver/registration.html)。

| 配置项 | 类型 | 说明 | 默认值 |
|:---|:---|:---|:---|
| `service_name` | `string` | 非空服务名，设置后启用注册 | 未设置 |
| `service_resolver` | `Swoole\NameResolver` | 注册使用的解析器。省略时 `name_resolver` 中必须恰好有一个匹配项 | 未设置 |
| `name_resolver` | `array` | 未指定 `service_resolver` 时用于匹配服务名的解析器列表 | 协程配置 |
| `service_address` | `string` | 客户端可访问的服务地址 | 监听值 |
| `service_port` | `int` | 注册端口，范围为 `1` 至 `65535` | 监听端口 |
| `service_options` | `array` | 传给解析器的注册选项 | `[]` |
| `service_heartbeat_interval` | `float` | 续约间隔（秒），大于 `0` 且不超过 `86400` | `5.0` |

**示例**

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
