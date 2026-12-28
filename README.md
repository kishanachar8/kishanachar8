<div align="center">

<!-- Animated Hero Banner -->
<img src="./assets/hero-banner.svg" alt="Kishan Kumar — Full Stack Software Engineer" width="100%" />

<br/><br/>

<!-- Quick Action Badges -->
<p>
  <a href="https://kishan-portfolio-five.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-0f172a?style=for-the-badge&logo=vercel&logoColor=38bdf8" alt="Live Portfolio"/>
  </a>
  <a href="https://linkedin.com/in/kishan-kumar-dev" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:kishanachar8@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/kishanachar8">
    <img src="https://visitor-badge.laobi.icu/badge?page_id=kishanachar8.kishanachar8&left_color=0f172a&right_color=0284c7&left_text=PROFILE%20VIEWS" alt="Profile Views"/>
  </a>
</p>

</div>

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## About Me

I'm **Kishan Kumar**, a **Full Stack Software Engineer** in Bengaluru with **3+ years of experience** building scalable e-commerce, EdTech, and enterprise SaaS platforms using **Next.js 16, React 19, Node.js, TypeScript, PostgreSQL, MongoDB, and AWS Serverless**. I specialize in high-concurrency backend architecture, distributed caching, performance tuning, and application security.

<p align="center">
  <img src="./assets/terminal-bio.svg" alt="Interactive Terminal Bio" width="100%" />
</p>

### Engineering Impact

<p align="center">
  <img src="./assets/impact-metrics.svg" alt="Engineering Impact Highlights" width="100%" />
</p>

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## Experience

**Full Stack Software Engineer · Ramxora AI Pvt Ltd** — Bengaluru &nbsp;|&nbsp; *Sep 2026 – Present*
> *Serverless E-Commerce, AI Commerce &amp; Vedic Astrology Platform*
- Architected checkout concurrency &amp; 5-minute stock reservations using **Valkey distributed locks**, idempotent replay, ordered row-level locking, and webhook-driven recovery — preventing overselling and deadlocks.
- Built a shared **ElastiCache Valkey** caching layer with request coalescing, lease-based locks, stale-while-revalidate refresh, epoch invalidation, and **SQS** retry queues.
- Cut **AWS Lambda** cold-start latency by **58.1% at p99** (`2,539 → 1,065 ms`) and **15.0% at p50** (`667 → 567 ms`) across **16 microservices** via `esbuild` on `arm64`, consolidated routers, and Provisioned Concurrency auto-scaling.
- Eliminated PostgreSQL RDS connection exhaustion &amp; deadlocks with centralized pooling, read-replicas, UTC fixes, and **68 composite &amp; text-search indexes** (plus N+1 query removal).
- Hardened the **Next.js 16** app with `HttpOnly` cookies, single-flight token refresh, cross-tab session sync, nonce-based CSP, `AES-256-GCM` URL context, and a same-origin API proxy.
- Delivered **React 19** storefront, Admin &amp; Founder features (**28 Zustand stores**, checkout lock, guest cart merge), **WhatsApp AI agents**, and AI token-budget guardrails; automated CI with **4 parallel sharded Jest runners** and Serverless OIDC deploys.

**Associate Software Developer · TopGrep Tech Pvt Ltd** — Bengaluru &nbsp;|&nbsp; *Sep 2025 – Feb 2026*
> *AIVAGAM (Enterprise EdTech SaaS Platform)*
- Designed SMS OTP login with rate limiting, cutting fraudulent login attempts by **60%** and login failures by **80%**.
- Built an automated PDF certificate service backed by indexed MongoDB collections, role-based React portals, and JSON-configurable workflow engines in JavaScript.

**Full Stack Developer (MERN) · Snipe Tech Pvt Ltd** — Bengaluru &nbsp;|&nbsp; *Jan 2023 – Aug 2025*
> *UPL · AI Disha · VigyanHub*
- Built RBAC dashboards with Redis-backed JWT sessions and rate limiting, cutting brute-force attacks by **60%**; managed AWS (**EC2, S3**) deployments and MySQL migrations.
- Engineered an AI-powered interview suite (resume parsing + dynamic Q&amp;A) reducing platform load times by **20%**.
- Scaled microservices and MongoDB indexing/aggregations, cutting query latency by **66%** (`600ms → 200ms`); integrated Google OAuth 2.0 &amp; QR verification, reducing bot fraud by **80%**.

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## Tech Stack

<div align="center">

**Frontend &amp; State**
<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,redux,tailwind,materialui,html,css&theme=dark" alt="Frontend"/>

**Backend, Databases &amp; Caching**
<br/>
<img src="https://skillicons.dev/icons?i=nodejs,express,postgres,mongodb,mysql,dynamodb,redis&theme=dark" alt="Backend and Databases"/>

**Cloud, DevOps &amp; QA**
<br/>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,jest,postman,git,github&theme=dark" alt="Cloud and DevOps"/>

<br/>

