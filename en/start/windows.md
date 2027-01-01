# Native Windows installation

Since `v6.3.0`, Swoole runs natively on Windows. The build uses `config.w32` and IOCP for network events. For classic multi-process servers, follow the [WSL installation instructions](/en/start/install.html) to run the Linux build.

## Load the extension

1. Check the PHP major and minor version, architecture, thread safety mode and compiler with `php -v` and `php -i`. Choose matching extension and dependency DLLs.
2. Place `php_swoole.dll` in `extension_dir` and make its dependencies available to the system loader. Use `php --ini` to find the configuration loaded by the CLI.
3. Add this entry, restart PHP and verify with `php --ri swoole`.

```ini
extension=php_swoole.dll
```

## Supported features

| Module | Native Windows |
|:---|:---|
| `Swoole\Coroutine`, `Swoole\Event`, `Swoole\Timer` | Coroutines, the event loop and timers are available |
| `Swoole\Client`, `Swoole\Async\Client` | Use TCP or UDP. Avoid relying on Unix domain sockets |
| `Swoole\Thread` | Optional. Requires PHP ZTS and thread support |
| `Swoole\Server`, `Swoole\Process`, `Swoole\Table` | Unavailable. For HTTP services use `Swoole\Coroutine\Http\Server` |

**Example**

```php
<?php
foreach ([Swoole\Coroutine::class, Swoole\Thread::class, Swoole\Server::class] as $class) {
    printf("%s %s\n", $class, class_exists($class, false) ? 'yes' : 'no');
}
Swoole\Coroutine\run(function () {
    Swoole\Coroutine::sleep(0.01);
    echo "OK\n";
});
```

Optional modules depend on the build. See the [Windows support matrix](https://github.com/swoole/swoole-src/blob/v6.3.2/docs/windows-native-support.md).
