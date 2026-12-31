<div align="center">

<img src="assets/header.svg" width="100%" alt="Aayush Raj: computer science student and developer focused on systems, backend and open source">

<br>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&pause=900&color=F97316&center=true&vCenter=true&width=760&lines=Computer+science+student;Native+tools+in+C%2B%2B+%C2%B7+Backend+services+in+Java;Merged+PRs+in+Deno%2C+moon+and+LanceDB;SIH+Finalist+%C2%B7+2%C3%97+Hackathon+Winner" alt="Typing animation: computer science student, native tools in C++, backend services in Java, merged PRs in Deno, moon and LanceDB">

<br>

<a href="https://aayushraj.dev"><img src="https://img.shields.io/badge/Portfolio-f97316?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
<a href="https://github.com/Aayush-Raj-01"><img src="https://img.shields.io/badge/GitHub-f97316?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/aayush-raj-a70a63272/"><img src="https://img.shields.io/badge/LinkedIn-f97316?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:aush110804@gmail.com"><img src="https://img.shields.io/badge/Email-f97316?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://leetcode.com/u/RashmalaiOG/"><img src="https://img.shields.io/badge/LeetCode-f97316?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"></a>

<br>

<img src="https://img.shields.io/badge/SIH-Finalist-f97316?style=for-the-badge" alt="Smart India Hackathon Finalist">
<img src="https://img.shields.io/badge/2%C3%97-Hackathon%20Winner-f97316?style=for-the-badge" alt="2x Hackathon Winner">
<img src="https://img.shields.io/badge/Cybersecurity-Quiz%20Winner-f97316?style=for-the-badge" alt="Cybersecurity Quiz Winner">

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

## whoami

<img align="right" src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Desktop%20Computer.png" width="120" alt="Animated laptop">

I build native tools in **C++** and backend services in **Java** — and I fix bugs in codebases other people ship.

