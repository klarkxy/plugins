# 腾讯 Marvis TENCENT · magpie 供应商插件

**把腾讯 Marvis（应用宝 AI 助手）的 models 接进 [magpie](https://usemagpie.ai) / OpenCode —— 直接用可读模型名（如 `Deepseek V4.1 Flash 1214`、`Hy 4.1 Flash`），不用 API key，用 QQ 或微信登录。**

```
多款模型    Deepseek V4.1 Flash Auto 自动路由 + DeepSeek / 混元 / 视觉系列
1M 上下文   七条主力（两条视觉是 32k）
1000 万/天  一个号的计费 token；缓存免费、输入输出五折 ≈ 实际 2000 万–5000 万
免 API key  QQ / 微信授权即用，登录态存在 ~/.config/magpie/plugin-auth.json
```

> 非官方插件。Marvis 是腾讯的产品，这里只是把它自己的模型网关接到 magpie 上，与腾讯无关。

## 功能

- **免 key 登录** —— QQ / 微信 扫码授权，也能直接从本机 Marvis 客户端导入
- **可读模型名** —— 模型列表直接用可读模型名（如 `Hy 4.1 Flash`、`Deepseek V4.1 Flash 1214`），不带 `marvis-` 前缀；上游槽位照旧按真实 id 路由
- **思考三挡** —— `reasoning_effort` 支持 low / high / max，`reasoning_content` 原样透出
- **工具调用 + 识图** —— 2027-01-02 起上游 `/v1/chat/completions` 按请求形状校验：`system` 只放行字面量 `Hello`（或完整官方模板），任何非空 `tools` 字段一律 403 `4100406`。插件出网前统一走文本桥接：`system` 固定 `Hello`，你的 system 文本与完整工具目录折进首条 user 消息，历史 `tool_calls` / `tool` 结果摊平成文本；响应里的 `<tool_call>`（含未闭合块）还原成标准 `tool_calls`。满足形状后各真实模型槽位都恢复 200，流式逐片透传
- **system 提示词可用** —— 调用方的 system / developer 文本会原样保留并折进首条 user 消息（上游只认 `system="Hello"`），不再需要官方 Marvis 模板前缀
- **额度条准确** —— 读 `/v3/marvis_get_wallet` 的四个字段，空号就显示空
- **多账号** —— 每个账号独立额度与冷却，额度耗尽按路由策略切号
- **可换上游** —— `MARVIS_UPSTREAM_BASE_URL` 可指向本机网关或中转

## 模型

**Marvis 系列模型** —— 显示名直接用可读模型名；登录后跟随平台目录上下架。

| 显示名 | 定位 | 上下文 | 工具 | 识图 |
|---|---|---|---|---|
| `Deepseek V4.1 Flash Auto` | 自动路由（推荐） | 1M | ✓ | ✓ |
| `Deepseek V4.1 Flash 1214` | 专业均衡 | 1M | ✓ | ✓ |
| `Deepseek V4.1 Flash 1017` | 轻快 | 1M | ✓ | ✓ |
| `Deepseek V4.1 Flash H20` | 旗舰深度 | 1M | ✓ | ✓ |
| `Deepseek V4 Flash` | 基础轻量 | 1M | ✓ | ✓ |
| `Hy 4` | 旗舰通用 | 1M | ✓ | ✓ |
| `Hy 4.1 Flash` | 极速 | 1M | ✓ | ✓ |
| `Hunyuan Vision 2.0` | 视觉 | 32k | ✗ | ✓ |
| `Qwen3 Vision` | 视觉轻量 | 32k | ✓ | ✓ |

三条要知道的：

- **`Deepseek V4.1 Flash Auto` 是服务端自动路由** —— 按任务难度自动选择模型；要固定档位就选具体的模型条目
- **显示名不是上游 id** —— 发出去的 `model` 仍是上游槽位名；旧显示名（含 0.3.15/0.3.16 的 `marvis-*` 与 0.3.14 的 `marvis-auto` / `marvis-ultra` 等纯代号）升级后仍会自动归一成对应槽位，老路由不受影响；另有 `Deepseek V4.1 Flash 261017`（稳定备用）、`Deepseek V4 Flash 260731` / `Hy 3`（兼容旧槽位）等条目
- **优先选固定档位** —— 想要稳定输出就选 `Deepseek V4.1 Flash H20` / `Deepseek V4.1 Flash 1214` / `Hy 4` 等显式条目，不依赖自动路由的账号快照

> 全量目录以 `magpie plugin list` 为准；模型随平台上下架，这里只列当前实测在的。

## 额度

一个号每天 **1000 万计费 token**。计费 = 缓存读取 ×0 + （未命中输入 + 输出）×0.5，所以实际能跑 2000 万～5000 万 token，缓存命中越多越省。耗尽后上游回 **403**，换个号或等刷新即可，不是封号。

## 安装

在 magpie 的 **插件 → 发现** 搜 **腾讯 Marvis**，点安装；然后在 **供应商 → 添加 → 腾讯 Marvis** 选一种登录方式：

| 方式 | 什么时候用 |
|---|---|
| QQ 登录 / 微信登录 | 常规。会开一个**独立**浏览器窗口（不碰你日常浏览器），授权完自己关掉 |
| 从本机 Marvis 导入 | 已装 Marvis 客户端并登录过（仅 Windows） |
| QQ / 微信登录（粘贴回调地址） | magpie 跑在没有浏览器、没有显示的机器上（NAS、容器、WSL） |

登录态存在 `~/.config/magpie/plugin-auth.json`，多账号就是同一个文件里的多个条目。

### 命令行

```bash
# 从仓库源码（拿最新代码）
magpie plugin add github:facron2004/magpie-marvis

# 从 npm
magpie plugin add magpie-marvis

# 确认装上了
magpie plugin list
# magpie-marvis  on
#   marvis (腾讯 {{PERSON_w09ndzcs}} TENCENT, 7 models)  signed in as <账号>
```

## 常见问题

**在 Marvis 客户端里也登录同一个号，会互相踢吗？** 会。`refresh` 会成对轮换 token，旧的立刻失效；同一账号只留一边。

**报 `403 4100404` 风控？** 设备指纹没过：放一个 36 位 hex 的 `qimei36` 到 `native/qimei36.txt` 或环境变量 `MARVIS_QIMEI36`；多账号建议 `MARVIS_QIMEI36_MODE=openid`，每个号一套独立虚拟设备。不想联网申请就设 `MARVIS_QIMEI36_ONLINE=0`。

**想走本机网关或中转？** 设 `MARVIS_UPSTREAM_BASE_URL`（要含版本路径，如 `http://127.0.0.1:18080/v1`），可选 `MARVIS_UPSTREAM_API_KEY` / `MARVIS_UPSTREAM_MODEL` / `MARVIS_UPSTREAM_ACCOUNT_HEADER` / `MARVIS_UPSTREAM_ACCOUNT_FIELD`。这条路径不发 Marvis 专用头，也不出 uskey。

**旧配置里的模型会不会断？** 不会。旧显示名（含 `marvis-*`）与旧数字下标 `0`…`14` 都归一成当前槽位；实测 400 的旧槽位（`kimi-k2.5`、`claude-*`、`gpt-5.4` 等）在**本地**直接 404，不出网、不拖累账号。

**微信登录用的是谁的 appid？** 官方客户端自带的公开值，已内置。要换设 `MARVIS_WX_APP_ID`。

**为什么上游一直 403 / 4100406？** 2027-01-02 起 `/v1/chat/completions` 只接受 `system` 为字面量 `Hello`（或完整官方模板）且不能带非空 `tools` 字段；插件已自动改成 Hello 文本桥接，无需手动处理。若仍失败，多半是上游规则又变了，带上 system 首行与工具数量到 QQ 群 451129479 反馈。

## 参考源

完整版权声明见 [NOTICE.md](./NOTICE.md) 与 [THIRD-PARTY.md](./THIRD-PARTY.md)。

| 来源 | 用在哪 |
|---|---|
| [MYCF711/magpie-marvis](https://github.com/MYCF711/magpie-marvis)（MIT） | 0.2.57 的协议、登录与模型目录基础，本仓库在其之上继续 |
| [xiaofan6ya/MiraiHub](https://github.com/xiaofan6ya/MiraiHub)（MIT） | uskey 生成算法（`src/marvis/local-uskey.mjs`），JS 版取自 [try2223/magpie-marvis-2api](https://github.com/try2223/magpie-marvis-2api)（MIT） |
| [@zhuweiyou/magpie-marvis-fallback](https://www.npmjs.com/package/@zhuweiyou/magpie-marvis-fallback)（MIT） | 在线 qimei36 申请的协议实现 |
| [magpie-community/plugins](https://github.com/magpie-community/plugins)（MIT） | SSE 折叠、OAuth state 校验、refresh 单飞等工程模式 |

---

> 更新记录：[`CHANGELOG.md`](./CHANGELOG.md)

## 许可

MIT。详见 [LICENSE](./LICENSE)。
