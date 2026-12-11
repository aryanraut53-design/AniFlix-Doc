<div align="center">

<!-- Animated Wave Hero Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0d14,50:1e293b,100:facc15&height=210&section=header&text=ANIFLIX&fontSize=74&fontColor=facc15&animation=fadeIn&fontAlignY=38&desc=Official%20Documentation%20%26%20Cloud%20Architecture%20Hub&descAlignY=62&descColor=f8fafc&descSize=18" width="100%" alt="AniFlix Animated Banner" />

<br />

<!-- Live AniFlix Brand Logo -->
<a href="https://aniflixstream.xyz">
  <img src="https://aniflixstream.xyz/assets/img/logo.png" width="96" alt="AniFlix Logo" />
</a>

<br />

<!-- Animated Typing Tagline -->
<a href="https://aniflixstream.xyz">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=21&duration=2600&pause=900&color=FACC15&center=true&vCenter=true&width=720&lines=Dual-Server+%240%2FMonth+Cloud+Streaming+Architecture;Server-to-Thin-Client+Live+Screen+Broadcast+(WebRTC+%2B+Relay);YouTube-Style+Real-Time+Comments+%26+Watch2Gether+Party;52%2C000%2B+Anime+Quiz+%26+Naruto+AniFlix+Telegram+Bot;Self-Hosted+Private+DNS+%2B+20+TB%2Fmo+HLS+Offloader" alt="AniFlix Animated Typing SVG" />
</a>

<br /><br />

