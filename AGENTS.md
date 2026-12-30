# AGENTS.md

本文件供 AI 编程代理阅读，帮助其快速理解本项目。

## 项目概览

本项目是一个单文件项目，仓库内唯一的代码文件是 `overwrite.js`。它是 Clash Verge Rev 与 Mihomo Party 通用的「脚本覆写」（JavaScript 覆写脚本），导出一个 `function main(config)` 函数：订阅的原始 YAML 配置被解析为对象后传入，函数原地修改并返回该对象，覆写结果作为最终生效的 Mihomo 内核配置。

主要功能：

- 强制将策略组精简为四个：`🚀 Proxies`（select，全部节点，**首位为 `🔄 Fallback`**，新装配置默认即自动故障转移，选中具体节点则回到手动模式）、`🇺🇸 US`（select，按名称正则筛选美国节点；**刻意不设兜底成员**，筛不到美国节点时应表现为无可用出口而不是静默回落）、`🔄 Fallback`（fallback，自动切换健康节点）、`🐟 Others`（select，未命中规则的兜底出口，成员为 DIRECT、`🚀 Proxies`、`🔄 Fallback` 与全部节点）。不自定义 `GLOBAL` 分组，由 Mihomo 内置 GLOBAL 兜底。
- 前置/中转/跳板分组不删除，改建为 `url-test` 附在四个固定分组之后，由内核自动选择延迟最低的前置节点。识别条件：节点 `dialer-proxy` 引用（强证据），或名称命中 `RELAY_GROUP_REGEX` **且未被任何规则引用**（名称命中只是弱证据，机场常把总组命名为「中转专线」）。可见性由 `RELAY_GROUP_HIDDEN`（默认 `false`）控制：入口全挂时出口节点仍显示「可用」，只有入口分组能反映真实链路状态。测速地址沿用原分组配置，缺省用国内可达的 `RELAY_HEALTH_CHECK_URL`（中转节点在国内，用 gstatic 会被全部误判失败）；间隔缺省 `RELAY_HEALTH_CHECK_INTERVAL`（60 秒，比出口更快发现入口故障）。前置节点仅作入口，从四个固定出口分组的成员中排除；前置分组引用的 provider 也从出口组的 `use` 中排除。**成员为空时绝不补 `DIRECT`**：`DIRECT` 延迟最低会被 `url-test` 永远选中，依赖该分组的 `dialer-proxy` 链会被静默降级为直连。无可用成员时降级为 `select` 并以 `REJECT` 占位（失败关闭而不静默直连，与 `🇺🇸 US` 空组一致），同时清理无效的 `use`。前置分组引用到的其他分组递归保留并隐藏（`auxGroupNames` 在第四章预先递归收集）；其中非空的 `select` 组改建为 `url-test`（隐藏的 `select` 无法切换，会永远停在第一个成员）。
- 仅包装内置策略的分组（如「拦截」→[REJECT]、「不拦截」→[PASS]，含成员全是此类分组的开关组如「🛑 广告拦截」）会被删除，规则引用改写为解析出的内置策略（多个内置策略时按 REJECT > REJECT-DROP > PASS > DIRECT 优先）。带 `include-all` 的分组以及**已保留的前置/辅助分组**（`relayGroupNames` / `auxGroupNames`）不会被当作纯内置包装组删除——后者可防止空辅助组补占位策略后二次执行被重新归类吞掉，保证幂等。
- 同名节点去重（保留第一个）：Mihomo 遇到重名节点会判定整份配置非法（`proxy xxx is the duplicate name`）。
- 为所有 proxy-provider 强制开启健康检查，并兼容订阅的驼峰 `healthCheck` 写法（内核只认中划线 `health-check`，两者并存时订阅自带的测速地址会被静默丢弃）。`lazy` 缺省由 `PROVIDER_HEALTH_CHECK_LAZY` 控制。
- 重写路由规则中引用已删除策略组的策略名（`SUB-RULE` 末段是子规则名不改写；`stripNoResolve` 循环剥离末尾多个 `no-resolve` / `src` 附加参数并原样拼回，避免把 `src` 误当策略名导致真分组名残留悬空），删除旧 `MATCH` 规则并在末尾统一追加 `MATCH,🐟 Others`。`sub-rules` 内的策略（含其中的 `MATCH`）一并改写，否则会指向已删除分组导致内核拒绝加载。
- **国内流量绝不能被改写进代理分组**：指向「国内直连」类分组的规则回落到 `DIRECT`；`GEOIP,CN` / `GEOSITE,cn`（含 `cn@属性` 写法）/ `*.cn` / 命中 `CN_RULE_SET_NAME_REGEX` 的常见国内 `RULE-SET`（`cn`/`china`/`direct`/`ChinaDomain` 等）即使被改写进 `🚀 Proxies` 等四个代理分组，也会被 `isCnRouteRule` 强制拉回 `DIRECT`。`DIRECT_POLICY_REGEX` 除 `国内|大陆|境内|直连|direct|\bcn\b`（`\bcn\b` 避免误伤 `CN2 GIA`）外还包含 `白名单|绕过|不代理|中国|\bchina\b` 等候选词，但必须经 `isDirectPolicyName` / `isDirectPolicyGroup` 复核：`STRONG_DIRECT_POLICY_REGEX`（国内/大陆/白名单等强词）直接认；弱 `直连`/`direct`/`CN`/`绕过` 命名若命中 `DIRECT_LINE_EXCLUDE_REGEX`（专线/线路/中转/隧道/IPLC/IEPL）则排除，对已知分组还要求 `groupHasDirectMember` 为真——防止「直连专线」「CN-IPLC」等代理线路组被误判成 `DIRECT`，也让这类线路组能正常参与 `detectAirportGroup`。`detectAirportGroup` 用 `isDirectPolicyGroup` 排除真直连分组（而非裸正则），避免把 `🎯 全球直连` 误判成机场主分组。
- **删除原分组时保留其默认出口意图**（`resolveDeletedGroupPolicy` 生成 `deletedGroupPolicyByName` 供 `resolveOldPolicy` 统一查询）：优先级为 `builtinWrapperByName`（纯包装组）→ `airportGroupName`（机场主组→`🚀 Proxies`）→ `CHATGPT_POLICY_REGEX`（`chatgpt|openai`，`detectAirportGroup` 同样排除）与 `US_POLICY_REGEX` → `🇺🇸 US` → `isDirectPolicyGroup` → `DIRECT` → **默认直连服务组推断**（`select`/`url-test`/`fallback` 类型、名称不命中 `PROXY_SELECTOR_NAME_REGEX`、首成员为 `DIRECT` 或纯 DIRECT 包装组/国内直连子组，如 `[DIRECT, 🚀 节点选择]` 的爱奇艺/腾讯视频/Apple/Steam 组）→ `DIRECT`；其余默认走代理的分组 → `🚀 Proxies`。首成员为代理的服务组仍归 `🚀 Proxies`，不强行直连。
- **`rule-providers[].proxy` 与 `proxy-providers[].proxy` 的悬空引用改写与路由规则共用 `resolveOldPolicy`**：引用已删除直连组映射为 `DIRECT`、美国/ChatGPT 组映射为 `🇺🇸 US`、保留的前置/辅助组及内置/四固定组保持不变，不再单独写一套只改到 `🚀 Proxies` 的逻辑导致国内规则集下载被强制走代理。
- **`.cn` 顶级后缀兜底直连**：由 `CN_DIRECT_SUFFIXES`（默认 `["cn"]`，设为 `[]` 关闭）生成 `DOMAIN-SUFFIX,cn,DIRECT` 等规则，插入在 `gfw-mrs` 规则集**之后**、`GEOIP,CN` 与 `MATCH` **之前**，并纳入 `forcedRules` 按键去重。原因：部分订阅（或经客户端合并展开后）只有 `GEOIP,CN` 而没有 `DOMAIN-SUFFIX,cn` / `GEOSITE,cn`，解析到境外 IP 的 `.cn` 站点（海外镜像、海外 CDN）会穿透 `GEOIP,CN`（含 `no-resolve` 条目）落到 `MATCH,🐟 Others`；一旦用户把 `🐟 Others` 选成代理节点，这些站点就会走境外代理出口被拒/限流。放在 `gfw-mrs` 之后是为了让 GFW 列表里确实被墙的少数 `.cn` 域名仍优先命中代理。
- **额外指定直连域名与关键词**：由 `EXTRA_DIRECT_DOMAINS`（含 `sonovault.now` 与大陆 B 站主站/API/CDN/PCDN 域名）生成 `DOMAIN-SUFFIX,<domain>,DIRECT` 规则，由 `EXTRA_DIRECT_KEYWORDS`（默认 `["302kodo", "302ppio"]`，B 站 PCDN 调度关键词）生成 `DOMAIN-KEYWORD,<keyword>,DIRECT` 规则，与 `CN_AI_DOMAINS` 一起**放在规则最前面**，并纳入 `forcedRules` 按键去重以保证幂等。用于「直连正常，但经境外代理出口被目标站拦截/限流/TLS 握手超时」的场景——这类域名既会因专用分组被精简而改写进 `🚀 Proxies`，也会因 `GEOIP,CN` 带 `no-resolve` 穿透落到 `MATCH,🐟 Others` 走代理。B 站清单刻意排除 `bilibili.tv`、`biliintl.com` 等国际版 `@!cn` 域名；同一产品主站与 API 子域建议整域放入，避免会话/Cookie 来源 IP 不一致。
- 在中国大陆 AI 产品主站（DeepSeek、Kimi、豆包等）置顶 DIRECT 分流规则；ChatGPT/OpenAI 域名与 `ChatGPT`/`OpenAI` 专用分组规则走 `🇺🇸 US`；常用测速网站与常用国外网站（`FOREIGN_COMMON_DOMAINS`：Google、YouTube、X 等）走 `🚀 Proxies`。
- GitHub 单独用 `DOMAIN-KEYWORD,github`（`GITHUB_KEYWORD`）覆盖全部含 `github` 的域名，再补 `GITHUB_RELATED_DOMAINS`（`ghcr.io`、`vscode.dev`）。原因：Release 产物与 Issue/README 图片托管在 `github-production-*-asset-*.s3.amazonaws.com`，后缀规则命中不了；这些子资源落到 `🐟 Others`（首位 DIRECT）就会直连，浏览器一直等它们，表现为「GitHub 加载很慢、页面转圈」。
- 注入 GFW 规则集（rule-provider 键名 `gfw-mrs`，引用活跃维护的 MetaCubeX meta-rules-dat `geosite/gfw.mrs`），被墙网站统一走 `🚀 Proxies`。`RULE-SET` 规则插到订阅的**第一条中国大陆归属判断之前**（`GEOIP,CN` / `GEOSITE,cn` 等）：被墙域名常解析到大陆 IP（CDN 回落），若 `GEOIP,CN,DIRECT` 先命中就会直连打不开；其余规则顺序不变，`MATCH` 仍在最后。覆写保留订阅自带的 rule-providers，注入键固定以保证幂等；旧版本的 `gfw` 键在 URL 一致时会被清理。只有 URL 命中 `RULE_PROVIDER_PROXY_HOSTS`（github / jsdelivr 等国内直连不稳的站点）的 http 类型 rule-providers 才加 `proxy: 🚀 Proxies`，国内镜像保持直连。
- 开启 `unified-delay`、`tcp-concurrent` 和策略选择持久化（`profile.store-selected` / `store-fake-ip`）。

