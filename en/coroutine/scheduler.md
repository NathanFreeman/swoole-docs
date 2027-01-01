# Coroutine Scheduler

`Swoole\Coroutine\Scheduler` is a coroutine task scheduler. It creates coroutine tasks in batches and drives the event loop until all tasks have finished. The commonly used [run() function](/en/coroutine/container.html#the-run-function) is a wrapper around this class.

> [!NOTE]
> Available since Swoole `v4.4.0`. Alias: `Co\Scheduler`. The class is `final` and cannot be serialized or cloned.

## Methods

### add

Adds a coroutine task to the scheduler. The task is **not executed immediately**; all tasks are created and executed together when [start](#start) is called.

```php
public function add(callable $func, mixed ...$param): void
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$func` | The coroutine task callback | Required |
| `$param` | Variadic arguments passed to the callback | None |

> [!WARNING]
> Calling `add` after `start` produces a warning and the task is not added.

### parallel

Adds `n` coroutine tasks that share the same callback. The only difference from [add](#add) is the repetition count; all coroutines are created at once when `start` is called, not in batches.

```php
public function parallel(int $n, callable $func, mixed ...$param): void
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$n` | Number of coroutine tasks, must be greater than `0`, otherwise a `ValueError` is thrown | Required |
| `$func` | The coroutine task callback | Required |
| `$param` | Variadic arguments passed to the callback | None |

### set

Configures coroutine scheduling. These settings are shared with [Coroutine::set()](/en/coroutine/coroutine_api.html#set) and affect other coroutines in the same process.

```php
public function set(array $settings): void
```

| Parameter | Description | Default |
|:---|:---|:---|
| `$settings` | Configuration array | Required |

#### Coroutine scheduling {#set-coro}

<!-- @include: @/includes/en/settings.md#coro-max-coroutine -->

**Example**

```php
<?php
$scheduler->set([
    'max_coroutine' => 5000,
    'enable_deadlock_check' => true,
]);
```

#### DNS cache and event loop {#set-scheduler}

These three options apply only to `Coroutine::set()` and `Scheduler::set()`.

<!-- @include: @/includes/en/settings.md#scheduler-dns-cache-expire -->

**Example**

```php
<?php
$scheduler->set([
    'dns_cache_expire' => 30,
    'dns_cache_capacity' => 500,
]);
```

#### Global socket and DNS settings {#set-global}

<!-- @include: @/includes/en/settings.md#global-coroutine-api -->

**Example**

```php
<?php
$scheduler->set([
    'socket_connect_timeout' => 3.0,
    'socket_read_timeout' => 10.0,
]);
```

#### HTTP/2 {#set-http2}

<!-- @include: @/includes/en/settings.md#http2-coroutine-api -->

**Example**

```php
<?php
$scheduler->set([
    'http2_max_concurrent_streams' => 64,
    'http2_max_headers' => 200,
]);
```

#### Logging and debugging {#set-logs}

<!-- @include: @/includes/en/settings.md#logs-log-file -->

**Example**

```php
<?php
$scheduler->set([
    'log_level' => SWOOLE_LOG_WARNING,
    'log_date_with_microseconds' => true,
]);
```

#### Events and signals {#set-events}

<!-- @include: @/includes/en/settings.md#events-enable-signalfd -->

**Example**

```php
<?php
$scheduler->set([
    'enable_signalfd' => true,
]);
```

#### Usage examples {#set-examples}

```php
<?php
$scheduler = new Swoole\Coroutine\Scheduler();
$scheduler->set([
    'max_coroutine' => 128,
    'dns_cache_expire' => 60,
    'exit_condition' => static function (): bool {
        return true;
    },
]);
$scheduler->add(function () {
    echo Swoole\Coroutine::getCid(), PHP_EOL;
});
$scheduler->start();
```

### getOptions

Gets the coroutine options that have been set.

```php
public function getOptions(): ?array
```

**Return value**: Returns a copy of the coroutine options array; returns `null` if `set` has never been called.

### start

Creates all coroutine tasks and starts the event loop, **blocking** until every coroutine has exited.

```php
public function start(): bool
```

**Return value**: Returns `true` when all coroutines were created successfully and have finished; returns `false` when there are no tasks, coroutine creation fails, `start` is called again while running, or event-loop initialization fails.

> [!TIP]
> After `start` finishes, the scheduler is reset, so you can `add` new tasks and call `start` again. Calling `start` with no tasks produces a `no coroutine task` warning and returns `false`.

## Relationship with the run() Function

The [run() function](/en/coroutine/container.html#the-run-function) is a wrapper around `Scheduler`, equivalent to:

```php
<?php
function run(callable $fn, mixed ...$args): bool
{
    $s = new Swoole\Coroutine\Scheduler();
    $options = Swoole\Coroutine::getOptions();
    if (!isset($options['hook_flags'])) {
        $s->set(['hook_flags' => SWOOLE_HOOK_ALL]);
    }
    $s->add($fn, ...$args);
    return $s->start();
}
```

The difference: `run()` automatically enables full coroutinization when `hook_flags` has not been set, while using `Scheduler` directly requires you to call `set` yourself.

## Example

```php
<?php
$sch = new Co\Scheduler();
$sch->set(['max_coroutine' => 100]);
$sch->parallel(10, function ($t, $n) {
    Co::sleep($t);
    echo "Co " . Co::getCid() . "\n";
}, 0.05, 'A');
$sch->start();
```
