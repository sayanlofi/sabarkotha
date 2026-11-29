<div align="center">

# 📰 Sabar Kotha · সবার কথা

### Everyone's Voice · First for Everyone · Close to Everyone

> *জলরঙের কাগজে আঁকা বাংলার খবরপত্র — গাঁয়ের মাঠ, পাড়ার আড্ডা আর শহরের রাস্তা থেকে*
>
> *A hand-painted Bengali news world — from village fields to city streets.*

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Live-sabarkotha.vercel.app-C2410C?style=for-the-badge&logo=vercel&logoColor=white)](https://sabarkotha.vercel.app/)
[![GitHub Repo stars](https://img.shields.io/github/stars/sayanlofi/sabarkotha?style=for-the-badge&color=F59E0B)](https://github.com/sayanlofi/sabarkotha)
[![Last Commit](https://img.shields.io/github/last-commit/sayanlofi/sabarkotha?style=for-the-badge&color=DC2626)](https://github.com/sayanlofi/sabarkotha)
[![Commits](https://img.shields.io/github/commit-activity/m/sayanlofi/sabarkotha?style=for-the-badge&color=0EA5E9)](https://github.com/sayanlofi/sabarkotha)

<br/>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 📖 About

**Sabar Kotha (সবার কথা)** is a full-stack Bengali news & live-streaming platform built with the soul of a watercolor newspaper. It blends **2.5D parallax storytelling**, real-time YouTube live broadcasts, a digital e-paper archive, and a curated collection of Bengali fiction (including spine-chilling horror stories 🕯️) — all wrapped in a warm terracotta UI that honors Bengali typography and cultural aesthetics.

This isn't just a news site. It's a *digital adda* — where village fields, neighborhood chats, and city streets meet on one screen.

---

## ✨ Features

| | Feature | Description |
|---|---------|-------------|
| 🎭 | **2.5D Parallax Visuals** | Multi-layered depth animations designed for immersive digital storytelling |
| 📡 | **Live Stream Hub** | Embedded YouTube live broadcast with custom overlay and in-app controls |
| 📰 | **Today's Headlines** | Dynamic, categorized news feed — updated daily from ground reporters |
| 📚 | **E-Paper Archive** | Digital newspaper editions with read & download support |
| 🕯️ | **Special Stories** | Bengali fiction & horror series — "বুনো রাজবাড়ি", "অশরীরী আত্মা", and more |
| 🛡️ | **Admin Dashboard** | Secure Supabase auth with token storage for real-time CMS updates |
| 📱 | **Fully Responsive** | Culturally rich Bengali typography, optimized from mobile to desktop |
| 🎨 | **Terracotta UI** | Warm, watercolor-inspired design system rooted in Bengali art |
| ⚡ | **Vercel Deployed** | CI/CD pipeline with instant preview builds on every push |

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| **Frontend** | React · TypeScript · Vite · Tailwind CSS · Lucide Icons |
| **Backend & Auth** | Supabase (PostgreSQL + Row-Level Security + Auth) |
| **Live Streaming** | YouTube Embedded Player with custom controls |
| **Deployment** | Vercel (CI/CD with preview deployments) |
| **Styling** | Tailwind CSS · Custom Bengali typography · Watercolor textures |
| **Language Breakdown** | TypeScript 69% · HTML 16% · JavaScript 11% · CSS 4% |

---

## 🗂️ Project Structure

```
sabarkotha/
├── api/                  # Supabase Edge Functions & API routes
│   └── updates.js        # News updates endpoint
├── public/               # Static assets, fonts & playlist.json
├── src/                  # React source
│   ├── components/       # UI components (Live, News, Paper, Story, etc.)
│   ├── App.tsx           # Root app with parallax layout
│   └── Live.tsx          # Live stream hub component
├── index.html            # Entry HTML with Bengali meta tags
├── vite.config.ts        # Vite build configuration
├── vercel.json           # Vercel deployment config
├── tsconfig.json         # TypeScript config
└── package.json          # Dependencies & scripts
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/sayanlofi/sabarkotha.git
cd sabarkotha

# 2. Navigate to the project folder
cd agon-agent_2-b6d333a8

# 3. Install dependencies
npm install

# 4. Set up environment variables
# Create a .env file in the project root:
# VITE_SUPABASE_URL=your_supabase_url
# VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# 5. Fire it up locally
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and dive into the world of সবার কথা. 📰

<details>
<summary><b>📦 Deploying your own copy on Vercel</b></summary>

<br/>

1. Fork this repo to your GitHub account
2. Create a Firebase project & enable the services you use (Auth / Firestore)
3. Import the repo at [vercel.com/new](https://vercel.com/new)
4. Add your Firebase env vars (`VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`)
5. Hit **Deploy** — your own Bengali news platform is live! 🎉

</details>


---

## 🎨 Design Philosophy

> *কালি আর জলরঙে বাঁধাই করা — Bound in ink and watercolor.*

- **Cultural first:** Every font, color, and texture honors Bengali visual heritage
- **Story over scroll:** Parallax layers pull readers deeper into each narrative
- **Live & local:** Real-time streaming meets ground-level reporting
- **Accessible:** Lightweight, responsive, and readable on every device

---

## 📊 Repo Insights

<div align="center">

![Top Language](https://img.shields.io/github/languages/top/sayanlofi/sabarkotha?style=for-the-badge&color=3178c6)
![Repo Size](https://img.shields.io/github/repo-size/sayanlofi/sabarkotha?style=for-the-badge&color=06b6d4)
![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)

</div>

---

## 📬 Advertise With Us

> ❀ কম খরচে বিজ্ঞাপন দিন — Sabar Kotha TV-তে

Reach a passionate Bengali-speaking audience. Get in touch:

- 📞 **9804002449** / **9474148706**
- 🌐 [sabarkotha.vercel.app](https://sabarkotha.vercel.app/)

---

## 🌐 Let's Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-@sayanlofi-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sayanlofi)
[![X](https://img.shields.io/badge/X-@sayanlofi-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/sayanlofi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fsayanlofi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sayanlofi)
[![Gmail](https://img.shields.io/badge/Email-sayanchatterjee.iitjee%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sayanchatterjee.iitjee@gmail.com)

</div>

---

## 💖 Show Your Support

If this project brought a smile to your face or inspired your own build, drop a ⭐ — it fuels the next story.

> *সবার কথা, সবার আগে, সবার কাছে।*
> Everyone's voice. First for everyone. Close to everyone. 🌺

---

<div align="center">

*Crafted with 💖, Bengali ink, and lo-fi beats — by [Sayan Chatterjee](https://github.com/sayanlofi)*

</div>