## 技术栈与运行时

- 语言：JavaScript（ES2015+，使用 `const`、箭头函数、`Set`、`Map`、`Object.fromEntries` 等）。
- 无构建步骤、无依赖、无 `package.json`、无测试框架。
- 运行时由 Clash Verge Rev / Mihomo Party 的覆写功能提供：脚本被宿主应用加载执行，宿主调用 `main(config)`。脚本必须保持「导出顶层 `main(config)` 函数并返回 config」的签名不变。
- 编辑建议：仓库采用 Git 管理；`.history/` 目录为编辑器本地历史插件产物，与项目无关，不要修改。

## 代码组织

`overwrite.js` 单文件按注释编号分为七个部分：

1. 一、用户可调参数：策略组名称常量、`MANUAL_AIRPORT_GROUP`（机场总策略组手动指定）、`ENABLE_IPV6`、健康检查参数（含 `PROVIDER_HEALTH_CHECK_LAZY`）、中国大陆 AI 域名列表、`CN_DIRECT_SUFFIXES`（国内顶级后缀直连兜底）、`EXTRA_DIRECT_DOMAINS` 与 `EXTRA_DIRECT_KEYWORDS`（额外置顶直连域名与关键词）、`GITHUB_KEYWORD` / `GITHUB_RELATED_DOMAINS`、美国节点识别正则、国内直连分组识别正则组（`DIRECT_POLICY_REGEX`、`STRONG_DIRECT_POLICY_REGEX`、`DIRECT_LINE_EXCLUDE_REGEX`）、`CHATGPT_POLICY_REGEX`、`PROXY_SELECTOR_NAME_REGEX`、`CN_RULE_SET_NAME_REGEX`、前置分组识别正则 `RELAY_GROUP_REGEX`、前置分组默认测速地址 `RELAY_HEALTH_CHECK_URL`、测速间隔 `RELAY_HEALTH_CHECK_INTERVAL`、`RELAY_URL_TEST_TOLERANCE`、`RELAY_GROUP_HIDDEN`、`RULE_PROVIDER_PROXY_HOSTS`。
2. 二、读取原始配置：解析 rules、proxies、proxy-groups、proxy-providers；**同名节点去重**；规则读取辅助（`getRuleType` / `stripNoResolve`（剥离 `no-resolve`/`src`）/ `extractPolicy`）与 `policyUsage`（策略被规则引用次数）也在此计算，供第四、六章复用。
3. 三、为 provider 开启健康检查（含驼峰 `healthCheck` 归一化）。
4. 四、识别前置/辅助分组集合（`relayGroupNames`、预收集 `auxGroupNames`）与纯内置包装组（`builtinWrapperByName`，排除保留组）、识别机场原策略组（`detectAirportGroup`，含递归统计可达节点 `collectReachableNodes`；评分权重：规则引用次数 > `include-all` > provider 数 > 静态可达节点数）、直连命名/成员判定辅助（`groupHasDirectMember` / `isDirectPolicyName` / `isDirectPolicyGroup`）。
5. 五、创建四个策略组并覆写 `config["proxy-groups"]`；含 `sanitizeMembers`（仅保留节点与已保留的前置/辅助分组）、`relayUrlTestGroups`、`auxGroups`。
6. 六、重写规则策略引用并追加专用分流规则（`config.rules` 只在此处统一写入一次，勿拆分赋值；含 `resolveDeletedGroupPolicy` / `deletedGroupPolicyByName` 与 `resolveOldPolicy`，并复用于 `rule-providers[].proxy` 改写）；`gfw` 规则集的插入位置由 `isCnGeoRule` 决定，`CN_DIRECT_SUFFIXES` 规则紧跟在 `gfw` 规则集之后、`rulesAfterCnGeo` 之前。
7. 七、通用性能与持久化优化（含 `config.ipv6`、`proxy-providers[].proxy` 用 `resolveOldPolicy` 改写，**不覆写 `config.dns`**，DNS 完全沿用订阅或客户端默认配置）。

