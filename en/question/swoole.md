# How Swoole began and got its name

> [!NOTE]
> This page was written by Rango, founder of the Swoole open-source project, and reflects his personal views only.

## Project origins

The idea for Swoole came from an enterprise software project I worked on around the end of 2010. Our product needed to let users generate email addresses at will. When someone sent mail to one of those addresses, the backend had to parse the message into structured data and notify the user immediately. We were building the product in PHP, and we ran into a problem. We relied on an external SMTP server to receive mail and polled it periodically over POP3. That meant a delay. To process mail in real time, I had to write a `TCP Socket Server` that could receive messages over `SMTP`. At the time, there was little support for this kind of work in `PHP` and no mature networking framework I could use. I started with `socket` programming and worked my way through `TCP/IP`, I/O multiplexing, `libevent` and multiprocessing until I had a working system. Once I finished the project, I wanted to release the code so other PHP developers could solve similar problems. With a framework like this, PHP could reach well beyond building websites.

## Performance issues

PHP performance was another important motivation. I first learned Java and switched to PHP after I started working. As I wrote PHP applications, I kept asking myself what PHP’s biggest advantage over Java was. For me, it was simplicity and efficiency. PHP released memory and resources at the end of each request, so I didn’t have to worry about memory leaks. Even uneven code ran smoothly. Yet this was also a serious weakness. Under heavy concurrent traffic, repeatedly creating resources and immediately releasing them caused performance to drop sharply. Adding features and growing the codebase could make matters worse. At the time, I thought this explained why PHP developers were slower to adopt frameworks than Java developers. The overhead could slow down even the best framework. I began thinking about writing an application server for PHP in PHP itself. Once loaded into memory, the application code could live longer, along with database connections and other large objects. Each request would run only a small amount of code. The PHP interpreter would compile it on first use and keep it in memory. I could also do things I hadn’t been able to do before, such as keeping objects alive across requests and pooling database and cache connections. I expected a substantial gain in efficiency.

After some research, I had a working prototype. I wrote a standalone HTTP server in PHP. A page that created objects, connected to a database and rendered a Smarty template went from taking 0.0x seconds to 0.00x seconds. With ApacheBench (ab) at a concurrency of 100, the server handled at least 10 times as many requests per second as a traditional LAMP setup. On my test machine running Ubuntu 10.04 with an Intel Core E5300 and 2 GB of RAM, Apache reached 83 RPS. Swoole Server exceeded 1150 RPS.

That project was the first version of Swoole. I maintained it for over two years. As I gained experience, I came to understand the limitations of the design, including poor performance, restrictions on calling operating system interfaces directly and inefficient memory management.

## Joining Tencent

In late 2011, I joined Tencent to develop the PHP platform for Pengyou, a social network. To my surprise, my colleagues had already put the same idea into production. Three systems supported Pengyou. The first, PWS, was a web server written entirely in PHP. More than 600 production servers ran PWS without Apache or PHP-FPM. The second, SAPS, was a distributed queue written entirely in PHP. A cluster of about 150 servers ran it to handle image cropping, avatar processing, messaging and data synchronization asynchronously. The third, PSF, was a server framework written in PHP. Many of Pengyou’s business logic services used PSF, with around 300 servers running those applications. At Pengyou I learned a great deal about Linux internals and networking. I also gained hands-on experience tracing and debugging network traffic in large clusters under heavy concurrent loads. That experience prepared me to develop Swoole.

## Developing Swoole

During this time I also studied Node.js and Go. Both inspired me. In 2012, I decided to build a faster, more capable version in C. That work became the Swoole extension.

PHP teams in China and abroad have used Swoole in production. Examples in China include Baidu’s order center, Baidu Maps, Tencent’s QQ Official Accounts and Enterprise QQ, Zhanqi Live, 360, Dangdang and Qyer. Many IoT, hardware and gaming projects also use Swoole. A growing number of open-source frameworks build on it, including TSF, Blink and swPromise. You can find many more Swoole projects and code examples on GitHub.

## Where the name came from

I coined the name Swoole for its sound. It has no meaning as an English word. My first idea was `sword-server`, because I wanted to give PHP developers a sharp sword. Then I remembered that Google was also an invented name, so I called my project `swoole`.
