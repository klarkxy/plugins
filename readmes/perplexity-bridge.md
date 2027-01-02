# perplexity-bridge

<div align="center">

![perplexity-bridge](https://raw.githubusercontent.com/DaBinBinah/perplexity-bridge/main/docs/assets/banner.png)

</div>

<p align="center">
  <a href="https://x.com/yedabinbinah"><img src="https://img.shields.io/badge/Follow-%40yedabinbinah-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @yedabinbinah on X"></a>
  <a href="https://github.com/DaBinBinah"><img src="https://img.shields.io/badge/GitHub-DaBinBinah-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub DaBinBinah"></a>
</p>
<p align="center">👋 作者 <b>DaBin</b>，欢迎在 X（推特）关注我，第一时间获取插件更新，也欢迎交流和反馈！</p>

---

## 一句话说明白

**perplexity-bridge 是一个 Magpie（喜鹊）插件：把你电脑上已经登录好的 Perplexity 官方命令行工具（Perplexity CLI）接进喜鹊，让喜鹊里能直接选它的模型来聊天、写代码、处理图片和文件。**

它本身不提供账号，也不碰你的登录令牌——登录这件事完全交给官方 CLI 自己做，插件只负责"把喜鹊的问题递过去，把模型的回答接回来"。

> 这是非官方插件，和 Perplexity 官方没有关系。用的是你自己的 Perplexity 账号，请求会消耗账号的用量和积分，**账号风险自负**。

---

## 它帮你做什么

| 你想要的 | 插件怎么做 |
| --- | --- |
| 在喜鹊里用上 Perplexity 里的模型 | 把官方 CLI 能用的模型以 `perplexity-bridge/<模型名>` 的形式列出来，走标准的 OpenAI Chat Completions 接口 |
| 多聊几轮还记得前面说过什么 | 自动续接同一个云端会话，只把新消息发过去，省流量也省额度 |
| 发图片、PDF、音频、视频给它看 | 图片变成真正的"看图"输入，文档和音视频交给云端自带的文件阅读能力处理 |
| 让 AI 调用你本机的工具（读写文件、跑命令等） | 把模型写的 `<tool_call>` 文本翻译成标准的 `tool_calls`；**真正执行不执行、怎么执行，由你的客户端决定**，插件自己从不执行模型写的命令 |
| 让它画图、生成视频或音频 | 云端生成的图片直接嵌在回答里显示，其他文件变成下载链接 |
| 一份超长的文档或代码想整个丢给它 | 超过约 3.6 万字符的内容会打包成一个附件上传，并埋入"阅读校验码"，确认模型真的把整份内容读完了才给答案 |

---

## 用之前要准备什么

1. **Magpie（喜鹊）**
2. **官方 Perplexity CLI**，以及一个能使用它的 Perplexity 账号
3. **macOS**（Apple 芯片）。Linux 也许能跑，但没测过；Windows 不支持。

---

## 三步装好

### 第 1 步：装好官方 CLI 并登录

按[官方说明](https://github.com/perplexityai/perplexity/blob/main/docs/getting-started/install-and-update.md)安装，一般是一行命令：

```sh
curl -fsSL https://releases.perplexity.ai/install.sh | sh
```

然后只登录账号（不需要把你的电脑连接成设备，本插件也用不到）：

```sh
perplexity login --account-only
perplexity account status
```

### 第 2 步：把插件加进 Magpie

```sh
magpie plugin add perplexity-bridge
```

也可以从 GitHub 直接装：

```sh
magpie plugin add github:DaBinBinah/perplexity-bridge
```

或者用本地目录：`magpie plugin add /path/to/perplexity-bridge`。

### 第 3 步：在 Magpie 里点一下登录

```sh
magpie plugin login perplexity-bridge
```

这一步只是**检查**本机 CLI 有没有登录，不会读取也不会保存令牌。

装好之后，在 Magpie 的模型列表里就能看到 `perplexity-bridge/<模型名>`，比如 `perplexity-bridge/pplx_asi_opus_5_6`。

---

## 它是怎么工作的（大白话版）

```mermaid
flowchart LR
    C[你的客户端 / 喜鹊] --> M[Magpie]
    M --> P[本插件：把提示、工具、历史打包]
    P --> CLI[官方 Perplexity CLI（云端会话）]
    CLI -->|写出 tool_call 文本| T[你的客户端决定要不要执行]
    T --> M
    CLI -->|文字 + 生成的文件| M
```

- 每次请求，插件会在一个临时空目录里启动一次 `perplexity computer exec`，固定使用云端模式（`--device cloud --incognito`），跑完就把临时目录删掉。
- 模型本来不会直接"调用工具"，插件就在提示里约定：想用工具，就写一个 `<tool_call>{"name":"...","arguments":{...}}</tool_call>` 文本块。插件看到后把它转成标准格式交给你的客户端，客户端执行完再把结果送回来。
- 后续轮次只发新消息，接着同一个云端会话聊。会话最多记 64 个、每个最多一小时，存在本机缓存里（权限 600），插件重载也不会忘；删掉这个文件就等于全部忘掉。
- 插件在云端只放行"只读地看附件"和"生成媒体"这几件事，**不允许云端执行任何 shell 命令**；一旦看到就立刻停掉，丢结果、重试一次，再犯就报错。

---

## 能调哪些选项

用 `magpie plugin options perplexity-bridge '<JSON>'` 设置；环境变量必须对 Magpie 应用可见，只在终端里设置是不够的。

| 插件选项 | 环境变量 | 默认值 | 通俗解释 |
| --- | --- | --- | --- |
| `bin` | | `~/.local/bin/perplexity` | 官方 CLI 装在哪；装在别处就改这个 |
| `pplxHome` | `PPLX_HOME` | CLI 自己的默认位置（`~/.perplexity`） | 你给 CLI 指定过单独的登录目录时用 |
| `maxConcurrent` | | `2` | 同时最多跑几个请求，超出的排队 |
| `timeoutMs` | | `600000` | 单个请求最多等多久（毫秒） |
| `stopOnCredits` | | `false` | 设成 `true` 后，一旦发现某个会话扣了积分就不再发送。检查发生在回答之后，所以拦不住第一笔 |
| `sessionStore` | | `~/.cache/perplexity-bridge/sessions.store` | 会话快照存哪（gzip 压缩、权限 600，里面有对话内容） |
| `contextChars` | | `2000000` | 最多接受多少字符的输入；默认相当于 Magpie 侧 1M token。可按下面的实测上限调高到 `3000000` 或 `4500000` |

> 请求消耗的是你 Perplexity 账号的用量和积分。

---

## 可用模型

模型列表是实时问官方 CLI（`perplexity computer models`）拿来的，所以**不同账号看到的可能不一样**，CLI 升级后新模型也会自动出现。

上游作者在 2026 年 12 月的测试账号里看到过：GPT-6.3 Astra、GPT-6.2 Sol、Gemini 4 Neon、Gemini Helium、Claude Fable 5.2、Claude Opus 5.5、Claude Opus 5.6、Claude Sonnet 5.6、Computer-1、GLM 5.3、Kimi K3、Grok 4.7、DeepSeek V4.1 Flash 1214、Amazon Ergo 1.0 等。其中只有 Opus 5.6 和 Sonnet 5.6 用这个插件实际测过。

---

## 实测上限（来自上游作者）

测试条件：CLI 2026.12.23、Apple 芯片 macOS、2026 年 12 月。输入是自造的文本，埋了随机校验码让模型找。

| 模型 | 字符上限 | 测试内容 |
| --- | --- | --- |
| Claude Opus 5.6 | 4,500,000 | 中英混合 451 万字符：校验码一次通过，7 个随机码全对，281 秒（一次） |
| Claude Sonnet 5.6 | 3,000,000 | 没用现在的分页方式测过 |
| 其他模型 | 3,000,000 | 早先版本用 Gemini Helium 测过 300 万字符，没有用现在的分页方式复测 |

默认上下文是 1M（2,000,000 字符），表里更高的上限要用 `contextChars` 手动开启。**这是插件的上限，不是模型的上下文窗口**；超出时会直接返回 `context_length_exceeded`，不会偷偷截断。

工具调用：上游用 10 次不同的单轮请求测过，都得到了预期的调用（每个模型 5 次）——样本很小，仅供参考。

---

## 已知限制（说实话）

- **工具调用是靠文本约定转出来的**，不是原生功能。写坏的调用会纠正一次，还不行就报错。
- 云端自带的工具关不干净，所以插件只放行只读的附件阅读、云端自己的记忆压缩，以及你明确要媒体时的生成流程。看到别的动作就停掉；但停止的那一刻，云端动作可能已经发生了。
- **你的提示、工具定义、工具结果和历史都会发给 Perplexity，长内容会作为附件上传。** 别发机密。
- 带工具时，即使开了流式，也要等回答校验完才给出。不带工具时，CLI 输出多少就转发多少，不过它通常一次给整段。
- 用户消息里的图片、PDF、音频、视频会变成附件，支持 `data:`、`http(s):`、`file:` 地址。远程图片由你的电脑下载，指向本机或局域网的地址一律不取，跳转后也会重新检查。用代理时由代理解析域名，代理把公网域名解析到内网的情况拦不住。
- 工具开启时，回答里写出完整的 `<tool_call>` 示例会被当成调用或报错；单独写在反引号里的标签按普通文字处理。
- 支持 `stop`、`max_tokens`（作为指导）、`response_format`（`json_object` / `json_schema`，校验不过纠正一次）、`parallel_tool_calls` 和 `stream_options.include_usage`。`temperature`、`top_p`、`logprobs`、`seed`、各种 penalty 和 `n>1` 会被接受但忽略，因为 CLI 不提供这些控制。
- `usage` 里的 token 数是估算的，CLI 不报。

---

## 常见问题

- **提示找不到 CLI（`cli_missing`）**：确认已经装好官方 CLI，或者用 `magpie plugin options perplexity-bridge '{"bin":"/你的路径/perplexity"}'` 告诉插件它在哪。
- **提示未登录（`sign_in_required`）**：在终端跑一次 `perplexity login --account-only`。
- **看不到模型**：先在终端跑 `perplexity computer models` 确认账号能用；列表有 30 分钟缓存，重启 Magpie 或等一会儿会刷新。
- **想让它忘掉之前聊的**：删掉 `~/.cache/perplexity-bridge/sessions.store`（以及同目录的 `models.json`）即可。
- **回答很慢**：首轮通常要几十秒，续接会话只要几秒；超长输入会更久（见上面的实测表）。

---

## 致谢与来源

- 本插件的代码来自 [ly6656/magpie-perplexity-cli](https://github.com/ly6656/magpie-perplexity-cli)（MIT 协议），按原样复制过来，只改了插件名、供应商 ID、缓存目录和这份说明；后续优化在此基础上进行。原项目作者与贡献者（含 AI 助手 Alma）的署名保留在 [LICENSE](LICENSE) 里。
- 感谢 [ly6656](https://github.com/ly6656) 把这么完整的实现开源出来。

---

## 开发者

- 语法检查：`npm run check`
- 测试：`npm test`（`node --test`，用假 CLI，不联网；101 个用例）
- 目录结构：
  - `index.mjs`：插件入口，向 Magpie 注册供应商、模型、登录与用量卡片
  - `chat.mjs`：OpenAI Chat Completions 接口 → 一次 CLI 运行（含流式、工具调用、JSON 格式、媒体回传）
  - `cli.mjs`：启动官方 CLI、解析 NDJSON 事件、并发排队、超时与取消
  - `guard.mjs`：逐个事件判断云端在干什么，越界就停
  - `prompt.mjs`：把 OpenAI 请求打包成给模型的文本提示；太长时生成带校验码的附件与分页阅读指引
  - `sessions.mjs`：会话匹配与续接（比较历史差异、告诉模型哪里变了）
  - `toolcalls.mjs`：`<tool_call>` 文本 → 标准 `tool_calls`，以及参数 JSON Schema 校验
  - `media.mjs`：图片/文件/音视频 → CLI 附件（含外链下载的地址安全检查）
  - `cli-config.toml`：只给本插件用的 CLI 配置（不碰 CLI 自己的配置）

## License

[MIT](LICENSE)

---

## English

**perplexity-bridge** is an unofficial Magpie provider plugin that runs the official [Perplexity CLI](https://github.com/perplexityai/perplexity) installed on your Mac and exposes its models to Magpie as `perplexity-bridge/<model>` on the OpenAI-compatible Chat Completions endpoint.

It does not provide an account and never reads the CLI's sign-in files — the CLI handles its own login. Your prompts use your own Perplexity account's usage and credits. **Use at your own risk.**

### Requirements

- Magpie
- The official Perplexity CLI, signed in with an account that can use it
- macOS (Apple silicon). Linux may work but is untested; Windows is not supported.

### Install

```sh
curl -fsSL https://releases.perplexity.ai/install.sh | sh   # 1. official CLI
perplexity login --account-only                             # 2. sign in the CLI
magpie plugin add perplexity-bridge                         # 3. add the plugin (npm)
magpie plugin login perplexity-bridge                       # 4. check the CLI login
```

From GitHub instead: `magpie plugin add github:DaBinBinah/perplexity-bridge`. From a local checkout: `magpie plugin add /path/to/perplexity-bridge`.

### What it does

- **Same conversation, continued.** Later turns resume the same cloud session and send only new messages; up to 64 sessions are kept for one hour, compressed, mode 600, under the cache directory.
- **Vision and files.** Images become real vision input; PDFs, audio and video are ingested by the cloud's own file reader. `data:`, `http(s):` and `file:` URLs are supported.
- **Client-side tools.** The model writes `<tool_call>` blocks; the plugin turns them into standard `tool_calls` and your client decides whether to run them. The plugin never runs model-written commands, and cloud-side shell execution is stopped outright.
- **Generated media.** Images come back inline as data URLs, other files as download links.
- **Long input.** Content over about 36,000 characters rides one text attachment with planted read-check codes; the answer must echo them, or it is retried once and then refused.

### Options

| Option | Env | Default |
| --- | --- | --- |
| `bin` | | `~/.local/bin/perplexity` |
| `pplxHome` | `PPLX_HOME` | the CLI's own default (`~/.perplexity`) |
| `maxConcurrent` | | `2` |
| `timeoutMs` | | `600000` |
| `stopOnCredits` | | `false` |
| `sessionStore` | | `~/.cache/perplexity-bridge/sessions.store` |
| `contextChars` | | `2000000` |

Set them with `magpie plugin options perplexity-bridge '<json>'`.

### Known limits

- Tool calling is a text protocol, corrected once and then reported as an error.
- Your prompts, tool definitions, tool results and history go to Perplexity; long content is uploaded as an attachment. Don't send secrets.
- With tools, the reply is held until checked, even when streaming.
- `temperature`, `top_p`, `logprobs`, `seed`, penalties and `n>1` are accepted and ignored; `usage` token counts are estimates.
- Measured reliable input ceilings: 4.5M characters for Claude Opus 5.6, 3M for others; higher values are opt-in via `contextChars`. Over the limit returns `context_length_exceeded`; nothing is cut.

### Credits

Based on [ly6656/magpie-perplexity-cli](https://github.com/ly6656/magpie-perplexity-cli) (MIT), copied as-is with the provider renamed to `perplexity-bridge`, cache directories renamed, and this README rewritten. Original authors and contributors are credited in [LICENSE](LICENSE).
