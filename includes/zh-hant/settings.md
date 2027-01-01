<!-- #region coro-max-coroutine -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`max_coroutine` / `max_coro_num`](/zh-hant/server/setting.html#max-coroutine-max-coro-num) | `int` | 同時存在的協程數上限 | `100000` |
| [`c_stack_size` / `stack_size`](/zh-hant/server/setting.html#c-stack-size-stack-size) | `int` | 每個協程的 C 棧大小（字節） | `2097152` |
| [`enable_deadlock_check`](/zh-hant/server/setting.html#enable-deadlock-check) | `bool` | 退出時檢測協程死鎖 | `true` |
| [`enable_preemptive_scheduler`](/zh-hant/server/setting.html#enable-preemptive-scheduler) | `bool` | 啟用搶占式調度 | `false` |
| [`hook_flags`](/zh-hant/server/setting.html#hook-flags) | `int` | 需要協程化的阻塞函數類別掩碼 | `0` |
| [`name_resolver`](/zh-hant/server/setting.html#name-resolver) | `array` | 按順序嘗試的名字解析器對象數組 | `[]` |
<!-- #endregion coro-max-coroutine -->

<!-- #region network-backlog -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`backlog`](/zh-hant/server/setting.html#backlog) | `int` | 等待接受的連接隊列長度 | `512` |
| [`open_tcp_nodelay`](/zh-hant/server/setting.html#open-tcp-nodelay) | `bool` | 禁用 Nagle 算法 | `false` |
| [`open_tcp_keepalive`](/zh-hant/server/setting.html#open-tcp-keepalive) | `bool` | 啟用 TCP 保活探測 | `false` |
| [`tcp_keepidle`](/zh-hant/server/setting.html#tcp-keepidle) | `int` | 開始保活探測前的空閑秒數 | `3600` |
| [`tcp_keepinterval`](/zh-hant/server/setting.html#tcp-keepinterval) | `int` | 保活探測間隔（秒） | `60` |
| [`tcp_keepcount`](/zh-hant/server/setting.html#tcp-keepcount) | `int` | 斷開連接前的探測次數 | `5` |
| [`tcp_defer_accept`](/zh-hant/server/setting.html#tcp-defer-accept) | `int` | 延遲接受連接的秒數 | `0` |
| [`tcp_user_timeout`](/zh-hant/server/setting.html#tcp-user-timeout) | `int` | 數據未確認時的超時（毫秒） | `0` |
| [`tcp_fastopen`](/zh-hant/server/setting.html#tcp-fastopen) | `bool` | 啟用 TCP Fast Open | `false` |
| [`heartbeat_idle_time`](/zh-hant/server/setting.html#heartbeat-idle-time) | `int` | 心跳檢查允許的最長未收包時間（秒）。只設置檢查間隔時取間隔的兩倍 | `0` |
| [`max_idle_time`](/zh-hant/server/setting.html#max-idle-time) | `float` | 連接讀寫空閑超時（秒），支持小數。省略時不啟動計時器 | `0` |
| [`kernel_socket_recv_buffer_size`](/zh-hant/server/setting.html#kernel-socket-recv-buffer-size) | `int` | 內核接收緩沖區大小（字節） | 系統默認 |
| [`kernel_socket_send_buffer_size`](/zh-hant/server/setting.html#kernel-socket-send-buffer-size) | `int` | 內核發送緩沖區大小（字節） | 系統默認 |
| [`socket_buffer_size`](/zh-hant/server/setting.html#socket-buffer-size) | `int` | 套接字緩沖區大小（字節） | `8388608` |
<!-- #endregion network-backlog -->

<!-- #region buffers-buffer-high-watermark -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`buffer_high_watermark`](/zh-hant/server/setting.html#buffer-high-watermark) | `int` | 觸發 `BufferFull` 的字節數。設為 `0` 時取發送緩沖區的 80% | `0` |
| [`buffer_low_watermark`](/zh-hant/server/setting.html#buffer-low-watermark) | `int` | 緩沖區回落後觸發 `BufferEmpty` 的閾值（字節） | `0` |
<!-- #endregion buffers-buffer-high-watermark -->

<!-- #region protocol-open-http-protocol -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`open_http_protocol`](/zh-hant/server/setting.html#open-http-protocol) | `bool` | 解析 HTTP 請求 | 按服務器類型 |
| [`open_websocket_protocol`](/zh-hant/server/setting.html#open-websocket-protocol) | `bool` | 處理 WebSocket 握手和數據幀 | 按服務器類型 |
| [`open_redis_protocol`](/zh-hant/server/setting.html#open-redis-protocol) | `bool` | 解析 Redis 協議 | 按服務器類型 |
<!-- #endregion protocol-open-http-protocol -->

<!-- #region packet-open-eof-check -->
| [`open_eof_check`](/zh-hant/server/setting.html#open-eof-check) | `bool` | 檢查收到的數據是否以 `package_eof` 結尾 | `false` |
| [`open_eof_split`](/zh-hant/server/setting.html#open-eof-split) | `bool` | 根據結束符拆分連續的數據包 | `false` |
<!-- #endregion packet-open-eof-check -->

<!-- #region packet-package-eof -->
| [`package_eof`](/zh-hant/server/setting.html#package-eof) | `string` | 指定包結束符 | `"\r\n\r\n"` |
<!-- #endregion packet-package-eof -->

<!-- #region packet-open-length-check -->
| [`open_length_check`](/zh-hant/server/setting.html#open-length-check) | `bool` | 根據長度字段判斷數據包是否完整 | `false` |
| [`package_length_type`](/zh-hant/server/setting.html#package-length-type) | `string` | 長度字段的格式，`N` 表示網絡字節序的 32 位無符號整數 | `'N'` |
| [`package_length_offset`](/zh-hant/server/setting.html#package-length-offset) | `int` | 長度字段相對包頭的偏移量，單位為字節 | `0` |
<!-- #endregion packet-open-length-check -->

<!-- #region packet-package-body-offset -->
| [`package_body_offset` / `package_body_start`](/zh-hant/server/setting.html#package-body-offset-package-body-start) | `int` | 正文相對包頭的偏移量，單位為字節 | `4` |
<!-- #endregion packet-package-body-offset -->

<!-- #region packet-package-length-func -->
| [`package_length_func`](/zh-hant/server/setting.html#package-length-func) | `callable` | 自定義長度解析函數，接收已緩沖的字節串，返回完整包長。返回 `0` 表示還需數據，負數表示格式錯誤 | 未設置 |
| [`package_max_length`](/zh-hant/server/setting.html#package-max-length) | `int` | 協議允許的最大包長，單位為字節，包含包頭或結束符 | `2097152` |
| [`open_mqtt_protocol`](/zh-hant/server/setting.html#open-mqtt-protocol) | `bool` | 按 MQTT 報文長度收包 | `false` |
<!-- #endregion packet-package-length-func -->

<!-- #region packet-open-http2-protocol -->
| [`open_http2_protocol`](/zh-hant/server/setting.html#open-http2-protocol) | `bool` | 解析 HTTP/2 請求 | 按服務器類型 |
<!-- #endregion packet-open-http2-protocol -->

<!-- #region tls-ssl-protocols -->
| [`ssl_protocols`](/zh-hant/server/setting.html#ssl-protocols) | `int` | 允許的協議版本掩碼，例如 `SWOOLE_SSL_TLSv1_2`。 | `0` |
| [`ssl_cert_file`](/zh-hant/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端證書文件，與私鑰配對使用 | 未設置 |
| [`ssl_key_file`](/zh-hant/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端私鑰文件 | 未設置 |
| [`ssl_verify_peer`](/zh-hant/server/setting.html#ssl-verify-peer) | `bool` | 驗證對端證書。 | `false` |
<!-- #endregion tls-ssl-protocols -->

<!-- #region tls-ssl-client-cert-file -->
| [`ssl_client_cert_file`](/zh-hant/server/setting.html#ssl-client-cert-file) | `string` | 服務端驗證客戶端證書時使用的 CA 文件。客戶端提供自身證書請用 `ssl_cert_file`。 | 未設置 |
<!-- #endregion tls-ssl-client-cert-file -->

<!-- #region tls-ssl-cafile -->
| [`ssl_cafile`](/zh-hant/server/setting.html#ssl-cafile) | `string` | 驗證對端證書的 CA 文件 | 未設置 |
| [`ssl_capath`](/zh-hant/server/setting.html#ssl-capath) | `string` | 存放 CA 證書的哈希目錄 | 未設置 |
| [`ssl_verify_depth`](/zh-hant/server/setting.html#ssl-verify-depth) | `int` | 證書鏈的最大驗證深度。 | 依賴庫默認值 |
| [`ssl_allow_self_signed`](/zh-hant/server/setting.html#ssl-allow-self-signed) | `bool` | 是否允許自簽名證書。 | `false` |
| [`ssl_ciphers`](/zh-hant/server/setting.html#ssl-ciphers) | `string` | TLS 密碼套件列表 | 依賴庫默認值 |
<!-- #endregion tls-ssl-cafile -->

<!-- #region tls-ssl-ecdh-curve -->
| [`ssl_ecdh_curve`](/zh-hant/server/setting.html#ssl-ecdh-curve) | `string` | ECDH 曲線名稱 | 依賴庫默認值 |
<!-- #endregion tls-ssl-ecdh-curve -->

<!-- #region tls-ssl-compress -->
| [`ssl_compress`](/zh-hant/server/setting.html#ssl-compress) | `bool` | 啟用 TLS 壓縮，設為 `false` 關閉 | `false` |
| [`ssl_dhparam`](/zh-hant/server/setting.html#ssl-dhparam) | `string` | DH 參數文件 | 未設置 |
| [`ssl_prefer_server_ciphers`](/zh-hant/server/setting.html#ssl-prefer-server-ciphers) | `bool` | 優先采用服務端的密碼套件順序 | `true` |
| [`ssl_sni_certs`](/zh-hant/server/setting.html#ssl-sni-certs) | `array` | 按 SNI 主機名選擇證書和私鑰 | `[]` |
<!-- #endregion tls-ssl-compress -->

<!-- #region parse-http-parse-cookie -->
| [`http_parse_cookie`](/zh-hant/server/setting.html#http-parse-cookie) | `bool` | 解析 Cookie | `true` |
| [`http_parse_post`](/zh-hant/server/setting.html#http-parse-post) | `bool` | 解析表單數據 | `true` |
| [`http_parse_files`](/zh-hant/server/setting.html#http-parse-files) | `bool` | 解析上傳文件的數組字段 | `false` |
| [`upload_tmp_dir`](/zh-hant/server/setting.html#upload-tmp-dir) | `string` | 上傳文件臨時目錄 | `'/tmp'` |
<!-- #endregion parse-http-parse-cookie -->

<!-- #region compress-http-compression -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`http_compression`](/zh-hant/server/setting.html#http-compression) | `bool` | 編譯支持時壓縮 HTTP 響應 | `true` |
| [`http_compression_preferred`](/zh-hant/server/setting.html#http-compression-preferred) | `int` | 客戶端給出相同權重時優先使用的壓縮方式（`v6.4.0`） | `SWOOLE_HTTP_COMPRESS_NONE` |
| [`http_compression_level` / `compression_level` / `http_gzip_level`](/zh-hant/server/setting.html#http-compression-level-compression-level-http-gzip-level) | `int` | 壓縮級別 | `1` |
| [`http_compression_min_length` / `compression_min_length`](/zh-hant/server/setting.html#http-compression-min-length-compression-min-length) | `int` | 啟用壓縮的最小響應長度（字節） | `20` |
| [`http_compression_types` / `compression_types`](/zh-hant/server/setting.html#http-compression-types-compression-types) | `array` | 限定可壓縮的 MIME 類型 | 未設置 |
<!-- #endregion compress-http-compression -->

<!-- #region static-enable-static-handler -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`enable_static_handler`](/zh-hant/server/setting.html#enable-static-handler) | `bool` | 啟用靜態文件服務 | `false` |
| [`document_root`](/zh-hant/server/setting.html#document-root) | `string` | 靜態文件根目錄的絕對路徑 | 未設置 |
| [`static_handler_locations`](/zh-hant/server/setting.html#static-handler-locations) | `array` | 靜態資源 URL 前綴列表 | `[]` |
| [`url_rewrite_rules`](/zh-hant/server/setting.html#url-rewrite-rules) | `array` | URL 重寫規則 | `[]` |
| [`http_autoindex`](/zh-hant/server/setting.html#http-autoindex) | `bool` | 允許顯示目錄列表 | `false` |
| [`http_index_files`](/zh-hant/server/setting.html#http-index-files) | `array` | 按順序查找的目錄首頁文件名 | `[]` |
<!-- #endregion static-enable-static-handler -->

<!-- #region ws-control-frames -->
| [`open_websocket_ping_frame`](/zh-hant/server/setting.html#open-websocket-ping-frame) | `bool` | 將 Ping 幀交給應用處理 | `false` |
| [`open_websocket_pong_frame`](/zh-hant/server/setting.html#open-websocket-pong-frame) | `bool` | 將 Pong 幀交給應用處理 | `false` |
| [`open_websocket_close_frame`](/zh-hant/server/setting.html#open-websocket-close-frame) | `bool` | 將 Close 幀交給應用處理 | `false` |
<!-- #endregion ws-control-frames -->

<!-- #region global-dns-server -->
| [`dns_server`](/zh-hant/server/setting.html#dns-server) | `string` | DNS 服務器地址 | 系統默認 |
| [`dns_edns`](/zh-hant/server/setting.html#dns-edns) | `bool` | 是否啟用 EDNS（c-ares，`v6.4.0`） | 依賴庫默認值 |
| [`socket_dns_timeout`](/zh-hant/server/setting.html#socket-dns-timeout) | `float` | 域名解析超時（秒） | `60` |
| [`socket_connect_timeout`](/zh-hant/server/setting.html#socket-connect-timeout) | `float` | 連接超時（秒） | `10` |
| [`socket_timeout`](/zh-hant/server/setting.html#socket-timeout) | `float` | 統一設置讀寫超時（秒），優先於單項設置 | 未設置 |
| [`socket_read_timeout` / `socket_recv_timeout`](/zh-hant/server/setting.html#socket-read-timeout-socket-recv-timeout) | `float` | 讀取超時（秒） | `60` |
| [`socket_write_timeout` / `socket_send_timeout`](/zh-hant/server/setting.html#socket-write-timeout-socket-send-timeout) | `float` | 寫入超時（秒） | `60` |
<!-- #endregion global-dns-server -->

<!-- #region http2-http2-max-headers -->
| [`http2_max_headers`](/zh-hant/server/setting.html#http2-max-headers) | `int` | 頭字段數量上限 | `1000` |
| [`http2_header_table_size`](/zh-hant/server/setting.html#http2-header-table-size) | `int` | HPACK 動態表大小（字節） | `4096` |
| [`http2_enable_push`](/zh-hant/server/setting.html#http2-enable-push) | `int` | HTTP/2 推送設置，`0` 禁用，`1` 啟用 | `0` |
| [`http2_max_concurrent_streams`](/zh-hant/server/setting.html#http2-max-concurrent-streams) | `int` | 每個連接的並發流數量上限 | `128` |
| [`http2_init_window_size`](/zh-hant/server/setting.html#http2-init-window-size) | `int` | 流的初始窗口大小（字節） | `65535` |
| [`http2_max_frame_size`](/zh-hant/server/setting.html#http2-max-frame-size) | `int` | 單幀載荷上限（字節） | `16384` |
| [`http2_max_header_list_size`](/zh-hant/server/setting.html#http2-max-header-list-size) | `int` | 頭列表大小上限（字節） | `4294967295` |
<!-- #endregion http2-http2-max-headers -->

<!-- #region logs-log-file -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`log_file`](/zh-hant/server/setting.html#log-file) | `string` | 日志文件路徑 | 未設置 |
| [`log_level`](/zh-hant/server/setting.html#log-level) | `int` | 記錄日志的最低級別 | `SWOOLE_LOG_INFO` |
| [`log_date_format`](/zh-hant/server/setting.html#log-date-format) | `string` | 日志時間格式，遵循 `strftime` | `'%F %T'` |
| [`log_date_with_microseconds`](/zh-hant/server/setting.html#log-date-with-microseconds) | `bool` | 在時間中附加微秒 | `false` |
| [`log_rotation`](/zh-hant/server/setting.html#log-rotation) | `int` | 日志輪轉周期 | `SWOOLE_LOG_ROTATION_SINGLE` |
| [`display_errors`](/zh-hant/server/setting.html#display-errors) | `bool` | 顯示錯誤信息 | `true` |
| [`print_backtrace_on_error`](/zh-hant/server/setting.html#print-backtrace-on-error) | `bool` | 出錯時打印調用棧 | `false` |
| [`debug_mode`](/zh-hant/server/setting.html#debug-mode) | `bool` | 啟用調試日志 | `false` |
| [`trace_flags`](/zh-hant/server/setting.html#trace-flags) | `int` | 選擇跟蹤日志類別的位掩碼 | `0` |
<!-- #endregion logs-log-file -->

<!-- #region events-enable-signalfd -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`enable_signalfd`](/zh-hant/server/setting.html#enable-signalfd) | `bool` | 在支持的平臺使用 signalfd 處理信號 | 支持時為 `true` |
| [`enable_kqueue`](/zh-hant/server/setting.html#enable-kqueue) | `bool` | 在支持的平臺使用 kqueue | `false` |
<!-- #endregion events-enable-signalfd -->

<!-- #region aio-aio-max-wait-time -->
| [`aio_max_wait_time`](/zh-hant/server/setting.html#aio-max-wait-time) | `float` | 觸發擴容的任務等待時間（秒） | `0.001` |
| [`aio_max_idle_time`](/zh-hant/server/setting.html#aio-max-idle-time) | `float` | 空閑線程回收時間（秒） | `1` |
<!-- #endregion aio-aio-max-wait-time -->

<!-- #region uring-iouring-entries -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| [`iouring_entries`](/zh-hant/server/setting.html#iouring-entries) | `int` | 提交隊列容量，需編譯啟用 `--enable-iouring` | `8192` |
| [`iouring_workers`](/zh-hant/server/setting.html#iouring-workers) | `int` | 工作線程數，0 使用系統默認值 | `0` |
| [`iouring_flag`](/zh-hant/server/setting.html#iouring-flag) | `int` | 創建隊列時使用的標志 | `0` |
<!-- #endregion uring-iouring-entries -->

<!-- #region connection-timeout -->
| `timeout` | `float` | 統一設置連接的讀寫超時（秒），單項設置優先 | 未設置 |
<!-- @include: @/includes/zh-hant/settings.md#connection-read-timeout -->
<!-- #endregion connection-timeout -->

<!-- #region connection-socket-buffer-size -->
| `socket_buffer_size` | `int` | 請求設置內核收發緩沖區大小（字節），必須大於 `0` | 系統默認（TCP） |
<!-- #endregion connection-socket-buffer-size -->

<!-- #region tls-open-ssl -->
| `open_ssl` | `bool` | 啟用 TLS。只有啟用後才讀取證書等 TLS 配置 | `false` |
<!-- #endregion tls-open-ssl -->

<!-- #region tls-ssl-protocols-http -->
| [`ssl_protocols`](/zh-hant/server/setting.html#ssl-protocols) | `int` | 允許的協議版本掩碼，例如 `SWOOLE_SSL_TLSv1_2`。 | `0` |
| [`ssl_cert_file`](/zh-hant/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端證書文件，與私鑰配對使用 | 未設置 |
| [`ssl_key_file`](/zh-hant/server/setting.html#ssl-cert-file-ssl-key-file) | `string` | 本端私鑰文件 | 未設置 |
<!-- #endregion tls-ssl-protocols-http -->

<!-- #region tls-ssl-passphrase -->
<!-- @include: @/includes/zh-hant/settings.md#tls-key-password -->
| `ssl_host_name` | `string` | 客戶端握手時使用的服務器主機名。 | 未設置 |
<!-- #endregion tls-ssl-passphrase -->

<!-- #region tls-ssl-verify-peer -->
| [`ssl_verify_peer`](/zh-hant/server/setting.html#ssl-verify-peer) | `bool` | 驗證對端證書。 | `false` |
<!-- #endregion tls-ssl-verify-peer -->

<!-- #region tls-ssl-verify-host -->
| `ssl_verify_host` | `bool` | 客戶端校驗證書中的主機名，配合 `ssl_verify_peer` 和 `ssl_host_name` 使用。 | 未設置 |
<!-- #endregion tls-ssl-verify-host -->

<!-- #region tls-ssl-compress-http -->
| `ssl_compress` / `ssl_disable_compression` | `bool` | 啟用 TLS 壓縮，設為 `false` 關閉。兩個鍵含義相同，優先讀取 `ssl_compress`。 | `false` |
| `ssl_grease` | `int` | 僅 BoringSSL 支持，`1` 啟用 TLS GREASE | `0` |
<!-- #endregion tls-ssl-compress-http -->

<!-- #region packet-package-eof-tcp_udp -->
| [`package_eof`](/zh-hant/server/setting.html#package-eof) | `string` | 指定包結束符 | 未設置 |
<!-- #endregion packet-package-eof-tcp_udp -->

<!-- #region packet-package-body-offset-tcp_udp -->
| [`package_body_offset`](/zh-hant/server/setting.html#package-body-offset-package-body-start) | `int` | 正文相對包頭的偏移量，單位為字節 | `0` |
<!-- #endregion packet-package-body-offset-tcp_udp -->

<!-- #region packet-open-fastcgi-protocol -->
| `open_fastcgi_protocol` | `bool` | 按 FastCGI 記錄頭解析包長。 | `false` |
| [`open_http2_protocol`](/zh-hant/server/setting.html#open-http2-protocol) | `bool` | 設置底層套接字的 HTTP/2 標志。需要發送 HTTP/2 請求時請使用 [HTTP/2 客戶端](/zh-hant/client/http2.html)。 | `false` |
<!-- #endregion packet-open-fastcgi-protocol -->

<!-- #region connection-bind-address -->
| `bind_address` | `string` | 綁定本地 IP 地址 | 未設置 |
| `bind_port` | `int` | 本地端口，0 表示由系統分配 | `0` |
<!-- #endregion connection-bind-address -->

<!-- #region tcp-nodelay -->
| `open_tcp_nodelay` | `bool` | 啟用 TCP_NODELAY，關閉 Nagle 算法 | `true` |
<!-- #endregion tcp-nodelay -->

<!-- #region proxy-socks5-host -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `socks5_host` | `string` | SOCKS5 代理地址 | 未設置 |
| `socks5_port` | `int` | SOCKS5 代理端口 | 未設置 |
| `socks5_username` | `string` | SOCKS5 用戶名 | 未設置 |
| `socks5_password` | `string` | SOCKS5 密碼 | 未設置 |
| `http_proxy_host` | `string` | HTTP 代理地址 | 未設置 |
| `http_proxy_port` | `int` | HTTP 代理端口 | 未設置 |
| `http_proxy_username` / `http_proxy_user` | `string` | HTTP 代理用戶名，優先使用 `http_proxy_username` | 未設置 |
| `http_proxy_password` | `string` | HTTP 代理密碼。 | 未設置 |
<!-- #endregion proxy-socks5-host -->

<!-- #region tls-ssl-verify-peer-sync -->
| [`ssl_verify_peer`](/zh-hant/server/setting.html#ssl-verify-peer) | `bool` | 驗證對端證書。 | `false` |
| [`ssl_cafile`](/zh-hant/server/setting.html#ssl-cafile) | `string` | 驗證對端證書的 CA 文件 | 未設置 |
| [`ssl_capath`](/zh-hant/server/setting.html#ssl-capath) | `string` | 存放 CA 證書的哈希目錄 | 未設置 |
| [`ssl_verify_depth`](/zh-hant/server/setting.html#ssl-verify-depth) | `int` | 證書鏈的最大驗證深度。 | 依賴庫默認值 |
| [`ssl_allow_self_signed`](/zh-hant/server/setting.html#ssl-allow-self-signed) | `bool` | 是否允許自簽名證書。 | `false` |
| [`ssl_ciphers`](/zh-hant/server/setting.html#ssl-ciphers) | `string` | TLS 密碼套件列表 | 依賴庫默認值 |
<!-- #endregion tls-ssl-verify-peer-sync -->

<!-- #region tls-ssl-compress-sync -->
| `ssl_compress` | `bool` | 啟用 TLS 壓縮，設為 `false` 關閉 | `false` |
<!-- #endregion tls-ssl-compress-sync -->

<!-- #region connection-timeout-tcp_udp -->
| `timeout` | `float` | 統一設置 DNS、連接、讀寫超時（秒），`0` 不修改套接字超時 | 未設置 |
<!-- #endregion connection-timeout-tcp_udp -->

<!-- #region connection-connect-timeout -->
| `connect_timeout` | `float` | 連接超時（秒） | `10` |
<!-- #endregion connection-connect-timeout -->

<!-- #region connection-read-timeout -->
| `read_timeout` | `float` | 讀取超時（秒） | `60` |
| `write_timeout` | `float` | 寫入超時（秒） | `60` |
<!-- #endregion connection-read-timeout -->

<!-- #region h2-http2-max-buffered-response-bytes -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `http2_max_buffered_response_bytes` | `int` | 上傳請求體期間可暫存的響應字節數上限，必須大於 `0` | `67108864` |
| `package_max_length` | `int` | 底層接收單個 HTTP/2 幀的長度上限（字節），包含 9 字節幀頭 | `2097152` |
<!-- #endregion h2-http2-max-buffered-response-bytes -->

<!-- #region scheduler-dns-cache-expire -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `dns_cache_expire` | `int` | DNS 緩存有效期，單位為秒。 | `60` |
| `dns_cache_capacity` | `int` | DNS 緩存容量，設為 `0` 可禁用緩存。 | `1000` |
| `exit_condition` | `callable` | 無參數回調。事件循環滿足默認退出條件後調用，返回 `false` 可阻止本次退出。 | 未設置 |
<!-- #endregion scheduler-dns-cache-expire -->

<!-- #region global-socket-buffer-size -->
| [`socket_buffer_size`](/zh-hant/server/setting.html#socket-buffer-size) | `int` | 默認套接字緩沖區大小（字節） | `8388608` |
<!-- #endregion global-socket-buffer-size -->

<!-- #region packet-methods -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-eof -->
<!-- @include: @/includes/zh-hant/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-body-offset -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-length-func -->
<!-- @include: @/includes/zh-hant/settings.md#packet-open-http2-protocol -->
<!-- #endregion packet-methods -->

<!-- #region tls-methods -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-protocols -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-compress -->
<!-- #endregion tls-methods -->

<!-- #region tls-http -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-http -->

<!-- #region packet-tcp-udp -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/zh-hant/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-length-func -->
<!-- @include: @/includes/zh-hant/settings.md#packet-open-fastcgi-protocol -->
<!-- #endregion packet-tcp-udp -->

<!-- #region connection-sync -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh-hant/settings.md#connection-classic-buffer -->
<!-- @include: @/includes/zh-hant/settings.md#tcp-nodelay -->
<!-- #endregion connection-sync -->

<!-- #region packet-sync -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#packet-open-eof-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-eof-tcp_udp -->
<!-- @include: @/includes/zh-hant/settings.md#packet-open-length-check -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-body-offset-tcp_udp -->
<!-- @include: @/includes/zh-hant/settings.md#packet-package-length-func -->
<!-- #endregion packet-sync -->

<!-- #region tls-sync -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-peer-sync -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-compress-sync -->
<!-- #endregion tls-sync -->

<!-- #region connection-tcp-udp -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#connection-timeout-tcp_udp -->
<!-- @include: @/includes/zh-hant/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/zh-hant/settings.md#connection-read-timeout -->
<!-- @include: @/includes/zh-hant/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh-hant/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/zh-hant/settings.md#tcp-nodelay -->
<!-- #endregion connection-tcp-udp -->

<!-- #region global-coroutine-api -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#global-dns-server -->
<!-- @include: @/includes/zh-hant/settings.md#global-socket-buffer-size -->
<!-- #endregion global-coroutine-api -->

<!-- #region http2-coroutine-api -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#http2-http2-max-headers -->
<!-- #endregion http2-coroutine-api -->

<!-- #region connection-classic-buffer -->
| `socket_buffer_size` | `int` | 套接字緩沖區大小（字節），可通過全局配置修改 | `8388608` |
<!-- #endregion connection-classic-buffer -->

<!-- #region connection-http-client -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `timeout` | `float` | HTTP 響應等待時間（秒），同時設置底層套接字超時 | 未設置 |
<!-- @include: @/includes/zh-hant/settings.md#connection-connect-timeout -->
<!-- @include: @/includes/zh-hant/settings.md#connection-read-timeout -->
<!-- @include: @/includes/zh-hant/settings.md#connection-bind-address -->
<!-- @include: @/includes/zh-hant/settings.md#connection-socket-buffer-size -->
<!-- @include: @/includes/zh-hant/settings.md#tcp-nodelay -->
<!-- #endregion connection-http-client -->

<!-- #region tls-key-password -->
| `ssl_passphrase` | `string` | 解密私鑰使用的口令。 | 未設置 |
<!-- #endregion tls-key-password -->

<!-- #region tls-coroutine-server -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh-hant/settings.md#tls-key-password -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-coroutine-server -->

<!-- #region tls-socket -->
| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
<!-- @include: @/includes/zh-hant/settings.md#tls-open-ssl -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-protocols-http -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-passphrase -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-peer -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-verify-host -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-client-cert-file -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-cafile -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-ecdh-curve -->
<!-- @include: @/includes/zh-hant/settings.md#tls-ssl-compress-http -->
<!-- #endregion tls-socket -->

<!-- #region service-registration -->
監聽通配地址時請指定可訪問的地址。詳見[服務注冊與心跳](/zh-hant/name_resolver/registration.html)。

| 配置項 | 類型 | 說明 | 默認值 |
|:---|:---|:---|:---|
| `service_name` | `string` | 非空服務名，設置後啟用注冊 | 未設置 |
| `service_resolver` | `Swoole\NameResolver` | 注冊使用的解析器。省略時 `name_resolver` 中必須恰好有一個匹配項 | 未設置 |
| `name_resolver` | `array` | 未指定 `service_resolver` 時用於匹配服務名的解析器列表 | 協程配置 |
| `service_address` | `string` | 客戶端可訪問的服務地址 | 監聽值 |
| `service_port` | `int` | 注冊端口，范圍為 `1` 至 `65535` | 監聽端口 |
| `service_options` | `array` | 傳給解析器的注冊選項 | `[]` |
| `service_heartbeat_interval` | `float` | 續約間隔（秒），大於 `0` 且不超過 `86400` | `5.0` |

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
