# 🛡️ Non-Functional Testing Playbook

A complete, free, interactive course on Non-Functional Testing — Performance,
Security, Usability, Accessibility, Reliability, Compatibility, Maintainability,
Portability, Compliance, and everything else that decides whether software survives
contact with the real world.

> 🚀 **Live demo:** <a href="https://ghanendra-sdet.github.io/non-functional-testing-playbook/" target="_blank" rel="noopener noreferrer">Open the interactive course</a>

Built the same way as its sister course, the
<a href="https://ghanendra-sdet.github.io/manual-testing-playbook/" target="_blank" rel="noopener noreferrer">Manual Testing Playbook</a>:
real examples grounded in real portfolio project case studies, not generic textbook
filler — plus dark mode, instant search, progress tracking, and zero build steps.

## What's covered

13 parts organized around **ISO/IEC 25010**, with **two full parts dedicated to
Security Testing** — the highest-blast-radius, most under-practiced discipline in most
QA careers:

1. [NFT Fundamentals & ISO 25010](Part_01_NFT_Fundamentals_ISO25010.md)
2. [Performance Testing I — Load & Stress](Part_02_Performance_Testing_Load_Stress.md)
3. [Performance Testing II — Spike, Soak & Scalability](Part_03_Performance_Testing_Spike_Soak_Scalability.md)
4. [Security Testing I — OWASP & Fundamentals](Part_04_Security_Testing_Fundamentals_OWASP.md)
5. [Security Testing II — Penetration Testing & DevSecOps](Part_05_Security_Testing_PenTesting_DevSecOps.md)
6. [Usability & Interaction Testing](Part_06_Usability_Interaction_Testing.md)
7. [Accessibility Testing](Part_07_Accessibility_Testing.md)
8. [Compatibility Testing](Part_08_Compatibility_Testing.md)
9. [Reliability, Availability & Recovery Testing](Part_09_Reliability_Availability_Recovery_Testing.md)
10. [Maintainability & Portability Testing](Part_10_Maintainability_Portability_Testing.md)
11. [Compliance, Privacy & Localization Testing](Part_11_Compliance_Privacy_Localization_Testing.md)
12. [NFT Test Planning & Strategy](Part_12_NFT_Test_Planning_Strategy.md)
13. [NFT in CI/CD, Chaos Engineering & Modern Trends](Part_13_NFT_CICD_Chaos_Modern_Trends.md)

Full breakdown: [`00_Table_of_Contents.md`](00_Table_of_Contents.md)

## Running locally

No build step — it's a static SPA. It does need a local web server: the page loads
each part's Markdown file with `fetch()`, and browsers block that when `index.html`
is opened straight from disk (`file://`).

Pick whichever you have installed:

```bash
# Python
python3 -m http.server 8000
# open http://localhost:8000

# Node.js
npx serve
# open http://localhost:3000
```

Or, in VS Code, install the **Live Server** extension and click **Go Live**.

## License

Free to use for learning. If it helped you, a star is always appreciated.
