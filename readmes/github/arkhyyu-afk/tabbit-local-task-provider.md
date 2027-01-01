# Tabbit 本地任务 Provider（Agent2API 脚本插件）

中文说明 | [English README](./README.en.md)

**已正式收录于 Agent2API 官方社区脚本插件目录**，可在 Agent2API 客户端内**一键在线安装与自动更新**，也可下载 `.tgz` 离线导入。

将 **Tabbit 浏览器（2.2+）内置的「本地任务」运行时**（本机 Codex 执行文件读写与 Shell，使用 `gpt-6-sol` 等 GPT 系列模型）接入 **Agent2API**，作为标准 OpenAI Chat Completions 供应商，供 **Codex、Claude Code、指纹测试或任意 OpenAI 兼容客户端**直接调用。

> **非官方社区脚本插件（Unofficial Script Plugin）**：个人开源作品，与 Tabbit 官方、Agent2API 官方无隶属关系。

---

## 安装方式

### 方式一：Agent2API 社区插件目录一键安装（推荐，已收录）
1. 打开 Agent2API 面板 → **插件**，进入**脚本插件（Script Plugins）** 的在线社区/发现列表（界面里社区来源标签可能显示为官方源码预设的「Magpie 社区」字样——**该目录实际由 Agent2API 官网 `agent2api.dev` 独立运营和分发，与是否安装 Magpie 软件无关**）。
2. 在搜索框输入 **`Tabbit 本地任务`** 或 **`tabbit-local-task-provider`**（或在筛选中切到社区来源），点击 **安装** 并确认信任提示即可。
3. 或者直接在「添加插件 / 在线安装」输入框中粘贴以下地址一键安装：
   ```text
   github:arkhyyu-afk/tabbit-local-task-provider
   ```

### 方式二：离线 `.tgz` 导入
前往 **[Releases](../../releases/latest)** 下载 `tabbit-local-task-provider-*.tgz` → Agent2API **插件 → 更多操作 → 从文件安装…** 选择即可。

### 安装后配置账号
1. 确保 **Tabbit 浏览器已运行并登录**（本地任务功能可用），且本机装有 **Node.js 20+**（`node.exe` 在 `PATH` 中）。
2. 在「Tabbit 本地任务」提供商下点击 **添加账号 → 一键连接本机 Tabbit 本地任务（自动拉起桥接器）**。无需填写 Cookie 或 Key。
3. 刷新模型，选择 **`gpt-6-sol`**（默认 `low` 档，支持 `low / medium / high / xhigh / max / ultra`）。模型名为 `tabbit-local-task/gpt-6-sol`，接口地址使用你本机 Agent2API 的地址（如 `http://127.0.0.1:3065/v1`）。

---

## ✨ 核心特性（0.2.0）

- **全本地执行、隐私边界清晰**：模型任务在本机 Tabbit 的本地运行时里执行，数据只在本机 `127.0.0.1` 回环与 Tabbit 自身已登录会话之间流转，**不经过任何第三方中转服务器**，也不需要向本插件提供任何 Cookie / API Key。
- **免手动添加项目文件夹**：使用 `full_access` 权限预设时本地任务拥有完整文件与命令执行权限，自动识别客户端请求携带的工作目录（如 `<cwd>...</cwd>`、`<environment_context>`、`metadata.workdir`）。
- **零子进程轮询、不断流**：桥接器（Bridge）在 Tabbit 持久 worker 内运行回环 HTTP 事件枢纽，页面事件产生即推送，无需高频拉起 `tabbit-cli` 子进程，杜绝流中途断流与 `exit=0` 空输出报错。
- **多轮同房间 + 断线/重试幂等接管**：
  - 只有客户端确实回传上一轮 assistant 回复历史时才在原会话 thread 上续接（同一房间连续对话）；
  - 客户端超时/断线后在 **30 秒内**重试同一条提问，会自动接回正在运行的原任务，**不会重复开房间、不会重复执行写文件操作**；超过 30 秒无人接管才自动中断孤儿任务。
- **探针/无历史请求相互隔离**：独立的单轮请求（如模型指纹测试的随机整数探针）各自使用独立任务房间，绝不串话。
- **自动拉起 & 自动归档侧边栏**：
  - 升级插件保留原账号时也能在每次请求前自动检测并拉起本机桥接器（无需重新登录账号）；
  - 空闲 30 分钟的插件任务房间自动归档（不删除记录，可在 Tabbit「已归档」中找回；绝不动你自己手动创建的任务）。

## 📋 前置条件（仅支持 Windows）

