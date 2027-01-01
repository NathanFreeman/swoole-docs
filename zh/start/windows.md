# Windows 原生安装

从 `v6.3.0` 开始，可以在原生 Windows 上使用 Swoole。原生构建通过 `config.w32` 配置，网络事件由 IOCP 驱动。需要运行经典多进程服务器时，请按 [WSL 安装说明](/zh/start/install.html) 部署 Linux 版。

## 加载扩展

1. 用 `php -v` 和 `php -i` 核对 PHP 主次版本、架构、线程安全模式及编译器。选择与这些信息匹配的扩展和依赖 DLL。
2. 将 `php_swoole.dll` 放到 `extension_dir`，确保其依赖可被系统加载。用 `php --ini` 找到命令行实际加载的配置文件。
3. 添加以下配置，重新启动 PHP 进程并用 `php --ri swoole` 检查。

```ini
extension=php_swoole.dll
```

## 支持范围

| 模块 | 原生 Windows |
|:---|:---|
| `Swoole\Coroutine`、`Swoole\Event`、`Swoole\Timer` | 支持协程、事件循环和定时器 |
| `Swoole\Client`、`Swoole\Async\Client` | 使用 TCP、UDP。不要依赖 Unix 域套接字 |
| `Swoole\Thread` | 可选，要求 PHP ZTS 并开启线程模块 |
| `Swoole\Server`、`Swoole\Process`、`Swoole\Table` | 不提供。HTTP 服务可使用 `Swoole\Coroutine\Http\Server` |

**示例**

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

可选模块取决于编译选项，详情见 [Windows 支持矩阵](https://github.com/swoole/swoole-src/blob/v6.3.2/docs/windows-native-support.md)。
