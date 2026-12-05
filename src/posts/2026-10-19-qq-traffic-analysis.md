---
title: 抓一次 QQ 的包：TCP、TLS，还有没加密的文件
date: 2026-10-19
updated: 2026-12-05
category: 网络协议
tags: [Wireshark, QQ, TLS, 流量分析]
excerpt: 用 Wireshark 抓取自己 QQ 通信流量，依次验证传输层走 TCP 还是 UDP、聊天内容是否加密、传输的文件能否从流量里还原。
---

实验目的：抓取本机 QQ 在 PC 与手机、PC 与 PC 通信过程中的数据包，弄清传输层协议（TCP 还是 UDP）、正文是否加密，以及传输文件能否还原。

系统环境：Windows 物理机，PC 端 QQ 9.x（QQNT 内核）与手机端 QQ

实验工具：Wireshark、tshark、010 Editor、binwalk

## 实施细节

1、打开 Wireshark 开始抓包。QQ 通信端口不固定，捕获过滤器如果只填 port 443 会漏掉直连和媒体流，直接留空全量捕获，后续用显示过滤器筛选。抓包期间给手机发三条文字、一张图片、一个文档，再由手机回传一张图片，停止捕获并保存为 qq.pcapng。

2、排查传输层协议是 TCP 还是 UDP。在 Wireshark 菜单点「统计 -> 会话」，按字节数降序看，排在前面的几乎都是目标端口 443 的 TCP 会话；切到 UDP 标签页，平时只有零星小包，只有 P2P 直连传文件或音视频通话时流量才会明显上涨。

3、确认这些 443 流量确实属于 QQ。TLS（传输层安全协议）握手阶段会在 Client Hello 里携带明文域名字段 SNI，用下面两条显示过滤器筛出 QQ 相关连接。

```text
tls.handshake.type == 1
tls.handshake.extensions_server_name contains "qq.com"
```

分析：PC 端 QQ 9.x 采用 QQNT 架构，登录、拉消息、发文件信令以及手机与 PC 之间的中转传输都走 TCP 443 并套一层 TLS；只有局域网或打洞成功的 P2P 直连传文件、语音视频这类场景才会走高端随机端口的 UDP。老资料常写 QQ 用 UDP 8000，那是早期 OICQ 协议的旧情况。

4、验证聊天内容是明文还是加密。选中一条发往 qq.com 的 TCP 443 流，右键「追踪 -> TCP 流」。流开头是 TLS 握手，之后每条应用数据都以 17 03 03（TLS Application Data 记录头）开头，负载全部是不可读密文，搜不到任何发出的聊天文字。

分析：旧版 OICQ 协议虽然没有套 TLS、报文头里能看到版本号和 QQ 号，但消息体也用 16 轮 TEA 变种加密；现在的 QQNT 叠加了 TLS，信令、凭证和聊天正文在链路层全都是密文。

5、判断传输的文件能不能还原。如果文件经服务器中转走 TCP 443，外层有 TLS 加密，没有会话密钥解不开；如果是局域网或打洞成功的 P2P 直连，数据面走大流量 UDP 会话，包长整齐且文件本体没有再套加密，可以按文件头和文件尾特征截出来。另外如果文件走了未加密的 HTTP 下载，可以直接在 Wireshark 点「文件 -> 导出对象 -> HTTP」导出。

6、从 UDP 流手工还原文件。选中那条大流量 UDP 会话，右键「追踪 -> UDP 流」，左下角显示格式切到「原始数据」，另存为 dump.bin，再用 010 Editor 按常见文件魔数找起止位置。

```text
JPEG: 开头 FF D8 FF，结尾 FF D9
PNG:  开头 89 50 4E 47 0D 0A 1A 0A，结尾 49 45 4E 44 AE 42 60 82
GIF:  开头 47 49 46 38 39 61，结尾 3B
PDF:  开头 25 50 44 46，结尾 25 25 45 4F 46
ZIP/docx/xlsx/pptx: 开头 50 4B 03 04，结尾 50 4B 05 06
```

分析：比如还原 JPG 时，从 FF D8 FF 选中到 FF D9 另存为 .jpg 即可打开。如果还原后文件打不开，通常是 UDP 不重传导致丢了分片，先检查尾部标记是否完整，缺包时重抓比手工修快。

7、用命令行脚本批量提取。不想在图形界面点，可以用 tshark 导出十六进制流再用 Python 拼回二进制，或者直接丢给 binwalk 自动分离。

```powershell
tshark -r qq.pcapng -Y "udp.stream==3" -T fields -e data.data > hex.txt
```

```python
import re
s = open('hex.txt', encoding='utf-8').read()
open('dump.bin', 'wb').write(bytes.fromhex(re.sub(r'[^0-9a-fA-F]', '', s)))
```

```bash
binwalk -e dump.bin
```

8、记一下本次排查最常用的几条 Wireshark 显示过滤器，留作复查参考。

```text
tls.handshake.type == 1                                    # 只看 TLS 握手
tls.handshake.extensions_server_name contains "qq.com"     # 按 SNI 域名筛选
tcp.stream eq 5                                            # 只看指定 TCP 流
udp.stream eq 3                                            # 只看指定 UDP 流
frame contains 50:4b:03:04                                 # 搜索 ZIP 文件头
!arp && !nbns && !mdns                                     # 过滤局域网广播噪音
```

9、归档前的脱敏处理。提交截图或报告前，把本机 IP、QQ 号、昵称、群名和文件名全部打码，原始 pcapng 文件不要直接上传，里面会残留大量元数据。

## 实验小结

这次抓包把课本里抽象的传输层和加密概念落到了具体流量上。同样一个 QQ 客户端，控制面和聊天消息走 TCP 443 套 TLS，实时音视频和直连大文件走 UDP，不同业务选不同协议完全取决于可靠性和延迟的权衡。

动手排查时按「会话统计 -> 追踪单流 -> 看十六进制负载」这三步走，基本能快速定位问题。以后遇到其他客户端软件的流量分析，也可以直接套用这套排查顺序。
