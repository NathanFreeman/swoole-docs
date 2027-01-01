# 性能分析與內存檢測

在命令行啟動時開啟需要的[配置項](/zh-hant/start/ini.html)。跟蹤會增加運行開銷，建議先在測試環境中縮小問題范圍。

```shell
php -d swoole.profile=On profile.php
php -d swoole.leak_detection=On allocations.php
```

## 函數

### swoole_tracer_prof_begin

開始記錄用戶函數的調用事件。

```php
function swoole_tracer_prof_begin(?array $options = null): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$options` | 可選配置，通常省略 | `null` |

**返回值**：成功返回 `true`。未啟用 `swoole.profile` 或已經開始記錄時返回 `false`。

### swoole_tracer_prof_end

結束記錄，將包含 `traceEvents` 的 JSON 寫入文件。

```php
function swoole_tracer_prof_end(string $output_file): bool
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$output_file` | 輸出路徑，已有文件會被覆蓋 | 必填 |

**返回值**：成功返回 `true`。沒有活動記錄或無法打開文件時返回 `false`。

**示例**

```php
<?php
function workload(): int {
    return array_sum(range(1, 10000));
}
if (!swoole_tracer_prof_begin()) {
    throw new RuntimeException('Cannot start profiler');
}
try {
    echo workload(), PHP_EOL;
} finally {
    if (!swoole_tracer_prof_end(__DIR__ . '/trace.json')) {
        throw new RuntimeException('Cannot save trace');
    }
}
```

### swoole_tracer_leak_detect

按分配位置匯總仍未釋放的內存。未啟用 `swoole.leak_detection` 時直接返回。

```php
function swoole_tracer_leak_detect(int $threshold = 64): void
```

| 參數 | 說明 | 默認值 |
|:---|:---|:---|
| `$threshold` | 同一位置的分配次數閾值，單位為次 | `64` |

**示例**

```php
<?php
$cache = [];
for ($i = 0; $i < 128; $i++) {
    $cache[] = str_repeat('a', 1024);
}
swoole_tracer_leak_detect(64);
unset($cache);
```

示例中數組仍持有這些字符串。定位泄漏時應在多輪請求結束后比較同一位置的統計，排除緩存等正常持有的對象。