| 依赖 | 说明 |
|---|---|
| **操作系统** | Windows 10 / 11（x64） |
| **Tabbit 浏览器** | 2.2.x 及以上版本，**保持运行并已登录**，且已开通/开启「本地任务（Local Task）」功能 |
| **Node.js** | **20+**（需要 `node.exe` 在系统 `PATH` 中，用于运行常驻本地桥接器） |
| **宿主** | [Agent2API](https://github.com/Agent2Builder/agent2api-releases)（已内置 Magpie / OpenCode 脚本插件运行时）或 Magpie |

## 🚀 核心特性补充说明

多轮续接、指纹探针隔离、断线重试幂等、自动拉起桥接器等特性已在上方与下方说明中详述。

## ⚙️ 配置项说明

在提供商「设置 / 开关」面板中可调整（全部为布尔开关）：

| 开关 | 默认 | 说明 |
|---|---|---|
| `full_access` | 开 | 允许本地任务读写任意目录和执行命令（`full_access` 预设，无沙箱限制、免审批）。关闭后使用 `read_only` 只读权限。 |
| `bridge_autostart` | 开 | 桥接器不可达时自动拉起本机桥接器；若 17831 端口被旧版 0.1.x 桥接器占用，会先调用其自带 `/admin/close` 优雅退出再拉起新版。 |
| `auto_archive` | 开 | 插件创建的任务房间在空闲 30 分钟后自动归档（保持 Tabbit 侧边栏干净，不影响活跃多轮对话，可在 Tabbit 已归档列表恢复）。 |

## 🧪 多轮与外部客户端使用建议

1. **超时时间**：本地 Codex 执行命令、读写文件、跑测试通常需要 **10–90 秒**，复杂任务可能需要数分钟。请把客户端（如 Codex CLI / IDE 插件）的请求超时设为 **≥ 180 秒**。
2. **多轮上下文**：Bridge 依赖客户端回传的 assistant 历史消息来匹配同一会话（与主流 OpenAI 无状态协议一致）。如果客户端裁剪或改写上一轮的 assistant 回复文本，可能匹配不到旧房间而开启新房间（这是为了保护上下文纯净的有意设计）。
3. **指纹测试 / 随机整数探针说明**：模型在 `low` 推理档被要求「禁止用工具直接输出几百个随机整数」时，偶尔会在心里计数时陷入循环写到输出上限而超时（这是本地模型自身的概率特性，不是桥接断流）。如果你的指纹测试因此偶发失败，可以把该模型的测试推理档切到 **`medium`** 再试。

## 🔧 常见问题（FAQ）

- **Q: 报 `本地任务推理服务尚未就绪` 或 `Tabbit 本地任务功能未开启`？**
  A: 请确认 Tabbit 浏览器已经打开、账号已登录，并且在 Tabbit 里能正常手动发起本地任务。插件不会替你绕过登录。
- **Q: 报 `连接本地任务桥接器失败` 或 `tcp connect error (os error 10061)`？**
  A: 新版插件每次请求前会自动尝试拉起桥接器。如果仍然失败，请检查：① 本机是否安装了 **Node.js 20+** 且命令行运行 `node -v` 有输出；② Tabbit 的本地运行时服务是否正常（可在 Tabbit 内手动试跑一个本地任务）。你也可以手动双击插件安装目录下 `bridge/start-bridge.cmd` 启动桥接器查看控制台日志。
- **Q: 会把我的 Cookie 或聊天内容发到外部吗？**
  A: 不会。桥接器只监听 `127.0.0.1`，只读取 Tabbit 官方放在本机的运行时连接描述文件（仅提取本机管道地址与进程令牌用于本机进程间通信），绝不读取或上传你的 Cookie / 密码 / API Key。

## 🛠️ 本地开发与测试

```powershell
# 运行离线单元测试（纯 mock，不访问外网、不需要 Tabbit）
npm test

# 构建可分发的 .tgz（纯 Node 构建脚本，无需 Python）
npm run build
```

项目结构：
```text
index.mjs                          # 插件入口（仅 export default，兼容 Agent2API / OpenCode v1 工厂收集）
bridge/
  tabbit-local-task-bridge.mjs      # 本地桥接服务（OpenAI Chat SSE、链哈希会话、inflight 幂等、自动拉起 Hub）
  page-controller.mjs               # 注入 Tabbit 页面的控制器（chrome.tabLocalAgent 调用与事件主动推送）
  start-bridge.cmd                  # 手动启动桥接器的 Windows 批处理脚本（调试用）
scripts/
  build-tgz.mjs                     # 纯 Node .tgz 打包脚本
tests/                              # 离线单元测试与网络隔离护栏
.github/workflows/                  # CI 自动测试与 Release 自动发版工作流
```

## 安全边界与免责声明

- 本插件授予本地 Codex 任务在本机执行命令和读写文件的能力（尤其默认开启 `full_access` 时）。**请只在你信任的工作目录与网络环境中使用**，切勿把绑定本插件的端口暴露到公网或局域网（Agent2API 请保持只监听 `127.0.0.1`）。
- 模型输出与工具执行由 Tabbit 本地运行时和 OpenAI 模型提供，请自行遵守相应服务的使用条款。
- 本软件按 **MIT License** 「原样」提供，作者不对因使用本插件导致的文件修改、数据丢失或账号限制承担责任。

## License

[MIT](./LICENSE)
