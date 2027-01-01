# PHP INI settings

Use `php --ini` to locate the configuration file. Restart persistent processes after editing it. The table covers `v6.3.2`. Set `SYSTEM` entries at startup. `ALL` entries accept `ini_set()`, but changing them does not register classes or functions again.

## Directives

| Name | Default | Scope | Purpose |
|:---|:---|:---|:---|
| `swoole.enable_library` | `On` | ALL | Load the bundled PHP library |
| `swoole.enable_fiber_mock` | `Off` | ALL | Report coroutine switches to PHP Fiber observers for debugging |
| `swoole.enable_preemptive_scheduler` | `Off` | ALL | Enable preemptive coroutine scheduling |
| `swoole.display_errors` | `On` | ALL | Display extension errors |
| `swoole.use_shortname` | `On` | SYSTEM | Register short names such as `go()` and `defer()` |
| `swoole.socket_buffer_size` | `SW_SOCKET_BUFFER_SIZE` | ALL | Default socket buffer size in bytes. Read the build value with `ini_get()` |
| `swoole.blocking_detection` | `Off` | SYSTEM | Detect long calls without a coroutine switch |
| `swoole.blocking_threshold` | `100000` | SYSTEM | Threshold in microseconds, 100 ms by default |
| `swoole.profile` | `Off` | SYSTEM | Enable profiling |
| `swoole.leak_detection` | `Off` | SYSTEM | Track memory allocations |

**Example**

```ini
swoole.blocking_detection=On
swoole.blocking_threshold=200000
```

Inspect the effective values in the current process. See [Tracer](/en/tracer.html) for profiling and memory diagnostics.

```php
<?php
foreach (ini_get_all('swoole', false) as $key => $value) {
    echo $key, ' = ', $value, PHP_EOL;
}
```
