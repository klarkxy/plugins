![Pi Roam for Magpie](assets/cover.png)

# Pi Roam for Magpie

[简体中文](README.zh-CN.md) · [Download ZIP](https://github.com/ssdiwu/magpie-agent-pi-roam/releases/latest) · [npm](https://www.npmjs.com/package/@diwu507/magpie-agent-pi-roam)

Add **Pi Roam** to the Agents page in [Magpie](https://github.com/yetone/magpie). Pick visible models there and choose the active model in [Pi Roam](https://docs.earendil.com/pi/latest/roam). This independent Agent plugin runs inside Magpie, with no runtime dependencies or background watcher.

## Install

Start Pi Roam once. Use one `pi-roam` plugin at a time. Back up any existing `providers.Magpie` entry before connecting. If switching plugins, disconnect the previous one first.

The default target is `~/.config/pi/server/default/models.json`. Check `pi-roam paths --json` if available. For a different config path, skip to [custom setup](#custom-setup). The gateway key is stored in this file. Keep the directory private and restrict the file **before** connecting. On macOS or Linux, for a regular, user-owned file, run this in a shell. From an extracted ZIP, `node setup.mjs` also performs this step.

```sh
(
  set -eu
  umask 077
  file="$HOME/.config/pi/server/default/models.json"
  mkdir -p "$(dirname "$file")"
  test ! -L "$file"
  if [ ! -e "$file" ]; then (set -C; printf '%s\n' '{"providers":{}}' > "$file"); fi
  test -f "$file"
  chmod 600 "$file"
)
```

Choose **one** installation source. Examples assume the Magpie executable is on `PATH`. On macOS you can substitute the executable inside the app bundle.

```sh
# npm
magpie plugin add @diwu507/magpie-agent-pi-roam

# OR GitHub
magpie plugin add github:ssdiwu/magpie-agent-pi-roam

# OR unzip the release to a permanent location, then from the extracted folder
magpie plugin add "$PWD"
```

Open **Agents → Pi Roam** and switch it on, or run `magpie pi-roam magpie`. Check `magpie pi-roam` and `pi-roam config check`. Choose a model under **Magpie** in Roam. Session defaults and current conversations stay under your control.

## Custom setup

Use Node.js 22+ in the extracted release folder. `node setup.mjs` prepares the default model file, retains existing content and restricts POSIX file permissions to `0600`. On Windows, check the directory ACL yourself. Use `--out` to create a new, private, standalone plugin folder for a named Pi or a custom server. Its parent must exist. Install that folder **instead of** the standard plugin.

```sh
node setup.mjs --pi work --out "$HOME/roam-work.local"
magpie plugin add "$HOME/roam-work.local"
magpie pi-roam magpie
```

| Option | Purpose |
| --- | --- |
| `--pi NAME` | Select a named Pi. Defaults to `default`. |
| `--dir PATH` | Use the absolute config directory reported by Roam, in place of `--pi`. |
| `--machine PATH` | Set the Pi family folder for MCP and skills **and** the base for `PATH/server/NAME/models.json`, where Magpie stores the gateway key. To change only MCP and skills, also pass `--dir` with the existing server config directory. Defaults to `~/.config/pi` or the Linux XDG config home plus `pi`. |
| `--cli FILE` | Optionally read Pi CLI's standard JSON `models.json` once. Only group protocols, cache lifetimes and missing reasoning flags for matching IDs are carried over. |
| `--out PATH` | Absolute new output folder. Keep this private, outside source control. Magpie expands `$` in paths, so the helper rejects it. |

To refresh a local profile, generate a new folder, disconnect the old plugin and switch to the new one. The helper never registers plugins or contacts a service. Test coverage includes paths with spaces. End-to-end verification used macOS, Magpie 0.1.6651 and Pi Roam 1.10.0. Linux and Windows remain unverified on hardware.

## What changes

- Magpie updates `providers.Magpie` on connection and catalog changes. Other providers remain intact. Changes made by hand within this entry can be overwritten. An empty catalog raises an error and the previous list may remain.
- Each sync rebuilds the `providers.Magpie` entry from the current catalog. Credentials, endpoints, headers and prompts are never imported from Pi CLI or a separate metadata file.
- The adapter uses the local gateway only. It maps advertised endpoints to Chat Completions, Responses, Anthropic Messages or Google Generative AI, and passes through supported context, output, image, reasoning and price metadata. Individual upstream models may impose additional limits.
- Pi CLI and Pi Roam have separate visibility settings and credentials. No CLI files are read unless you explicitly pass `--cli`. Personal prompts and account data stay out of the package.
- Assign MCP servers and skills in **Magpie Library**. The adapter targets the machine's `mcp.json` and `skills/` under the Pi family folder. Other sessions on this machine may see them too. Enable machine MCP in Roam, avoid duplicate server entries, and assign only trusted tools. Search, vision and image generation require configured services and may incur charges. The plugin leaves `AGENTS.md` alone.

## Disconnect

Run `magpie pi-roam disconnect` to restore the previous provider entry. Manage MCP and skills separately in Library. To uninstall, use `magpie plugin list` and `magpie plugin rm <exact-spec>`. If the same name appears twice, check for a manual provider in Roam. Move session defaults and existing conversations to the file-managed provider before removing a manual one. Never share `models.json` or edit the Roam database.

## Development

Run `npm test` from the source repository. `npm run release:pack` uses npm, tar and zip to produce the npm tarball, installable ZIP and `SHA256SUMS` under `dist/`. Verify with `shasum -a 256 -c SHA256SUMS` alongside both downloads.

Thanks to the authors of [Pi Roam Plus](https://github.com/SivanCola/magpie-agent-pi-roam-plus), [liuweifeng's adapter](https://github.com/liuweifeng/magpie-agent-pi-roam), [Pi to Roam](https://github.com/elonnzhang/magpie-pi-to-roam), [Bridge for Pi Roam](https://github.com/JupiterD/magpie-pi-roam-bridge) and [Caho1's adapter](https://github.com/Caho1/magpie-agent-pi-roam) for reference implementations.

MIT · Unofficial community plugin.

The unmodified Pi Roam icon is from [Pi](https://github.com/earendil-works/pi), Copyright (c) 2026 Earendil Inc., under the MIT license included in `assets/PI-ROAM-LICENSE`. This project is not published or endorsed by Earendil.
