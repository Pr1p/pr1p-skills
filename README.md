# pr1p-skills

**Production-tested AI Agent skills for developer workflows, remote engineering, and multi-agent setups — built by [@Pr1p_1998](https://x.com/Pr1p_1998).**

面向一线工程师的实战级 AI Agent Skill 集合——拒绝空谈概念，只沉淀亲测跑通、装上就能干活的工程工作流（标准 Agent Skill 格式，支持 **Claude Code · Codex · Antigravity** 等主流 Agent，在 **Orca** 中可直接使用）。

```bash
# Install all skills / 一键安装全套
npx skills add Pr1p/pr1p-skills

# Install a single skill / 按需安装单个 Skill
npx skills add Pr1p/pr1p-skills --skill orca-private-wss
```

---

## Available Skills / 已上线技能

| Skill | One-liner | Best For |
| :--- | :--- | :--- |
| [`orca-private-wss`](./skills/orca-private-wss/SKILL.md) | Deploy a self-hosted fixed-IP **Nginx WSS reverse proxy + outbound reverse tunnel** for Orca Mobile pairing — zero phone VPN slot conflict (no Tailscale needed) and low-latency cellular access. | 手机蜂窝网随时远程连家里/公司电脑跑 Orca + GPT-6.3 多 Agent，不占手机 VPN 槽位 |

> More battle-tested skills coming soon: Orca Relay architecture teardown notes, multi-agent workflow templates, and editorial diagram generators. Follow **[@Pr1p_1998](https://x.com/Pr1p_1998)** on X for updates.

---

## Quick Start / 快速上手

1. Install via `npx`:
   ```bash
   npx skills add Pr1p/pr1p-skills --skill orca-private-wss
   ```
2. Open **Orca / Claude Code / Codex / Cursor** and say:
   > 「帮我用 `orca-private-wss` 把本机 Orca 配成自定义 `wss://` 私有中继」
   > *(or in English: "Use `orca-private-wss` to set up a private fixed-IP Nginx WSS endpoint for my local Orca desktop.")*
3. Your agent will ask for your domain & VPS SSH target, configure TLS + Nginx WSS + loopback-only reverse tunnel (`127.0.0.1:16768 -> 127.0.0.1:6768`), verify the WebSocket `101` handshake, and hand you the exact `wss://` URL to paste into Orca.

---

## Design Principles

- **Zero hand-editing boilerplate**: Every skill ships with exact reference configs (`references/`) and end-to-end verification checks.
- **Security by default**: Tunnel listeners stay bound to `127.0.0.1`; only TLS `443` is exposed publicly; existing Nginx sites are validated via `nginx -t` before reload.
- **Cross-platform aware**: Handles Windows, macOS, and Linux local desktop hosts cleanly.

## License

MIT — © 2026 [Pr1p](https://github.com/Pr1p) · X: [@Pr1p_1998](https://x.com/Pr1p_1998)
