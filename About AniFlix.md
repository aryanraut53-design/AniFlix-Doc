# 🔥 AniFlix — Complete Features, Architecture & Engineering Guide

> **Website:** [https://aniflixstream.xyz](https://aniflixstream.xyz)  
> **Telegram Channel:** [@aniflixstream](https://t.me/aniflixstream)  
> **Telegram Bot:** **Naruto AniFlix** (`@aniflix_updater_bot`)  
> **Live Status:** [https://status.aniflixstream.xyz](https://status.aniflixstream.xyz)  
> **Official Speedtest:** [https://speed.aniflixstream.xyz](https://speed.aniflixstream.xyz)  
> **Total Hosting Cost:** **₹0 / $0 per month** (100% Always Free Dual-Server Cloud Architecture)

---

## 🌟 1. AniFlix Kya Hai? (The Vision)

**AniFlix** ek next-gen, ultra-fast, **zero-database** Hindi & Multi-Audio Anime Streaming Web App (PWA) + Ecosystem hai jo scratch se build aur upgrade kiya gaya hai — bina ek rupya monthly server bill diye!

Normal anime sites sirf ek basic website hoti hain jo slow hoti hain, popups se bhari hoti hain, aur koi real-time features nahi deti. **AniFlix** ko ek **full-scale streaming platform** ki tarah engineer kiya gaya hai jisme:
- **2 Dedicated Cloud Servers** (Dual-Node Architecture)
- **11 Live Subdomains** (Streaming, Watch Party, Speedtest, Private DNS, Status, Analytics, OG Cards, Bot, Beta Mirror)
- **YouTube-Style Real-Time Comments & Watch2Gether Party**
- **52,000+ Anime Quiz + 7,790+ Quotes wala Viral Telegram Bot (`Naruto AniFlix`)**
- **Self-Hosted Private DNS Ad-Blocker**
- **24/7 Self-Healing Watchdog, Auto-Backups, Auto-SEO Indexing & Triple-Channel Alerts**

---

## 🏗️ 2. Dual-Server Cloud Architecture (₹0/Month, 20 TB/Month!)

AniFlix **2 × Oracle Cloud Always Free** servers + **Cloudflare** par chalta hai. Dono servers ka kaam smartly split kiya gaya hai taaki main website kabhi slow ya crash na ho:

```mermaid
flowchart TD
    U["Users (Mobile / PC / PWA)"] --> CF["Cloudflare CDN + WAF + SSL"]
    CF --> S1["Server #1: aniflix-web (Primary Site & API)"]
    CF --> S2["Server #2: aniflix-ops (Streaming Offload, WS, DNS, Bot, Ops)"]

    S1 --> W1["aniflixstream.xyz (Frontend + Catalog + Player)"]
    S2 --> O1["hls.aniflixstream.xyz (20 TB/mo Stream Offloader)"]
    S2 --> O2["party.aniflixstream.xyz (Watch2Gether + Live Viewers + Live Comments WS)"]
    S2 --> O3["sync.aniflixstream.xyz (6-Digit Cloud Sync + YT Comments API)"]
    S2 --> O4["card.aniflixstream.xyz (Dynamic 1200x630 OG Share Cards)"]
    S2 --> O5["speed.aniflixstream.xyz (Official AniFlix Speedtest)"]
    S2 --> O6["dns.aniflixstream.xyz (AdGuard Home Private DNS DoT/DoH)"]
    S2 --> O7["bot.aniflixstream.xyz (Naruto AniFlix Telegram Bot)"]
    S2 --> O8["status.aniflixstream.xyz (Uptime Kuma Status Page)"]
    S2 --> O9["analytics.aniflixstream.xyz (GoatCounter Live Analytics)"]
    S2 --> O10["beta.aniflixstream.xyz (Staging & 30s Failover Mirror)"]
```

### 🌐 Complete 11-Subdomain Ecosystem

| # | Subdomain | Server | Kaam Kya Karta Hai (Hinglish) |
|---|---|---|---|
| **1** | `aniflixstream.xyz` | Server #1 | Main Netflix-style Midnight-Gold Anime Streaming PWA & Catalog |
| **2** | `hls.aniflixstream.xyz` | Server #2 | **Dual-Node HLS Stream Offloader** — Server #1 video sign karta hai aur Server #2 stream deliver karta hai (**20 TB/month free bandwidth!**) |
| **3** | `party.aniflixstream.xyz` | Server #2 | Lightweight Node.js WebSocket server (`~18 MB RAM`) — **Watch2Gether sync**, **Live Viewer Counter**, aur **Instant Real-Time Comments Push** |
| **4** | `sync.aniflixstream.xyz` | Server #2 | Zero-login **6-Digit PIN Cloud Sync** + **YouTube-Style Comments & Replies API** |
| **5** | `card.aniflixstream.xyz` | Server #2 | **Dynamic 1200×630 PNG Share Cards** (WhatsApp/Telegram/Discord pe link share karne par custom Netflix-style poster card dikhta hai) |
| **6** | `speed.aniflixstream.xyz` | Server #2 | **Official AniFlix Speedtest** — direct AniFlix server ke saath Ping, Jitter, Mbps & recommended video quality (`1080p HD`) check karta hai |
| **7** | `dns.aniflixstream.xyz` | Server #2 | **Self-Hosted AdGuard Home Private DNS** (DoT Port 853 + DoH) jo anime player ke redirect/popup ad domains ko block karta hai |
| **8** | `bot.aniflixstream.xyz` | Server #2 | Dedicated webhook & cron engine for **Naruto AniFlix** Telegram Bot |
| **9** | `status.aniflixstream.xyz` | Server #2 | Custom-branded **Uptime Kuma** live status page (AniFlix logo + 4/4 monitors + footer me live pulsing badge) |
| **10** | `analytics.aniflixstream.xyz` | Server #2 | Self-hosted privacy-first **GoatCounter** real-time traffic analytics (no cookies, no Google tracking) |
| **11** | `beta.aniflixstream.xyz` | Server #2 | `noindex` staging & nightly auto-synced **30-second disaster failover mirror** |

> **Engineering Flex:** Server #2 par **10+ live services** (Nginx, PHP 8.5-FPM, Node.js WebSocket, AdGuard Home DNS, Uptime Kuma, GoatCounter, Bot Webhook, Cron Automations) ek saath chal rahi hain aur total RAM usage sirf **~425 MB / 951 MB** hai (2 GB swap backup ke saath)! 🧊

---

## 🎬 3. Next-Gen Video Player & Multi-Server Streaming Engine

- **Multi-Server Architecture:** Har episode & movie me multiple backup servers hain (Direct HD Plyr + Hindi/Multi-Audio mirror fallback).
- **StreamRuby Direct HD Breakthrough (`Ruby · Direct HD`):**
  - Direct HLS stream extraction with custom header/signature handling.
  - **4 Video Qualities:** `360p`, `480p`, `720p`, `1080p HD`.
  - **7 Audio Tracks:** `हिन्दी (Hindi)`, `தமிழ் (Tamil)`, `తెలుగు (Telugu)`, `മലയാളം (Malayalam)`, `বাংলা (Bangla)`, `English`, `日本語 (Japanese)` — ek hi player me instant language switch!
- **Dual-Node HMAC-Signed HLS Proxy:**
  - Server #1 secure HMAC-signed streaming token generate karta hai aur browser direct Server #2 (`hls.aniflixstream.xyz`) se video chunks stream karta hai — Server #1 ka CPU & bandwidth bilkul free rehta hai!
- **AniSkip Auto-Skip Intro & Outro:**
  - Direct HD player me anime ke Opening (OP) & Ending (ED) automatically skip ho jaate hain.
  - **Fine-Tune Sync (`-1s / +1s`):** Har series ke liye custom timing offset auto-save hota hai.
- **Cinema-Grade Player Controls:**
  - **✨ Cinema Ambient Mode:** Video ke live colors se player ke aas-paas YouTube-style ambient glow banta hai.
  - **💡 Lights Off Mode:** Baaki pura page dim ho jaata hai theater experience ke liye.
  - **⛶ Expand Mode:** Wide theater view.
  - **⏭️ Auto-Next Episode:** Episode khatam hote hi next episode auto-play.
  - **⏱️ Exact-Second Watch Resume:** Jahaan chhoda tha bilkul usi second se resume hota hai (`localStorage` + Cloud Sync).
  - **✅ Mark Watched / Unwatched** tracking for both episodes & movies.
  - **⌨️ Keyboard Shortcuts (`?`):** Space, Arrow keys, Fullscreen, Next/Prev shortcuts.
  - **📥 Download Links Panel** & **🚩 1-Click Broken Stream Report**.

---

## 🔥 4. Interactive Social & Community Features (Episodes + Movies Dono Par!)

### 🍿 A. Watch2Gether / Live Watch Party
- Kisi bhi episode (`watch.php`) ya movie (`movie.php`) par **🍿 Watch Party** button click karo.
- **1-Click Create Room** → instant room code (`AF-XXXX`) + **Copy Invite Link** (`?room=AF-XXXX`).
- Friend link kholte hi **automatically same room me join** ho jaata hai!
- **Real-Time Sync:** Koi bhi Play, Pause ya Seek kare — sab doston ka video exact time par sync ho jaata hai.
- **Built-in Live Party Chat:** Room ke andar real-time live chat with clickable links & emojis + connected members list.

### 💬 B. Full YouTube-Style Real-Time Comments Section
- **Episodes aur Movies dono par live!**
- **Zero-Refresh Real-Time Updates (`● Real-Time`):** Koi bhi user comment, reply, ya like kare → `party.aniflixstream.xyz` WebSocket se **instantly bina page refresh ke** sab viewers ki screen par pop-in ho jaata hai!
- **Random Fun Anime Usernames + 🎲 Randomize Button:** Har new visitor ko auto-generated anime handle milta hai (jaise `@ShadowItachi42`, `@GojoSensei77`, `@LuffyKing88`) colorful gradient avatar ke saath — aur user apna naam edit ya `🎲 Random` kar sakta hai.
- **Emoji Quick-Bar:** 16 quick anime/reaction emojis (`🔥😂😭💀❤️🤯👑⚔️🍜⚡👀💯🙌😍😤🍿`) — 1 click me insert.
- **Clickable Links Support:** Koi bhi `https://...` URL safely clickable golden link ban jaata hai (100% XSS-protected).
- **YouTube-Style Clickable Timestamps (`⏱️ Timestamp`):** `04:20` ya `12:35` likhne par clickable blue timestamp ban jaata hai — click karte hi video direct us second par jump kar jaata hai!
- **Threaded Replies (`▼ X replies`):** Bilkul YouTube jaisa collapsible reply thread har comment ke neeche.
- **Likes / Dislikes + Sort (`Top` / `Newest`) + Spoiler Blur:** Spoiler comments blurred rehte hain, click karne par reveal hote hain. Anti-spam rate limit built-in hai.

### 🔴 C. Live "Watching Right Now" Pulse Counter
- Har episode aur movie ke player bar me glowing **`🔴 X watching`** pill real-time dikhata hai ki abhi kitne log exactly wahi episode/movie dekh rahe hain.

### ☁️ D. Zero-Login 6-Digit Cloud Sync (`/watchlist.php`)
- Bina account banaye, bina email/password diye apni **Watchlist + Watch History** cloud me save karo!
- **Save to Cloud** → ek **6-Digit PIN** milta hai (e.g. `691610`).
- Dusre phone ya PC par `/watchlist.php` kholo → 6-digit PIN daalo → pura Watchlist & Watch History 1 second me restore!

### 🎨 E. Dynamic Branded OG Share Cards (`card.aniflixstream.xyz`)
- Jab bhi koi AniFlix ka anime link WhatsApp, Telegram, ya Discord par share karta hai, Server #2 PHP GD se **live `1200×630` Netflix-style branded PNG card** generate karta hai (Anime poster + title + AniFlix branding).

### 🚀 F. Official AniFlix Speedtest (`speed.aniflixstream.xyz`)
- Midnight-Gold branded speedtest jo direct AniFlix Oracle Cloud servers ke against **Download Mbps**, **Ping (ms)**, **Jitter (ms)** aur **Best Quality (`1080p HD` / `720p`)** test karta hai. Footer me direct link diya gaya hai.

### ⚡ G. Episode Reactions & Instant Share Bar
- Har episode par 1-click reactions (**🔥 Fire, ❤️ Love, 😭 Feels, 🤯 Peak**) + **WhatsApp / Telegram / Copy Link** share buttons.

---

## 🛡️ 5. Self-Hosted Private DNS (`dns.aniflixstream.xyz`) — AdGuard Home

Third-party video embeds me aane wale annoying redirect/popup ad domains ko block karne ke liye Server #2 par **khud ka Private DNS server** host kiya gaya hai:
- **Encrypted DNS-over-TLS (DoT — Port 853):** Android Private DNS me sirf `dns.aniflixstream.xyz` daalna hota hai!
- **Encrypted DNS-over-HTTPS (DoH):** PC Chrome / Brave / Edge / iOS ke liye `https://dns.aniflixstream.xyz/dns-query`.
- **Auto-Renewing Let's Encrypt SSL** + Oracle VCN & `iptables` Port 853 configured.
- **Verified Blocklists:** Known anime iframe redirect/popup ad domains `0.0.0.0` par block hote hain.
- **AniFlix Shield Setup Popup:** Watch & Movie pages par ek clean, trustworthy **step-by-step Private DNS Setup Guide** (Android + PC Chrome tabs) diya gaya hai taaki koi bhi user 30 seconds me setup kar sake.

---

## 🦊 6. `Naruto AniFlix` Telegram Bot + 24/7 `@aniflixstream` Channel

AniFlix ka official Telegram Bot **Naruto AniFlix** (`@aniflix_updater_bot`) Server #2 par dedicated webhook par chalta hai aur community growth + full server management dono handle karta hai!

### 🎮 Public User Features (Viral Growth Engine)
- **🧠 52,000+ Unique Anime Quiz Questions:**
  - Mathematical coprime stepping se guarantee hai ki **ek user ko jo quiz dikh gaya wo kabhi repeat nahi hoga**!
  - **Quiz Streak Multiplier (up to `3× XP`)** — lagatar sahi answer dene par zyada XP!
  - **Shinobi Rank Progression:** `Academy Student` → `Genin` → `Chunin` → `Jonin` → `ANBU` → `Sannin` → `Kage` → `Sage of Six Paths` (fun aur challenging XP curve!).
  - **🪪 Shinobi Otaku Card (`/card`):** User ka rank, progress bar, total XP, streak, quiz accuracy & invites dikhata hai + `Challenge Friends` viral share button.
- **💬 7,790+ Unique Real Anime Quotes (`/quote`):**
  - Ultra-fast (`~3.8ms`) JSONL engine with **zero repeats**.
  - **Character-Specific Quotes:** `/quote itachi`, `/quote naruto`, `/quote gojo`, `/quote luffy` — strict word-boundary matching (`Itachi` search karne par `Hitachiin` jaise false matches nahi aate!).
  - `/quote off` / `/quote on` user toggle.
- **⚔️ Anime Battle Arena:** 2 animes ke beech live voting battle.
- **🎭 Mood Picker & 🎲 Random Anime:** Mood ke hisaab se instant anime recommendation.
- **🎁 Daily Bonus + 🤝 Referral Invite (`+250 XP`) + 🏆 Top Shinobi Leaderboard.**
- **🧹 1-Click `/clear` Chat Cleaner:** Users aur Admin dono 1 click me bot chat clean kar sakte hain.
- **📢 24/7 Automated `@aniflixstream` Channel:**
  - Auto-posts newly added animes & episodes with poster, description & direct watch button.
  - Daily trending showcase, interactive community polls, aur Indian festival wishes!

### 🔐 Strictly Locked Admin Command Center (97+ Commands + 10 Meta-Powers)
- **Zero Leak Security:** Saare admin commands regular users ke liye **100% hidden & Access Denied** hain.
- **4-Tab Interactive `/admin` Control Panel:** Dual-server control straight from Telegram!
- **Duplicate Anime Post Protection:** Agar admin galti se koi already-posted anime `/post` kare, to bot **refuse karke confirmation maangta hai** (`/delpost` ke saath synced).
- **Dual-Server Control & Monitoring:** `/stats`, `/health`, `/backup`, `/traffic`, `/errors`, `/servertest`, `/sitecheck`, `/exportdb`.
- **Live Website Controls from Telegram:** `/banner` (site-wide announcement banner), `/maintenance` (1-click maintenance mode), `/festival` (festival theme/wishes), `/givexp` (with 64-bit integer overflow protection).
- **⚡ 10 Meta-Powers:** `/report`, `/autocheck`, `/schedulepost`, `/bulkpost`, `/remind`, `/loggrep`, `/sitecheck`, `/api`, `/kv`, `/whois`.
- **🔔 Triple-Channel Instant Admin Alerts:**
  - **Telegram DM** + **Mobile Push Notifications (`ntfy`)** + **WhatsApp Alerts** — server down ho, recovery ho, ya daily report aaye, teeno jagah instant message aata hai!

---

## ☁️ 7. Cloudflare Security, Speed & SEO Engine

- **Full (Strict) SSL/TLS** with Origin Certificates + HSTS + Security Headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`).
- **Custom Cloudflare WAF Security Rules:**
  1. **SEO & Services Allowlist:** Verified Search Bots, Sitemaps, aur saare AniFlix service subdomains smoothly allow.
  2. **Scraper & Attack Blocker:** Automated scrapers, headless browsers, aur attack scanners block.
  3. **Smart Challenge:** Direct API leechers & high-threat IPs par Managed Challenge.
  4. **API Rate Limiting:** `80 requests / 10s` per IP protection on `/api/`.
- **SEO & Instant Indexing:**
  - Dynamic `sitemap.php`, clean metadata, structured descriptions, dynamic OG Share Cards.
  - **Automated 6-Hour IndexNow Submitter:** Har 6 ghante me 100 fresh AniFlix URLs automatically IndexNow (`HTTP 202 Accepted`) par submit hote hain!
- **Installable PWA:** Mobile & Desktop par native app ki tarah install ho jaata hai.

---

## 🤖 8. 24/7 Self-Healing Ops & Automations (Server #2)

Server #2 par 24/7 automated cron jobs bina kisi manual effort ke AniFlix ko fast aur alive rakhte hain:
1. **⚡ 4-Minute Cache Warmer:** Homepage & key APIs ko har 4 minute me warm rakhta hai taaki har user ko instant load mile.
2. **🩺 2-Minute External Watchdog:** Har 2 minute me direct origin health check — agar kabhi downtime aaye to turant Telegram + Push + WhatsApp alert!
3. **💾 3:00 AM IST Nightly Off-Server Backup:** Daily automated backup Server #1 se Server #2 par safe store hota hai.
4. **🪞 3:15 AM IST Beta Failover Auto-Sync:** `beta.aniflixstream.xyz` roz automatically sync hota hai taaki emergency me 30 seconds me failover ready rahe.
5. **🎬 6-Hour Player Health Watchdog:** Streaming servers ki availability check karta hai.
6. **🔍 6-Hour IndexNow SEO Push:** Fresh URLs ko search engines par push karta hai.
7. **📊 9:30 AM IST Daily CEO Digest:** Har subah 9:30 baje complete daily report (uptime, traffic, dual-server RAM/CPU, bot growth) direct admin ko milti hai.

---

## 🛠️ 9. Key Engineering Fixes & Upgrades Achieved From Scratch

- **Dual-Node Cluster Migration:** Single server se full **Dual-Server Oracle Always Free** architecture me upgrade kiya with shared HMAC stream signing (`20 TB/mo`).
- **StreamRuby Direct HLS Fix:** Dead `vidstreaming.xyz` server ko probe karke replace kiya aur `rubystm.com` direct HLS extraction + header filtering fix karke **multi-audio 1080p Plyr playback** unlock kiya.
- **Bot Scale & Reliability Fixes:**
  - 52,000+ zero-repeat quiz engine + 7,790+ word-boundary filtered quotes database build kiya.
  - `/quote` GCD crash fix, `/givexp` 64-bit integer overflow clamp fix, aur duplicate channel post refusal guard add kiya.
  - Bot ko Server #1 se Server #2 par shift kiya taaki main site par zero load pade.
- **Networking & Firewall Hardening:** Oracle Ubuntu `iptables` & VCN rules (Ports `80`, `443`, `853`) + Cloudflare WAF rules + PHP 8.5-FPM OPcache tuning.
- **Full Frontend & Social Unification:** Watch2Gether, Live Viewers, Real-Time YouTube Comments, Private DNS Popup, Cloud Sync, Speedtest, Status Page, aur GoatCounter Analytics sabko seamlessly ek cohesive Midnight-Gold UI me integrate kiya!

---

*Built with passion, late-night debugging, and pure engineering hustle — **AniFlix** 🎬⚡*