## 开发与测试约定

- 注释与文档使用中文，新增注释应保持中文。
- 代码风格：2 空格缩进，函数与常量集中定义在所属章节内；策略名、域名等可配置项集中在第一部分的用户可调参数区。
- 没有自动化测试。验证方式：修改后在 Clash Verge Rev / Mihomo Party 中实际加载该覆写脚本，检查生成配置中策略组数量、规则顺序（专用规则在前、`MATCH,🐟 Others` 收尾）是否符合预期。
- 幂等性是重要约定：脚本对同一份已覆写配置重复执行必须得到相同结果（识别原策略组时已排除自身创建的四个组）。修改时不得破坏幂等性。
- 双写注意：美国节点识别存在两份表达式——JS 正则 `US_NODE_REGEX` 与 RE2 字符串 `US_PROVIDER_FILTER`（provider filter 用），修改时须同步。

## 安全注意事项

- 脚本不覆写 `config.dns`，DNS 行为由订阅原始配置或客户端默认决定；如未来恢复 DNS 覆写，监听地址必须固定在本机回环，不要向局域网暴露 DNS 服务。
- 脚本不读取环境变量、文件系统或网络，无密钥、无外部请求；请保持这一性质，不要引入网络请求或敏感信息。
- 中国 AI 域名列表刻意只列产品专用域名，避免 `baidu.com`、`qq.com` 等过宽规则导致误直连；新增域名时遵循同一原则。
