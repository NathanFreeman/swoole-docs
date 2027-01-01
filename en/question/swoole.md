# How Swoole began and got its name

> [!NOTE]
> This page was written by Rango, founder of the Swoole open-source project, and reflects his personal views only.

## The first project

In late 2010, Rango was working on an enterprise application that let users create email addresses on demand. As soon as a message arrived, the application had to extract data from it and notify the user.

Polling a mail server over `POP3` meant a message could sit in the inbox until the next check. To process mail as it arrived, Rango wrote a `TCP` server in `PHP` that could receive messages over `SMTP`.

Few `PHP` frameworks at the time could handle this task. Starting with sockets, he learned about `TCP/IP`, I/O multiplexing, `libevent` and multiple processes. Once the mail service worked, he wanted to share the reusable parts so other `PHP` developers could build network services too.

## The cost of starting over on each request

Rango was also curious about the work repeated on every page load. The application initialized itself, created objects and connected to a database, only to release those resources when the request ended. What if it stayed in memory and did that work once at startup?

He built a standalone `HTTP` server in `PHP`. The process loaded the application code at startup. Subsequent requests could reuse long-lived objects and borrow database and cache connections from pools.

He used `ApacheBench` with 100 concurrent requests to test a page that created objects, connected to a database and rendered a `Smarty` template. On an `Intel Core E5300` machine with 2 GB of RAM running `Ubuntu 10.04`, the `LAMP` setup handled about 83 requests per second. The prototype handled more than 1,150.

> [!NOTE]
> These figures describe the early prototype under the conditions of Rango’s original test.

Over more than two years of maintaining the prototype, Rango encountered limits in what he could do in pure `PHP`, particularly when accessing operating system interfaces and managing memory.

## Joining Tencent

In late 2011, Rango joined Tencent to work on the `PHP` platform for Pengyou, a social network. The team already ran three large-scale `PHP` systems in production.

| System | Role | Servers at the time |
| --- | --- | --- |
| `PWS` | Served web requests independently of Apache and PHP-FPM | Over 600 |
| `SAPS` | Queued background work such as image cropping, avatar processing and data synchronization | About 150 |
| `PSF` | Provided a server framework for business logic | About 300 |

Tracing network traffic and diagnosing problems under load gave him practical experience with `Linux` and network debugging that he later drew on when building `Swoole`.

## Building the Swoole extension

In 2012, inspired by `Node.js` and `Go`, Rango decided to reimplement the core networking features in `C`. That work became the `Swoole` extension.

Rango recalls that early adopters included Baidu’s order processing platform, Baidu Maps, Tencent’s Enterprise QQ and Zhanqi Live. Developers also used `Swoole` for connected devices and game servers, and built open-source frameworks such as `TSF`, `Blink` and `swPromise` on top of it.

## Where the name came from

Rango first considered `sword-server`. He pictured the project as a sharp sword in the hands of `PHP` developers. The name `Google` inspired him to invent a word of his own, and he settled on the sound of `Swoole`.
