<!-- ============================================================
     NARENDRA SINGH JETHI — GitHub Profile README
     Theme: Data Engineering — "Life of a Data Pipeline"
     Items marked TODO need your real details before you publish.
     ============================================================ -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:238636,100:0d1117&height=120&section=header&text=&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=30&duration=3000&pause=800&color=3FB950&center=true&vCenter=true&width=800&height=60&lines=Narendra+Singh+Jethi;Data+Engineer;I+move+data.+Reliably.+At+scale." alt="Narendra Singh Jethi" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2500&pause=600&color=58A6FF&center=true&vCenter=true&width=800&height=40&lines=Kafka+%E2%86%92+PySpark+%E2%86%92+Hive+%E2%86%92+AWS;Streaming+%7C+Batch+%7C+ETL+%7C+Data+Modeling;Open+to+Data+Engineering+roles" alt="stack" />

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=narendrajethi220&label=PROFILE+VIEWS&color=238636&style=flat-square)
&nbsp;
![Open To Work](https://img.shields.io/badge/OPEN_TO-DATA_ENGINEERING_ROLES-3fb950?style=flat-square&logo=statuspage&logoColor=white)
&nbsp;
![Location](https://img.shields.io/badge/NAVI_MUMBAI,_IN-58a6ff?style=flat-square&logo=googlemaps&logoColor=white)
&nbsp;
![CDAC](https://img.shields.io/badge/PGCP--BDA-CDAC_MUMBAI-a371f7?style=flat-square&logo=academia&logoColor=white)

</div>

---

## 🛰️ Pipeline Overview

I'm a **Data Engineer** (with a backend and cloud foundation) who builds the plumbing that turns raw, messy, fast-moving data into something analysts and ML models can trust.

```mermaid
flowchart LR
    A["📥 INGEST<br/>APIs · Streams · Files"] --> B["⚙️ PROCESS<br/>Kafka · PySpark"]
    B --> C["🗄️ STORE<br/>HDFS · Hive · S3"]
    C --> D["📊 SERVE<br/>SQL · Dashboards · ML"]
    style A fill:#0d1117,stroke:#3fb950,color:#e6edf3
    style B fill:#0d1117,stroke:#58a6ff,color:#e6edf3
    style C fill:#0d1117,stroke:#a371f7,color:#e6edf3
    style D fill:#0d1117,stroke:#f0883e,color:#e6edf3
```

| | |
|---|---|
| 🎓 **Education** | PG Certificate in Big Data Analytics (PGCP-BDA), CDAC Mumbai |
| 💼 **Experience** | 1.5+ years: backend systems, AWS deployments, real-time apps |
| 🔨 **Currently building** | Real-time flight tracking ETL pipeline (Kafka + PySpark) |
| 🎯 **Looking for** | Data Engineer / Big Data Engineer roles |
| 🧩 **Also comfortable with** | Backend, full-stack, and applied AI/ML work |
| 📫 **Reach me** | narendrajethi20@gmail.com <!-- TODO: your old README had two different emails (…20@ and …220@). Keep the correct one. --> |

---

## 🧱 Tech Stack, by Pipeline Layer

#### 📥 Ingestion & Streaming
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-009688?style=flat-square&logo=fastapi&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

#### ⚙️ Processing & Compute
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

#### 🗄️ Storage & Warehousing
![Hadoop](https://img.shields.io/badge/Hadoop%20HDFS-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Hive](https://img.shields.io/badge/Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

#### ☁️ Infra & DevOps
![AWS](https://img.shields.io/badge/AWS%20EC2-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

#### 🌐 Backend (the "also builds services" layer)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

---

## 🚀 Featured Project: Real-Time Flight Tracking ETL

> Streaming pipeline that ingests live flight data, processes it in near real time, and stores it for analytics.

```mermaid
flowchart LR
    S["✈️ Flight Data API"] --> P["Kafka Producer"]
    P --> K[("Kafka Topic")]
    K --> SP["PySpark<br/>Structured Streaming"]
    SP --> H[("HDFS / Hive")]
    H --> Q["SQL Analytics"]
    style S fill:#0d1117,stroke:#3fb950,color:#e6edf3
    style P fill:#0d1117,stroke:#3fb950,color:#e6edf3
    style K fill:#0d1117,stroke:#58a6ff,color:#e6edf3
    style SP fill:#0d1117,stroke:#f0883e,color:#e6edf3
    style H fill:#0d1117,stroke:#a371f7,color:#e6edf3
    style Q fill:#0d1117,stroke:#a371f7,color:#e6edf3
```
<!-- TODO: edit this diagram to match your REAL architecture (source API, sink, orchestration, etc.) -->

**What it demonstrates:** event streaming with Kafka · stream processing with PySpark · schema handling and cleaning · partitioned storage in Hive

🔗 **[View repository →](https://github.com/narendrajethi220/YOUR-REPO-NAME)** <!-- TODO: add repo link -->

---

## 🧾 Experience Log

```
[Jun'25 → Jan'26]  IIT ROORKEE, EEW LAB                     Consultant (Backend & Cloud)
──────────────────────────────────────────────────────────────────────────────────────────
  ✦ Maintained backend systems for a live Earthquake Early Warning application,
    where reliability and low latency are critical
  ✦ Handled AWS deployment, configuration and performance tuning of production services
  ✦ Stack: AWS · Linux · CI/CD · Networking

[Jun'24 → Jun'25]  ISPOCK TECHNOLOGIES, ROORKEE             Associate Software Engineer
──────────────────────────────────────────────────────────────────────────────────────────
  ✦ Built a real-time app streaming live data, alerts and GPS tracking (Socket.IO)
  ✦ Designed REST APIs and backend-to-frontend data flow across the full SDLC
  ✦ Shipped to production on AWS using CodeCommit, Docker and EC2
  ✦ Stack: Node.js · React · MongoDB · Docker · AWS
```
<!-- TODO: add 1-2 measurable results per role if you have them (e.g. "reduced latency by X%", "served N users", "processed N events/day"). Numbers make a big difference to recruiters. -->

---

## 📈 GitHub Telemetry

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=narendrajethi220&show_icons=true&theme=github_dark&border_color=30363d&title_color=3fb950&icon_color=3fb950&text_color=e6edf3&bg_color=0d1117&include_all_commits=true&count_private=true" height="170"/>
&nbsp;
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=narendrajethi220&layout=compact&theme=github_dark&border_color=30363d&title_color=3fb950&text_color=e6edf3&bg_color=0d1117&langs_count=6" height="170"/>

<br/><br/>

<img src="https://streak-stats.demolab.com?user=narendrajethi220&theme=github-dark-blue&border=30363d&ring=3fb950&fire=ff6b35&currStreakLabel=3fb950&sideLabels=58a6ff&dates=8b949e" />

</div>

---

## 🏅 Certifications

| Certification | Issuer | Link |
|---|---|---|
| Azure Fundamentals | Microsoft | [Credly badge](https://www.credly.com/badges/4b9bb54e-0919-43cd-b2d8-9603504ee5d0/public_url) |
| SQL Basics | HackerRank | [Certificate](https://www.hackerrank.com/certificates/e1c23a3aa6e7) |
| Python Foundation (CPF) | Career Credentials | — |

---

## 🔌 Connect

<div align="left">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/narendra-singh-jethi-4b701b195)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/mrJethi/)
[![HackerRank](https://img.shields.io/badge/HackerRank-2EC866?style=flat-square&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/narendrajethi220)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:narendrajethi220@gmail.com)

</div>

<sub>Off the clock: sport climbing (IMF Level 1 certified) 🧗 · running · badminton · swimming</sub>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=12&duration=4000&pause=500&color=238636&center=true&vCenter=true&width=600&lines=%5BINGEST%5D+%E2%9C%93+%5BPROCESS%5D+%E2%9C%93+%5BSTORE%5D+%E2%9C%93+%5BSERVE%5D+%E2%9C%93+%5BREPEAT%5D+%E2%9C%93" alt="footer" />

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:238636,100:0d1117&height=80&section=footer" />

</div>
