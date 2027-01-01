# 性能分析与内存检测

在命令行启动时开启需要的[配置项](/zh/start/ini.html)。跟踪会增加运行开销，建议先在测试环境中缩小问题范围。

```shell
php -d swoole.profile=On profile.php
php -d swoole.leak_detection=On allocations.php
```

## 函数

### swoole_tracer_prof_begin

开始记录用户函数的调用事件。

```php
function swoole_tracer_prof_begin(?array $options = null): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$options` | 可选配置，通常省略 | `null` |

**返回值**：成功返回 `true`。未启用 `swoole.profile` 或已经开始记录时返回 `false`。

### swoole_tracer_prof_end

结束记录，将包含 `traceEvents` 的 JSON 写入文件。

```php
function swoole_tracer_prof_end(string $output_file): bool
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$output_file` | 输出路径，已有文件会被覆盖 | 必填 |

**返回值**：成功返回 `true`。没有活动记录或无法打开文件时返回 `false`。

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

按分配位置汇总仍未释放的内存。未启用 `swoole.leak_detection` 时直接返回。

```php
function swoole_tracer_leak_detect(int $threshold = 64): void
```

| 参数 | 说明 | 默认值 |
|:---|:---|:---|
| `$threshold` | 同一位置的分配次数阈值，单位为次 | `64` |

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

示例中数组仍持有这些字符串。定位泄漏时应在多轮请求结束后比较同一位置的统计，排除缓存等正常持有的对象。
