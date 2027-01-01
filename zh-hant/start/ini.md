# PHP INI 配置

用 `php --ini` 確認配置文件路徑，修改后重啟常駐進程。下表對應 `v6.3.2`。`SYSTEM` 項需要在啟動時設置，`ALL` 項允許調用 `ini_set()`，但不會重新注冊已經初始化的類或函數。

## 配置項

| 名稱 | 默認值 | 范圍 | 說明 |
|:---|:---|:---|:---|
| `swoole.enable_library` | `On` | ALL | 加載內置 PHP 類庫 |
| `swoole.enable_fiber_mock` | `Off` | ALL | 向 PHP Fiber 觀察器報告協程切換，供調試工具使用 |
| `swoole.enable_preemptive_scheduler` | `Off` | ALL | 開啟搶占式協程調度 |
| `swoole.display_errors` | `On` | ALL | 控制擴展錯誤信息的顯示 |
| `swoole.use_shortname` | `On` | SYSTEM | 注冊 `go()`、`defer()` 等短名稱 |
| `swoole.socket_buffer_size` | `SW_SOCKET_BUFFER_SIZE` | ALL | 默認套接字緩沖區大小，單位為字節。使用 `ini_get()` 查看當前構建的值 |
| `swoole.blocking_detection` | `Off` | SYSTEM | 檢測沒有發生協程切換的耗時調用 |
| `swoole.blocking_threshold` | `100000` | SYSTEM | 阻塞檢測閾值，單位為微秒，默認 100 毫秒 |
| `swoole.profile` | `Off` | SYSTEM | 啟用性能分析 |
| `swoole.leak_detection` | `Off` | SYSTEM | 啟用內存分配跟蹤 |

**示例**

```ini
swoole.blocking_detection=On
swoole.blocking_threshold=200000
```

檢查當前進程中生效的值。性能分析與內存檢測的用法見 [Tracer](/zh-hant/tracer.html)。

```php
<?php
foreach (ini_get_all('swoole', false) as $key => $value) {
    echo $key, ' = ', $value, PHP_EOL;
}
```
