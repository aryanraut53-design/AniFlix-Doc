# AniFlix — Full-Stack Cloud Streaming Platform & Automation Ecosystem
### Student Independent Computer Science & Cloud Engineering Project

> **Live Platform:** [https://aniflixstream.xyz](https://aniflixstream.xyz)  
> **Live Screen Broadcast Studio:** [https://aniflixstream.xyz/broadcast.php](https://aniflixstream.xyz/broadcast.php)  
> **Live System Status Monitor:** [https://status.aniflixstream.xyz](https://status.aniflixstream.xyz)  
> **Network Speedtest Tool:** [https://speed.aniflixstream.xyz](https://speed.aniflixstream.xyz)  
> **Telegram Bot & Community:** `Naruto AniFlix` (`@aniflix_updater_bot`) | `@aniflixstream`  
> **Total Monthly Infrastructure Cost:** **$0 / ₹0** (Engineered using Cloud Free-Tier Optimization)

---

## 1. Executive Summary

**AniFlix** is a complete, production-grade media streaming web application (Progressive Web App) and cloud infrastructure ecosystem designed, engineered, and deployed independently from scratch.

Instead of relying on expensive paid cloud subscriptions or pre-built templates, this project demonstrates how **distributed systems, real-time networking, cybersecurity, and automated server operations** can be combined to run **11 live web services** across **2 Linux cloud servers** at **zero monthly cost**, while supporting up to **20 TB/month** of streaming bandwidth.

### Key Project Highlights at a Glance
| Metric | Achievement |
|---|---|
| **Cloud Infrastructure** | 2 Distributed Linux Servers (Oracle Cloud) behind Cloudflare Global CDN |
| **Live Microservices** | 11 Active Subdomains (Streaming, Real-Time WebSockets, DNS, Bot, Analytics, Status, Speedtest, Failover) |
| **Resource Efficiency** | 10+ concurrent services running on **~425 MB RAM** on the operations server |
| **Real-Time Features** | Server-to-Thin-Client Live Screen Broadcast (Hybrid WebRTC + Server Relay), Watch2Gether, Live Viewers & YouTube-Style Real-Time Comments |
| **Bot & Gamification** | 52,000+ non-repeating quiz questions, 7,790+ searchable quotes, and 97+ role-locked admin commands |
| **Reliability & Automation** | 24/7 health monitoring, nightly off-server backups, auto-failover mirror, and instant multi-channel alerts |

---

## 2. System Architecture (Dual-Server Cloud Design)

To ensure high speed, fault tolerance, and zero downtime, workloads are separated across **two independent cloud servers** connected through **Cloudflare**:

```mermaid
flowchart TD
    U["End Users (Mobile, Desktop & PWA)"] --> CF["Cloudflare CDN, SSL & Firewall (WAF)"]
    CF --> S1["Server 1: Primary Web & API Node"]
    CF --> S2["Server 2: Operations, Streaming & Real-Time Node"]

    S1 --> A1["aniflixstream.xyz (Main Streaming Web App)"]
    S2 --> B1["hls.aniflixstream.xyz (Media Stream Offloader)"]
    S2 --> B2["party.aniflixstream.xyz (Real-Time WebSocket Hub)"]
    S2 --> B3["sync.aniflixstream.xyz (Cloud Sync & Comments API)"]
    S2 --> B4["card.aniflixstream.xyz (Dynamic Social Preview Generator)"]
    S2 --> B5["speed.aniflixstream.xyz (Network Speedtest App)"]
    S2 --> B6["dns.aniflixstream.xyz (Encrypted Private DNS Server)"]
    S2 --> B7["bot.aniflixstream.xyz (Telegram Bot Webhook Server)"]
    S2 --> B8["status.aniflixstream.xyz (24/7 Uptime Status Page)"]
    S2 --> B9["analytics.aniflixstream.xyz (Privacy-First Analytics)"]
    S2 --> B10["beta.aniflixstream.xyz (Staging & Failover Mirror)"]
```

### Overview of All 11 Live Services
1. **`aniflixstream.xyz`** — Main responsive streaming Progressive Web App (installable on phones and desktops).
2. **`hls.aniflixstream.xyz`** — Dedicated media stream offloader using cryptographic HMAC token signing between Server 1 and Server 2, doubling free bandwidth capacity to **20 TB/month**.
3. **`party.aniflixstream.xyz`** — Lightweight Node.js WebSocket server (`~18 MB RAM`) powering synchronized watch rooms, live viewer counts, and instant comment updates.
4. **`sync.aniflixstream.xyz`** — Zero-login 6-digit PIN cloud synchronization service and threaded comments API.
5. **`card.aniflixstream.xyz`** — Server-side graphics engine (PHP GD) that generates custom `1200×630` PNG preview cards on the fly when links are shared on WhatsApp, Telegram, or Discord.
6. **`speed.aniflixstream.xyz`** — Custom network diagnostic tool that measures Download Speed (Mbps), Ping (ms), Jitter (ms), and recommends optimal playback resolution (`1080p HD`).
7. **`dns.aniflixstream.xyz`** — Self-hosted encrypted Private DNS server (AdGuard Home) supporting both **DNS-over-TLS (Port 853)** and **DNS-over-HTTPS** to block intrusive third-party ad/tracker domains.
8. **`bot.aniflixstream.xyz`** — Dedicated webhook host for the `Naruto AniFlix` Telegram Bot.
9. **`status.aniflixstream.xyz`** — Public real-time uptime dashboard (Uptime Kuma) monitoring all core services 24/7.
10. **`analytics.aniflixstream.xyz`** — Self-hosted, cookie-free, privacy-respecting traffic analytics (GoatCounter).
11. **`beta.aniflixstream.xyz`** — Nightly auto-synced staging and disaster-recovery mirror capable of full failover in under 30 seconds.

---

## 3. Core Platform Features Built

### A. Advanced Adaptive Video Player & Multi-Server Engine
- **Adaptive Quality & Multi-Audio Streaming:** Supports 4 video resolutions (`360p` to `1080p HD`) and **7 selectable audio tracks** (Hindi, Tamil, Telugu, Malayalam, Bangla, English, and Japanese) inside a unified player.
- **Automatic Intro/Outro Skipping:** Integrates time-segment skipping with per-series `-1s / +1s` fine-tuning saved automatically.
- **Modern Viewer Experience:** Includes Cinema Ambient Lighting (real-time canvas color glow), Theater/Lights-Off Mode, Auto-Next Episode, Exact-Second Watch Resume, Watch Progress tracking, Keyboard Shortcuts, and multi-server fallback switching.

### B. Real-Time Social & Community Features (Episodes & Movies)
- **Server-to-Thin-Client Live Screen Broadcast (`/broadcast.php`):**
  - **Host (Server System):** Captures live desktop/window/tab video & system audio via HTML5 `getDisplayMedia()` with selectable resolution/FPS (`720p`/`1080p`, `30`/`60 FPS`) and generates an instant room code (`LIVE-XXXX`) + shareable viewer link.
  - **Hybrid WebRTC + Automatic Server-Relay Engine:** Uses Server #2 (`wss://party.aniflixstream.xyz`) for WebRTC SDP/ICE signaling for low-latency P2P streaming, and **automatically switches to Server #2 WebSocket Frame Relay** within 3.5 seconds if a mobile carrier's CGNAT or strict firewall blocks P2P — guaranteeing 100% playback on any zero-install browser thin client.
  - **Live Thin-Client Management:** Real-time connected thin-client roster (name & device), live viewer counter, fullscreen toggle, and real-time broadcast chat.
- **Watch2Gether (Synchronized Watch Party):** Users can create a private room, share a single invite link (`?room=CODE`), and watch together with real-time Play, Pause, and Seek synchronization plus live room chat.
- **YouTube-Style Real-Time Comments Section:**
  - **Instant Delivery:** Uses WebSocket push notifications so new comments, replies, and likes appear live without refreshing the page.
  - **1-Time Locked & Globally Unique Identity:** Users claim a unique `@username` once (enforced server-side via atomic file-locked registry) so handles cannot be changed or impersonated by another user.
  - **Rich Media Support:** Quick emoji picker, XSS-safe clickable URLs, **clickable video timestamps** (e.g., clicking `04:20` seeks the video directly to that second), collapsible threaded replies, Likes/Dislikes, Top/Newest sorting, Spoiler blur, and anti-spam rate limiting.
- **Live Viewer Pulse Counter:** Displays a real-time indicator showing how many viewers are currently watching the same episode or movie.
- **Zero-Login 6-Digit Cloud Sync:** Users can back up their Watchlist and Watch History to the cloud using a generated 6-digit PIN and restore it on any other device without creating an account or sharing an email address.
- **Episode Reactions & Instant Sharing:** One-click reaction counters and direct sharing to WhatsApp and Telegram with dynamically generated preview cards.

---

## 4. Network Privacy: Self-Hosted Encrypted Private DNS

To protect viewers from malicious popups and redirect scripts served by third-party embeds, an independent **Encrypted Private DNS server** (`dns.aniflixstream.xyz`) was deployed and configured:
- Configured with **auto-renewing Let's Encrypt SSL certificates**, Linux `iptables` firewall rules, and Cloud Virtual Network (VCN) security lists.
- Supports **DNS-over-TLS (DoT)** for Android devices and **DNS-over-HTTPS (DoH)** for desktop browsers (Chrome/Edge/Brave).
- Integrated an accessible, step-by-step **Setup Guide Modal** directly on the watch pages so non-technical users can enable DNS protection in under 30 seconds.

---

## 5. Automated Telegram Bot & Remote Server Control (`Naruto AniFlix`)

A full-featured Telegram Bot (`@aniflix_updater_bot`) was built in PHP to drive user engagement and provide mobile DevOps administration:

### User Engagement & Gamification
- **52,000+ Non-Repeating Quiz Engine:** Uses mathematical coprime stepping to guarantee that a user never sees the same question twice, paired with streak multipliers (up to `3× XP`), a multi-tier ranking system, and shareable **Otaku Profile Cards**.
- **7,790+ Indexed Quote Engine:** Fast JSONL-backed search (`~3.8 ms` lookup) supporting character-specific word-boundary filtering (e.g., `/quote itachi`) with zero repeats.
- **Interactive Utilities:** Anime Battle polls, Mood-based recommendations, Daily Bonus, Referral tracking, Leaderboards, and 1-click chat cleanup (`/clear`).
- **24/7 Automated Channel (`@aniflixstream`):** Automatically publishes new releases, trending highlights, community polls, and festival greetings.

### Role-Locked Admin & DevOps Control Center
- **Strict Access Control:** All **97+ administrative commands** and the 4-tab interactive `/admin` dashboard are completely hidden and blocked from non-admin users.
- **Remote Server Operations from Mobile:** Monitor dual-server CPU/RAM/health, inspect logs, trigger backups, toggle maintenance mode, publish site-wide banners, and prevent duplicate channel posts with confirmation prompts.
- **Triple-Channel Instant Alerting:** Automated alerts for server health, downtime, and daily performance summaries are delivered simultaneously to **Telegram**, **Mobile Push Notifications**, and **WhatsApp**.

---

## 6. Cybersecurity, Performance & 24/7 Self-Healing Automation

### Security & Edge Protection (Cloudflare)
- **End-to-End Strict SSL/TLS** with Origin Certificates, HSTS, and modern browser security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).
- **Custom Web Application Firewall (WAF):** Blocks automated scrapers and attack scanners, applies Managed Challenges to abusive traffic, enforces **API Rate Limiting (`80 requests / 10 seconds`)**, and protects against XSS and integer overflow vulnerabilities.
- **Search Engine Optimization (SEO):** Dynamic XML sitemaps, rich Open Graph metadata, and an automated **IndexNow** pipeline submitting 100 fresh URLs every 6 hours.

### Autonomous Background Jobs (Cron Automation)
1. **4-Minute Cache Warmer:** Keeps frequently visited pages and API responses fast.
2. **2-Minute External Watchdog:** Continuously verifies origin uptime and triggers immediate alerts on failure or recovery.
3. **Nightly Off-Server Backups (3:00 AM IST):** Automatically backs up critical application data from Server 1 to Server 2.
4. **Nightly Failover Mirror Sync (3:15 AM IST):** Keeps `beta.aniflixstream.xyz` synchronized for rapid disaster recovery.
5. **6-Hour Stream Health & SEO Jobs:** Monitors streaming node availability and pushes fresh URLs to search engines.
6. **Daily Morning Digest (9:30 AM IST):** Sends an automated executive summary of uptime, traffic, and system health.

---

## 7. Computer Science & Engineering Skills Demonstrated

| Domain | Technologies & Concepts Applied |
|---|---|
| **Cloud & Linux Systems** | Ubuntu Linux administration, Nginx reverse proxying, Systemd services, Swap & RAM tuning, SSH key security, `iptables` & VCN firewalls |
| **Backend & API Design** | PHP 8.5-FPM, Node.js, RESTful JSON APIs, zero-database file-locked (`flock`) persistence, HMAC cryptographic token signing, server-side GD image generation |
| **Real-Time Systems** | WebRTC (`RTCPeerConnection`, STUN, SDP/ICE), Server-to-Thin-Client Live Screen Broadcast, Automatic CGNAT Server-Relay Fallback, WebSockets (`ws`), Watch2Gether sync, real-time pub/sub comments |
| **Frontend Engineering** | Responsive UI (Tailwind CSS), Progressive Web App (PWA), Adaptive HLS video streaming (`hls.js` & `Plyr`), Canvas ambient rendering, `localStorage` state management |
| **Networking & Security** | DNS-over-TLS (DoT), DNS-over-HTTPS (DoH), SSL/TLS certificate lifecycle (Let's Encrypt & Origin Certs), Cloudflare WAF, Rate Limiting, XSS & Overflow prevention |
| **DevOps & Automation** | Multi-node deployment, cron job orchestration, Uptime Kuma monitoring, GoatCounter analytics, automated off-server backups, multi-channel alerting |

---

> *"The best brains of the nation may be found on the last benches of the classroom."*  
> — **Dr. A. P. J. Abdul Kalam**

*Prepared as an independent technical showcase of the **AniFlix** platform — demonstrating practical full-stack engineering, distributed cloud architecture, and real-world problem solving.*

