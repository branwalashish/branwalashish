<!-- ===================== HEADER ===================== -->
<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0e7490,100:22d3ee&height=260&section=header&text=Ashish%20Kumar&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineer%20%7C%20Test%20Automation%20%7C%20AI%20Product%20Quality&descSize=20&descAlignY=58&descColor=cffafe&animation=fadeIn)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Segoe+UI&weight=600&size=22&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=760&lines=Testing+LLM+agents+for+an+AI+SDLC+product;Building+Playwright+%2B+TypeScript+automation;Killing+flaky+tests+one+XHR+at+a+time;Java+%2B+Spring+Boot+backend+roots;Ex-Oracle+FLEXCUBE+core+banking+engineer)](https://git.io/typing-svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_me-0e7490?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0f172a)](https://www.linkedin.com/in/branwalashish)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-0e7490?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0f172a)](mailto:branwalashish@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-DataStructureAndAshish-0e7490?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0f172a)](https://www.youtube.com/@DataStructureAndAshish)
[![HackerRank](https://img.shields.io/badge/HackerRank-branwalashish-0e7490?style=for-the-badge&logo=hackerrank&logoColor=white&labelColor=0f172a)](https://www.hackerrank.com/profile/branwalashish)
[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-branwalashish-0e7490?style=for-the-badge&logo=geeksforgeeks&logoColor=white&labelColor=0f172a)](https://www.geeksforgeeks.org/user/branwalashish)

</div>

---

## ✨ About Me

> **Software Engineer** who started on the **Java / Spring Boot / SQL** backend side and now focuses on **test automation and quality engineering for AI-driven products**. I care about systems that are reliable, fast and easy to maintain.

### 🔭 Currently Working On

- 🤖 Testing **PostQode**, a multi-agent AI SDLC product: LLM behavior, context condensation, token/cost usage and agents
- 🧪 Building **E2E UI and API automation** with **Playwright + TypeScript**
- 🎯 Reducing **flaky tests** and making suites stable in slow, XHR-heavy environments

### 🌱 Currently Learning

- Deeper **LLM agent evaluation** and multi-provider behavior (Anthropic, OpenAI, Gemini)
- Scalable **test architecture** and CI/CD for automation suites
- **Data Structures & Algorithms**: practicing consistently

### 👯 Open To

- Test automation and QA engineering for AI products
- Backend (Java / Spring Boot) and reliability problems
- Knowledge sharing: DSA, Java and testing content

**💬 Ask me about:** `Playwright` · `TypeScript` · `Flaky Test Reduction` · `LLM Agent Testing` · `Java` · `Spring Boot` · `SQL` · `DSA`

---

## 🧠 What I Do

| Focus Area | What it covers |
| --- | --- |
| **🤖 AI Product Testing** | LLM agent behavior, context handling and condensation, tokenization, cost/latency across multiple LLM providers |
| **🧪 Test Automation** | Playwright + TypeScript, Page Object Model, fixtures, custom wait strategies, E2E design |
| **🔌 API Testing** | REST API validation with Playwright and Postman |
| **⚙️ Backend Development** | Java, Spring Boot, JPA/Hibernate, REST APIs, layered architecture |
| **🏦 Core Banking** | Oracle FLEXCUBE: real-time transaction flows, PL/SQL, production debugging |
| **🗄️ Databases** | Oracle SQL, MySQL, MongoDB, query optimization |

---

## 🧩 How I Tame Flaky Tests

Slow, XHR-heavy apps break `waitForLoadState`. On the DuckCreek insurance platform I replaced it with a custom wait that holds the test until pending XHR requests clear:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0f172a','primaryTextColor':'#ffffff','primaryBorderColor':'#22d3ee','lineColor':'#22d3ee','secondaryColor':'#0e7490','tertiaryColor':'#0b1220','fontFamily':'Segoe UI'}}}%%
flowchart LR
    A[🖱️ Test Action] --> B{⏳ Pending XHR requests?}
    B -- Yes --> C[🔄 Keep waiting]
    C --> B
    B -- No --> D[🔎 Interact / Assert]
    D --> E[✅ Stable Result]
```

---

## 💼 Experience

<table>
<tr>
<td width="50%" valign="top">

### 🔹 Software Engineer
**ElevenXN Technologies** · Bangalore
*May 2026 – Present*

- Test **PostQode**, a multi-agent AI SDLC product: agent behavior, context handling, tokenization, cost/latency across LLM providers
- Built the **E2E UI automation flow from scratch** for a DuckCreek-based insurance framework
- Created a **Playwright + TypeScript** suite engineered to minimize flakiness

</td>
<td width="50%" valign="top">

### 🔹 Java Developer Intern
**Finexta Infotech** · Bangalore
*Nov 2024 – Apr 2025*

- Worked on **Oracle FLEXCUBE** core banking: optimized PL/SQL queries, packages and stored procedures (**~15% faster** transaction retrieval)
- Built **RESTful APIs** and backend integrations
- Resolved database issues, cutting downtime by **25%**

</td>
</tr>
</table>

---

## 🚀 Featured Projects

### 🔹 Insurance UI Automation Framework (DuckCreek)
**End-to-end UI automation for an insurance-domain platform, built at ElevenXN.**

- **Problem:** A slow, XHR-heavy environment caused flaky failures from premature actions
- **Approach:** Page Object Model structure, Playwright fixtures for shared setup/teardown, and a custom XHR-aware wait strategy
- **Stack:** `Playwright` `TypeScript` `POM` `Fixtures`

### 🔹 [Student Management System](https://github.com/branwalashish/student-management-system)
**Full-stack app for managing student records and academic history.**

- **Problem:** Centralize student data with clean admin workflows
- **Approach:** Full CRUD with layered architecture (Controller → Service → Repository) and JPA/Hibernate over MySQL
- **Stack:** `Spring Boot` `JPA` `MySQL` `Thymeleaf`

### 🔹 [Employee Management System](https://github.com/branwalashish/EmployeeManagementSystem)
**CRUD-based system for managing employee data.**

- **Stack:** `Java` `Spring Boot` `SQL`

### 🔹 [DSA Practice](https://github.com/branwalashish/DSA)
**Ongoing Data Structures & Algorithms practice repo.**

- **Stack:** `Java` `DSA`

---

## 💻 Tech Stack

### 🧬 Languages

![TypeScript](https://img.shields.io/badge/-TypeScript-0e7490?style=for-the-badge&logo=typescript&logoColor=white&labelColor=0f172a)
![JavaScript](https://img.shields.io/badge/-JavaScript-0e7490?style=for-the-badge&logo=javascript&logoColor=white&labelColor=0f172a)
![Java](https://img.shields.io/badge/-Java-0e7490?style=for-the-badge&logo=openjdk&logoColor=white&labelColor=0f172a)
![SQL](https://img.shields.io/badge/-SQL-0e7490?style=for-the-badge&logo=mysql&logoColor=white&labelColor=0f172a)
![C](https://img.shields.io/badge/-C-0e7490?style=for-the-badge&logo=c&logoColor=white&labelColor=0f172a)

### 🧪 Test Automation & AI Testing

![Playwright](https://img.shields.io/badge/-Playwright-0e7490?style=for-the-badge&logo=playwright&logoColor=white&labelColor=0f172a)
![Postman](https://img.shields.io/badge/-Postman-0e7490?style=for-the-badge&logo=postman&logoColor=white&labelColor=0f172a)
![Anthropic](https://img.shields.io/badge/-Anthropic-0e7490?style=for-the-badge&logo=anthropic&logoColor=white&labelColor=0f172a)
![OpenAI](https://img.shields.io/badge/-OpenAI-0e7490?style=for-the-badge&logo=openai&logoColor=white&labelColor=0f172a)
![Gemini](https://img.shields.io/badge/-Gemini-0e7490?style=for-the-badge&logo=googlegemini&logoColor=white&labelColor=0f172a)

### ⚙️ Backend & Web

![Spring Boot](https://img.shields.io/badge/-Spring_Boot-0e7490?style=for-the-badge&logo=springboot&logoColor=white&labelColor=0f172a)
![Hibernate](https://img.shields.io/badge/-Hibernate-0e7490?style=for-the-badge&logo=hibernate&logoColor=white&labelColor=0f172a)
![React](https://img.shields.io/badge/-React-0e7490?style=for-the-badge&logo=react&logoColor=white&labelColor=0f172a)
![Node.js](https://img.shields.io/badge/-Node.js-0e7490?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=0f172a)
![Express](https://img.shields.io/badge/-Express-0e7490?style=for-the-badge&logo=express&logoColor=white&labelColor=0f172a)

### 🗄️ Databases

![Oracle](https://img.shields.io/badge/-Oracle_SQL-0e7490?style=for-the-badge&logo=oracle&logoColor=white&labelColor=0f172a)
![MySQL](https://img.shields.io/badge/-MySQL-0e7490?style=for-the-badge&logo=mysql&logoColor=white&labelColor=0f172a)
![MongoDB](https://img.shields.io/badge/-MongoDB-0e7490?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=0f172a)

### 🛠️ Tools

![Git](https://img.shields.io/badge/-Git-0e7490?style=for-the-badge&logo=git&logoColor=white&labelColor=0f172a)
![GitHub](https://img.shields.io/badge/-GitHub-0e7490?style=for-the-badge&logo=github&logoColor=white&labelColor=0f172a)
![IntelliJ IDEA](https://img.shields.io/badge/-IntelliJ_IDEA-0e7490?style=for-the-badge&logo=intellijidea&logoColor=white&labelColor=0f172a)
![VS Code](https://img.shields.io/badge/-VS_Code-0e7490?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=0f172a)
![Linux](https://img.shields.io/badge/-Linux-0e7490?style=for-the-badge&logo=linux&logoColor=white&labelColor=0f172a)

---

## 🎯 Learning Roadmap

| Status | Topic | Goal |
| --- | --- | --- |
| 🟢 In progress | **LLM Agent Testing** | Better ways to evaluate agent behavior, context and cost |
| 🟢 In progress | **Scalable Test Architecture** | Fast, stable, maintainable Playwright suites |
| 🟢 In progress | **Data Structures & Algorithms** | Consistent problem-solving practice |
| 🔜 Next | **CI/CD for Automation** | Reliable pipelines running tests on every change |

---

## 📊 GitHub Stats

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=branwalashish&show_icons=true&include_all_commits=true&count_private=true&bg_color=0f172a&title_color=22d3ee&text_color=cffafe&icon_color=22d3ee&border_color=0e7490&border_radius=16)](https://github.com/branwalashish)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=branwalashish&layout=compact&bg_color=0f172a&title_color=22d3ee&text_color=cffafe&border_color=0e7490&border_radius=16)](https://github.com/branwalashish)

[![GitHub Streak](https://streak-stats.demolab.com/?user=branwalashish&background=0f172a&border=0e7490&ring=22d3ee&fire=22d3ee&currStreakNum=cffafe&currStreakLabel=22d3ee&sideNums=cffafe&sideLabels=67e8f9&dates=67e8f9&stroke=0e7490&border_radius=16)](https://git.io/streak-stats)

[![Contribution Graph](https://github-readme-activity-graph.vercel.app/graph?username=branwalashish&bg_color=0f172a&color=22d3ee&line=0e7490&point=ffffff&area=true&area_color=0e7490&hide_border=true&title_color=22d3ee)](https://github.com/branwalashish)

</div>

---

## 📺 Knowledge Sharing

I share DSA, Java and technical implementations on my YouTube channel:

👉 [**DataStructureAndAshish**](https://www.youtube.com/@DataStructureAndAshish)

---

## 🤝 Let's Connect

I'm always happy to talk about test automation, AI product quality, Java backends and DSA.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0e7490?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0f172a)](https://www.linkedin.com/in/branwalashish)
[![Email](https://img.shields.io/badge/Email-Say_Hello-0e7490?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0f172a)](mailto:branwalashish@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=branwalashish&label=PROFILE+VIEWS&color=0e7490&style=for-the-badge)

> *Building reliable, scalable systems, from backend services to stable test automation, and growing through continuous learning.*

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:0e7490,100:0f172a&height=140&section=footer)

</div>
