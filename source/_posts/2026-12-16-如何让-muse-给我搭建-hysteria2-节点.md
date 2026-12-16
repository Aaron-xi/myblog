---
title: 如何让 Muse 给我搭建 Hysteria2 节点
date: 2026-12-16T20:15:00.000Z
published: true
tags:
  - "#技术分享"
---
<iframe width="560" height="315" src="https://www.youtube.com/embed/Td9NtZbr14I?si=Ytvv9cn51GXZaq_f" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>



感谢Ops World大佬分享

原视频<https://www.youtube.com/watch?v=Td9NtZbr14I&t=129s>

原文链接<https://blog.ywsj.eu.org/2026/12/muse-hysteria2.html>[](https://www.youtube.com/watch?v=Td9NtZbr14I&t=129s)

以前搭节点，要自己登录服务器、敲命令、改配置、开防火墙，折腾半天还容易出错。现在换个玩法：买一台 VPS，把信息交给 Muse，剩下的它全包了。整个过程就三步。

准备：先给 Muse 打开 SSH 出站权限

Muse 要登录你的服务器搭建节点，需要先允许它向外发起 SSH 连接。打开 Muse 设置 → 权限 → 直接网络协议，把「出站 SSH」开关打开（「其他 TCP 连接」「其他 UDP 流量」也可以一并打开，方便 Muse 验证订阅链接和测试节点）。搭建时如果弹出连接批准，点允许即可。没开这个权限，Muse 连不上服务器，后面两步都走不下去。

![](https://png.ywsj365.com/i/2026/12/14/12vzic4.png "Muse 设置-权限-直接网络协议，打开出站 SSH")

第一步：购买一台 VPS

随便买一台海外的 VPS 就行，配置不用高，LightNode 最低就是 1 核 2G 内存，完全够用，系统选 Ubuntu 24.04。地区优先选离你近的，比如香港、日本、新加坡，延迟低速度快。

服务器我用的是 LightNode，按小时计费、支持支付宝，购买链接：LightNode 官网（点此购买）。或者用 Evoxt：Evoxt 官网（点此购买）（最低 VM-0.5：1 核 512MB，$2.99/月，搭节点够用）。

买好以后记下三个信息：服务器公网 IP、用户名 root、root 密码。

第二步：把信息发给 Muse

打开 Muse，把下面这段话发给它（IP 和密码换成你自己的）：

```
vps:203.0.113.88
root
你的密码

帮我搭建 hysteria2 节点

bing 伪装、BBR 开启

节点保活：开机自启、崩溃自动重启

并帮我测试节点是否可用

最后直接生成
FlClash 订阅链接+通用订阅+单节点链接+二维码
```

就这么简单。Muse 会自己登录服务器，装好 Hysteria2、配好 bing 伪装、开启 BBR 加速，最后直接把订阅链接发给你：

FlClash 订阅链接：打开 FlClash，配置 → + → URL，粘贴进去就能用

通用订阅链接：v2rayN、Shadowrocket 等客户端都能导入

单节点链接：也可以直接复制导入

代理客户端推荐 FlClash（Windows/Mac/Android 都支持）：FlClash 下载（GitHub Releases）

整个过程你什么命令都不用敲，等它搭完复制订阅链接就行。

两个提醒

root 密码发给 Muse 之后，建议去 VPS 后台改一次密码，或者让 Muse 帮你关掉密码登录、只留密钥登录，更安全。

订阅链接里带随机密钥，不要公开分享，泄露了让 Muse 换一个就行。

自己搭的节点独享带宽，不用看别人脸色。想试的，买台 VPS 把信息丢给 Muse 就完事了。

进阶玩法：一台 VPS 同时搭建多个协议

只搭一个 Hysteria2 其实已经够用，但想更稳一点，可以在一台 VPS 上同时跑多个协议，互为备份，哪个不顺手就切哪个：

Hysteria2（UDP 443）：走 UDP，抗丢包能力强，网络丢包时也不容易降速，适合看视频、下载这类吃带宽的场景。

VLESS + Reality（TCP 443）：走 TCP，伪装成访问大网站的正常 HTTPS 流量，隐蔽性强，适合网络环境比较严格的时候。

Trojan（TCP 8443）：同样伪装成 HTTPS，兼容性好，很多客户端都支持；因为 TCP 443 已被 VLESS + Reality 占用，所以它改用 8443 端口。

三者端口和协议互不冲突（Hysteria2 是 UDP 443，VLESS + Reality 是 TCP 443，Trojan 是 TCP 8443），可以共存于同一台 VPS。搭好后让 Muse 生成一个统一订阅链接，里面包含全部节点，导入 FlClash 后一键切换，不用每个节点单独添加。

关于 Trojan 的提醒：Trojan 的标准玩法需要一个真域名并配上正规证书，伪装效果才完整；没有域名时用自签证书也能跑，但隐蔽性会打折。介意的话可以先只搭 Hysteria2 + VLESS + Reality，或者准备好域名再加 Trojan。

把下面这段话发给 Muse（IP 和登录方式换成你自己的）：

```
VPS IP：203.0.113.88
用户名：root
（密钥登录，不用密码；或在此填密码）

帮我在一台 VPS 上同时搭建多个协议的节点：
1. Hysteria2（UDP 443，bing 伪装）
2. VLESS + Reality（TCP 443，伪装大网站，伪装目标你自选，不用问我）
3. Trojan（TCP 8443；我没有域名，用自签证书，客户端配置里开启跳过证书验证，不要因为没域名停下来问我）

要求：
- BBR 开启
- 节点保活：开机自启、崩溃自动重启
- 检查并放行防火墙的 UDP 443、TCP 443、TCP 8443；端口被占就自动换可用端口，不要动我已有的服务
- 每个节点都帮我从外部实测是否可用，三个都通了再交付
- 最后生成一个统一订阅链接，里面包含全部节点（FlClash 订阅 + 通用订阅，带 AUTO 自动选速），再附每个节点的单节点链接和二维码；订阅文件名用「国家汉字+国家简称+协议」命名（如泰国TH-三协议.yaml，单协议如日本JP-Hysteria2.yaml），不要用随机数字，导入客户端后配置名一目了然。
```

搭完后把统一订阅链接导入 FlClash（配置 → + → URL），三个节点会一起出现。日常用 Hysteria2 跑速度，遇到 UDP 不通或不稳定的网络，就切到 VLESS + Reality 或 Trojan。
