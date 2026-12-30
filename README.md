<div align="center">

# Hi, I'm Ani Abraham 👋

### Senior Software Engineer · Backend APIs, Cloud Platforms & Fintech

**Node.js · TypeScript · AWS · API Gateway (Kong) · Payments & Integrations**

I design and build secure, scalable APIs and cloud microservices for fintech:<br>
the services that move payments, messages and data reliably.

[![Connect with Ani Abraham on LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abrahamani)
![Based in Dallas-Fort Worth, Texas](https://img.shields.io/badge/Dallas--Fort_Worth,_TX-1F2937?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## 👨‍💻 About me

- 🏦 Senior Software Engineer on an **API & platform team** at a fintech
- ⚙️ Build and run **Node.js / TypeScript microservices on AWS**
- 🔐 Work on **API governance** with Kong Gateway and **access control** with IAM scopes and claims
- 💳 Build the **payments integration layer** and **customer communications** (SMS, email, webhooks)
- 📱 Background in **full-stack and mobile** development with Angular, Android and Flutter
- 🤖 Currently exploring **AI-powered products** and running LLMs locally

## 🤝 How I can help

| If you need… | I can help with… |
| --- | --- |
| **APIs that scale** | REST API design, API gateway setup and governance with Kong |
| **Secure access** | Authentication and authorization using IAM, scopes and claims |
| **Backend services** | Node.js / TypeScript microservices that are tested and easy to maintain |
| **AWS cloud** | Lambda, ECS, EC2, S3, CloudWatch, CloudFormation, IAM and security groups |
| **Fintech integrations** | Payment provider integrations, webhooks, SMS and email notifications |
| **Web & mobile apps** | Angular front ends and Flutter / Android mobile apps |

## 🚀 Side projects

### [Minnamini](https://minnamini.com) · serverless commerce platform

**Live and generating revenue.** I architected and built the full platform behind an online and in-person jewelry store: storefront, payments, inventory, point of sale and admin.

| 26 | 580+ | 5.0 ★ | 1 |
| :---: | :---: | :---: | :---: |
| production releases in 10 weeks | automated tests | from 28 verified buyer reviews (Dec 2026) | edge Worker, with no servers to manage |

**Key architecture decisions**

- 🔒 **Overselling blocked at the database.** Stock is reserved in one atomic transaction, and database constraints reject the loser when two shoppers race for the last piece.
- 🔁 **Idempotent payment webhooks.** Each Stripe event and its order, stock and gift card updates commit together, so a repeated delivery changes nothing.
- 🧭 **Clear data ownership.** Stripe owns the catalog and payments; D1 owns stock and orders. Catalog changes are validated before they publish, so a bad edit never replaces the last good version.
- 🩺 **Self-healing by design.** Scheduled jobs release abandoned stock and compare Stripe payments with recorded orders every 15 minutes, with alerts and a heartbeat monitor.
- 🚦 **Gated delivery.** Every change passes automated tests, then end-to-end tests on staging, before it can be promoted to production.

**Stack:** TypeScript, Astro, Tailwind CSS, Cloudflare Workers, D1 (SQLite), R2, Stripe, Resend, Vitest, Playwright, GitHub Actions

## 🧰 Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,nodejs,aws,angular,flutter,dart,androidstudio,git,github&theme=dark" />
  <img alt="Tech stack: TypeScript, JavaScript, Node.js, AWS, Angular, Flutter, Dart, Android, Git and GitHub" src="https://skillicons.dev/icons?i=ts,js,nodejs,aws,angular,flutter,dart,androidstudio,git,github&theme=light" />
</picture>

**Languages:** TypeScript, JavaScript, Dart<br>
**Backend:** Node.js, REST APIs, microservices<br>
**API & security:** Kong Gateway, IAM, scopes and claims<br>
**Cloud:** AWS (Lambda, ECS, EC2, S3, CloudWatch, CloudFormation, IAM), Cloudflare (Workers, D1, R2)<br>
**Front end & mobile:** Angular, Astro, Tailwind CSS, Flutter, Android

## 📫 Let's connect

I'm always happy to talk about **API design, platform engineering, fintech and AI**.<br>
The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/abrahamani).
