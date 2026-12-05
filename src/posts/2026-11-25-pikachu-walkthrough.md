---
title: 皮卡丘靶场通关记录：十二个页面，十二行坏代码
date: 2026-11-25
updated: 2026-12-05
category: 渗透测试
tags: [皮卡丘, Web安全, SQL注入, XSS, 文件上传]
excerpt: 皮卡丘把常见 Web 漏洞各做了一个页面，页面右边就贴着源码。练完一轮的结论是漏洞几乎都出在同一件事上，把用户输入当成了代码或者 SQL 的一部分。
---

实验目的：把 Pikachu 靶场里的 Web 漏洞逐个打通，看清每个漏洞在源码里错在哪一行，以及应该怎么改。

系统环境：Windows 物理机 + phpStudy（PHP 7.3.4、MySQL 5.7.26），靶场地址 `http://127.0.0.1:8080`

实验工具：浏览器、Burp Suite、蚁剑

## 实施细节


1、进首页看结构。左边菜单按漏洞类型分栏，点进去右边直接贴着这个页面的源码。这点比 DVWA 方便，动手之前能先看清错在哪一行。

2、暴力破解。登录接口没有失败计数，也没有验证码，同一个账号可以一直试。Burp 挂字典跑一会儿就出结果。

源码在 vul/burteforce/bf_form.php：

```php
$sql = "select * from users where username=? and password=md5(?)";
$line_pre = $link->prepare($sql);
$line_pre->bind_param('ss', $username, $password);
if ($line_pre->execute()) {
    $line_pre->store_result();
    if ($line_pre->num_rows > 0) {   // 命中就算成功，失败次数不做限制
```

分析：SQL 写的是预处理，防住了注入，但缺了登录失败限制，挡在前面的只有口令强度。

改法三条一起上：失败五次锁十分钟、加验证码、口令改用带盐哈希（如 bcrypt）存储。

3、反射型 XSS。message 参数直接拼进页面 HTML，浏览器把它当成脚本标签解析。

```php
// vul/xss/xss_reflected_get.php
$html .= "<p class='notice'>who is {$_GET['message']},i don't care!</p>";
```

访问 /vul/xss/xss_reflected_get.php?message=<script>alert(1)</script>&submit=submit，脚本立刻执行。

![](../assets/img/lab/pika-xss-reflected.png)

改法：输出前过一遍 htmlspecialchars($message, ENT_QUOTES, 'UTF-8')，再补一条 CSP（内容安全策略，告诉浏览器只允许执行受信来源的脚本）。

4、存储型 XSS。留言入库时虽然做了 SQL 转义，但取出展示时原样输出到页面，等于把脚本存进了数据库。

```php
// vul/xss/xss_stored.php
$message = escape($link, $_POST['message']);
$query = "insert into message(content,time) values('$message',now())";
```

![](../assets/img/lab/pika-xss-stored.png)

分析：反射型要诱骗受害者点链接，存储型只要有人打开留言板就会触发，影响面更大。修复位置都在输出侧做 HTML 实体转义。

5、CSRF。修改个人资料的 GET 接口只校验登录态，没有校验随机 token，改完直接跳转。

```php
// vul/csrf/csrfget/csrf_get_edit.php
$getdata = escape($link, $_GET);
$query = "update member set sex='{$getdata['sex']}',phonenum='{$getdata['phonenum']}',address='{$getdata['add']}',email='{$getdata['email']}' where username='{$_SESSION['csrf']['username']}'";
header("location:csrf_get.php");
```

把带新资料参数的修改链接嵌进攻击者页面（比如图片标签或自动跳转链接），受害者在已登录状态下访问就会触发资料修改。

![](../assets/img/lab/pika-csrf-profile.png)

改法：改用 POST 提交，每个表单附带服务端校验的一次性 CSRF token，敏感资料修改再校验原密码。

6、SQL 注入。id 参数是数字型，代码里没有引号包裹，也没有做类型强转或预处理，直接拼进了查询语句。

```php
// vul/sqli/sqli_id.php
$id = $_POST['id'];
$query = "select username,email from member where id=$id";
$result = execute($link, $query);
```

