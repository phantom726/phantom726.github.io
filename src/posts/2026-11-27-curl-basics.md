---
title: curl 常用姿势：我平时真会敲的那几条
date: 2026-11-27
updated: 2026-12-02
category: 渗透测试
tags: [curl, HTTP, 命令行]
excerpt: curl 的参数两屏都放不下，真正常用的就那几条。这篇按顺序记一遍我当时敲的命令和原样输出，下次直接抄。
---

实验目的：把 curl 在渗透测试里最常用的几条命令走一遍，每条都记下真实输出。

系统环境：Windows 11，PowerShell 调用 C:\Windows\System32\curl.exe；本机另有皮卡丘靶场跑在 8080

实验工具：curl 8.x

## 实施细节


1、只看响应头。加 -I 发的是 HEAD 请求，只要头部不要正文。

```bash
curl -I https://www.guet.edu.cn
```

输出：

```text
HTTP/1.1 403 Forbidden
Server: none
Date: Wed, 02 Dec 2026 10:23:38 GMT
Content-Type: text/html
Connection: keep-alive
```

分析：这里返回 403 是个典型情况，不少 WAF 直接拒绝 HEAD。看到 403 别以为站点挂了，换成 GET 再看一眼。

2、存成文件，同时把状态码和耗时打出来。

```bash
curl -o page.html -w "code=%{http_code} size=%{size_download} time=%{time_total}s\n" https://www.guet.edu.cn
```

输出：

```text
code=200 size=159616 time=0.057534s
```

分析：-o 存盘，-w 按格式打统计。%{http_code} 看结果，%{size_download} 看返回了多少字节，%{time_total} 看总耗时。批量测活的时候这三样比正文有用。只要状态码不存盘就写 -o NUL。

3、发 POST 表单。拿本机皮卡丘的注入页试。

```bash
curl -s -X POST -d "id=1&submit=submit" http://127.0.0.1:8080/vul/sqli/sqli_id.php
```

输出：

```text
<p class='notice'>hello,vince <br />your email is: hacked@evil.com</p>
```

分析：-d 默认就是 POST，-X POST 可以省。多个 -d 会用 & 拼起来，所以 -d "a=1" -d "b=2" 和 -d "a=1&b=2" 等价。

4、自定义请求头。改 User-Agent 用 -A，改别的头用 -H。

```bash
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) MozillaCurl" -o NUL -w "ua-sent code=%{http_code}\n" https://www.guet.edu.cn
```

输出：

```text
ua-sent code=200
```

分析：抓包看到目标校验了某个头，用这条最快复现。-H 可以叠多个，X-Forwarded-For、Referer、Cookie 都是这么塞的。

5、跟随跳转，并看最后落到哪。

```bash
curl -L -o NUL -w "redirect=%{http_code} -> %{url_effective}\n" http://www.guet.edu.cn
```

输出：

```text
redirect=200 -> https://www.guet.edu.cn/
```

分析：-L 自动跟 3xx，%{url_effective} 是最后一跳的地址。http 跳 https 的站很多，不加 -L 只会拿到一个 301 和空正文，然后误判成没内容。

6、测活只看码。

```bash
curl -s -o NUL -w "%{http_code}\n" https://www.guet.edu.cn
```

7、忽略证书错误。遇到自签证书的站，不加 -k 直接报错退出。

```bash
curl -k https://192.168.110.128/
```

8、带 Cookie 复现登录态。打 DVWA 这类要安全级别的靶场必用。

```bash
curl -b "PHPSESSID=xxx; security=low" http://192.168.110.129/dvwa/vulnerabilities/sqli/
```

9、存 Cookie，登录一次之后后面都带着。

```bash
curl -c cookie.txt -d "username=admin&password=password" http://192.168.110.129/dvwa/login.php
```

10、上传文件，顺便伪造类型。

```bash
curl -F "file=@shell.php;type=image/jpeg" http://127.0.0.1:8080/vul/unsafeupload/clientcheck.php
```

11、提交 JSON。注意 -d 会自动把 Content-Type 改成表单格式，要发 JSON 必须自己用 -H 覆盖。

```bash
curl -H "Content-Type: application/json" -d "{\"a\":1}" http://127.0.0.1:8080/api
```

12、从正文里筛东西。Windows 上管道接 findstr 或者 Select-String，没有 grep。

```bash
curl -s http://127.0.0.1:8080/vul/sqli/sqli_id.php | findstr /i "notice"
```

13、两个容易踩的坑。第一，PowerShell 里 -d '{"a":1}' 会被拆掉，写成 -d '{\"a\":1}'，或者用 --data-binary "@body.json" 从文件读，批量测试时后者更省心。第二，Windows 的 curl 是内置的 System32 版本，个别参数和老版本不一样，报错先 curl -V 看一眼版本。

## 实验小结

curl 的价值是把浏览器做的事拆成一条命令。改一个头、换一个参数、只看状态码，都是浏览器做起来很麻烦的事。

写 exp、测注入点、验证 SSRF，第一反应都应该是它。参数不用背全，把这几条用熟就够了。
