---
title: curl 常用姿势：我平时真会敲的那几条
date: 2026-11-27
category: 渗透测试
tags: [curl, HTTP, 命令行]
excerpt: curl 参数有几百个，实际用到的没几个。这篇只留我平时真的会敲的那几条，每条都有跑出来的结果，方便下次直接抄。
---

curl 的 `--help` 打印出来两屏都放不下，但真正常用的就那几条。下面每一条我都实际跑过，输出原样贴出来。

## 一、只看响应头

```bash
curl -I https://www.guet.edu.cn
```

```
HTTP/1.1 403 Forbidden
Server: none
Date: Wed, 02 Dec 2026 10:23:38 GMT
Content-Type: text/html
Connection: keep-alive
```

`-I` 发的是 HEAD 请求，只要头部不要正文。这里返回 403 是个典型情况：不少 WAF 直接拒绝 HEAD，看到 403 别以为站点挂了，换成 GET 再看一眼。

## 二、存成文件，同时把状态码和时间打出来

```bash
curl -o page.html -w "code=%{http_code} size=%{size_download} time=%{time_total}s\n" https://www.guet.edu.cn
```

```
code=200 size=159616 time=0.057534s
```

`-o` 存盘，`-w` 按格式打统计。`%{http_code}` 看结果，`%{size_download}` 看返回了多少字节，`%{time_total}` 看总耗时——批量测活的时候这三样比正文有用得多。只要状态码不存盘就写 `-o NUL`。

## 三、发 POST 表单

```bash
curl -X POST -d "id=1&submit=submit" http://127.0.0.1:8080/vul/sqli/sqli_id.php
```

```
<p class='notice'>hello,vince <br />your email is: hacked@evil.com</p>
```

`-d` 默认就是 POST，`-X POST` 其实可以省。多个 `-d` 会用 `&` 拼接，所以 `-d "a=1" -d "b=2"` 和 `-d "a=1&b=2"` 等价。

## 四、自定义请求头

```bash
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) MozillaCurl" -o NUL -w "ua-sent code=%{http_code}\n" https://www.guet.edu.cn
```

```
ua-sent code=200
```

`-A` 是 `-H "User-Agent: ..."` 的简写。要改别的头就直接 `-H "X-Forwarded-For: 127.0.0.1"`，可以叠多个 `-H`。抓包看到目标校验了某个头，用这条复现最快。

## 五、跟随跳转，并看最终落到哪

```bash
curl -L -o NUL -w "redirect=%{http_code} -> %{url_effective}\n" http://www.guet.edu.cn
```

```
redirect=200 -> https://www.guet.edu.cn/
```

`-L` 自动跟随 3xx，`%{url_effective}` 是最后一跳的地址。http 跳 https 的站很多，不加 `-L` 你只会拿到一个 301 和空正文，然后误判成「没内容」。

## 六、几个我常用的组合

| 场景 | 命令 |
| --- | --- |
| 测活只看码 | `curl -s -o NUL -w "%{http_code}\n" URL` |
| 忽略证书错误 | `curl -k URL` |
| 带 Cookie | `curl -b "PHPSESSID=xxx; security=low" URL` |
| 存 Cookie | `curl -c cookie.txt URL` |
| 上传文件 | `curl -F "file=@shell.php;type=image/jpeg" URL` |
| JSON 提交 | `curl -H "Content-Type: application/json" -d '{"a":1}' URL` |
| 只用正文里的某段 | `curl -s URL \| findstr /i "notice"` |
| 指定出口 IP | `curl --interface 192.168.110.1 URL` |
| 限速 | `curl --limit-rate 200k -O URL` |

PowerShell 里管道接 `findstr`、`Select-String` 都行，别用 `grep`，Windows 上默认没有。

## 七、两个容易踩的坑

**第一个：`-d` 会改 Content-Type。** 用了 `-d`，curl 自动加 `Content-Type: application/x-www-form-urlencoded`；要发 JSON 必须自己用 `-H` 覆盖，不然服务端解析不出来。

**第二个：Windows 的引号。** `-d '{"a":1}'` 在 PowerShell 里会被拆掉，写成 `-d '{\"a\":1}'` 或者用 `--data-binary "@body.json"` 从文件读。批量测试时后者更省心。

## 八、一句话总结

curl 的价值在于「把浏览器做的事拆成一条命令」。改一个头、换一个参数、只看状态码，都是浏览器做不到或者做起来很麻烦的事。写 exp、测注入点、验证 SSRF，第一反应应该是它。
