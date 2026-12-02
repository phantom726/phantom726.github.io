---
title: 皮卡丘靶场通关记录：十二个页面，十二行坏代码
date: 2026-11-25
updated: 2026-12-02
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

源码在 vul/bf/bf_form.php：

```php
$line_pre = $link->prepare("select * from member where username=? and password=?");
$line_pre->bind_param('ss', $username, $password);
$line_pre->execute();
if ($line_pre->num_rows > 0) {   // 命中就算成功，错多少次都不管
```

分析：SQL 写的是预处理，本身没问题。缺的是登录失败的处理，所以挡在前面的只有口令强度。

改法三条一起上：失败五次锁十分钟、加验证码、口令用 bcrypt 存。

3、反射型 XSS。message 参数拼进页面，浏览器把它当标签解析。

```php
$html .= "<p class='notice'>who is {$_GET['message']},i don't care!</p>";
```

访问 /vul/xss/xss_reflected.php?message=<script>alert(1)</script>，脚本立刻执行。

![](../assets/img/lab/pika-xss-reflected.png)

改法：输出前过一遍 htmlspecialchars($message, ENT_QUOTES, 'UTF-8')，再补一条 CSP。

4、存储型 XSS。留言入库时原样存，取出来原样打印，等于把脚本存进了数据库。

```php
$query = "insert into xssblind values(..., '{$content}', now())";
while ($data = mysqli_fetch_assoc($result)) {
    echo "<p class='con'>{$data['content']}</p>";
}
```

![](../assets/img/lab/pika-xss-stored.png)

分析：反射型要人点链接，存储型不用，谁打开留言板谁中招，危害高一个量级。修复位置一样，都在输出侧。

5、CSRF。改资料的表单没有 token，改完直接跳转。

```php
// vul/csrf/csrfget/csrf_get_edit.php
$query = "update member set sex='{$_GET['sex']}',phonenum='{$_GET['phonenum']}' where username='{$_SESSION['username']}'";
header("location: csrf_get.php");
```

把这条请求写进攻击者页面的自动提交表单，受害者一打开，资料就被改了。

![](../assets/img/lab/pika-csrf-profile.png)

改法：每个表单带一次性 token 并在服务端校验，敏感操作再要求输一次密码。

6、SQL 注入。id 参数没有引号包裹，也没有过滤，直接拼进语句。

```php
// vul/sqli/sqli_id.php
$id = $_POST['id'];
$query = "select username,email from member where id=$id";
// 上面几行原本写好的参数化版本被注释掉了
```

先测 1，再测 1 union select username,password from users。原查询返回两列，union 也凑两列，账号和口令哈希一起出来。

![](../assets/img/lab/pika-sqli-union.png)

分析：e10adc3949ba59abbe56e057f20f883e 是 123456 的 MD5，反查就出明文。哈希不加盐，等于明文。

改法：把注释里那段预处理语句放回来。

7、命令执行。ping 页把 IP 直接接在 shell_exec 后面。

```php
$result .= shell_exec('ping ' . $ip);   // Windows 分支
```

提交 127.0.0.1 & whoami，ping 结果后面就多一行账号。

![](../assets/img/lab/pika-rce-whoami.png)

改法：用 escapeshellarg 处理参数，或者干脆不经 shell，用 socket 自己发 ICMP。

8、文件包含。title 参数直接进 require。

```php
$filename = $_GET['title'];
require "soup/$filename";
```

传 title=../../../../Windows/win.ini，系统文件就出来了。

![](../assets/img/lab/pika-lfi-winini.png)

改法：白名单，只放行几个固定文件名。

9、文件上传。前端只看 Content-Type，服务端按原文件名落盘。

```php
if (!move_uploaded_file($_FILES[$key]['tmp_name'], $save_path . $_FILES[$key]['name'])) {
```

把文件名改成 shell.php 传上去，访问对应路径就执行。

![](../assets/img/lab/pika-upload-shell.png)

改法：扩展名白名单、随机重命名、上传目录禁止解析 PHP。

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

11、反序列化。unserialize 的结果被带进执行路径，序列化串里写的东西就成了代码。

```text
O:1:"S":1:{s:4:"test";s:43:"<script>alert('hacked by phantom')</script>";}
```

![](../assets/img/lab/pika-unserialize.png)

分析：s: 后面那个数字必须等于内容的实际字节数，对不上页面只回一句「来点劲爆点儿的」，这处最容易卡住。

改法：不反序列化用户输入，要传结构就用 JSON。

12、越权。个人信息页从参数取用户名查询，不看当前会话是谁。用自己的账号登录，把 username 换成别人的，就能看到别人的手机号和地址。改法是把查询条件绑到 $_SESSION['username']，参数只用来选展示字段。

13、SSRF。curl 页把用户给的 URL 原样请求。内网 127.0.0.1:8081 上放了个不对外开放的页面，交给靶场去取就拿到了内容。改法是协议白名单，解析出来的 IP 不允许落在内网段。

## 实验小结

十二个页面过下来，坏代码几乎都是同一个形状，外部输入被当成了程序的一部分。SQL 拼字符串、HTML 不转义、require 跟参数、shell_exec 跟参数、unserialize 用户数据，换汤不换药。

落到写代码上就三件事：SQL 用预处理，输出先转义，路径和命令走白名单。这三条都不难，难的是每个入口都记得做。皮卡丘把源码贴在旁边，就是为了让人把这三件事看成本能。
