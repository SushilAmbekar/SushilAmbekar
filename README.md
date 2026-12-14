<h1 align="center">Hi, I'm Sushil Ambekar 👋</h1>

<h3 align="center">Java Full Stack Developer · Java Backend Engineer<br/>Java · Spring Boot · Microservices · Hibernate · MySQL · Docker · Kubernetes · Angular</h3>

<p align="center">
  3+ years building and supporting secure, scalable web applications, from API design to deployment and production support. I also ship my own products to real users.<br/>
  📍 Pune, India · Open to Java backend / full stack roles
</p>

<p align="center">
  <a href="https://sushilambekar.github.io/Sushil_Ambekar.github.io/"><img src="https://img.shields.io/badge/Portfolio-ff4c29?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sushilambekarsa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sushilambekar09@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.hackerrank.com/profile/sushilambekar221"><img src="https://img.shields.io/badge/HackerRank-2EC866?style=for-the-badge&logo=hackerrank&logoColor=white" alt="HackerRank" /></a>
</p>

---

## 🧑‍💻 About me

- 💼 **Java Backend Developer** at **Innover Infotech** (Oct 2023 – Present), after an internship there (Apr 2023 – Sep 2023)
- ⚡ Cut API response time by **30%** through SQL query tuning and caching
- 🔧 Build and run Spring Boot microservices with Docker, Jenkins CI/CD and production support
- 🏆 Code merged into **[Apache Wicket](https://github.com/apache/wicket/pull/1988)**, the Apache Software Foundation's Java web framework; also contributing to **jdbi** and a **Jenkins** plugin
- 🚀 Shipped 3 live products: **[PDFConvertz](https://pdfconvertz.com)** (private, in-browser PDF tools in 19 languages), **[RecruitScrape](https://www.recruitscrape.com)** (recruiter SaaS) and **[Hindu Prayer Lock](https://play.google.com/store/apps/details?id=com.hinduprayer.lock)** (5K+ downloads on Google Play)
- 🧠 200+ LeetCode problems solved
- 🌱 Moved into software from a B.Sc. in Agriculture; learning fast is my favourite skill

---

## 📄 Live product: PDFConvertz

<p>
  <a href="https://pdfconvertz.com"><img src="https://img.shields.io/website?url=https%3A%2F%2Fpdfconvertz.com&label=pdfconvertz.com&up_message=live&style=flat-square" alt="Website status" /></a>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Cloudflare%20Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers and D1" />
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly" />
</p>

**[PDFConvertz](https://pdfconvertz.com)** is a PDF tools site I built and run: **59 tools** to merge, split, compress, convert, sign, OCR and edit PDFs, and everything runs **in the browser**, so files never leave the user's device.

- **Private by design:** pdf-lib, pdf.js, tesseract.js OCR and WebAssembly (HEIC) do the work on the device; nothing is uploaded
- **19 languages, 1,805 static pages** with hreflang and structured data, including right-to-left Arabic and Urdu
- **Cloudflare Worker + D1** back end: passwordless email-code sign-in, usage limits, subscriptions through Dodo Payments with verified webhooks
- **Made for India:** GST invoices, Aadhaar masking, UPSC / IBPS / NEET exam photo sizes, Hindi OCR
- **383 automated tests** (Vitest; API tests on a real D1 database in Miniflare)

<a href="https://pdfconvertz.com"><img src="assets/pdfconvertz-home.png" alt="PDFConvertz home page" width="720" /></a>

👉 [pdfconvertz.com](https://pdfconvertz.com) · [About the project](https://github.com/SushilAmbekar/pdfconvertz)

---

## 🔎 Live product: RecruitScrape

<p>
  <a href="https://www.recruitscrape.com"><img src="https://img.shields.io/website?url=https%3A%2F%2Fwww.recruitscrape.com&label=recruitscrape.com&up_message=live&style=flat-square" alt="Website status" /></a>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL%20%2F%20Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="PostgreSQL / Supabase" />
  <img src="https://img.shields.io/badge/Chrome%20Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Extension" />
</p>

**[RecruitScrape](https://www.recruitscrape.com)** is a recruiter SaaS I built and run: evidence-backed candidate screening for recruitment agencies.

- **Chrome extension** (Manifest V3) checks the profile a recruiter already has open against a job, requirement by requirement, and quotes the line that proves each one
- **REST API** with bearer-token auth; every query runs as the signed-in user with **PostgreSQL row-level security**
- **Credits** change only through a transactional database function, so concurrent requests can't overspend
- Branded, client-ready **PDF submissions**, job management, team workspaces and subscriptions

<a href="https://www.recruitscrape.com"><img src="assets/recruitscrape-1.jpg" alt="RecruitScrape Chrome extension screening a candidate profile" width="720" /></a>

<table>
  <tr>
    <td><img src="assets/recruitscrape-2.jpg" alt="Every requirement checked with the quote that proves it" width="356" /></td>
    <td><img src="assets/recruitscrape-4.jpg" alt="Branded candidate submission and client portal" width="356" /></td>
  </tr>
</table>

👉 [recruitscrape.com](https://www.recruitscrape.com) · [About the project](https://github.com/SushilAmbekar/recruitscrape-saas)

---

## 🙏 Live product: Hindu Prayer Lock

<p>
  <a href="https://play.google.com/store/apps/details?id=com.hinduprayer.lock"><img src="https://img.shields.io/badge/Google%20Play-5K%2B%20downloads-414141?style=flat-square&logo=googleplay&logoColor=white" alt="5K+ downloads on Google Play" /></a>
  <img src="https://img.shields.io/badge/rating-4.5%E2%98%85-f59e0b?style=flat-square" alt="Rated 4.5 stars" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
</p>

**[Hindu Prayer Lock](https://play.google.com/store/apps/details?id=com.hinduprayer.lock)** is an Android app on Google Play (**5K+ downloads, 4.5★**). It turns every phone unlock into a moment of prayer: a mantra, shloka, aarti or blessing before the home screen.

- Mantra lock screen, Bhagavad Gita shlokas, daily sankalp and a 108 japa challenge with streaks and progress stats
- Offline aartis and chalisas in **8+ Indian languages** (Room database)
- **Firebase** backend with Firestore security rules and Cloud Functions; **Play Billing** subscriptions
- Owned the full lifecycle: build, Play Store releases, subscriptions and production fixes

<a href="https://play.google.com/store/apps/details?id=com.hinduprayer.lock"><img src="assets/hindu-prayer-lock-screens.jpg" alt="Hindu Prayer Lock app screens: prayer lock screen, daily sankalp, home and mantra library" width="720" /></a>

👉 [Get it on Google Play](https://play.google.com/store/apps/details?id=com.hinduprayer.lock) · [About the project](https://github.com/SushilAmbekar/hindu-prayer-lock)

---

## ⭐ Featured backend project: MediSync

<p>
  <a href="https://github.com/SushilAmbekar/medisync-healthcare-app/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/SushilAmbekar/medisync-healthcare-app/ci.yml?branch=master&label=CI&style=flat-square" alt="CI status" /></a>
  <a href="https://sushilambekar.github.io/medisync-healthcare-app/"><img src="https://img.shields.io/badge/live%20demo-online-2ea44f?style=flat-square" alt="Live demo" /></a>
</p>

**[MediSync](https://github.com/SushilAmbekar/medisync-healthcare-app)** is a healthcare appointment system built the way production services are built:

- **3 Spring Boot microservices** (patient, doctor, appointment) with Spring Data JPA / Hibernate and MySQL, plus an **Angular** frontend
- **Tested:** JUnit 5 and Mockito tests for controllers, services and repositories, run on an in-memory H2 database
- **Containerised:** Dockerfiles and Docker Compose for the full stack
- **Kubernetes:** Kustomize manifests with Actuator readiness and liveness probes and resource limits
- **CI/CD:** GitHub Actions builds and tests every service, starts the stack with Docker Compose, deploys it to a Kubernetes (kind) cluster and runs the **Jenkins** pipeline on every push
- **Live demo:** the Angular app is deployed to GitHub Pages and runs with sample data

👉 [Code](https://github.com/SushilAmbekar/medisync-healthcare-app) · [Live demo](https://sushilambekar.github.io/medisync-healthcare-app/)

---

## 💰 Full-stack project: Expense Tracker

<p>
  <a href="https://github.com/SushilAmbekar/expense-tracker-fullstack/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/SushilAmbekar/expense-tracker-fullstack/ci.yml?branch=main&label=CI&style=flat-square" alt="CI status" /></a>
  <a href="https://sushilambekar.github.io/expense-tracker-fullstack/"><img src="https://img.shields.io/badge/live%20demo-online-2ea44f?style=flat-square" alt="Live demo" /></a>
</p>

**[Expense Tracker](https://github.com/SushilAmbekar/expense-tracker-fullstack)**: track expenses, set monthly budgets per category and see spending trends.

- **Spring Boot 3.5 REST API** secured with **Spring Security and JWT**; every query is scoped to the signed-in user
- **JPA / Hibernate on MySQL** with **Flyway** migrations, JPA Specifications for filters and aggregate queries for the dashboard
- **Angular 20** dashboard with Chart.js: spending by category, 6-month trend, budget progress, CSV export
- **36 backend tests** (MockMvc integration tests + Mockito), **Docker Compose** for MySQL + API + nginx, and a CI smoke test of the whole stack

<a href="https://sushilambekar.github.io/expense-tracker-fullstack/"><img src="https://raw.githubusercontent.com/SushilAmbekar/expense-tracker-fullstack/main/docs/screenshots/dashboard.png" alt="Expense Tracker dashboard" width="720" /></a>

👉 [Code](https://github.com/SushilAmbekar/expense-tracker-fullstack) · [Live demo](https://sushilambekar.github.io/expense-tracker-fullstack/)

---

## 🌍 Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| **[Apache Wicket](https://github.com/apache/wicket)**: Java web framework (Apache Software Foundation) | [Separate the component id from the sequence in development mode markup ids](https://github.com/apache/wicket/pull/1988), fixing duplicate markup ids reported in [#1951](https://github.com/apache/wicket/issues/1951) | <img src="https://img.shields.io/github/pulls/detail/state/apache/wicket/1988?label=%231988&style=flat-square" alt="Wicket #1988 status" /> |
| **[jdbi](https://github.com/jdbi/jdbi)**: Java SQL library | [Rename `TestingInitializers` so PMD checks test classes again](https://github.com/jdbi/jdbi/pull/3066) | <img src="https://img.shields.io/github/pulls/detail/state/jdbi/jdbi/3066?label=%233066&style=flat-square" alt="jdbi #3066 status" /> |
| **[Jenkins Batch Control plugin](https://github.com/jenkinsci/batch-control-plugin)** | [Give the Cancel Request confirmation an OK button that does not say Cancel](https://github.com/jenkinsci/batch-control-plugin/pull/161) | <img src="https://img.shields.io/github/pulls/detail/state/jenkinsci/batch-control-plugin/161?label=%23161&style=flat-square" alt="batch-control #161 status" /> |
| **[Jenkins Batch Control plugin](https://github.com/jenkinsci/batch-control-plugin)** | [Caption the list pager's links Newer and Older](https://github.com/jenkinsci/batch-control-plugin/pull/162) | <img src="https://img.shields.io/github/pulls/detail/state/jenkinsci/batch-control-plugin/162?label=%23162&style=flat-square" alt="batch-control #162 status" /> |

---

## 💼 Experience

**Java Backend Developer, Innover Infotech** · Remote · *Oct 2023 – Present*
- Designed and maintained **10+ RESTful APIs** with Spring Boot and Hibernate, integrated with an Angular frontend
- Developed and maintained **3+ microservices** with Spring Cloud
- Reduced API response time by **30%** through SQL query tuning and caching
- Deployed containerized applications with Docker on Linux servers
- Built **Jenkins CI/CD pipelines** for automated builds, code quality checks and bi-weekly production releases
- Resolved **5+ production issues per month**, typically within a few hours, keeping SLAs
- Worked in a remote Agile team of 6+ developers (JIRA, Confluence)

**Software Engineer Intern, Innover Infotech** · Pune · *Apr 2023 – Sep 2023*
- Java and Spring Boot development, unit testing, debugging, deployments and production bug fixes

---

## 🛠️ Tech stack

**Backend**<br/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
<img src="https://img.shields.io/badge/Hibernate%20%2F%20JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white" />
<img src="https://img.shields.io/badge/REST%20APIs-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
<img src="https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white" />

**Frontend & Mobile**<br/>
<img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />

**Cloud & DevOps**<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />

**Databases**<br/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />

---

## 📂 More projects

| Project | What it is | Stack |
|---|---|---|
| **Capital Pay** | Banking operations workflow: JWT authentication, transaction workflows, reporting and compliance controls | Spring Boot · Angular · JWT |
| **[Portfolio](https://sushilambekar.github.io/Sushil_Ambekar.github.io/)** | My personal portfolio website | HTML · CSS · JS |

<details>
<summary>Early front-end projects</summary>

| Project | What it is | Links |
|---|---|---|
| **[Curry Leaves](https://github.com/SushilAmbekar/curry-leaves-restaurant)** | Responsive restaurant website with animated UI | [Live](https://sushilambekar.github.io/curry-leaves-restaurant/) |
| **[FooDiee](https://github.com/SushilAmbekar/FooDiee)** | Responsive food & recipes website | [Live](https://sushilambekar.github.io/FooDiee/) |
| **[Amazon Clone](https://github.com/SushilAmbekar/amazon-clone-by-sushil)** | E-commerce UI with search, filtering and cart | [Code](https://github.com/SushilAmbekar/amazon-clone-by-sushil) |
| **[Job Portal](https://github.com/SushilAmbekar/job-portal)** | Add, delete and browse job listings | [Code](https://github.com/SushilAmbekar/job-portal) |

</details>

---

## 📜 Certifications

- ✅ Software Engineering Virtual Experience: **JPMorgan Chase & Co.** (Forage), Jul 2025
- ✅ Google Cloud Fundamentals: Core Infrastructure: **Google**, May 2025
- ✅ AWS Cloud Practitioner Essentials: **Amazon Web Services**, May 2025
- ✅ Java (Basic) & MySQL (Advanced): **HackerRank**, Apr 2025

---

<p align="center">
  <b>Open to Java backend and full stack engineering roles.</b><br/>
  📫 <a href="mailto:sushilambekar09@gmail.com">sushilambekar09@gmail.com</a> · 💼 <a href="https://www.linkedin.com/in/sushilambekarsa/">LinkedIn</a> · 🌐 <a href="https://sushilambekar.github.io/Sushil_Ambekar.github.io/">Portfolio</a>
</p>
