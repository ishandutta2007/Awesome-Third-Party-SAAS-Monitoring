<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Third-Party SaaS Monitoring Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-qquare&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Third-Party-SAAS-Monitoring/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Third-Party-SAAS-Monitoring?style=social" alt="GitHub stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Third-Party-SAAS-Monitoring

## 🌐 Top Third-Party SaaS Monitoring Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SaaS Availability & Synthetic Monitoring, SaaS Management Platforms (SMP), Shadow IT Discovery, License Usage & OAuth/API Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Third-Party SaaS Monitoring**. These tools span two critical pillars: monitoring external SaaS uptime, API latency, and synthetic user journeys, as well as discovering Shadow IT, tracking SaaS license utilization, auditing third-party OAuth app grants, and managing vendor compliance.



**Examples** include Datadog SaaS Monitoring, ThousandEyes, Catchpoint, Zluri, Torii, BetterCloud, Josys, Productiv, Trelica, and Lumos (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for synthetic uptime and API monitoring, status page aggregation, SaaS license & IT asset inventory, OAuth/SSO discovery, and SaaS security posture management (SSPM) — ideal for IT Ops teams, SREs, procurement managers, and security engineers monitoring third-party SaaS dependencies.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The third-party SaaS monitoring ecosystem spans two high-growth segments: **SaaS Management Platforms (SMP)**, valued at **$4.5B–$5.6B in 2025** (expanding to ~$5.8B+ in 2026 at ~15–16% CAGR), and **Synthetic Monitoring**, valued at **$3.1B–$4.5B in 2025–2026** (~15–16.5% CAGR). Both sectors are **moderately fragmented to consolidating**—synthetic monitoring remains competitive due to open-source standards like OpenTelemetry, while SMP is actively consolidating as major security and IT platforms acquire specialized point solutions (e.g., 1Password acquiring Trelica, Infotech acquiring Zluri).

## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog SaaS Monitoring (Synthetic & Third-Party Monitoring)](https://datadoghq.com)** | Cloud observability suite offering synthetic browser/API tests, status page tracking, and real-time latency monitoring for critical third-party SaaS providers. | $5.00 / 10,000 API test runs/mo; $12.00 / 1,000 browser test runs/mo (annual) | 14-day free trial (Pro/Enterprise, capped test executions & ingest); Free tier limited to 5 hosts (Infra only, 1-day retention) | ~$60B–$63B market cap (~$4.28B–$4.52B ARR) |
| **[Trelica (by 1Password)](https://trelica.com)** | SaaS management and access governance solution helping IT and security teams discover apps, automate access reviews, and optimize renewals. | $8.99 / user / mo (1Password Business base); ~$10,000/yr platform commitment for SaaS Manager (historically $250/mo standalone) | 14-day free trial for core 1Password Business; SaaS Manager requires guided sales demo/evaluation | $6.8B valuation (parent 1Password; ~$400M–$500M ARR) |
| **[Cisco ThousandEyes](https://thousandeyes.com)** | Network and digital experience intelligence platform providing end-to-end visibility into internet routing, ISP paths, and third-party SaaS performance. | ~$9.84 / unit / yr (1,500 unit minimum); Endpoint Agents from $72 / user / yr | 15-day free trial (no credit card; restricted to pre-provisioned Cloud Agents & limited Enterprise Agents) | ~$1B acquisition by Cisco (~$100M ARR at acquisition) |
| **[Catchpoint](https://catchpoint.com)** | Internet Performance Monitoring (IPM) platform tracking SaaS availability, DNS, BGP, and synthetic user experiences from global vantage points. | ~$25,000–$40,000+ / yr (Enterprise IPM); WebPageTest Pro from $15 / mo | WebPageTest Free tier: 300 test runs/mo; Enterprise IPM offers sales-provisioned PoC with point limits | $250M+ acquisition by LogicMonitor (~$50M–$60M est. ARR) |
| **[BetterCloud](https://bettercloud.com)** | SaaS management and zero-touch IT automation platform specializing in user lifecycle management, file security, and SaaS spend optimization. | ~$1.00 / user / mo baseline (annual contract commitments apply) | Time-bound, feature-restricted free trial (e.g., File Governance) with capped managed user licenses | ~$210M+ peak valuation (~$50M–$70M est. ARR; acquired by CoreStack) |
| **[Lumos](https://lumos.com)** | Autonomous identity and SaaS governance platform uniting an internal AppStore, automated access reviews, and license reclamation. | ~$10,000+ / yr (custom enterprise quote based on user volume & connectors) | No self-serve trial; offers a free identity assessment / guided PoC with sales engineering | ~$140M est. valuation ($35M Series B; ~$10M–$50M est. ARR) |
| **[Josys](https://josys.com)** | Unified SaaS and IT device management platform enabling IT teams to track app subscriptions, shadow accounts, and employee access across global offices. | $100 / mo (Discovery Plan, billed annually, up to 300 user identities) | 14-day free trial (Discovery tier, no credit card, up to 300 IDs) | $222.7M+ total funding/debt (~$10M+ est. ARR) |
| **[Productiv](https://productiv.com)** | SaaS Intelligence platform combining deep feature-level engagement analytics, vendor contract management, and AI-driven license rationalization. | ~$20,000+ / yr (custom quote based on employee headcount & app count) | No self-serve trial; offers guided PoC using a limited subset of organization SaaS/spend data | $73M total funding (~$4M–$30M est. ARR) |
| **[Torii](https://toriihq.com)** | Automated SaaS management and Shadow IT discovery platform providing real-time app inventory, renewal tracking, and no-code lifecycle workflows. | ~$14,000–$50,000+ / yr (~$32,000 median ACV, scaled by employee count) | Guided free trial upon request (sandbox access with restricted automation & AI workflows) | $65M total funding (private ARR, 300%+ YoY growth post-Series B) |
| **[Zluri](https://zluri.com)** | Enterprise SaaS Management Platform (SMP) offering Shadow IT discovery, license optimization, automated onboarding/offboarding, and spend analytics. | ~$10,000+ / yr (custom modular quote by headcount & modules) | Guided free trial / PoC upon request (scoped by connected apps & employee headcount) | $32.5M total funding (~$10M–$15M+ est. ARR; acquired by Infotech) |





## Open-Source GitHub Projects



- **[Uptime Kuma](https://github.com)**  

  Self-hosted, easy-to-use monitoring tool for tracking third-party SaaS endpoints, HTTP/S APIs, DNS, and status pages with 90+ notification integrations.



- **[Gatus](https://github.com)**  

  Developer-oriented open-source health dashboard that monitors external SaaS APIs and endpoints using HTTP, ICMP, TCP, and DNS assertions with alerting.



- **[Checkly / Playwright Synthetic Monitoring](https://github.com)**  

  Open-source browser automation framework widely deployed to run scheduled synthetic end-to-end health checks against critical third-party SaaS logins and workflows.



- **[Prometheus Blackbox Exporter](https://github.com)**  

  Official Prometheus exporter enabling continuous probing of third-party SaaS endpoints over HTTP, HTTPS, DNS, TCP, and ICMP for latency and TLS expiry metrics.



- **[ChangeDetection.io](https://github.com)**  

  Self-hosted open-source web monitoring tool ideal for tracking third-party SaaS status pages, pricing updates, terms-of-service changes, and API changelogs.



- **[Statping-ng](https://github.com)**  

  Open-source status page and external service monitoring server designed to track third-party API response times and broadcast internal SaaS outage alerts.



- **[Snipe-IT](https://github.com)**  

  Leading open-source IT asset and software license management system for tracking SaaS seats, renewal dates, vendor contracts, and user assignments.



- **[GLPI](https://github.com)**  

  Comprehensive open-source IT asset management (ITAM) and CMDB platform supporting software license tracking, vendor contracts, and financial cost centers.



- **[OCS Inventory NG](https://github.com)**  

  Open-source IT asset discovery and inventory solution that scans endpoints for installed desktop SaaS clients, browser plugins, and unauthorized software.



- **[Fleet (FleetDM)](https://github.com)**  

  Open-source osquery-powered device and software inventory platform used by IT and security teams to detect unapproved desktop apps and browser extensions across fleets.



- **[authentik](https://github.com)**  

  Open-source Identity Provider (IdP) acting as a centralized SSO/OAuth catalog to govern, audit, and revoke employee access across connected third-party SaaS apps.



- **[Keycloak](https://github.com)**  

  CNCF open-source identity and access management platform enabling centralized OIDC/SAML SaaS login auditing, session visibility, and role enforcement.



- **[Pomerium](https://github.com)**  

  Open-source identity-aware access proxy that logs and enforces context-aware access policies for internal web apps and third-party SaaS portals.



- **[Steampipe](https://github.com)**  

  Open-source SQL query engine with plugins for GitHub, Slack, Google Workspace, Okta, AWS, and Stripe—enabling SQL audits of SaaS users, licenses, and OAuth apps.



- **[CloudQuery](https://github.com)**  

  High-performance open-source ELT framework syncing SaaS APIs (Okta, Google Workspace, HubSpot, GitHub, Cloudflare) into SQL tables for license and posture reporting.



- **[Prowler](https://github.com)**  

  Open-source security posture management tool supporting SaaS security checks (Microsoft 365, Google Workspace, GitHub) for misconfigurations and risky permissions.



- **[Cartography](https://github.com)**  

  CNCF open-source graph tool built on Neo4j that maps relationships across cloud infrastructure, identities, and third-party SaaS access permissions.



- **[CISO Assistant](https://github.com)**  

  All-in-one open-source GRC platform featuring third-party vendor risk assessments, compliance tracking, and SaaS supplier security reviews.



- **[Eramba](https://github.com)**  

  Established open-source enterprise GRC application for managing third-party vendor inventories, data processing agreements (DPAs), and supplier audits.



- **[n8n](https://github.com)**  

  Fair-code/open-source workflow automation engine used to query SaaS admin APIs for inactive seats, post third-party outage alerts, and automate license reclamation.



### Additional Strong Open-Source Options



- **[Wallos](https://github.com)** for a lightweight, self-hosted subscription and recurring SaaS contract tracker with renewal reminders and currency conversion.

- **[Grafana Synthetic Monitoring / k6](https://github.com)** for open-source load and synthetic API reliability testing against external SaaS dependencies.

- **[OpenMetadata](https://github.com)** for cataloging third-party SaaS data connectors, API ingestion lineage, and PII flows.

- **[Metabase](https://github.com)** for building self-hosted SaaS spend, seat utilization, and vendor renewal dashboards over synced SaaS data.

- **[nTopng](https://github.com)** for open-source network traffic visibility and deep packet inspection (nDPI) to detect Shadow IT SaaS usage on corporate networks.



**Frameworks for building custom systems**: Combine **Uptime Kuma + Prometheus Blackbox Exporter** (third-party SaaS uptime & latency monitoring), **Snipe-IT + Wallos** (license & renewal tracking), **CloudQuery + Steampipe** (SaaS user & Shadow IT discovery), and **authentik + n8n** (SSO governance & automated seat reclamation) for a complete open-source Third-Party SaaS Monitoring platform.



## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Third-Party-SAAS-Monitoring&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Third-Party-SAAS-Monitoring&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Third-Party-SAAS-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Third-Party-SAAS-Monitoring&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you found it helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your network.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Third-party SaaS monitoring and Shadow IT discovery tools access employee directory data, OAuth tokens, and network telemetry; deployments must comply with GDPR, SOC 2, CCPA, and workplace privacy policies.