![ElastiCache Valkey](https://img.shields.io/badge/ElastiCache_Valkey-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Serverless](https://img.shields.io/badge/Serverless_Framework-FD5750?style=flat-square&logo=serverless&logoColor=white)
![CloudFront](https://img.shields.io/badge/CloudFront_%7C_SQS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
<br/>
![OpenAI](https://img.shields.io/badge/OpenAI_SDK-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_SDK-191919?style=flat-square&logo=anthropic&logoColor=D97757)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=3395FF)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-2DD4BF?style=flat-square&logo=semgrep&logoColor=0f172a)
![GitLeaks](https://img.shields.io/badge/GitLeaks-111827?style=flat-square&logo=github&logoColor=white)

</div>

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## Featured Projects

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">What It Solves</th>
      <th align="left">Stack</th>
      <th align="center">Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>InfyFleet</strong><br/><sub>FleetLedger</sub></td>
      <td>Owner-operated cab fleet ledger tracking revenue, vehicle/driver costs, payroll, transfers, and profitability with strict audit accounting</td>
      <td><code>TypeScript</code> <code>React</code> <code>TanStack Query</code> <code>Zustand</code> <code>Zod</code> <code>Express</code> <code>MongoDB</code></td>
      <td align="center"><a href="https://github.com/kishanachar8/InfyFleet">Repo</a></td>
    </tr>
    <tr>
      <td><strong>CareerSync</strong></td>
      <td>AI-powered job application automation featuring resume parsing, Gemini AI matching, real-time tracking, and queued background jobs</td>
      <td><code>TypeScript</code> <code>Gemini AI</code> <code>Playwright</code> <code>BullMQ</code> <code>Redis</code> <code>Socket.io</code> <code>Docker</code></td>
      <td align="center"><a href="https://careersync-theta.vercel.app">Live</a> · <a href="https://github.com/kishanachar8/CareerSync">Repo</a></td>
    </tr>
    <tr>
      <td><strong>CrediFlow</strong></td>
      <td>Credit &amp; loan workflow platform with deterministic risk assessment, audit trails, Google OAuth 2.0, CSRF protection, and sanitized APIs</td>
      <td><code>MERN</code> <code>Passport OAuth 2.0</code> <code>JWT</code> <code>Helmet</code> <code>Joi</code> <code>Winston</code></td>
      <td align="center"><a href="https://github.com/kishanachar8/CrediFlow">Repo</a></td>
    </tr>
    <tr>
      <td><strong>EngineerResourceManager</strong></td>
      <td>Enterprise allocation suite managing engineering bandwidth, sprint assignments, skill matrices, and role-based access views</td>
      <td><code>MERN</code> <code>Redux Toolkit</code> <code>RBAC</code> <code>REST APIs</code></td>
      <td align="center"><a href="https://github.com/kishanachar8/EngineerResourceManager">Repo</a></td>
    </tr>
    <tr>
      <td><strong>E-Commerce Platform</strong></td>
      <td>Full-stack store with JWT auth, CRUD product catalog, persistent cart state, Braintree payment gateway, and order tracking</td>
      <td><code>MERN</code> <code>Redux</code> <code>Braintree</code> <code>SendGrid</code></td>
      <td align="center"><a href="https://github.com/kishanachar8/Ecommerce">Repo</a></td>
    </tr>
  </tbody>
</table>

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## Credentials &amp; Education

<div align="center">

![Anthropic](https://img.shields.io/badge/Anthropic-Claude_Platform_101-191919?style=for-the-badge&logo=anthropic&logoColor=D97757)
![Anthropic](https://img.shields.io/badge/Anthropic-Claude_Code_101-191919?style=for-the-badge&logo=anthropic&logoColor=D97757)
![Anthropic](https://img.shields.io/badge/Anthropic-Claude_101-191919?style=for-the-badge&logo=anthropic&logoColor=D97757)
<br/>
![Databricks](https://img.shields.io/badge/Databricks-Generative_AI_Fundamentals-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-JavaScript_Essentials_1-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)

<br/>

**B.E. in Information Science &amp; Engineering** · Canara Engineering College, Mangaluru *(Graduated Jan 2023)*

</div>

<!-- Animated Divider -->
<p align="center">
  <img src="./assets/section-divider.svg" width="100%" alt=""/>
</p>

## GitHub Activity &amp; Analytics

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kishanachar8/kishanachar8/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kishanachar8/kishanachar8/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution Snake Animation" src="https://raw.githubusercontent.com/kishanachar8/kishanachar8/output/github-contribution-grid-snake-dark.svg" />
</picture>

<br/><br/>

<img height="175" src="https://github-readme-stats-fast.vercel.app/api?username=kishanachar8&show_icons=true&theme=tokyonight&bg_color=0d1117&hide_border=true&count_private=true&title_color=38bdf8&icon_color=34d399" alt="GitHub Stats"/>
&nbsp;
<img height="175" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=kishanachar8&layout=compact&theme=tokyonight&bg_color=0d1117&hide_border=true&title_color=38bdf8" alt="Top Languages"/>

<br/><br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=kishanachar8&theme=tokyonight&background=0d1117&hide_border=true&ring=38bdf8&fire=34d399&currStreakLabel=38bdf8" alt="GitHub Streak"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=kishanachar8&theme=tokyo-night&bg_color=0d1117&color=94a3b8&line=38bdf8&point=34d399&area=true&area_color=1e3a5f&hide_border=true" alt="Contribution Activity Graph" width="95%"/>

</div>

<br/>

<!-- Animated Wave Footer -->
<p align="center">
  <img src="./assets/footer-wave.svg" alt="Thanks for visiting — First, solve the problem. Then, write the code." width="100%" />
</p>
