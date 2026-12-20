# opencode-antdigital-auth

[中文说明](#中文说明)

An [OpenCode](https://opencode.ai) and [Magpie](https://github.com/magpie-community/plugins) provider plugin for
**Ant Group Digital Tech MaaS** — 蚂蚁集团 数字科技·大模型服务平台, `https://maas-api.antdigital.com`.

| Provider id | Site | API |
|---|---|---|
| `antdigital` | 蚂蚁集团 数字科技·大模型服务平台 | `https://maas-api.antdigital.com/v1` (OpenAI-compatible) |

Models are picked as `antdigital/<model id>`, for example `antdigital/glm-5.4`,
`antdigital/deepseek-v4.1-flash-1214` or `antdigital/kimi-k3.1-pro`.

## Why a plugin

The platform speaks the OpenAI protocol at `/v1` behind an `sk-` API key, so a
generic custom provider *should* work. It doesn't, for one reason: the platform's
`/v1/models` accepts a `limit` of 1–100 only. Asked for more it answers
`400 "limit must be between 1 and 100"`, and pages by `has_more` / `last_id`.
Magpie's own custom provider asks for `limit=1000`, so it gets the 400, an empty
list, and "没有可试用的模型" under every protocol.

This plugin asks the way the platform wants, a page at a time.

The catalog also mixes chat models with image, video, audio, embedding, rerank
and decision models, which refuse `/chat/completions`. The plugin lists only the
ones known to answer it.

## Install

In Magpie:

```sh
magpie plugin add opencode-antdigital-auth      # from npm
magpie plugin add github:<owner>/opencode-antdigital-auth   # straight from GitHub
magpie plugin login antdigital                  # paste the platform's sk- key
```

Or from a checkout / tarball, by path. In OpenCode 1.x the package's
`opencode.mjs` is the plugin; OpenCode 2.x loads `opencode2.mjs`.

## Sign in

Two ways.

**API key** (`sk-…`). A key from the console's API Keys page, on pay-as-you-go.
`@ai-sdk/openai-compatible` sends it as a Bearer token; the plugin keeps nothing
and sends nothing of its own.

**Token Plan for Agent, with the console's sign-in.** The plan
([`/console/token-plan-agent`](https://maas.antdigital.com/console/token-plan-agent))
is paid in Credits, and only a plan key (`BY_CREDIT`) spends them — from the
same `/v1` as any key. To sign in this way, paste the console's `authorization`
cookie:

1. Sign in to <https://maas.antdigital.com/> in the browser.
2. Developer tools → Application → Cookies → `https://maas.antdigital.com`;
   copy the value of `authorization`.
3. In Magpie, sign in to the provider with "Token Plan for Agent: the
   console's sign-in" and paste it: the value, `authorization=<value>`, or the
   whole `Cookie` header.

The plugin asks the console who the cookie is (`/onexapi/common/spi/userInfo`),
takes the account's default plan key
(`/api/v1/user-tokens/{userId}?tokenType=BY_CREDIT`), and keeps both. The cookie
is sent only to `maas.antdigital.com`, and only to read the plan: the account's
usage card lists each credit pack with how much of it is used and when the rest
runs out. When the console stops taking the cookie, the card says the sign-in
expired; sign in again the same way.

The free claim ("免费领取") and the purchase are a web flow the plugin doesn't
automate: do those in the console.

> **Status of this way.** The signed-in reads follow the console's own
> front-end code and are tested against mocks. Against the live console only
> the refusal path has been exercised (an unknown cookie is HTTP 403). It has
> not yet been tried with a real account — if yours doesn't work, please open
> an issue with what the card says.

## The model list

- **Signed in:** the plugin reads the platform's live catalog and lists the
  chat models among it, replacing the built-in table.
- **Not signed in, or the catalog can't be read:** the built-in table
  (`models.mjs`). Magpie's model editor says the list fell back, and why. A key
  the platform refuses (401) is reported as a sign-in that no longer holds.
- **New models:** an entry the platform gives an input limit, under an id from
  none of the non-chat families, is listed as it appears.

`models.mjs` is what a probe found on 2026-12-20 — three tiny requests per
model: a chat, a tool call, and one solid-red image to name the color:

| | count |
|---|---|
| answer `/chat/completions` | 43 of the platform's 80 models |
| really read the image | 25 |
| made a tool call when asked | 42 of the 42 that answered the chat |

Vision can't be read off the id: `ling-3.0-flash-vl` wasn't confirmed, while
`deepseek-v4.1-flash-1214`, `qwen4-max` and others without `vl` do read images.
The table is the measurement. `scripts/` re-runs it: `chat-probe.mjs` probes,
`gen-models.mjs` writes the table, `smoke.mjs` runs the plugin's hooks without
Magpie. See [scripts/README.md](scripts/README.md).

## Behavior

| Case | What the plugin does |
|---|---|
| catalog page stalls or answers 5xx | asked once more (8 s each), then the built-in table, saying so |
| catalog answers 4xx | no retry; the built-in table, with the platform's words |
| key refused (401) | throws `signIn: "expired"`, so Magpie marks the account |
| catalog lists nothing chat-capable | the built-in table, saying so |

Magpie-specific hooks are used where it has them: the model-list `signal` (its
20 s budget), and `Symbol.for("magpie.fellBack")` / `"magpie.fellBackWhy"` on a
list handed back in place of the vendor's.

## Development

No dependencies. Node 20.3+ or Bun.

```sh
node scripts/smoke.mjs                    # offline; add KEY=sk-… for the live checks
KEY=sk-… node scripts/chat-probe.mjs research/probe-<date>.jsonl
node scripts/gen-models.mjs research/probe-<date>.jsonl
npm pack                                  # the tarball Magpie / npm install
```

## Risk

- **This is a community package.** It has nothing to do with Ant Group, Ant
  Digital Tech, or the magpie-community maintainers, and none of them reviewed
  it. The platform's name and marks belong to Ant Group; the icon is the
  favicon of `https://antdigital.com/`, used only to identify the provider.
- **Your key and its quota are yours.** What the platform's terms allow is for
  the platform to say; this package only calls the same public `/v1` endpoints
  its documentation describes.
- **The catalog is read, not guaranteed.** A model the probe saw answer one day
  can be busy, renamed or withdrawn the next; the plugin lists what the platform
  says, and falls back as described above.

## License

MIT. `opencode2.mjs` is copied unchanged from
[magpie-community/plugins](https://github.com/magpie-community/plugins) (MIT);
see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## 中文说明

蚂蚁集团 数字科技·大模型服务平台（`maas-api.antdigital.com`）的 OpenCode / Magpie
供应商插件，供应商 id 为 `antdigital`，用平台的 `sk-` API Key 登录。

**为什么要插件**：平台 `/v1/models` 的 `limit` 只收 1–100，Magpie 的自定义供应商写死
`limit=1000`，于是 400、模型列表为空。本插件按平台规矩分页拉取，并且只列真能对话的
模型（平台 80 个里的 43 个；其中 25 个实测能读图，全部会调工具）。图像、视频、语音、
向量、重排、决策类模型不走 `/chat/completions`，不列出。

**安装**：`magpie plugin add opencode-antdigital-auth`，然后
`magpie plugin login antdigital` 粘贴 Key。

**声明**：社区包，与蚂蚁集团、蚂蚁数字科技、magpie-community 均无关；图标取自
antdigital.com 的 favicon，仅用于标识该供应商。
