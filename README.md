### Hi, I'm Gafar 👋

Backend & infrastructure engineer from Jakarta, Indonesia. I build production
systems that stay up when nobody is watching — Python services, self-hosted
infrastructure, and trading tooling.

---

## 🚧 Building

### [RangkaiJanji](https://rangkaijanji.my.id) — digital wedding invitations

Platform undangan pernikahan digital untuk pasar Indonesia. Live di production.

```
FastAPI + PostgreSQL      API & data layer
Cloudflare Tunnel         edge + TLS without opening ports
systemd user units        service supervision
encrypted backup vault    off-host schedule
```

Dijalankan di satu VPS 3.6 GB — semua komponen diukur, bukan ditebak.

### [HGROUTIQ](https://github.com/gfazhqi/hgroutiq) — lightweight LLM router in Go

Single-binary OpenAI-compatible gateway that sits in front of many upstreams.
Built as a lighter alternative to [9router](https://github.com/decolua/9router):
no Node.js, no external runtime, low memory.

```
client ──▶ HGROUTIQ :20501 ──┬──▶ upstream A (key pool)
  (any OpenAI SDK)           ├──▶ upstream B (key pool)
                             └──▶ upstream C (key pool)
                                    ▲
                              key pool + cooldown + proxy rotator
```

```
Key pool with cooldown     failed keys (401/429) auto-skipped, then retried
Proxy rotation             per-request egress pool with independent cooldown
Web console                live pool dashboard, SSE traffic pulse, playground
Per-request jailbreak      inject a system-prompt profile via one body field
900 KB body limit          9router chokes near 1 MB; this does not
Chrome TLS fingerprint     bogdanfinn/tls-client for browser-grade handshakes
```

Go · `net/http` + SSE · embedded static console · systemd unit included

---

## 📊 Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=gfazhqi&show_icons=true&theme=transparent&hide_title=true&hide_rank=true&count_private=true&include_all_commits=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gfazhqi&layout=compact&theme=transparent&hide_title=true&langs_count=6" alt="Top languages" />
</p>

**Verified figures** — read from the GitHub API, not estimated:

| Metric | Value |
|---|---|
| Public commits | **297** |
| Active year | 2026 — 291 commits |
| Primary language | Python — 11 repositories |
| Also building in | TypeScript (3), Go, MQL5, JavaScript, HTML |
| Account since | March 2024 |

---

## 🛠 Tech I actually run

```
Python        FastAPI · asyncio · systemd · PostgreSQL · SQLite
Go            net/http · SSE · single-binary services · embedded assets
Infra         Linux · Docker · Cloudflare Tunnel · nginx · WARP
Reverse       HTTP protocol analysis · JS deobfuscation · pure-protocol clients
Frontend      TypeScript · Next.js · Tailwind
Trading       MQL5 · Solana RPC · market data pipelines
```

---

## 🧭 How I work

Every claim I make is backed by a measurement. When a solver breaks I read the
deobfuscated JavaScript. When a service dies I read the kernel log. When a number
looks wrong I check it against the source of truth before shipping it. The
runbooks live in the repo next to the code that needs them.

---

<sub>Jakarta, Indonesia · open to backend & infrastructure work</sub>