先传 1 确认正常回显，再用 order by 判列数：传 1 order by 2 正常，传 1 order by 3 报错，确认原查询返回 2 列。接着用 union（联合查询，把前后两条 SELECT 结果合并输出，要求列数一致）查账号表：提交 1 union select username,password from users，页面把 users 表里的账号和口令哈希一起回显出来。

![](../assets/img/lab/pika-sqli-union.png)

分析：回显里的 e10adc3949ba59abbe56e057f20f883e 是 123456 的 MD5，反查就能拿到明文。不加盐的弱哈希几乎等于明文。

改法：把直接拼接改成 mysqli 预处理（prepare + bind_param），或者对数字型参数先做 intval 强转。

7、命令执行。ping 页把 IP 直接接在 shell_exec 后面。

```php
$result .= shell_exec('ping ' . $ip);   // Windows 分支
```

提交 127.0.0.1 & whoami，ping 结果后面就多一行账号。

![](../assets/img/lab/pika-rce-whoami.png)

改法：用 escapeshellarg 处理参数，或者干脆不经 shell，用 socket 自己发 ICMP。

8、文件包含。filename 参数直接拼进 include 语句，没有限制目录穿越符。

```php
// vul/fileinclude/fi_local.php
$filename = $_GET['filename'];
include "include/$filename";
```

传 filename=../../../../Windows/win.ini，系统文件内容直接被读取并输出到页面。

![](../assets/img/lab/pika-lfi-winini.png)

改法：使用白名单，只放行固定的几个文件名（源码注释里就给出了 file1.php 到 file5.php 的白名单写法）。

9、文件上传。前端只靠 JS 的 checkFileExt 校验扩展名，服务端直接按原文件名落盘，没有做二次校验。

```php
// vul/unsafeupload/clientcheck.php
$save_path = 'uploads';
$upload = upload_client('uploadfile', $save_path);
```

在浏览器禁用前端校验，或者先选图片再用 Burp 截断把文件名改回 shell.php 传上去，访问返回路径即可执行。

![](../assets/img/lab/pika-upload-shell.png)

改法：服务端扩展名白名单、随机重命名、上传目录禁止解析 PHP。

10、XXE。simplexml_load_string 带了 LIBXML_NOENT，外部实体被展开。

```php
$data = @simplexml_load_string($xml, 'SimpleXMLElement', LIBXML_NOENT);
```

请求体：

```xml
<?xml version="1.0"?>
<!DOCTYPE ANY [ <!ENTITY f SYSTEM "file:///C:/Windows/win.ini"> ]>
<x>&f;</x>
```

![](../assets/img/lab/pika-xxe-winini.png)

改法：解析前调 libxml_disable_entity_loader(true)，PHP 8 以后默认已经安全。

11、反序列化。序列化是把对象转成字符串保存，反序列化则是把字符串还原成对象。unser.php 把用户 POST 上来的字符串直接交给 unserialize，再把还原出对象的 test 属性原样输出到页面，构造带脚本的序列化串就能触发 XSS。

```text
O:1:"S":1:{s:4:"test";s:43:"<script>alert('hacked by phantom')</script>";}
```

![](../assets/img/lab/pika-unserialize.png)

分析：s:43 里的 43 必须严格等于后面字符串的字节长度（这段脚本正好 43 字节），差一个字节 unserialize 就会失败并返回「大兄弟,来点劲爆点儿的!」。

改法：不要反序列化外部输入，需要传递结构化数据时改用 JSON，并在输出前做转义。

12、越权。个人信息页从参数取用户名查询，不看当前会话是谁。用自己的账号登录，把 username 换成别人的，就能看到别人的手机号和地址。改法是把查询条件绑到 $_SESSION['username']，参数只用来选展示字段。

13、SSRF。curl 页把用户给的 URL 原样请求。内网 127.0.0.1:8081 上放了个不对外开放的页面，交给靶场去取就拿到了内容。改法是协议白名单，解析出来的 IP 不允许落在内网段。

## 实验小结

十二个页面过下来，坏代码几乎都是同一个形状，外部输入被当成了程序的一部分。SQL 拼字符串、HTML 不转义、require 跟参数、shell_exec 跟参数、unserialize 用户数据，换汤不换药。

落到写代码上就三件事：SQL 用预处理，输出先转义，路径和命令走白名单。这三条都不难，难的是每个入口都记得做。皮卡丘把源码贴在旁边，就是为了让人把这三件事看成本能。