Five pull requests merged upstream in [Deno](https://github.com/denoland/deno/pull/37440), [moon](https://github.com/titon/moon/pull/2889) and [LanceDB](https://github.com/lancedb/lancedb/pull/7291).

- **Native C++ tooling** — chunked file partitioning with SHA-256 verification, and a Windows process-tree monitor backed by SQLite.
- **Backend services** — Spring Boot + PostgreSQL real-time chat with STOMP over WebSocket and JWT; FastAPI analysis pipelines over image, video, audio and PDF input.
- **Upstream fixes** — five merged pull requests across Deno, moon and LanceDB.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

## Merged upstream

| Project | Pull requests |
|:--|:--|
| **Deno** | [Allow `--env-file` / `--env` before the subcommand](https://github.com/denoland/deno/pull/37440) |
| **moon** | [Expand env var globs in file groups](https://github.com/titon/moon/pull/2889) · [Treat empty variables as set in `${VAR-x}` and `${VAR+x}`](https://github.com/titon/moon/pull/2888) |
| **LanceDB** | [List available vector columns on dimension mismatch](https://github.com/lancedb/lancedb/pull/7291) · [Document POSIX filesystem requirements](https://github.com/lancedb/lancedb/pull/7282) |

Also: [233 LeetCode solutions](https://github.com/Aayush-Raj-01/LeepCode-Problems) (count as of December 2026).

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gear.png" width="28" alt="Gear"> Native C++

#### [GitDrive](https://github.com/Aayush-Raj-01/Gisto) · file partitioning
Splits large binary files into verifiable chunks. `C++17` `std::filesystem` `OpenSSL`

- 20 MB chunks, streamed through a 1 MB buffer
- SHA-256 digest per chunk, recorded with its size in a metadata manifest
- Hierarchical part directories for large archives
- **Status:** splitter implemented; reconstruction decoder in progress

#### [TraceTime](https://github.com/Aayush-Raj-01/Desktop-digital-wellbeing) · Windows screen-time tracker
A native process monitor with a desktop dashboard. `C++17` `Win32` `SQLite` `Electron` `React` `TypeScript`

- Groups multi-process apps into one session by walking the process tree, guarding against PID reuse
- Writes transactionally to SQLite in WAL mode
- Merges overlapping intervals so parallel apps are not double-counted

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="28" alt="Rocket"> Backend and AI

#### [Annoyie](https://github.com/Aayush-Raj-01/Annoyie) · student communication platform
Real-time chat and marketplace for students. `Spring Boot` `Next.js` `PostgreSQL`

- STOMP over WebSocket with JWT checked on connect
- Year-group rooms enforced server-side at subscription
- Email OTP sign-in flow, marketplace messaging, admin rate limiting

#### [GenAI Social Studio](https://github.com/Aayush-Raj-01/Project-Gen-Ai-Socail) · media to social content
Team project; I wrote most of the backend analysis pipeline. `FastAPI` `Next.js` `PyTorch`

- Handles image, video, audio and PDF input
- Uses Florence-2, EasyOCR, Whisper and YOLOv8, with a local LLM and Gemini
- Unloads models after use to free GPU memory

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Toolbox.png" width="28" alt="Toolbox"> Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,java,typescript,javascript,python,rust,spring,fastapi,nodejs,react,nextjs,tailwind,electron,postgres,sqlite,linux,docker,git,pytorch,sklearn&perline=10" alt="Skill icons">

</div>

**Languages**<br>
![C++](https://img.shields.io/badge/C%2B%2B-1c1c1c?style=flat-square&logo=cplusplus&logoColor=f97316) ![Java](https://img.shields.io/badge/Java-1c1c1c?style=flat-square&logo=openjdk&logoColor=f97316) ![TypeScript](https://img.shields.io/badge/TypeScript-1c1c1c?style=flat-square&logo=typescript&logoColor=f97316) ![JavaScript](https://img.shields.io/badge/JavaScript-1c1c1c?style=flat-square&logo=javascript&logoColor=f97316) ![Python](https://img.shields.io/badge/Python-1c1c1c?style=flat-square&logo=python&logoColor=f97316) ![Rust](https://img.shields.io/badge/Rust-1c1c1c?style=flat-square&logo=rust&logoColor=f97316)

**Backend & data**<br>
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1c1c1c?style=flat-square&logo=springboot&logoColor=f97316) ![FastAPI](https://img.shields.io/badge/FastAPI-1c1c1c?style=flat-square&logo=fastapi&logoColor=f97316) ![Node.js](https://img.shields.io/badge/Node.js-1c1c1c?style=flat-square&logo=nodedotjs&logoColor=f97316) ![WebSocket (STOMP)](https://img.shields.io/badge/WebSocket%20%28STOMP%29-1c1c1c?style=flat-square) ![JWT](https://img.shields.io/badge/JWT-1c1c1c?style=flat-square&logo=jsonwebtokens&logoColor=f97316) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1c1c1c?style=flat-square&logo=postgresql&logoColor=f97316) ![SQLite](https://img.shields.io/badge/SQLite-1c1c1c?style=flat-square&logo=sqlite&logoColor=f97316)

**Frontend & desktop**<br>
![React](https://img.shields.io/badge/React-1c1c1c?style=flat-square&logo=react&logoColor=f97316) ![Next.js](https://img.shields.io/badge/Next.js-1c1c1c?style=flat-square&logo=nextdotjs&logoColor=f97316) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-1c1c1c?style=flat-square&logo=tailwindcss&logoColor=f97316) ![Electron](https://img.shields.io/badge/Electron-1c1c1c?style=flat-square&logo=electron&logoColor=f97316)

**Systems & tools**<br>
![Win32 API](https://img.shields.io/badge/Win32%20API-1c1c1c?style=flat-square) ![OpenSSL](https://img.shields.io/badge/OpenSSL-1c1c1c?style=flat-square&logo=openssl&logoColor=f97316) ![Linux](https://img.shields.io/badge/Linux-1c1c1c?style=flat-square&logo=linux&logoColor=f97316) ![Docker](https://img.shields.io/badge/Docker-1c1c1c?style=flat-square&logo=docker&logoColor=f97316) ![Git](https://img.shields.io/badge/Git-1c1c1c?style=flat-square&logo=git&logoColor=f97316)

**Environments**<br>
![VS Code](https://img.shields.io/badge/VS%20Code-1c1c1c?style=flat-square) ![Android Studio](https://img.shields.io/badge/Android%20Studio-1c1c1c?style=flat-square&logo=androidstudio&logoColor=f97316)

**AI/ML**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-1c1c1c?style=flat-square&logo=pytorch&logoColor=f97316) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1c1c1c?style=flat-square&logo=scikitlearn&logoColor=f97316) ![Whisper](https://img.shields.io/badge/Whisper-1c1c1c?style=flat-square) ![YOLOv8](https://img.shields.io/badge/YOLOv8-1c1c1c?style=flat-square) ![Florence-2](https://img.shields.io/badge/Florence--2-1c1c1c?style=flat-square)

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Bar%20Chart.png" width="28" alt="Chart"> GitHub activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Aayush-Raj-01&theme=github_dark" width="100%" alt="GitHub profile summary for Aayush-Raj-01">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Aayush-Raj-01&theme=github_dark" width="49%" alt="Repositories per language">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Aayush-Raj-01&theme=github_dark" width="49%" alt="Most-commit language">

<a href="https://github.com/Aayush-Raj-01"><img src="https://github-readme-activity-graph.vercel.app/graph?username=Aayush-Raj-01&bg_color=0d0d0d&color=ffffff&line=f97316&point=ffffff&area=true&area_color=f97316&hide_border=true&custom_title=Contribution%20activity" width="100%" alt="Recent contribution activity graph for Aayush-Raj-01; the profile page has the full calendar"></a>

<img src="https://streak-stats.demolab.com?user=Aayush-Raj-01&background=0D0D0D&border=2A2A2A&stroke=2A2A2A&ring=F97316&fire=F97316&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=F97316&sideLabels=D4D4D4&dates=8A8A8A" width="400" alt="Total contributions and streaks for Aayush-Raj-01">
<img src="assets/languages.svg" width="400" alt="Languages by authored lines: TypeScript 74%, Java 15%, C++ 6%, Python 6%">

</div>

<sub>Language chart: snapshot of my own lines in five project repositories, 29 December 2026. CSS, vendored and generated code excluded.</sub>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="28" alt="Bulb"> LeetCode

<div align="center">

<img src="https://leetcard.jacoblin.cool/RashmalaiOG?theme=dark&font=Karma&ext=heatmap" width="70%" alt="LeetCode stats for RashmalaiOG">

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" alt="">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Wrench.png" width="26" alt="Wrench"> Now

- **Building:** GitDrive reconstruction, TraceTime
- **Exploring:** advanced C++, data structures and algorithms, backend engineering, Java and Spring Boot, open-source development, systems engineering

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=f97316&height=120&section=footer" width="100%" alt="">

</div>
