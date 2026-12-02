---
title: 皮卡丘靶场：十二个漏洞的成因、复现和改法
date: 2026-11-25
category: 渗透测试
tags: [皮卡丘, Web安全, SQL注入, XSS, 文件上传]
excerpt: 皮卡丘把常见的 Web 漏洞各做了一个页面，每个页面都留着可以照抄的坏代码。练完一轮我的感受是：漏洞几乎都出在同一件事上——把用户输入当成了代码或者 SQL 的一部分。
---

皮卡丘（Pikachu）是本机 phpstudy 起的，PHP 7.3 + MySQL 5.7，访问 `http://127.0.0.1:8080`。它和 DVWA 的区别是：每个漏洞页旁边就放着对应的源码，错在哪一眼能看见。

下面按我练的顺序记，每节只留四样东西：原理一句、源码哪里错、怎么打通、怎么改。

## 一、暴力破解

登录处理没有失败计数，也没有验证码，同一个账号可以无限次试。

```php
// bf_form.php 第 25-37 行
$line_pre = $link->prepare("select * from member where username=? and password=?");
$line_pre->bind_param('ss', $username, $password);
if ($line_pre->execute()) {
    $line_pre->store_result();
    if ($line_pre->num_rows > 0) {   // 命中就成功，错多少次都无所谓
```

burpsuite 挂个字典跑，`admin / 123456` 很快就出来。改法有三条一起上：失败五次锁十分钟、加验证码、口令不存明文。

## 二、反射型 XSS

`message` 参数直接拼进 HTML，浏览器把它当标签解析。

```php
$html .= "<p class='notice'>who is {$_GET['message']},i don't care!</p>";
```

访问 `/vul/xss/xss_reflected.php?message=<script>...</script>`，脚本立刻执行。

![](../assets/img/lab/pika-xss-reflected.png)

修复用 `htmlspecialchars($message, ENT_QUOTES, 'UTF-8')` 输出，再加上 `Content-Security-Policy`。

## 三、存储型 XSS

留言内容入库时原样存，取出来时原样打印，等于把脚本存进了数据库，谁打开留言板谁中招。

```php
$query = "insert into xssblind values(..., '{$content}', now())";
while ($data = mysqli_fetch_assoc($result)) {
    echo "<p class='con'>{$data['content']}</p>";   // 原样输出
}
```

![](../assets/img/lab/pika-xss-stored.png)

存储型的危害比反射型大得多，因为不需要诱导点击。修复同样是输出转义，入库存原样没关系。

## 四、SQL 注入

`id` 参数没有引号包裹，也没有过滤，直接进了 SQL 语句。

```php
$id = $_POST['id'];
$query = "select username,email from member where id=$id";
```

先测 `1`，再测 `1 union select username,password from users`。原查询返回两列，union 也凑两列，账号和 MD5 就一起打出来了。

![](../assets/img/lab/pika-sqli-union.png)

`e10adc3949ba59abbe56e057f20f883e` 是 `123456` 的 MD5，拿去反查就出明文。修复用预处理语句，这是唯一可靠的做法：

```php
$stmt = $link->prepare("select username,email from member where id=?");
$stmt->bind_param('i', $id);
```

## 五、命令执行

ping 页把 IP 直接接在 `shell_exec` 后面。

```php
if (stristr(php_uname('s'), 'windows')) {
    $result .= shell_exec('ping ' . $ip);
}
```

提交 `127.0.0.1 & whoami`，ping 结果后面就多了一行账号。

![](../assets/img/lab/pika-rce-whoami.png)

修复不靠过滤 `&`，而是别经过 shell：用 `escapeshellarg($ip)` 并把参数交给 `proc_open` 的数组形式，或者干脆用 socket 自己发 ICMP。

## 六、文件包含

`title` 参数直接进 `require`。

```php
$filename = $_GET['title'];
require "soup/$filename";   // 传什么包含什么
```

`title=../../../../Windows/win.ini` 就能把系统文件读出来。

![](../assets/img/lab/pika-lfi-winini.png)

修复用白名单，只允许几个固定文件名：

```php
if (!in_array($filename, ['truman.php', 'pikachu.php'], true)) { exit; }
```

## 七、文件上传

前端只校验 `Content-Type`，服务端按原名落盘。

```php
if (!move_uploaded_file($_FILES[$key]['tmp_name'], $save_path . $_FILES[$key]['name'])) {
```

抓包把 `image/jpeg` 换成 `image/jpeg`（本来就对），把文件名改成 `shell.php` 就过了。

![](../assets/img/lab/pika-upload-shell.png)

服务端改三件事：白名单扩展名、随机重命名、上传目录禁止解析 PHP。

## 八、XXE

`simplexml_load_string` 带了 `LIBXML_NOENT`，外部实体被展开。

```php
$data = @simplexml_load_string($xml, 'SimpleXMLElement', LIBXML_NOENT);
```

```xml
<?xml version="1.0"?>
<!DOCTYPE ANY [ <!ENTITY f SYSTEM "file:///C:/Windows/win.ini"> ]><x>&f;</x>
```

![](../assets/img/lab/pika-xxe-winini.png)

修复在解析前调用 `libxml_disable_entity_loader(true)`（PHP 8 默认已安全），并禁用 DOCTYPE。

## 九、反序列化

`unserialize` 的结果被丢进 `eval` 一类的执行路径，序列化串里的内容就成了代码。

```
O:1:"S":1:{s:4:"test";s:43:"<script>alert('hacked by phantom')</script>";}
```

`s:` 后面的数字必须等于内容的实际字节数，对不上页面只会回一句「来点劲爆点儿的」。

![](../assets/img/lab/pika-unserialize.png)

修复：不要反序列化用户输入。真要传对象就用 JSON，并且只在白名单类里 `unserialize(['allowed_classes' => [...]])`。

## 十、越权

个人信息页从参数里取用户名查询，不看当前会话是谁。

```php
$username = $_GET['username'];   // 身份来自参数而非 session
$query = "select * from member where username='$username'";
```

用自己的账号登录，把 `username` 改成同事的，就能看别人的手机和住址。修复是查询条件绑定 `$_SESSION['username']`，参数只用来选展示字段。

## 十一、SSRF

`curl` 页把用户给的 URL 原样请求。

```php
curl_setopt($CH, CURLOPT_HEADER, FALSE);
curl_setopt($CH, CURLOPT_SSL_VERIFYPEER, FALSE);
$RES = curl_exec($CH);
```

内网 `127.0.0.1:8081` 上放了个不对外开放的页面，交给靶场去请求就拿到了内容。修复是协议白名单 + 解析后的 IP 不允许落在内网段。

## 十二、CSRF

改资料的接口没有 token，浏览器带着 Cookie 就认。

```php
header("location: csrf_get.php");   // 改完直接跳转，没有任何校验
```

写一个自动提交的表单放在攻击者页面，受害者一打开，邮箱就被改了。

![](../assets/img/lab/pika-csrf-profile.png)

修复是给每个表单加一次性 token，并且校验 `Referer`；敏感操作再要求输一次密码。

## 练完的结论

十二个页面，坏代码几乎都是同一个形状：把外部输入当成了程序的一部分。SQL 拼字符串、HTML 不转义、`require` 跟参数、`shell_exec` 跟参数、`unserialize` 用户数据——换汤不换药。

所以写代码时只有一句话要记：**用户输入永远是字符串，不是代码**。落到手上就是三件事——SQL 用预处理、输出先转义、路径和命令用白名单。
