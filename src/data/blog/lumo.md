---
title: Lumo 测速截图怎么看：AnyTLS兼容、节点倍率与套餐选择
description: 对照 Lumo 的广州移动和长沙电信测速图，看看 AnyTLS 怎么确认、Basic 和 Premium 怎么扣量，以及四档套餐有什么不同。
pubDatetime: '2026-10-27'
author: Ermaozi
tags:
  - 机场推荐
  - Lumo
  - AnyTLS
---

读者发来两张 Lumo 测速图：一张是广州移动 1Gbps，另一张是长沙电信 2Gbps。运营商和带宽都不同，不能直接比谁快。要不要试 Lumo，我会先看手里的客户端能不能连 AnyTLS，再看常用的节点怎么扣流量。

<a href="https://s1.lumo-invite.com/sign-up/?code=Duy8hdoL" rel="sponsored nofollow noopener" target="_blank">查看 Lumo 套餐与试用条件</a> · [公告频道](https://t.me/Lumo_Notice)

![用户提供的 Lumo 标志](https://www.ermao.net/images/lumo/logo.png)

## 两张原图分别记录了什么

![用户提供的广州移动 Lumo 测速原图，保留 SpeedCentre+ 水印](https://www.ermao.net/images/lumo/speed-guangzhou-20261025.jpg)

广州图标注的是 **2026-10-25 20:07:51 CST**，用移动 1Gbps、6 线程测了 10.77GB。

![用户提供的长沙电信 Lumo 测速原图，保留 SpeedCentre+ 水印](https://www.ermao.net/images/lumo/speed-changsha-20261025.jpg)

长沙图标注的是 **2026-10-25 21:38:24 CST**，用电信 2Gbps、6 线程测了 10.42GB。

图里 EG01 的速度栏是空的，别把这一行算成测速成功。表格行数也不等于独立节点数；图里的 10.77GB 和 10.42GB 是测试消耗，不是套餐额度。

## AnyTLS 兼容先于速度比较

商家资料和截图都标了 AnyTLS。先看[客户端公告](https://t.me/Lumo_Notice/4)，对照自己用的客户端版本、内核和可选的订阅格式。能导入之后，记得更新一次节点，再打开平常用的应用确认能连。Clash、Shadowrocket 和路由器固件各有不同版本，别只按客户端名字判断。

如果页面仍打不开，先检查系统代理或接管模式，也可以按[本站排障顺序](/posts/vpn-troubleshooting-guide/)查。发日志求助前，记得删掉订阅链接。

## Basic 与 Premium 的计费差异

按商家给的说明，Basic 是优化直连，01:00–19:00 按 0.6 倍扣量，19:00–01:00 按 1.0 倍扣。**说明没写按哪个时区算**，测速图上的 CST 也不能回答这个问题。

商家把 Premium 标为 Gomami / DMIT 三网精品线路，图里有节点标了 **2.8×**。别从线路名字推断独享或更快，也别用旧图猜现在的倍率。试用时开一下常用应用，再回账户看实际扣了多少流量。

## 用量确定后再选套餐

下表按读者提供的商家资料整理，流量单位是 GiB。

| 套餐 | 价格 | 流量周期 |
| --- | --- | --- |
| Lite | 119元/年 | 365GiB/年 |
| Plus | 29元/月 | 150GiB/月 |
| Pro | 45元/月 | 250GiB/月 |
| Max | 79元/月 | 450GiB/月 |

Lite 的 365GiB 是**全年总量**，不是每月发，也不是不限时包。Plus、Pro、Max 另有季付、半年付和年付，资料没给这些档位的价格。第一次用，可以先问有没有试用；想付费试一个月，再看小档月付。<a href="https://s1.lumo-invite.com/sign-up/?code=Duy8hdoL" rel="sponsored nofollow noopener" target="_blank">查看 Lumo 套餐与试用条件</a>。

## 尚需在购买前问清的条款

活动资料写着新用户下单填 `hellolumo` 减 10 元，注册可试用。下单时看结算页是否减了钱；试用多久、给多少流量、能不能叠券，以及退款和设备数，资料没写清。

据商家介绍，Lumo 成立于 2026 年，约 40 个节点会变动，常见地区有香港、台湾、新加坡、日本、美国，合计覆盖 10 多个地区。商家还提到自建 DNS、监控、负载均衡，以及 Netflix、ChatGPT 和 Gemini 支持。用哪个平台，就拿试用在那个平台上试。

资料：读者提供的介绍与原图、[二毛主站的 Lumo 文章](https://www.ermao.net/blog/lumo/)和官方公告。另可看 [XXYun 历史测速记录](/posts/xxyun/)或[机场候选清单](/posts/vpn-recommendation/)。入口含推广链接，本站可能获得佣金。
