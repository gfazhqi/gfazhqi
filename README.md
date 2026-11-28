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
Duitku                    payment gateway integration
systemd user units        service supervision
encrypted backup vault    off-host schedule
```

Dijalankan di satu VPS 3.6 GB — semua komponen diukur, bukan ditebak.

### HGROUTIQ — *in development*

Sedang dibangun. Belum ada repo publik maupun rilis; akan diumumkan di sini
begitu ada yang layak ditunjukkan.

---

## 📦 Shipped

| Proyek | Isi |
|---|---|
| [xau-hf-scalper](https://github.com/gfazhqi/xau-hf-scalper) | XAUUSD high-frequency scalper, MQL5. Tick-level entry, session filter, risk cap per trade |
| [alche-meme-sniper](https://github.com/gfazhqi/alche-meme-sniper) | Solana / Pump.fun market integration — live pool detection |
| [threlay](https://github.com/gfazhqi/threlay) | OpenAI-compatible relay: per-key health tracking, upstream rotation, budget enforcement |
| [bypass-inventory](https://github.com/gfazhqi/bypass-inventory) | Inventaris solver captcha — Turnstile pure-protocol, Funcaptcha, reCAPTCHA, PX |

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
| Also building in | TypeScript (3), MQL5, JavaScript, HTML |
| Account since | March 2024 |

---

## 🛠 Tech I actually run

```
Python        FastAPI · asyncio · systemd · PostgreSQL · SQLite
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