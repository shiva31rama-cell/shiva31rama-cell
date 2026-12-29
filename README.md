<div align="center">

<img src="assets/profile-header.svg" width="100%" alt="Rama Krishna — full-stack developer and systems builder"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=42D6B2&center=true&vCenter=true&width=820&lines=Full-stack+Developer+%7C+Systems+Builder;React+%C2%B7+TypeScript+%C2%B7+Node.js+%C2%B7+Python;Cloudflare+Workers+%C2%B7+D1+%C2%B7+R2;Product+engineering+%C2%B7+Applied+AI+%C2%B7+Verification)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-Explore-14b8a6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://shiva31rama-cell.github.io/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tirumala-manda-983993336)
[![Email](https://img.shields.io/badge/EMAIL-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tirumalamanda31@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-shiva31rama--cell-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shiva31rama-cell)

</div>

## About

I’m **Manda Tirumala Shiva Rama Krishna Gupta**, known as **Rama** — a B.Tech Computer Science student and software developer based in India.

I work on full-stack applications, cloud-backed business systems, responsive customer experiences and applied-intelligence workflows. I’m particularly interested in the engineering between an idea and a dependable product: understanding the operating context, shaping the data model, defining service boundaries, designing usable interfaces, handling failure paths and verifying behavior.

My project work spans workforce operations, business platforms, cyber-safety, travel planning, multilingual digital catalogues and academic software systems.

> **Build around the real workflow. Make system boundaries explicit. Verify what ships.**

## Engineering map

<img src="assets/engineering-map.svg" width="100%" alt="Conceptual map connecting interfaces, application services, data storage and verification."/>

The diagram is a shared engineering model, not a claim that every project uses the same stack. Each repository applies the layers that fit its actual scope.

## Focus areas

| Area | Engineering concerns |
|---|---|
| **Full-stack product development** | React interfaces, TypeScript, REST APIs, authentication, roles and domain workflows |
| **Cloud application infrastructure** | Cloudflare Workers, Pages, D1, R2, environment configuration and deployment |
| **Data systems** | Relational and document databases, schema design, migrations, validation and reporting |
| **Product experience** | Responsive UI, accessibility, multilingual content, search and PWA behavior |
| **Applied intelligence** | AI-assisted user workflows, text classification, information triage and automation |
| **Quality and operations** | CI, smoke testing, responsive checks, permission boundaries, backups and deployment readiness |

---

## Selected systems

The projects below are selected for the engineering problems they represent. Descriptions distinguish implemented behavior from configuration requirements, prototypes and known limitations.

### 01 — Kids World Workforce
**Attendance workflows · Location-aware validation · Cloud data**

A workforce-management application organized around employee records, branch context, operator-led attendance, geofence checks and reporting.

<div align="center">

[![Repository](https://img.shields.io/badge/SOURCE-kids--world--workforce-181717?style=flat-square&logo=github)](https://github.com/shiva31rama-cell/kids-world-workforce/tree/feature/production-attendance-implementation)
[![CI](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/kids-world-workforce/ci.yml?branch=main&style=flat-square&label=main%20CI)](https://github.com/shiva31rama-cell/kids-world-workforce/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers%20%2F%20D1%20%2F%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)

</div>

- React 19 and TypeScript application with Nitro server routes on Cloudflare Workers.
- D1 workforce records, R2 private image evidence and server-managed HTTP-only sessions.
- PBKDF2-SHA-256 password hashing and server-side Haversine geofence validation.
- Browser camera and geolocation workflows with exportable attendance reporting.

**Implementation boundary:** the production-oriented implementation is maintained on the **feature/production-attendance-implementation branch**; the default **main** branch preserves the earlier demo. The documented attendance flow captures selfie evidence and validates submitted coordinates. It does **not** implement automated face identity matching or liveness detection, and device GPS is not tamper-proof. Deployment readiness requires environment, migration, security and real-device verification.

[Implementation status](https://github.com/shiva31rama-cell/kids-world-workforce/blob/feature/production-attendance-implementation/docs/IMPLEMENTATION-STATUS.md) · [Client prerequisites](https://github.com/shiva31rama-cell/kids-world-workforce/blob/feature/production-attendance-implementation/docs/CLIENT-PREREQUISITES.md)

### 02 — SRI HASH Jewellers
**Business platform · Owner workspace · Dynamic content**

A business application with a read-only public jewellery showcase and a separate authenticated owner workspace for brand, catalogue, media and business operations.

<div align="center">

[![Repository](https://img.shields.io/badge/SOURCE-sri--hash--jewellers-181717?style=flat-square&logo=github)](https://github.com/shiva31rama-cell/sri-hash-jewellers)
[![Validation](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/sri-hash-jewellers/validate.yml?branch=main&style=flat-square&label=validation)](https://github.com/shiva31rama-cell/sri-hash-jewellers/actions/workflows/validate.yml)
[![Worker + D1](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/sri-hash-jewellers/pages-d1-integration.yml?branch=main&style=flat-square&label=Worker%20%2B%20D1)](https://github.com/shiva31rama-cell/sri-hash-jewellers/actions/workflows/pages-d1-integration.yml)
[![Responsive](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/sri-hash-jewellers/responsive-smoke.yml?branch=main&style=flat-square&label=responsive)](https://github.com/shiva31rama-cell/sri-hash-jewellers/actions/workflows/responsive-smoke.yml)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/sri-hash-jewellers/codeql.yml?branch=main&style=flat-square&label=CodeQL)](https://github.com/shiva31rama-cell/sri-hash-jewellers/actions/workflows/codeql.yml)

</div>

- Public catalogue, published gallery and owner-managed business profile and branding.
- Authenticated owner operations for designs, media, services, locations and business records.
- Owner-recorded custom orders and customer stories, precious-metal rate references and bill creation.
- Bill snapshots preserve relevant brand details at the time of issue.

**Product boundary:** the customer website is a read-only showcase. It does not provide public booking, appointment, enquiry, checkout or payment submissions. Customers use owner-configured direct contact and social channels. Owner-side records do not turn the public site into a booking workflow.

[Technical documentation](https://github.com/shiva31rama-cell/sri-hash-jewellers/tree/main/docs) · [Product scope](https://github.com/shiva31rama-cell/sri-hash-jewellers/blob/main/docs/PRODUCT_SCOPE.md)

### 03 — CyberRakshak
**Cyber-safety education · Message and URL triage · Incident workflows**

A cyber-safety application that combines learning resources with guided analysis of suspicious messages, URLs and reported incidents.

<div align="center">

[![Repository](https://img.shields.io/badge/SOURCE-CyberRakshak-181717?style=flat-square&logo=github)](https://github.com/shiva31rama-cell/CyberRakshak)
[![CI](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/CyberRakshak/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/shiva31rama-cell/CyberRakshak/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React%20%2B%20Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

</div>

- Cyber-awareness learning modules and quizzes.
- Guided message and URL analysis with cautious, evidence-based language.
- Incident assistance, scam-report workflows, authentication and feedback.
- Express backend with validation, service boundaries and MongoDB report persistence.

**Trust boundary:** URL analysis is heuristic; it does not visit the destination or query a live reputation service. The application provides educational guidance, not a definitive fraud verdict or a substitute for official reporting channels. The repository documents CI coverage and the limits of live database verification.

[Security model](https://github.com/shiva31rama-cell/CyberRakshak/blob/main/docs/SECURITY.md) · [AI workflow](https://github.com/shiva31rama-cell/CyberRakshak/blob/main/docs/AI_WORKFLOW.md) · [Source](https://github.com/shiva31rama-cell/CyberRakshak)

### 04 — TripMate AI
**Travel planning · Provider boundaries · Data provenance**

A travel-planning application foundation for itinerary organization, destination exploration, local discovery and transparent budget planning.

<div align="center">

[![Repository](https://img.shields.io/badge/SOURCE-Tripmate--ai-181717?style=flat-square&logo=github)](https://github.com/shiva31rama-cell/Tripmate-ai)
[![CI](https://img.shields.io/github/actions/workflow/status/shiva31rama-cell/Tripmate-ai/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/shiva31rama-cell/Tripmate-ai/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

</div>

- Trip inputs, itinerary timeline previews and estimated-budget breakdowns.
- Guest and Supabase-backed account flows when configured.
- Destination and nearby-place discovery, map context and route information.
- Explicit separation of live, verified, estimated, demo and unavailable data.

**Data boundary:** fares, booking inventory and provider availability must not be represented as live without a verified provider response. Static knowledge, source-backed snapshots, live results and estimates are treated as different data classes.

[Product principles and roadmap](https://github.com/shiva31rama-cell/Tripmate-ai#product-principles) · [Source](https://github.com/shiva31rama-cell/Tripmate-ai)

### 05 — Digital menu systems
**Multilingual product experience · Structured data · PWA**

A group of restaurant catalogue experiences focused on usable mobile navigation, bilingual content, predictable menu data and installable web-app behavior.

<div align="center">

[![Biryani Spot](https://img.shields.io/badge/Biryani%20Spot-113%20items%20%2F%2013%20categories-167B67?style=flat-square)](https://github.com/shiva31rama-cell/Biryani-Spot-Digital-Menu)
[![7 Senses](https://img.shields.io/badge/7%20Senses-251%20rows%20%2F%2032%20categories-C18A3D?style=flat-square)](https://github.com/shiva31rama-cell/7-senses-multi-cusine-restaurant)
[![Vemparaju](https://img.shields.io/badge/Vemparaju-Bilingual%20PWA-276A8B?style=flat-square)](https://github.com/shiva31rama-cell/Vemparaju-gari-vantillu)

</div>

- **Biryani Spot:** 113 menu entries across 13 categories, English/Telugu-script display, search, dietary filters, Half/Full options and PWA/offline app-shell support.
- **7 Senses:** static bilingual menu with 251 listed rows across 32 categories, predictive search, dietary filters, signature-dish discovery and four selectable themes.
- **Vemparajugari Vantillu:** restaurant and pickle catalogue under one brand, Telugu/English navigation, search, item details and offline app-shell fallback.

**Scope boundary:** these repositories document digital menu/catalogue experiences, not a shared ordering platform. The 7 Senses implementation is static and does not include online ordering, payment or an admin backend. Business-supplied prices, contact details, ingredients and assets require owner confirmation before publication.

[Biryani Spot](https://github.com/shiva31rama-cell/Biryani-Spot-Digital-Menu) · [7 Senses](https://github.com/shiva31rama-cell/7-senses-multi-cusine-restaurant) · [Vemparaju](https://github.com/shiva31rama-cell/Vemparaju-gari-vantillu)

### 06 — HostelHub / HRMS
**Hostel operations · REST services · Applied machine learning**

A full-stack academic system combining a Flutter application, Node/Express API, MongoDB persistence and a Python service for maintenance-ticket classification and analytics.

<div align="center">

[![Repository](https://img.shields.io/badge/SOURCE-HRMS-181717?style=flat-square&logo=github)](https://github.com/shiva31rama-cell/HRMS)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

</div>

- Role-aware student, warden and administrator workflows.
- Room/bed allocation, maintenance requests and hostel notices.
- TF-IDF features with Multinomial Naive Bayes for suggested maintenance category and priority.
- Held-out evaluation with class-level metrics and confusion matrices.

**Evaluation boundary:** the repository uses a synthetic labelled dataset for its ML exercise. Predictions are suggestions for staff review, not authoritative decisions about maintenance urgency.

[Project documentation](https://github.com/shiva31rama-cell/HRMS/tree/main/docs) · [Source](https://github.com/shiva31rama-cell/HRMS)

---

## Additional work

| Project | Technical focus | Current scope |
|---|---|---|
| [Pharmacy Inventory Management](https://github.com/shiva31rama-cell/PIM) | Node.js, Express, MongoDB, role-based access, batch and stock-movement records | Educational inventory prototype; not a dispensing, billing or regulatory-compliance system |
| [Smart Reminder](https://github.com/shiva31rama-cell/smart-reminder) | React, onboarding, Telugu/English resources, browser storage and voice-input components | Frontend prototype; backend and persistent cloud integration remain incomplete |
| [DSA pattern practice](https://github.com/shiva31rama-cell/Leetcode-problems-of-different-patterns) | Data structures, algorithms and problem-solving patterns | Ongoing practice repository |
| [FSD LabHub](https://github.com/shiva31rama-cell/fsd-labhub) | Coursework organization and lab exercises | Academic repository |

---

## Technology toolbox

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&logo=typescript&logoColor=3178C6)
![React](https://img.shields.io/badge/React-0D1117?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-0D1117?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E)
![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=3776AB)
![Flutter](https://img.shields.io/badge/Flutter-0D1117?style=for-the-badge&logo=flutter&logoColor=02569B)
![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=for-the-badge&logo=fastapi&logoColor=009688)
![MongoDB](https://img.shields.io/badge/MongoDB-0D1117?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Cloudflare](https://img.shields.io/badge/Cloudflare-0D1117?style=for-the-badge&logo=cloudflare&logoColor=F38020)
![Git](https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0D1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)

</div>

| Layer | Tools and technologies |
|---|---|
| Client | React, TypeScript, JavaScript, HTML, CSS, Flutter |
| Services | Node.js, Express, Python, FastAPI, REST APIs |
| Data | Cloudflare D1, MongoDB, browser storage |
| Cloud | Cloudflare Workers, Pages, R2, Wrangler |
| Quality | GitHub Actions, Playwright, smoke tests, responsive checks |
| Practices | Schema migrations, input validation, session security, environment separation, deployment documentation |

## How I approach engineering

**01 — Understand the domain.** Identify users, operating conditions, business rules and failure cases before choosing the implementation.

**02 — Define boundaries.** Keep UI, API, persistence, authorization and external-provider responsibilities explicit.

**03 — Build for real usage.** Consider denied permissions, unavailable services, weak networks, invalid input, data ownership and recovery paths.

**04 — Verify behavior.** Separate static checks, automated tests, integration evidence and real-device validation. One passing build is not proof of production readiness.

**05 — Document the truth.** State what works, what needs configuration, what is estimated and what remains outside the current scope.

## Current interests

Cloud-native applications · product engineering · applied machine learning · AI-enabled workflows · data provenance · developer tooling · software/hardware projects · hackathons.

I’m interested in meaningful collaboration, practical research and engineering problems where clear requirements and measurable outcomes matter.

## GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=shiva31rama-cell&show_icons=true&hide_border=true&rank_icon=github&theme=github_dark&bg_color=0D1117&title_color=42D6B2&icon_color=42D6B2&text_color=C9D1D9" alt="GitHub profile statistics"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shiva31rama-cell&layout=compact&hide_border=true&theme=github_dark&bg_color=0D1117&title_color=42D6B2&text_color=C9D1D9&langs_count=8" alt="Most used public repository languages"/>

</div>

<sub>These cards are generated from public GitHub activity and repository language metadata. They are dynamic summaries, not measures of engineering quality.</sub>

## Connect

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-shiva31rama--cell.github.io-14b8a6?style=flat-square&logo=googlechrome&logoColor=white)](https://shiva31rama-cell.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tirumala%20Manda-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tirumala-manda-983993336)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:tirumalamanda31@gmail.com)

**Build thoughtfully. Measure honestly. Improve continuously.**

</div>
