---
title: "2026 年 11 月 Java 生态在野利用汇总：Apache Roller、Apache Axis、GeoServer"
meta_title: "2026 年 11 月 Java 在野利用漏洞汇总：Roller / Axis / GeoServer — MatrixPlus"
description: "11 月有三个 Java 生态组件的漏洞被 CISA 列入已知在野利用目录（KEV），全部无需认证。本文整理影响版本、修复方式与临时缓解，其中 Apache Axis 1.x 已停止维护、不会发布修复版本。"
date: 2026-12-12T08:30:00+08:00
categories: ["安全研究"]
category: "research"
author: "MatrixPlus 团队"
tags: ["java", "kev", "漏洞预警", "apache-roller", "apache-axis", "geoserver"]
draft: false
---

2026 年 11 月，美国 CISA 的已知在野利用漏洞目录（KEV）新收录了三个 Java 生态组件的漏洞。它们有几个共同点：**都不需要认证**、都和「类型 / 类名 / 服务名在校验之前就被处理」有关，而且其中一个组件已经停止维护。

| 组件 | CVE | 类型 | 评分 | 收录 KEV |
|---|---|---|---|---|
| Apache Roller | CVE-2026-129448 | 反序列化（CWE-502） | 9.8（Apache） | 11-20 |
| Apache Axis 1.x | CVE-2026-90436 | 不安全反射（CWE-470） | 9.8（CISA-ADP） | 11-18 |
| GeoServer | CVE-2026-120705、CVE-2026-129243 | XML 注入、授权绕过 | 8.6 / 8.8（GitHub） | 11-27 |

本文只写影响判断与处置，不涉及利用细节。

## 一、Apache Roller：XML-RPC 端点在认证前反序列化

**问题**：Roller 的 XML-RPC 端点在认证请求者之前，就接受并反序列化扩展类型，未认证的远程攻击者可借此执行任意代码。Apache 在 CVE 记录中明确写道该漏洞「正在被积极利用」。

**影响与修复**

- CVE-2026-129448：4.0.0 至 6.1.4。
- 同一问题的早前编号 CVE-2026-82384（2026-09-28 发布）：6.1.5。
- 两者的修复版本都是 **6.1.6**。

**临时缓解**（来自 Apache 的 CVE 记录）

- 在 `WEB-INF/web.xml` 中把 `enabledForExtensions` 设为 `false`，或删除 `/roller-services/xmlrpc` 的 servlet 映射，然后重启。
- 注意：**只在管理界面里关闭 XML-RPC 不够**。早前的记录说明，该 servlet 的映射是无条件的，全局开关关闭时请求仍会被解析。

## 二、Apache Axis 1.x：已停止维护，不会有修复版本

**问题**：Axis 1.x 在校验类型之前，就按 SOAP fault 消息里的类名去解析并实例化类；当应用 classpath 上存在合适的类时，未认证的远程攻击者可以执行任意代码。按服务配置的认证处理器挡不住它。

**影响与修复**

- 影响 Axis 1.x 全部版本（至 1.4）。
- Apache 明确表示 **Axis 1 已停止维护（EOL），不打算发布修复这一问题的 1.x 版本**。
- 官方建议：**迁移到其他 SOAP 引擎，例如 Apache Axis2/Java**；过渡期可以自行应用 CVE 记录中给出的修复提交（`41f3b4e8`）。

**评分说明**：Apache（CNA）只给出了「critical」的文字定级，9.8 分来自 CISA 的补充评估（CISA-ADP）。

Axis 1.x 往往藏在老旧的 Java Web 应用和第三方产品里，而不是作为独立服务部署。排查时不要只看「有没有部署 Axis」，要看各个应用的依赖里有没有 `axis:axis` 或 `org.apache.axis:axis`。

## 三、GeoServer：两个漏洞 + 漏洞链

**CVE-2026-120705（XML 注入）**：WFS 2.0 GetFeatureById 存储查询中，请求参数未经转义就被代入 XML 模板，未认证的攻击者可以让服务器读取 GeoServer 进程可访问的本地文本文件，或请求攻击者指定的 HTTP(S) 地址（SSRF）。

**CVE-2026-129243（授权绕过）**：带前缀的 service 参数会被分发器解析成 WFS，但服务级安全规则检查的是未解析的名字，因此只靠服务级角色检查保护的操作可以被绕过。

**漏洞链**：CISA 在 KEV 中说明，这两个漏洞可以与 CVE-2026-129244、CVE-2026-129245、CVE-2026-129242 串联，实现**未认证远程代码执行**。两份 GitHub 公告本身描述的是文件读取、SSRF 与授权绕过，RCE 的结论来自整条链。

**影响与修复**

- GeoServer 2.27.6 及以下、2.28.0–2.28.5、3.0.0–3.0.1 受影响。
- 修复版本：**2.27.7、2.28.6、3.0.2**（CVE-2026-120705 同时涉及 GeoTools，修复版本为 33.7、34.6、35.2）。

**临时缓解**（来自 GeoServer 的 GitHub 公告）

- 用服务安全限制或关闭匿名用户的 WFS；不需要 WFS 时直接关闭。
- 在 GeoServer 前面的代理上拦截 service 参数中包含 `/` 的请求。
- 检查 `wfs/query` 与 `workspaces/*/wfs/query` 下是否有不是你创建的存储查询。

## 四、共同的教训

1. **「先处理、后校验」是这三个漏洞的共同根因**：Roller 在认证前反序列化，Axis 在校验前实例化类，GeoServer 检查的名字和实际分发的名字不一致。
2. **停止维护的组件不会等来补丁**。Axis 1.x 只能迁移或自行打补丁，越早盘点越主动。
3. **管理界面上的开关不等于真的关掉了**。Roller 的例子说明，缓解措施要以厂商给出的配置为准，并在改完后实际验证。

## 五、用 mxcwpp 盘点

[mxcwpp](/products/mxcwpp/) 的漏洞库会同步各发行版官方公告与 OSV 数据，并与主机上的软件包比对。需要注意：Roller、Axis、GeoServer 通常以 WAR 包或应用依赖的形式部署，不一定作为系统软件包出现，按软件包匹配可能覆盖不到。建议结合应用的依赖清单（如 `pom.xml`、`WEB-INF/lib`）逐个核对版本。

## 参考来源

- CVE-2026-129448：<https://www.cve.org/CVERecord?id=CVE-2026-129448>
- CVE-2026-82384：<https://www.cve.org/CVERecord?id=CVE-2026-82384>
- CVE-2026-90436：<https://www.cve.org/CVERecord?id=CVE-2026-90436>
- GeoServer 公告 GHSA-39mw-5chv-jh47：<https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47>
- GeoServer 公告 GHSA-rv5g-g2r9-58rj：<https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj>
- CISA 已知在野利用目录（KEV）：<https://www.cisa.gov/known-exploited-vulnerabilities-catalog>

需要协助排查，欢迎[联系我们](/contact/)。
