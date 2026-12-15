# Viko Manurung

Software engineer in Jakarta. I build payment and operations systems at Bank
Mandiri, and I review security labs for OWASP VulnerableApp.

[![Website](https://img.shields.io/badge/Website-vikoabastian.com-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://vikoabastian.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vikoabastian-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vikoabastian/)

## Open source

I sit on the SasanLabs reviewer committee for
[OWASP VulnerableApp](https://github.com/SasanLabs/VulnerableApp). New
vulnerability labs, including the LLM labs in
[LLMForge](https://github.com/SasanLabs/LLMForge), come to me for review, and I
reproduce each issue before it merges. I send fixes of my own too.

I have had more than 50 pull requests merged into
[nakama](https://github.com/ahmadrosid/nakama), an AI workspace where teams
share agents, skills and automations. I have also contributed to
[tokensave](https://github.com/tokensave-dev/tokensave-cli), a CLI that turns a
repository into a code graph for AI coding agents.

## My projects

[sprig](https://github.com/vianbas/sprig) is a static security linter for
Spring Boot, written in Java under the MIT license. It reads source and configuration without building
the project, and flags wildcard CORS with credentials, `{noop}` passwords,
`.anyRequest().permitAll()`, exposed actuator endpoints and hardcoded secrets.
Each of its ten rules documents its false positives.

[finwatch](https://github.com/vianbas/finwatch) is a Go reference design for
near-real-time transaction monitoring and alert workflows, built as a modular
monolith on synthetic data and licensed Apache-2.0. It is meant for learning, not for fraud detection or
compliance work.

[indonesia-kpr-calculator](https://github.com/vianbas/indonesia-kpr-calculator)
simulates Indonesian mortgages: annuity, flat and tiered floating rates, KPR
Syariah, and upfront costs such as notary fees and BPHTB. It runs in the browser
at [kpr.vikoabastian.com](https://kpr.vikoabastian.com).

[W-Commerce](https://github.com/vianbas/whatsapp-catalog-commerce) is a
storefront for small sellers that sends each order to the seller as a WhatsApp
message. There is a demo at
[w-commerce.vikoabastian.com](https://w-commerce.vikoabastian.com).

## Work

At Bank Mandiri since 2020, I work on telegraphic transfers and RTGS, ATM and
CRM monitoring, SKN clearing and tax collection, and card dispute management. I
also fix the penetration-test findings on the systems I build.

For a client, I built the [ArtSwara](https://artswara.co.id) online shop, with
Midtrans payments, courier tracking, ticket vouchers and an offline point of
sale.

I mostly work in Java, Spring Boot, Go, PHP, Laravel, TypeScript, React and
Next.js, with Docker, Jenkins, GitHub Actions, PostgreSQL and MySQL.
