<!-- GitHub Profile README | https://github.com/zopair -->

<div align="center">

# Aly Hussein Zopair

### AI Researcher | AI Agent Security | Verifiable AI Systems | Cyber Deception

**Researching and building evidence-driven AI systems, agent-security mechanisms, and reproducible defensive cybersecurity prototypes.**

[Research & Engineering Portfolio](https://zopair.github.io/Zubair-Engineering-Lab/) · [GitHub Repositories](https://github.com/zopair?tab=repositories)

</div>

---

## Research Profile

I am an independent AI and software systems researcher and the founder of **Zubair Investment**. My work explores how intelligent agents can be observed, constrained, evaluated, and audited through practical engineering rather than unsupported security claims.

My current research interests include:

- **AI agent security and trust boundaries:** tool-use control, process containment, authorization mediation, and the distinction between agent-reported activity and independently observed effects.
- **Verifiable AI execution:** signed execution receipts, cryptographic event chains, provenance, tamper detection, and offline verification.
- **Cyber deception and behavioral analysis:** synthetic decoys, semantic lures, event correlation, controlled experiments, and evidence-oriented threat analysis.
- **AI governance and accountability:** traceability, scope-aware evidence, human oversight, and explicit limits on what a system can prove.
- **Applied AI systems engineering:** agent orchestration, reproducible workflows, open-source tooling, and bounded automation.

I approach research through a cycle of hypothesis, implementation, controlled testing, evidence inspection, and documented limitations. I distinguish demonstrated behavior from simulations, design intent, and future work.

## Cybersecurity & AI Research Portfolio

### 1. Verifiable AI execution and cryptographic evidence

**Research focus:** How can an AI agent's tool activity be recorded and independently checked without trusting a mutable application log?

- **[AEGIS-Evidence](https://github.com/zopair/AEGIS-Evidence)** — an open execution-receipt protocol for AI-agent tool calls. It explores signed receipts, hash-linked event history, key rotation, timestamp anchoring, and offline verification.
  - [Protocol specification](https://github.com/zopair/AEGIS-Evidence/blob/main/spec/AEP-v0.1.md)
  - [Live verifier and playground](https://zopair.github.io/AEGIS-Evidence/)
  - [v0.3.1 release and implementation artifacts](https://github.com/zopair/AEGIS-Evidence/releases/tag/v0.3.1)

**What this demonstrates:** cryptographic integrity checks and independently inspectable execution records. It is evidence infrastructure and a proof of concept, not a certification or proof that every real-world action is captured.

### 2. AI-agent containment, observation, and evidence integrity

**Research focus:** What can a system actually prove about an agent's activity, and where do process, sensor, and supervisor trust boundaries limit that proof?

- **[SENTINEL](https://github.com/zopair/SENTINEL)** — a cybersecurity research laboratory combining controlled cyber-deception experiments with synthetic-agent process-containment and evidence-verification experiments.
  - [Repository and architecture](https://github.com/zopair/SENTINEL)
  - [CI workflows and execution evidence](https://github.com/zopair/SENTINEL/actions)
  - [Implementation and review pull requests](https://github.com/zopair/SENTINEL/pulls)

The work examines process boundaries, authorization mediation, signed event provenance, completeness, observation fidelity, tamper testing, and independent verdict reconstruction. It explicitly distinguishes authorization from execution and data integrity from claim sufficiency.

**Research boundary:** SENTINEL is a research PoC. Its evidence is bounded by declared sources and sensor coverage; it does not establish complete visibility into all agent activity or provide a production security boundary.

### 3. Defensive AI-agent security and semantic deception

**Research focus:** How can untrusted instructions and suspicious agent interactions be studied through controlled lures, telemetry, and counterfactual evaluation?

- **[Siren](https://github.com/zopair/Siren)** — research PoC for semantic lures, an acoustic canary, structured interaction telemetry, read-only Flask/MCP interfaces, containment-policy orchestration, and counterfactual evidence.
  - [Research documentation](https://zopair.github.io/Siren/)
  - [Source and CI](https://github.com/zopair/Siren/actions)

**What this demonstrates:** a reproducible research workflow for studying lure interactions and evidence quality. The local simulation does not itself provide operating-system or network isolation; real enforcement requires a deployment-owned adapter.

### 4. Cyber deception and synthetic threat-behavior analysis

**Research focus:** How can defensive detection and correlation logic be exercised without real customer data, credentials, wallets, or production infrastructure?

- **[TRAPVAULT-AI](https://github.com/zopair/TRAPVAULT-AI)** — a local banking and crypto deception lab using synthetic assets, controlled scenarios, event timelines, explainable correlation, risk findings, and evidence reports.
  - [Source, scenarios, and tests](https://github.com/zopair/TRAPVAULT-AI)
- **[SecurityMatrix](https://github.com/zopair/security_matrix)** — a defensive cyber-deception MVP exploring a gateway, explainable risk rules, synthetic decoy sandbox, structured telemetry, and SOC-style monitoring.
  - [Source and project documentation](https://github.com/zopair/security_matrix)

These projects are controlled prototypes. Their synthetic detections and simulated incidents are not claims of identifying or neutralizing real attackers.

## AI Systems & Engineering

Alongside security research, I design and build practical AI and software systems:

| Area | Selected work | Evidence |
|---|---|---|
| Agent engineering and orchestration | ZForge — agent-assisted workflows, task planning, specialist orchestration, bounded execution, and verification | [Repository](https://github.com/zopair/ZForge) · [Live UI](https://zopair.github.io/ZForge/) |
| Autonomous workflows | ENGINE — GitHub-native orchestration, local inference experiments, and human-reviewed workflow evolution | [Repository](https://github.com/zopair/Engine-) |
| AI research and open-source intelligence | Sovereign AI Arsenal — repository discovery, technical evaluation, and semantic search | [Repository](https://github.com/zopair/Sovereign-AI-Arsenal) |
| Automation and product systems | instinct-automation — product manifests, compliance preflight, workflow coordination, and owner approval | [Repository](https://github.com/zopair/instinct-automation) |
| Applied web engineering | Browser-local utilities and static web applications | [ARAGON](https://github.com/zopair/ARAGON-) · [EasyHub](https://github.com/zopair/EasyHub-) |
| Engineering portfolio | Case studies, prototypes, and technical documentation | [Zubair Engineering Lab](https://github.com/zopair/Zubair-Engineering-Lab) · [Portfolio site](https://zopair.github.io/Zubair-Engineering-Lab/) |

## Research & Engineering Methods

- Controlled experiments, deterministic scenarios, and reproducibility checks.
- Python-based prototypes and browser-native JavaScript implementations.
- Cryptographic signatures, SHA-256 hashing, hash chains, provenance, and offline verification.
- Process isolation experiments, authorization mediation, and trust-boundary analysis.
- Structured telemetry, event correlation, negative controls, and regression testing.
- GitHub Actions, CI evidence, technical reports, and explicit limitations.

**Technology index:** Python · JavaScript · Web Crypto · SQLite · Flask · FastAPI · MCP · Docker · Podman · Bubblewrap · GitHub Actions · GitHub Pages · Playwright · pytest · FFmpeg.

This is a cross-project index. Each repository's README and workflow files define the technologies, versions, dependencies, and test status actually used in that project.

## Research Integrity

I aim to make technical claims inspectable and appropriately scoped:

1. Separate measured results from hypotheses, simulations, and planned capabilities.
2. Identify the source, process, observer, signer, and trust dependency behind evidence.
3. Use negative controls and regression tests to challenge proposed claims.
4. Preserve null results and known limitations rather than presenting them as success.
5. Avoid describing a prototype as production-ready, certified, or comprehensive without evidence.
6. Credit upstream authors and distinguish original work from forks and external dependencies.

## Background

- **Role:** Founder, Zubair Investment
- **Academic background:** Master's degree in Mathematics; doctoral studies
- **Languages:** Arabic and English
- **Research interests:** Artificial intelligence, AI-agent security, cryptographic evidence, cyber deception, software architecture, and trustworthy automation.

## بالعربية

أنا علي حسين زبير، باحث في أنظمة الذكاء الاصطناعي وأمن وكلاء الذكاء الاصطناعي، ومؤسس شركة الزبير للاستثمار.

يركز عملي البحثي على أمن الوكلاء وحدود الثقة، وإثبات تنفيذ الأدوات، وسلامة الأدلة الرقمية، والتشفير وسلاسل الأحداث الموقعة، والخداع السيبراني، وتحليل السلوك في بيئات اصطناعية محكومة.

أهتم بتحويل الأفكار البحثية إلى نماذج قابلة للفحص والاختبار وإعادة التشغيل، مع توثيق ما تثبته التجارب فعليًا، وما لا تستطيع إثباته، والقيود المتبقية. وتشمل مشروعاتي SENTINEL وAEGIS-Evidence وSiren وTRAPVAULT-AI وSecurityMatrix.

أميز بوضوح بين النموذج البحثي والمنتج التشغيلي، وبين المحاكاة والرصد الفعلي، وبين سلامة البيانات وكفاية الأدلة لإثبات الادعاء.

---

<div align="center">

**Research with rigor. Build with purpose. Verify with evidence.**

</div>
