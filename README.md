<div align="center">

# 🔥 AniFlix — Official Documentation Hub (`AniFlix-Doc`)

**Complete Architecture, Features, Dual-Server Ops, Private DNS & Engineering Showcase of [AniFlix](https://aniflixstream.xyz)**

[![Live Website](https://img.shields.io/badge/Live_Site-aniflixstream.xyz-FACC15?style=for-the-badge&logo=cloudflare&logoColor=0b0d14)](https://aniflixstream.xyz)
[![System Status](https://img.shields.io/badge/Status-100%25_Operational-10B981?style=for-the-badge)](https://status.aniflixstream.xyz)
[![Speedtest](https://img.shields.io/badge/Speedtest-speed.aniflixstream.xyz-38BDF8?style=for-the-badge)](https://speed.aniflixstream.xyz)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@aniflixstream-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aniflixstream)
[![Hosting Cost](https://img.shields.io/badge/Cloud_Cost-%240%2FMonth-22C55E?style=for-the-badge)](https://aniflixstream.xyz)

</div>

---

## 📖 What is Inside This Repository?

This repository is the **official documentation & technical showcase hub** for **AniFlix** — a zero-database, high-speed Hindi & Multi-Audio Anime Streaming PWA + Distributed Dual-Server Cloud Ecosystem engineered from scratch at **$0/month**.

### 📚 Documents Index

| Document | Best For | Link |
|---|---|---|
| **About AniFlix** | Project vision, story, branding & core idea | [About AniFlix.md](./About%20AniFlix.md) |
| **About AniFlix Doc** | Detailed background & platform breakdown | [About AniFlix Doc.md](./About%20AniFlix%20Doc.md) |
| **AniFlix Features (Hinglish)** | Friends & community — every feature explained in Hinglish | [Aniflix Features.md](./Aniflix%20Features.md) |
| **Project Overview (Academic)** | Teachers, mentors & portfolio reviewers | [AniFlix_Project_Overview_For_Teachers.md](./AniFlix_Project_Overview_For_Teachers.md) |

---

## 🏗️ Dual-Server Architecture ($0/Month, 20 TB/Month)

AniFlix runs across **2 × Oracle Cloud Always Free Linux VMs** behind **Cloudflare CDN & WAF**, powering **11 live subdomains**:

```mermaid
flowchart TD
    U["Users (Mobile, Desktop & PWA)"] --> CF["Cloudflare CDN, SSL & WAF"]
    CF --> S1["Server 1: aniflix-web (Primary Web & API)"]
    CF --> S2["Server 2: aniflix-ops (Streaming, WS, DNS, Bot, Ops)"]

    S1 --> W1["aniflixstream.xyz — Main Streaming PWA"]
    S2 --> O1["hls.aniflixstream.xyz — 20 TB/mo HLS Stream Offloader"]
    S2 --> O2["party.aniflixstream.xyz — Watch2Gether + Live Counter + Live Comments WS"]
    S2 --> O3["sync.aniflixstream.xyz — 6-Digit Cloud Sync + YT Comments API"]
    S2 --> O4["card.aniflixstream.xyz — Dynamic 1200x630 PNG OG Share Cards"]
    S2 --> O5["speed.aniflixstream.xyz — Official Network Speedtest"]
    S2 --> O6["dns.aniflixstream.xyz — Self-Hosted Private DNS (DoT/DoH)"]
    S2 --> O7["bot.aniflixstream.xyz — Naruto AniFlix Telegram Bot"]
    S2 --> O8["status.aniflixstream.xyz — Uptime Kuma Public Status Page"]
    S2 --> O9["analytics.aniflixstream.xyz — GoatCounter Privacy Analytics"]
    S2 --> O10["beta.aniflixstream.xyz — Staging & 30s Failover Mirror"]
```

---

## ⚡ Core Highlights

- **🎬 Adaptive Multi-Audio Streaming:** 360p–1080p HD with 7 selectable audio tracks (Hindi, Tamil, Telugu, Malayalam, Bangla, English, Japanese), AniSkip Intro/Outro skip, Cinema Ambient Glow, and Exact-Second Resume.
- **📡 Server-to-Thin-Client Live Screen Broadcast (`/broadcast.php`):** Hybrid **WebRTC P2P + Automatic Server #2 WebSocket Relay** (CGNAT/firewall-proof) for zero-install browser thin clients with live chat & viewer roster.
- **🍿 Watch2Gether & 🔴 Live Viewer Pulse:** Real-time Play/Pause/Seek sync rooms + live viewer counter on both episodes and movies.
- **💬 YouTube-Style Real-Time Comments:** Instant WebSocket updates, 1-time locked globally unique anime usernames, quick emoji bar, clickable links & video timestamps, threaded replies, likes/dislikes, and spoiler blur.
- **☁️ Zero-Login 6-Digit Cloud Sync:** Save and restore Watchlist + Watch History across devices using a 6-digit PIN.
- **🛡️ Self-Hosted Private DNS (`dns.aniflixstream.xyz`):** Encrypted DoT (Port 853) & DoH ad-blocking DNS with an integrated user setup guide.
- **🦊 `Naruto AniFlix` Telegram Bot:** 52,000+ non-repeating anime quizzes, 7,790+ searchable quotes, Shinobi Rank cards, 24/7 `@aniflixstream` auto-poster, 97+ locked admin commands, and Triple-Channel alerts (Telegram + Push + WhatsApp).
- **🤖 24/7 Self-Healing Automation:** 4-min cache warmer, 2-min external watchdog, nightly off-server backups, beta mirror auto-sync, and 6-hour IndexNow SEO pushes.

---

## 🌐 Live Links

- **Main Platform:** [https://aniflixstream.xyz](https://aniflixstream.xyz)
- **Live Screen Broadcast:** [https://aniflixstream.xyz/broadcast.php](https://aniflixstream.xyz/broadcast.php)
- **Live Status:** [https://status.aniflixstream.xyz](https://status.aniflixstream.xyz)
- **Speedtest:** [https://speed.aniflixstream.xyz](https://speed.aniflixstream.xyz)
- **Telegram Channel:** [https://t.me/aniflixstream](https://t.me/aniflixstream)

---

<div align="center">

> *"I have no special talent. I am only passionately curious."*  
> — **Albert Einstein**

<br />

Built from scratch by <b>Aryan Raut</b> — Distributed Cloud, Real-Time WebSockets, Security & Full-Stack Engineering.
</div>

