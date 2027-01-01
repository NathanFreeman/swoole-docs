# Profiling and memory diagnostics

Enable the relevant [INI directives](/en/start/ini.html) at startup. Tracing adds overhead. Start with a small workload in a test environment.

```shell
php -d swoole.profile=On profile.php
php -d swoole.leak_detection=On allocations.php
```

## Functions

### swoole_tracer_prof_begin

Start recording user function calls.

```php
function swoole_tracer_prof_begin(?array $options = null): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$options` | Optional settings. Usually omitted | `null` |

**Return value** Returns `true` on success or `false` if profiling is disabled or already active.

### swoole_tracer_prof_end

Stop recording and save JSON containing `traceEvents`.

```php
function swoole_tracer_prof_end(string $output_file): bool
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$output_file` | Destination path. An existing file is overwritten | Required |

**Return value** Returns `true` on success or `false` if no trace is active or the file cannot be opened.

**Example**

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

Group outstanding allocations by location. The function returns immediately when `swoole.leak_detection` is disabled.

```php
function swoole_tracer_leak_detect(int $threshold = 64): void
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$threshold` | Minimum allocation count at one location, measured in allocations | `64` |

**Example**

```php
<?php
$cache = [];
for ($i = 0; $i < 128; $i++) {
    $cache[] = str_repeat('a', 1024);
}
swoole_tracer_leak_detect(64);
unset($cache);
```

The array still holds the strings at the time of inspection. Compare the same locations after successive requests and account for expected retention such as caches.
