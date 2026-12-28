<!-- GitHub Profile README | https://github.com/zopair -->

<div align="center">

# Aly Hussein Zopair
### AI Security Researcher | Cybersecurity Research | AI Agent Security | Verifiable AI Systems

**Independent researcher and systems engineer focused on securing AI agents, verifiable execution, cryptographic evidence, cyber deception, and trustworthy automation.**

[Research Portfolio](https://zopair.github.io/Zubair-Engineering-Lab/) · [Cybersecurity Projects](https://github.com/zopair?tab=repositories&q=security) · [All Repositories](https://github.com/zopair?tab=repositories)

</div>

---

## About

I am an independent AI and cybersecurity researcher and the founder of **Zubair Investment**. My primary research direction is **AI agent security**: understanding how autonomous systems use tools, cross trust boundaries, access resources, and produce evidence about their own actions.

I build and evaluate practical research prototypes that make security claims testable. My work connects cybersecurity, cryptography, software architecture, and applied artificial intelligence, with particular attention to the difference between what a system reports, what an observer measures, and what the available evidence can actually establish.

**Core research themes**
- AI agent security, tool-use authorization, execution control, and trust boundaries.
- Verifiable AI execution, signed receipts, cryptographic provenance, and offline evidence verification.
- Cyber deception, synthetic honeypots and decoys, semantic lures, and behavioral telemetry.
- Process containment, observation fidelity, evidence integrity, completeness, and claim sufficiency.
- Security testing, reproducible experiments, threat analysis, and accountable AI systems.

I work from hypothesis to implementation, controlled testing, evidence review, and documented limitations. I distinguish implemented features from simulations, research hypotheses, and planned capabilities.

## Cybersecurity & AI Security Research

### 1. AI Agent Security, Execution Evidence & Cryptographic Verification

**Research question:** How can an agent's tool interactions be recorded and independently verified without relying solely on a mutable application log or the agent's own report?

**[AEGIS-Evidence](https://github.com/zopair/AEGIS-Evidence)** — a proof-of-concept evidence protocol for AI-agent tool calls. The project explores signed execution receipts, ECDSA P-256 signatures, hash-linked event histories, key rotation, optional RFC 3161 timestamp anchoring, and deterministic offline verification.

- [AEP v0.1 protocol specification](https://github.com/zopair/AEGIS-Evidence/blob/main/spec/AEP-v0.1.md)
- [JSON receipt schema](https://github.com/zopair/AEGIS-Evidence/blob/main/schema/receipt.schema.json)
- [Browser-based verifier](https://zopair.github.io/AEGIS-Evidence/)
- [v0.3.1 release](https://github.com/zopair/AEGIS-Evidence/releases/tag/v0.3.1)

**Skills demonstrated:** applied cryptography, digital signatures, hash chains, tamper detection, key lifecycle design, timestamp evidence, protocol specification, browser-native cryptography, and offline verification.

**Evidence boundary:** cryptographic verification establishes the integrity and signer relationship of the records under the protocol's trust assumptions. It does not independently prove that every reported tool action occurred or that every real-world event was captured. AEP is evidence infrastructure and a PoC, not a certification.

### 2. AI Agent Containment, Trust Boundaries & Evidence Engineering

**Research question:** What can a controlled experiment prove about an agent's execution, and how do process boundaries, sensors, signing keys, and supervisor trust affect that proof?

**[SENTINEL](https://github.com/zopair/SENTINEL)** — a cybersecurity research laboratory with two distinct tracks: controlled cyber-deception experiments and synthetic-agent process-containment/evidence-verification experiments.

- [Source code, architecture, and documentation](https://github.com/zopair/SENTINEL)
- [GitHub Actions and CI evidence](https://github.com/zopair/SENTINEL/actions)
- [Implementation and review history](https://github.com/zopair/SENTINEL/pulls)

**Research and engineering areas:** process containment experiments, authorization mediation, source identity, signed event provenance, hash-chained evidence, completeness checkpoints, observation fidelity, tamper testing, independent verdict reconstruction, and explicit trust-boundary analysis.

**Skills demonstrated:** Python security engineering, process isolation experiments, Docker, Podman, Bubblewrap, Ed25519 signatures, SHA-256 evidence chains, strict JSONL schemas, independent verification, negative controls, reproducible test design, and CI-based validation.

**Evidence boundary:** SENTINEL is a bounded research PoC, not a production security boundary or certification. Its conclusions are limited to declared sources, tested backends, and sensor coverage. It does not establish complete visibility into all agent activity. The supervisor remains an explicit trust dependency, and logical component separation must not be confused with independent OS processes or independent evidence collection.

### 3. Defensive AI Agent Security, Semantic Lures & Prompt-Injection Research

**[Siren](https://github.com/zopair/Siren)** — a defensive AI-agent security research PoC exploring semantic lures, a fixed acoustic canary, structured interaction telemetry, read-only Flask and MCP interfaces, containment-policy orchestration, counterfactual evidence, and deterministic simulation.

- [Research documentation and project site](https://zopair.github.io/Siren/)
- [Source code and CI workflows](https://github.com/zopair/Siren/actions)

**Skills demonstrated:** AI security research, prompt-injection and untrusted-context experiments, semantic deception, canary design, MCP integration, event telemetry, controlled evaluation, and evidence-oriented analysis.

**Evidence boundary:** the local simulation does not itself provide operating-system or network isolation. Real enforcement requires a deployment-owned enforcement adapter. The project studies controlled interactions; it is not a claim of universal prompt-injection prevention.

### 4. Cyber Deception, Honeypot Concepts & Threat-Behavior Analysis

**[TRAPVAULT-AI](https://github.com/zopair/TRAPVAULT-AI)** — a local banking and cryptocurrency deception-lab PoC using synthetic financial records, fictional crypto artefacts, controlled scenarios, event classification, session timelines, explainable cross-event correlation, risk findings, and evidence reports.

- [Repository, scenarios, and tests](https://github.com/zopair/TRAPVAULT-AI)

**Skills demonstrated:** cyber deception, synthetic honeypot design, financial and crypto threat scenarios, event correlation, session analysis, explainable rule-based detection, local evidence persistence, and defensive security testing.

**Evidence boundary:** data and scenarios are synthetic. The service is loopback-only and is not a remotely reachable production honeypot. Findings demonstrate the behavior of configured rules, not attribution or detection of a live attacker.

**[SecurityMatrix](https://github.com/zopair/security_matrix)** — a defensive cyber-deception MVP/reference implementation exploring a FastAPI gateway, explainable risk rules, synthetic decoy sandbox, structured security telemetry, and SOC-style monitoring.

- [Source code and implementation notes](https://github.com/zopair/security_matrix)
- [Security scanning and CI workflows](https://github.com/zopair/security_matrix/actions)

**Skills demonstrated:** defensive security architecture, API security, rule-based risk analysis, deception routing, synthetic data boundaries, security automation, dependency auditing, static analysis, and CI-based security checks.

**Evidence boundary:** this is an evolving MVP. Heuristic risk signals and dashboard events are not proof that traffic came from an AI agent or that a real attacker was identified or neutralized. Features must be assessed against the current code and tests before operational use.

### 5. Agent Capability Governance & Open-Source Supply-Chain Intelligence

**[ZOPAIR Global Agent Intelligence](https://github.com/zopair/ZOPAIR-Global-Agent-Intelligence)** — a working Python/SQLite MVP for discovering open-source software, evaluating repository quality and supply-chain signals, maintaining a provenance-aware capability registry, and creating specialized agents with explicit permissions.

- Evaluates repository licensing, freshness, releases, issue pressure, OSV vulnerability advisories, OpenSSF Scorecard, deps.dev metadata, and project overlap.
- Separates reusable local adapters from reference-only capabilities; external repositories are not installed or executed by the discovery workflow.
- Defines explicit agent permissions and records discovery, evaluation, capability changes, and execution events.
- [Architecture](https://github.com/zopair/ZOPAIR-Global-Agent-Intelligence/blob/main/docs/ARCHITECTURE.md) · [Test evidence](https://github.com/zopair/ZOPAIR-Global-Agent-Intelligence/blob/main/docs/TEST-EVIDENCE.md)

**Skills demonstrated:** open-source supply-chain intelligence, vulnerability-advisory integration, license-aware repository evaluation, capability provenance, agent permission modeling, local-first orchestration, and audit logging.

**Evidence boundary:** repository scores and external metadata are evaluation inputs, not a formal security certification or proof that a dependency is vulnerability-free. The Telegram live connection requires user-provided credentials; the included scheduled workflow is not an always-on service.

## Detailed Technical Expertise

| Expertise area | Methods and technologies | Project evidence |
|---|---|---|
| AI agent security | Tool-use boundaries, authorization mediation, agent activity evidence, untrusted-context research | [SENTINEL](https://github.com/zopair/SENTINEL) · [Siren](https://github.com/zopair/Siren) |
| Applied cryptography | ECDSA P-256, Ed25519, SHA-256, hash chains, signed receipts, key rotation | [AEGIS-Evidence](https://github.com/zopair/AEGIS-Evidence) · [SENTINEL](https://github.com/zopair/SENTINEL) |
| Digital evidence engineering | Provenance, strict schemas, tamper detection, offline verification, completeness and claim boundaries | [AEGIS-Evidence](https://github.com/zopair/AEGIS-Evidence) · [SENTINEL](https://github.com/zopair/SENTINEL) |
| Process containment research | Linux process boundaries, Bubblewrap, rootless Podman, Docker, supervisor-mediated execution | [SENTINEL](https://github.com/zopair/SENTINEL) |
| Cyber deception | Synthetic decoys, semantic lures, acoustic canaries, controlled deception scenarios | [Siren](https://github.com/zopair/Siren) · [TRAPVAULT-AI](https://github.com/zopair/TRAPVAULT-AI) · [SecurityMatrix](https://github.com/zopair/security_matrix) |
| Threat behavior analysis | Structured telemetry, event timelines, session correlation, explainable risk rules, negative controls | [TRAPVAULT-AI](https://github.com/zopair/TRAPVAULT-AI) · [SecurityMatrix](https://github.com/zopair/security_matrix) |
| Security testing & assurance | Regression tests, tamper cases, reproducible experiments, CI workflows, static and dependency analysis | [SENTINEL CI](https://github.com/zopair/SENTINEL/actions) · [SecurityMatrix CI](https://github.com/zopair/security_matrix/actions) |
| AI systems engineering | Agent orchestration, workflow automation, local-first tooling, bounded execution, human review | [ZForge](https://github.com/zopair/ZForge) · [Sovereign AI Arsenal](https://github.com/zopair/Sovereign-AI-Arsenal) |

## AI Systems & Software Engineering

Cybersecurity is my primary focus. I also build AI-enabled software, automation platforms, and browser-native products that support applied research and practical engineering.

| Area | Selected project | Scope |
|---|---|---|
| Agent engineering | [ZForge](https://github.com/zopair/ZForge) · [Live interface](https://zopair.github.io/ZForge/) | Agent-assisted engineering workflows, task planning, specialist orchestration, bounded execution, and result verification. |
| Repository intelligence | [Sovereign AI Arsenal](https://github.com/zopair/Sovereign-AI-Arsenal) | Repository discovery, technical evaluation, classification, trend analysis, semantic search, and optional provider-neutral LLM routing. |
| Workflow automation | [instinct-automation](https://github.com/zopair/instinct-automation) | Product manifests, compliance preflight, workflow coordination, and owner approval boundaries. |
| Engineering portfolio | [Zubair Engineering Lab](https://github.com/zopair/Zubair-Engineering-Lab) · [Portfolio site](https://zopair.github.io/Zubair-Engineering-Lab/) | Engineering case studies, prototypes, reusable work samples, and technical documentation. |
| Browser-native tools | [ARAGON](https://github.com/zopair/ARAGON-) · [EasyHub](https://github.com/zopair/EasyHub-) | Static browser applications and client-side utilities. |

## Research Methods & Engineering Practices

- Define a testable research question and explicit scope before implementation.
- Separate independent variables, controls, observed outcomes, and interpretation.
- Prefer deterministic scenarios, reproducible seeds, and inspectable artifacts.
- Validate security claims with negative controls, tamper cases, and regression tests.
- Distinguish authorization, attempted action, execution, and independently observed effect.
- Record provenance and trust dependencies instead of treating logs as self-authenticating.
- Report null results, uncertainty, and coverage gaps instead of overstating success.
- Keep prototypes, simulations, and production controls clearly distinguished.

**Technology areas represented across the repositories:** Python, JavaScript, Node.js, Web Crypto, SQLite, Flask, FastAPI, MCP, Linux process controls, Docker, Podman, Bubblewrap, GitHub Actions, GitHub Pages, pytest, Playwright, and FFmpeg. Exact versions and dependencies are repository-specific.

## Open-Source, Authorship & Research Integrity

Each repository has its own license and contribution history. Reuse rights are determined by the license actually published for that repository and version. Third-party libraries, assets, models, datasets, and contributor-owned work remain subject to their respective terms.

I aim to keep authorship, provenance, and technical claims transparent:
1. Credit upstream authors and distinguish original work from forks and external dependencies.
2. Do not infer ownership solely from repository visibility or account ownership.
3. Preserve the applicable license notices and third-party terms.
4. Separate demonstrated capabilities from design goals and future work.
5. Make research limitations and evidence boundaries visible.

## Background

- **Professional role:** Founder, Zubair Investment.
- **Academic background:** Master's degree in Mathematics; doctoral studies.
- **Languages:** Arabic and English.
- **Research interests:** Artificial intelligence, cybersecurity, AI-agent security, cryptographic evidence, cyber deception, software architecture, and trustworthy automation.

## بالعربية

أنا علي حسين زبير، باحث مستقل في الذكاء الاصطناعي والأمن السيبراني، ومؤسس شركة الزبير للاستثمار. أركز بصورة أساسية على أمن وكلاء الذكاء الاصطناعي، وحدود الثقة والتحكم في تنفيذ الأدوات، وإثبات سلامة سجلات التنفيذ، والتشفير والتوقيعات الرقمية، والخداع السيبراني وتحليل السلوك في البيئات الاصطناعية.

أطوّر نماذج بحثية قابلة للفحص والاختبار وإعادة التشغيل، وأربط كل مجال خبرة بمشروعات وأدلة تنفيذية. أميز بين ما أثبتته الشيفرة والاختبارات فعليًا، وما يمثل محاكاة أو فرضية أو هدفًا مستقبليًا، مع توضيح القيود وحدود الرصد والثقة.

**أبرز المشروعات:** [SENTINEL](https://github.com/zopair/SENTINEL) · [AEGIS-Evidence](https://github.com/zopair/AEGIS-Evidence) · [Siren](https://github.com/zopair/Siren) · [TRAPVAULT-AI](https://github.com/zopair/TRAPVAULT-AI) · [SecurityMatrix](https://github.com/zopair/security_matrix).

---

<div align="center">

**Research with rigor. Build with purpose. Verify with evidence.**

</div>