<!-- Interactive Badges -->
[![Live Website](https://img.shields.io/badge/LIVE_PLATFORM-aniflixstream.xyz-FACC15?style=for-the-badge&logo=cloudflare&logoColor=0b0d14)](https://aniflixstream.xyz)
[![Live Broadcast](https://img.shields.io/badge/LIVE_BROADCAST-Server_to_Thin_Client-E11D48?style=for-the-badge&logo=webrtc&logoColor=white)](https://aniflixstream.xyz/broadcast.php)
[![Speedtest](https://img.shields.io/badge/SPEEDTEST-speed.aniflixstream.xyz-38BDF8?style=for-the-badge&logo=speedtest&logoColor=white)](https://speed.aniflixstream.xyz)
[![Status](https://img.shields.io/badge/SYSTEM_STATUS-100%25_ONLINE-10B981?style=for-the-badge&logo=uptimekuma&logoColor=white)](https://status.aniflixstream.xyz)
[![Telegram](https://img.shields.io/badge/TELEGRAM-@aniflixstream-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aniflixstream)
[![Hosting Cost](https://img.shields.io/badge/MONTHLY_COST-%240_FOREVER-22C55E?style=for-the-badge&logo=oracle&logoColor=white)](https://aniflixstream.xyz)

</div>

---

## 📚 Official Documents in This Repository

Click any document below to explore the complete story, architecture, and engineering behind **AniFlix**:

| 📄 Document | 🎯 Audience & Purpose | 🔗 Open Document |
| :--- | :--- | :---: |
| **About AniFlix** | Complete feature breakdown, vision & Hinglish walkthrough for friends & community | [**Read `About AniFlix.md` →**](./About%20AniFlix.md) |
| **About AniFlix Doc** | Structured academic & technical engineering overview for teachers, mentors & reviewers | [**Read `About AniFlix Doc.md` →**](./About%20AniFlix%20Doc.md) |

---

## 🏗️ Dual-Server Cloud Architecture (`$0/Month`, `20 TB/Month`)

AniFlix is engineered across **2 × Oracle Cloud Always Free Linux VMs** behind **Cloudflare CDN & WAF**, powering **11 live production services** on under **~425 MB RAM**:

```mermaid
flowchart TD
    U["Users (Mobile, Desktop & Zero-Install Thin Clients)"] --> CF["Cloudflare Global CDN + Strict SSL + WAF"]
    CF --> S1["Server #1: aniflix-web (Primary Frontend & API)"]
    CF --> S2["Server #2: aniflix-ops (Streaming, WebRTC/WS, DNS, Bot, Ops)"]

    S1 --> W1["aniflixstream.xyz — Streaming PWA & Broadcast Studio"]
    S2 --> O1["hls.aniflixstream.xyz — 20 TB/mo HLS Stream Offloader"]
    S2 --> O2["party.aniflixstream.xyz — WebRTC Signaling + Server Relay + Watch2Gether + Live Comments WS"]
    S2 --> O3["sync.aniflixstream.xyz — 6-Digit Cloud Sync + Locked-Handle Comments API"]
    S2 --> O4["card.aniflixstream.xyz — Dynamic 1200x630 Netflix-Style OG Share Cards"]
    S2 --> O5["speed.aniflixstream.xyz — Official Network Speedtest"]
    S2 --> O6["dns.aniflixstream.xyz — Self-Hosted AdGuard Private DNS (DoT/DoH)"]
    S2 --> O7["bot.aniflixstream.xyz — Naruto AniFlix Telegram Bot"]
    S2 --> O8["status.aniflixstream.xyz — Uptime Kuma 24/7 Status Page"]
    S2 --> O9["analytics.aniflixstream.xyz — GoatCounter Privacy Analytics"]
    S2 --> O10["beta.aniflixstream.xyz — Nightly Synced 30s Failover Mirror"]
```

---

## ⚡ Key Engineering Highlights

- **📡 Server-to-Thin-Client Live Screen Broadcast (`/broadcast.php`):** Hybrid **WebRTC P2P + Automatic Server #2 WebSocket Relay** (CGNAT & firewall-proof) allowing zero-install browser thin clients to watch live screen + audio with real-time chat & viewer roster.
- **🎬 Adaptive Multi-Audio Streaming:** 360p–1080p HD with 7 selectable audio tracks (Hindi, Tamil, Telugu, Malayalam, Bangla, English, Japanese), AniSkip Intro/Outro skip, Cinema Ambient Glow, and Exact-Second Resume.
- **🍿 Watch2Gether & 🔴 Live Viewer Pulse:** Real-time synchronized Play/Pause/Seek rooms + live viewer counter on both episodes and movies.
- **💬 YouTube-Style Real-Time Comments:** Instant WebSocket push, **1-time locked & globally unique usernames**, quick emoji bar, clickable links & video timestamps, threaded replies, likes/dislikes, and spoiler blur.
- **☁️ Zero-Login 6-Digit Cloud Sync:** Sync Watchlist & Watch History across devices with a 6-digit PIN — no email or password needed.
- **🛡️ Self-Hosted Private DNS (`dns.aniflixstream.xyz`):** Encrypted DoT (Port 853) & DoH ad-blocking DNS with an integrated user setup guide.
- **🦊 `Naruto AniFlix` Telegram Bot:** 52,000+ non-repeating anime quizzes, 7,790+ searchable quotes, Shinobi Rank cards, 24/7 `@aniflixstream` auto-poster, 97+ role-locked admin commands (`/live` viewer monitor, server health, backups), and Triple-Channel alerts (Telegram + Push + WhatsApp).
- **🤖 24/7 Self-Healing Automation:** 4-min cache warmer, 2-min external watchdog, nightly off-server backups, beta mirror auto-sync, and 6-hour IndexNow SEO pushes.

---

## 🛠️ Tech Stack Powering AniFlix

<div align="center">

![Ubuntu](https://img.shields.io/badge/Ubuntu_Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.5-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_WebSockets-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_WAF-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![AdGuard](https://img.shields.io/badge/AdGuard_DNS-68BC71?style=for-the-badge&logo=adguard&logoColor=white)

</div>

---

## 🌐 Quick Live Links

- 🔥 **Main Platform:** [https://aniflixstream.xyz](https://aniflixstream.xyz)
- 📡 **Live Screen Broadcast:** [https://aniflixstream.xyz/broadcast.php](https://aniflixstream.xyz/broadcast.php)
- 🚀 **Official Speedtest:** [https://speed.aniflixstream.xyz](https://speed.aniflixstream.xyz)
- 🟢 **Live System Status:** [https://status.aniflixstream.xyz](https://status.aniflixstream.xyz)
- 📢 **Telegram Community:** [https://t.me/aniflixstream](https://t.me/aniflixstream)

---

<div align="center">

> *"I have no special talent. I am only passionately curious."*  
> — **Albert Einstein**

<br />

Engineered & Deployed from Scratch by **Aryan Raut** ⚡

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:facc15,50:1e293b,100:0b0d14&height=110&section=footer" width="100%" alt="AniFlix Footer Wave" />

</div>
