# Windows 原生安裝

從 `v6.3.0` 開始，可以在原生 Windows 上使用 Swoole。原生構建通過 `config.w32` 配置，網絡事件由 IOCP 驅動。需要運行經典多進程服務器時，請按 [WSL 安裝說明](/zh-hant/start/install.html) 部署 Linux 版。

## 加載擴展

1. 用 `php -v` 和 `php -i` 核對 PHP 主次版本、架構、線程安全模式及編譯器。選擇與這些信息匹配的擴展和依賴 DLL。
2. 將 `php_swoole.dll` 放到 `extension_dir`，確保其依賴可被系統加載。用 `php --ini` 找到命令行實際加載的配置文件。
3. 添加以下配置，重新啟動 PHP 進程并用 `php --ri swoole` 檢查。

```ini
extension=php_swoole.dll
```

## 支持范圍

| 模塊 | 原生 Windows |
|:---|:---|
| `Swoole\Coroutine`、`Swoole\Event`、`Swoole\Timer` | 支持協程、事件循環和定時器 |
| `Swoole\Client`、`Swoole\Async\Client` | 使用 TCP、UDP。不要依賴 Unix 域套接字 |
| `Swoole\Thread` | 可選，要求 PHP ZTS 并開啟線程模塊 |
| `Swoole\Server`、`Swoole\Process`、`Swoole\Table` | 不提供。HTTP 服務可使用 `Swoole\Coroutine\Http\Server` |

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

可選模塊取決于編譯選項，詳情見 [Windows 支持矩陣](https://github.com/swoole/swoole-src/blob/v6.3.2/docs/windows-native-support.md)。
