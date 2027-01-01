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

| Category | Reference |
|:---|:---|
| Coroutine limits, stack size and hooks | [Coroutine scheduling](/en/coroutine/coroutine_api.html#coroutine-options) |
| DNS cache and `exit_condition` | [DNS cache and event loop](/en/coroutine/coroutine_api.html#scheduler-options) |
| Logging, networking and HTTP/2 | [Global options](/en/coroutine/coroutine_api.html#global-options) |

**Example**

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
