<h1 align="center">Hi, I'm Onkar 👋</h1>
<h3 align="center">Data Analyst & Full Stack Developer | B.Tech CS Graduate, 2025</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:YOUR-EMAIL@example.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

### 🧭 About Me

I'm a Computer Science graduate based in New Delhi, working across two tracks — **Data Analysis** and **Full Stack Development**. I enjoy building end-to-end systems, from ETL pipelines and dashboards to production-style web apps, and I like getting to the bottom of hard bugs rather than working around them.

- 🎓 B.Tech Computer Science, G.B. Pant DSEU, Delhi (2025)
- 💼 Frontend Intern @ Bondub — React.js, Zustand, Agile
- 📊 Data Analyst Intern @ Lambda AI LLP — ETL pipelines, BigQuery, Looker Studio
- 🌱 Currently open to Data Analyst / Full Stack Developer roles

---

### 🛠️ Tech Stack

**Languages & Core**
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)

**Backend**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)

**Data & Databases**
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat-square&logo=looker&logoColor=white)

---

### 🌍 Open Source Contribution

**[Mise](https://github.com/Rakosn1cek/Mise)** — a lightweight PyQt6 desktop browser

While setting up Mise on Windows, I ran into a silent crash on startup with no error output at all. I traced it through several layers — removing a stderr-suppression block in the app to surface the real error, reading Windows Event Viewer logs to identify a native `0xC0000005` access violation inside Qt's own `qwindows.dll`, and then systematically ruling out the app's rendering pipeline, GPU flags, DPI scaling, and third-party overlay software one by one — before isolating the actual cause: a regression in the very latest Qt6 (6.11.1) build on Windows.

- 🐛 **Filed:** [Issue #1 — Silent crash on Windows, root-caused to a Qt6 6.11.1 regression](https://github.com/Rakosn1cek/Mise/issues/1)
- ✅ **Fixed:** [PR #2 — Pinned dependencies to a known-stable Qt6 version](https://github.com/Rakosn1cek/Mise/pull/2) — **merged**
- 🔧 Also flagged and helped resolve a separate cross-platform bug where a terminal/clipboard feature relied on Linux-only tools (`wl-copy`, `kitty`), later fixed by the maintainer to be cross-platform compatible.

> *"Thank you for your contribution. Your pull request has been accepted."* — repo maintainer

---

### 📌 Featured Projects

- **Web Monitor** — URL change tracker built with Next.js 14, FastAPI, PostgreSQL, Gemini 1.5 Pro, JWT auth, and APScheduler, containerized with Docker.
- **Coupon Gap Filler** — A Chrome extension that helps sort Zomato/Swiggy menu items by price for smarter ordering.
- Additional data-focused builds spanning SQL analytics, ETL pipelines, and dashboarding (Cricsheet/IPL analytics, e-commerce churn analysis, public health workforce dashboards).

---

### 📫 Reach Me

- 📍 New Delhi, India
- 💼 Open to Data Analyst & Full Stack Developer roles
- 📧 YOUR-EMAIL@example.com
