# mugosec

**Security Researcher · AppSec, AI/MCP & Smart-Contract Security · Open-Source Tooling**

[![HackerOne](https://img.shields.io/badge/HackerOne-494649?style=for-the-badge&logo=hackerone&logoColor=white)](https://hackerone.com/blind-sec)
[![Bugcrowd](https://img.shields.io/badge/Bugcrowd-F26822?style=for-the-badge&logo=bugcrowd&logoColor=white)](https://bugcrowd.com/h/blind_sec)
[![Immunefi](https://img.shields.io/badge/Immunefi-00AEEF?style=for-the-badge&logo=ethereum&logoColor=white)](https://immunefi.com/profile/blind_sec)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/blind_sec)

---

## Focus

Security researcher focused on finding subtle logic, authorization, cryptographic, and smart-contract edge cases—and turning recurring bug classes into **zero-dependency, CI-ready defensive security tools**.

- **AppSec & Secrets Hygiene:** Catching credential leaks before commit (`secret-scan`)
- **AI / MCP Supply-Chain Security:** Auditing `.mcp.json`, agent skills, BiDi injection, and rug-pull drift (`mcp-audit`)
- **Web3 / Solidity Security:** Catching EIP-2612 `permit()` griefing, signature replay, arbitrary `from`, and ERC-4626/fee-on-transfer flaws (`permit-lint`)

---

## Featured Open-Source Tools

| Repository | Domain | Highlights | Stack |
|---|---|---|---|
| **[mcp-audit](https://github.com/mugosec/mcp-audit)** | AI / MCP Security | Audits MCP configs, `SKILL.md` / `AGENTS.md` / `.cursorrules`, Trojan Source BiDi, tool poisoning & SHA-256 rug-pull drift (`SARIF 2.1.0`) | Python · GitHub Actions |
| **[permit-lint](https://github.com/mugosec/permit-lint)** | Web3 / Solidity | Zero-`solc` Solidity linter for `permit()` front-running, signature replay, arbitrary `from`, `ecrecover(0)` & fee-on-transfer bugs (`SARIF 2.1.0`) | Python · Solidity · CI |
| **[secret-scan](https://github.com/mugosec/secret-scan)** | AppSec / DevSecOps | Zero-dependency codebase, staged-diff & git-history scanner (55+ AI/Cloud/Web3 rules, Shannon entropy, `SARIF 2.1.0`, pre-commit) | Python · GitHub Actions |
| **[security-projects](https://github.com/mugosec/security-projects)** | Research Hub | Index of standalone security utilities & defensive tools | Python |

---

## Technical Architecture & Domains

```text
AppSec & DevSecOps  | OWASP Top 10 · Auth/JWT · SSRF · CI/CD Supply Chain · SARIF 2.1.0
AI / Agent Security | MCP Server Hardening · Prompt Injection · Trojan Source · Lockfile Drift
Web3 / EVM Security | Solidity · EIP-2612 / EIP-712 · ERC-20 / ERC-4626 · Foundry Mainnet Forking
Infrastructure      | Python 3 · Bash · Linux Hardening · Active Directory · TCP/IP · DNS · TLS
```

---

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=mugosec&show_icons=true&theme=tokyonight&hide_border=true" height="155" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mugosec&layout=compact&theme=tokyonight&hide_border=true" height="155" />
</p>
