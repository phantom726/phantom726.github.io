---
title: curl 常用姿势：我平时真会敲的那几条
date: 2026-11-27
updated: 2026-12-05
category: 渗透测试
tags: [curl, HTTP, 命令行]
excerpt: curl 的参数两屏都放不下，真正常用的就那几条。这篇按顺序记一遍我当时敲的命令和原样输出，下次直接抄。
---

实验目的：把 curl 在渗透测试里最常用的几条命令走一遍，每条都记下真实输出。

系统环境：Windows 11，PowerShell 调用 C:\Windows\System32\curl.exe；本机另有皮卡丘靶场跑在 8080

实验工具：curl 8.x

## 实施细节


1、只看响应头。curl 是命令行下的 HTTP 请求工具，加 -I 发 HEAD 请求，只要响应头不要正文。在 Windows 物理机 PowerShell 中执行：

```powershell
curl.exe -I https://www.guet.edu.cn
```

输出：

```text
HTTP/1.1 403 Forbidden
Server: none
Date: Sat, 05 Dec 2026 07:10:47 GMT
Content-Type: text/html
Connection: keep-alive
```

分析：这里返回 403 是常见现象，不少 WAF 会直接拦截 HEAD 请求。看到 403 先别判断站点挂了，换成 GET 再测一次。

2、测状态码、响应体积与耗时，并跟随跳转验证最终落点。-o NUL 表示丢弃正文不存盘，-w 按指定模板打印统计，-L 自动跟随 3xx 跳转。

```powershell
curl.exe -s -o NUL -w "code=%{http_code} size=%{size_download} time=%{time_total}s\n" https://www.guet.edu.cn
curl.exe -s -L -o NUL -w "redirect=%{http_code} -> %{url_effective}\n" http://www.guet.edu.cn
```

![](../assets/img/lab/curl-demo.png)

分析：把 -I、-w 和 -L 三条放在同一个 PowerShell 窗口实测，可以看到 HEAD 被挡返回 403，GET 正常返回 200（约 161KB、耗时 0.065s），访问 http 会自动跳转到 `https://www.guet.edu.cn/`。批量测活时这几个统计字段比完整 HTML 更直观。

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

5、测活只看状态码。

```powershell
curl.exe -s -o NUL -w "%{http_code}\n" https://www.guet.edu.cn
```

6、忽略证书校验错误。遇到自签证书的内网靶机，不加 -k 会直接报错退出。

```powershell
curl.exe -k https://192.168.110.128/
```

7、带 Cookie 复现登录态。打 DVWA 这类带安全等级的靶场必用。

```powershell
curl.exe -b "PHPSESSID=xxx; security=low" http://192.168.110.129/dvwa/vulnerabilities/sqli/
```

8、把登录后的 Cookie 存进文件，后续请求直接复用。

```powershell
curl.exe -c cookie.txt -d "username=admin&password=password" http://192.168.110.129/dvwa/login.php
```

9、模拟表单上传文件并指定 MIME 类型。

```powershell
curl.exe -F "uploadfile=@shell.php;type=image/jpeg" http://127.0.0.1:8080/vul/unsafeupload/clientcheck.php
```

10、提交 JSON 数据。-d 默认把 Content-Type 设成表单格式，发 JSON 时要手动用 -H 覆盖。

```powershell
curl.exe -H "Content-Type: application/json" -d "{\"a\":1}" http://127.0.0.1:8080/api
```

11、从正文里过滤关键字。Windows 物理机没有 grep，管道接 findstr 或 Select-String 即可。

```powershell
curl.exe -s http://127.0.0.1:8080/vul/sqli/sqli_id.php | findstr /i "notice"
```

12、两个实操细节。第一，PowerShell 里传 JSON 双引号容易被拆掉，可以转义双引号，或者直接用 --data-binary "@body.json" 从文件读。第二，PowerShell 里裸敲 curl 有时会调到 Invoke-WebRequest 别名，统一写 curl.exe 就能稳稳调到系统自带的 curl 8.x。

## 实验小结

curl 的价值是把浏览器做的事拆成一条命令。改一个头、换一个参数、只看状态码，都是浏览器做起来很麻烦的事。

写 exp、测注入点、验证 SSRF，第一反应都应该是它。参数不用背全，把这几条用熟就够了。
