# PHP INI 配置

用 `php --ini` 确认配置文件路径，修改后重启常驻进程。下表对应 `v6.3.2`。`SYSTEM` 项需要在启动时设置，`ALL` 项允许调用 `ini_set()`，但不会重新注册已经初始化的类或函数。

## 配置项

| 名称 | 默认值 | 范围 | 说明 |
|:---|:---|:---|:---|
| `swoole.enable_library` | `On` | ALL | 加载内置 PHP 类库 |
| `swoole.enable_fiber_mock` | `Off` | ALL | 向 PHP Fiber 观察器报告协程切换，供调试工具使用 |
| `swoole.enable_preemptive_scheduler` | `Off` | ALL | 开启抢占式协程调度 |
| `swoole.display_errors` | `On` | ALL | 控制扩展错误信息的显示 |
| `swoole.use_shortname` | `On` | SYSTEM | 注册 `go()`、`defer()` 等短名称 |
| `swoole.socket_buffer_size` | `SW_SOCKET_BUFFER_SIZE` | ALL | 默认套接字缓冲区大小，单位为字节。使用 `ini_get()` 查看当前构建的值 |
| `swoole.blocking_detection` | `Off` | SYSTEM | 检测没有发生协程切换的耗时调用 |
| `swoole.blocking_threshold` | `100000` | SYSTEM | 阻塞检测阈值，单位为微秒，默认 100 毫秒 |
| `swoole.profile` | `Off` | SYSTEM | 启用性能分析 |
| `swoole.leak_detection` | `Off` | SYSTEM | 启用内存分配跟踪 |

**示例**

```ini
swoole.blocking_detection=On
swoole.blocking_threshold=200000
```

检查当前进程中生效的值。性能分析与内存检测的用法见 [Tracer](/zh/tracer.html)。

```php
<?php
foreach (ini_get_all('swoole', false) as $key => $value) {
    echo $key, ' = ', $value, PHP_EOL;
}
```
