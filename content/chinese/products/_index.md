---
title: "所有产品"
meta_title: "所有产品 — MatrixPlus"
description: "MatrixPlus 围绕「安全」与「身份」打造企业级产品矩阵 —— 社区版开源, 企业版商业, 标准接口, 拒绝锁定。"
layout: "products"
draft: false

label_detail: "查看详情"
label_contact: "联系销售"
label_highlights: "关键能力"

products:
  - key: "mxcwpp"
    tag: "云工作负载保护 · CWPP"
    name: "mxcwpp"
    tagline: "面向云原生的工作负载保护平台"
    status:
      key: "ga"
      label: "正式版"
    description: "在主机、容器、Kubernetes 之间提供统一的安全防护视角。运行时检测、漏洞管理、配置基线、合规审计一站式。社区版完整开源, 企业版面向规模化生产。"
    detail_url: "/products/mxcwpp/"
    repo_url: "https://github.com/matrixplusio/mxcwpp"
    contact_url: "/contact/"
    highlights:
      - "主机 · 容器 · Kubernetes 统一防护"
      - "eBPF 运行时威胁检测"
      - "镜像 / 主机漏洞扫描与闭环"
      - "CIS / NIST / 等保 配置基线"
      - "代码扫描 (SAST) 与依赖审计"
      - "OpenTelemetry / OCSF 开放标准"
      - "插件化检测规则架构"
      - "攻击链路可视化与处置"
    editions:
      - name: "社区版 · Community"
        open: true
        label: "AGPL-3.0"
        description: "完整核心能力，免费开源。个人、小团队、社区贡献者均可使用。"
      - name: "企业版 · Enterprise"
        open: false
        label: "商业授权"
        description: "面向生产规模化客户。HA、多租户、合规、SLA 与长期支持。"

  - key: "mxwaf"
    tag: "Web 应用防火墙 · WAF"
    name: "mxwaf"
    tagline: "WAF 与入口网关合一"
    status:
      key: "beta"
      label: "预览版 · 内测中"
    description: "在转发流量的同一条路径上检测并拦截攻击。基于原版 Envoy 与 Rust 检测引擎，用 Kubernetes Gateway API 接入，默认先观察、再拦截。预览版不推荐用于生产防护。"
    detail_url: "/products/mxwaf/"
    contact_url: "/contact/"
    highlights:
      - "兼容 ModSecurity 规则语法与 OWASP CRS"
      - "SQL 注入、XSS、命令注入等语义分析"
      - "IP 黑白名单、频率限制与等候室"
      - "OIDC、JWT 与客户端证书认证"
      - "Gateway API 路由，支持 gRPC 与 WebSocket"
      - "按站点或路由逐个打开拦截"
      - "误报一键放行，操作留审计"
      - "告警通知、Prometheus 指标与访问日志"
    editions:
      - name: "预览版 · Preview"
        open: false
        label: "即将开源"
        description: "0.1 版内测中，即将以 AGPL-3.0 协议开源。想提前试用，欢迎联系我们。"

  - key: "mxcmdb"
    tag: "配置管理 · CMDB"
    name: "mxcmdb"
    tagline: "开源 IT 资产管理与运维控制台"
    status:
      key: "ga"
      label: "正式版"
    description: "把物理服务器、虚拟机、云主机与网络设备的归属登记清楚，并在同一个控制台里完成 SSH 密钥、批量执行、Web 终端与操作审计，目标主机无需安装 Agent。"
    detail_url: "/products/mxcmdb/"
    repo_url: "https://github.com/imkerbos/mxcmdb"
    contact_url: "/contact/"
    highlights:
      - "资产台账：物理机 / 虚拟机 / 云主机 / 网络设备 / 机柜"
      - "项目、负责人、部门、环境与自定义标签"
      - "免 Agent 采集：通过 SSH 获取系统与硬件信息"
      - "SSH 密钥下发、回收与轮换"
      - "批量命令、剧本编排与文件分发"
      - "Web 终端与会话录制回放"
      - "IP 地址管理 (IPAM)"
      - "审批流程与操作审计"
    editions:
      - name: "社区版 · Community"
        open: true
        label: "AGPL-3.0"
        description: "资产管理与运维控制台全部功能，免费开源。"
      - name: "企业版 · Enterprise"
        open: false
        label: "商业授权"
        description: "部署支持、定制开发与长期维护。"

  - key: "ticketdesk"
    tag: "工单与服务台"
    name: "ticketdesk"
    tagline: "开源企业工单与服务台系统"
    status:
      key: "ga"
      label: "正式版"
    description: "面向 IT、安全与客户支持团队的开源工单系统：多渠道受理、SLA 管理、自动化工作流与客户门户，一套搞定。可与 mxcwpp / mxid 联动，形成完整的运营闭环。"
    detail_url: "/products/ticketdesk/"
    repo_url: "https://github.com/imkerbos/ticketdesk"
    contact_url: "/contact/"
    highlights:
      - "多渠道工单受理 (Web / 邮件 / API / IM)"
      - "工单分配与升级策略"
      - "SLA 管理与超时提醒"
      - "可视化工作流编排"
      - "客户自助门户与知识库"
      - "报表、看板与导出"
      - "与安全平台联动"
      - "完整 REST API"
    editions:
      - name: "社区版 · Community"
        open: true
        label: "MIT"
        description: "完整工单与服务台能力，免费开源。"
      - name: "企业版 · Enterprise"
        open: false
        label: "商业授权"
        description: "高可用、深度集成、合规审计与长期支持。"

  - key: "mxid"
    tag: "身份与访问管理 · EIAM"
    name: "mxid"
    tagline: "企业身份与访问管理平台"
    status:
      key: "ga"
      label: "正式版"
    description: "一体化的企业 EIAM 平台，统一身份、访问与合规。社区版开源完整核心能力，企业版面向规模化企业治理与高可用部署。"
    detail_url: "/products/mxid/"
    repo_url: "https://github.com/matrixplusio/mxid"
    contact_url: "/contact/"
    highlights:
      - "OAuth 2.0 / OIDC / SAML / SCIM 协议栈"
      - "SSO + 自适应多因素认证 (MFA)"
      - "员工生命周期自动化"
      - "策略即代码 (RBAC / ABAC / ReBAC)"
      - "Passkey / WebAuthn 无密码登录"
      - "审计日志与合规报表"
      - "OPA / Cedar 策略适配"
      - "Terraform Provider 与 CLI"
    editions:
      - name: "社区版 · Community"
        open: true
        label: "AGPL-3.0"
        description: "完整 EIAM 核心能力，免费开源。中小企业、初创团队、自建身份底座的工程团队适用。"
      - name: "企业版 · Enterprise"
        open: false
        label: "商业授权"
        description: "面向规模化企业。HA、合规报表、Workforce + Customer 双域治理、SLA。"

# Roadmap (可选, 后续新产品时填)
roadmap_title: "更多产品在路上"
roadmap_subtitle: "围绕安全、身份与数字化基础设施的更多能力，正在打磨中。"
roadmap:
  - tag: "敬请期待"
    name: "更多能力"
    description: "围绕安全运营、数据治理、AI 安全等方向，我们正在评估下一批可独立成品的能力。如对某个方向感兴趣，欢迎与我们交流。"

cta_title: "想了解哪个产品适合您?"
cta_subtitle: "我们可以根据您的场景，提供产品选型建议与定制部署方案。"
cta_label: "联系我们"
---
