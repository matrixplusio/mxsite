---
# 首页由 layouts/home.html 渲染；电商与培训业务只在「关于」页介绍，首页聚焦安全与研发运维

hero:
  eyebrow: "开源安全平台 · 工程服务"
  title: "让企业的安全与基础设施<br>可见、可控、可审计"
  content: "MatrixPlus 是一支互联网团队，成员来自全球各地。我们的目标是做开源世界里最好的安全产品：覆盖工作负载安全、身份、资产与工单，并以渗透测试、护网驻场与研发运维服务，帮助企业把安全真正落到生产环境。"
  primary:
    label: "预约交流"
    link: "/contact/"
  secondary:
    label: "了解产品"
    link: "/products/"
  badges:
    - "核心代码开源"
    - "支持私有化部署"
    - "等保 2.0 合规基线"
  arch:
    label: "MatrixPlus 平台"
    nodes:
      - name: "mxcwpp"
        desc: "检测威胁"
        icon: "shield"
      - name: "mxcmdb"
        desc: "查清归属"
        icon: "graph"
      - name: "ticketdesk"
        desc: "闭环处置"
        icon: "ticket"
    identity:
      name: "mxid 统一身份"
      desc: "SSO · MFA · SCIM · 细粒度授权"
    infra: ["主机", "容器", "Kubernetes", "多云"]

stats:
  - value: "3000+"
    label: "mxcwpp 生产部署主机"
  - value: "4"
    label: "款开源核心产品"
  - value: "4"
    label: "业务方向"
  - value: "AGPL / MIT"
    label: "开源协议"

products:
  eyebrow: "产品"
  title: "一套开源产品矩阵，覆盖安全运营全链路"
  subtitle: "社区版完整开源，企业版面向规模化生产。标准协议对接，不锁定。"
  more_label: "查看详情"
  items:
    - name: "mxcwpp"
      tag: "云工作负载保护 · CWPP"
      desc: "主机、容器、Kubernetes 统一防护。基于 eBPF 的运行时检测，漏洞、基线、合规一体化。"
      link: "/products/mxcwpp/"
      icon: "shield"
    - name: "mxid"
      tag: "身份与访问管理 · EIAM"
      desc: "SSO、自适应 MFA、身份生命周期与策略即代码授权，支持 OAuth / OIDC / SAML / SCIM。"
      link: "/products/mxid/"
      icon: "key"
    - name: "mxcmdb"
      tag: "IT 资产与运维 · CMDB"
      desc: "登记服务器、虚拟机与网络设备的归属，免 Agent 采集，集成 SSH 密钥、批量执行、Web 终端与审计。"
      link: "/products/mxcmdb/"
      icon: "graph"
    - name: "ticketdesk"
      tag: "工单与告警联动"
      desc: "告警自动建单、可视化审批流，让每一条告警都有人跟进、有记录可查。"
      link: "/products/ticketdesk/"
      icon: "ticket"
    - name: "mxwaf"
      tag: "Web 应用防火墙 · WAF"
      badge: "预览版 · 即将开源"
      desc: "WAF 与入口网关合一，在转发流量的同一条路径上检测并拦截攻击。内测中，欢迎试用。"
      link: "/products/mxwaf/"
      icon: "wall"
  flow:
    title: "一条安全告警，在 MatrixPlus 里怎么走完"
    steps:
      - title: "发现"
        desc: "mxcwpp 在工作负载上检测到异常行为或高危漏洞。"
      - title: "定位"
        desc: "在 mxcmdb 中查到对应主机的负责人、项目与环境。"
      - title: "处置"
        desc: "ticketdesk 生成工单并派发，按流程审批与跟踪。"
      - title: "审计"
        desc: "全程经由 mxid 身份认证，每一步操作都可追溯。"

services:
  eyebrow: "服务"
  title: "不止产品，还有一支能驻场的工程团队"
  subtitle: "从一次性的渗透测试，到长期的安全运营与研发运维外包。"
  more_label: "了解服务"
  items:
    - title: "网络安全服务"
      icon: "radar"
      desc: "从漏洞与攻防到长期安全运营，全链路守护企业核心业务。"
      points:
        - "渗透测试与代码审计"
        - "护网行动驻场（蓝队 / 红队）"
        - "等保 2.0 合规咨询与整改"
        - "安全运营与应急响应"
      link: "/services/#security"
    - title: "软件研发与运维"
      icon: "code"
      desc: "把安全工程能力延伸到通用业务，从定制系统到长期运维。"
      points:
        - "定制软件研发"
        - "中台与数据平台搭建"
        - "DevOps / SRE 咨询与落地"
        - "云平台运维托管"
      link: "/services/#engineering"

industries:
  eyebrow: "行业方案"
  title: "为强监管与高对抗场景而生"
  subtitle: "按行业的合规要求与威胁模型组合产品与服务。"
  items:
    - name: "金融"
      title: "强监管下的安全与合规底座"
      desc: "统一身份、核心系统防护与面向监管的审计证据。"
      link: "/solutions/#finance"
      icon: "bank"
    - name: "政府 / 央国企"
      title: "私有化部署与等保合规一体化"
      desc: "全栈私有化交付，配合等保测评与护网行动。"
      link: "/solutions/#gov-soe"
      icon: "landmark"
    - name: "跨国企业"
      title: "海外子公司一站式安全运营"
      desc: "驻场工程师 + mxcwpp 企业版补位本地安全团队，报表对齐总部口径。"
      link: "/solutions/#multinational"
      icon: "globe"
    - name: "互联网 / SaaS"
      title: "云原生安全 + 工程外援"
      desc: "Kubernetes 原生防护，研发与运维人力弹性补位。"
      link: "/solutions/#internet"
      icon: "cloud"
  more:
    label: "查看全部行业方案"
    link: "/solutions/"

why:
  eyebrow: "为什么选择 MatrixPlus"
  title: "可以验证，而不只是承诺"
  items:
    - title: "开源可审计"
      icon: "open"
      desc: "核心产品以 AGPL-3.0 或 MIT 协议开源，代码、协议、数据格式全部公开，不存在黑盒。"
    - title: "经过生产验证"
      icon: "server"
      desc: "mxcwpp 已在 3000+ 台主机上运行，覆盖跨国企业、政企与互联网业务。"
    - title: "私有化与合规"
      icon: "lock"
      desc: "支持全栈私有化部署，内置 CIS、NIST 与等保 2.0 配置基线。"
    - title: "工程师直接对接"
      icon: "users"
      desc: "做产品的工程师也做渗透、护网与驻场，团队持有 CISP、CISP-PTE、CISSP、CCSK 等认证，问题不在层层转述中走样。"

insights:
  title: "最新动态"
  subtitle: "安全研究、工程实践与团队故事。"
  more_label: "前往智库"

cta:
  title: "和 MatrixPlus 团队聊聊您的场景"
  content: "正在评估 CWPP、身份平台，或需要一支安全与研发团队？告诉我们您的目标，我们通常在 1–2 个工作日内回复。"
  primary:
    label: "联系我们"
    link: "/contact/"
  secondary:
    label: "浏览开源项目"
    link: "/open-source/"
---
