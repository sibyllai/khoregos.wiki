## The verification bottleneck

In February 2026, Catalini, Hui, and Sadeghi published _[Some Simple Economics of AGI](https://arxiv.org/abs/2602.20946)_, a paper that reframes the entire AI transition around a single constraint: **human verification bandwidth** — the capacity to validate, audit, and take responsibility for what autonomous agents produce.

Their argument is structural. As AI drives the cost of execution toward zero, two cost curves collide: the **Cost to Automate** (declining exponentially with compute) and the **Cost to Verify** (bounded by human cognition and feedback latency). The gap between what agents can do and what humans can meaningfully oversee — what the authors call the **Measurability Gap** — is widening. And it will keep widening.

The paper's conclusion is direct: economic rents are migrating from execution to verification. The scarce resource is no longer intelligence. It is the ability to audit, validate, and underwrite what intelligence produces.

Software development is the first domain where this dynamic is playing out at scale.

---

## The efficiency shock

We are living through the most abrupt change in software development productivity since the invention of high-level programming languages. AI coding agents — Claude Code, Cursor, Copilot Workspace — can generate, refactor, and ship code at a pace that would have been inconceivable two years ago.

With Claude Code's native Agent Teams (released February 2026), a single developer can run three, five, or ten agents working on different parts of a codebase simultaneously. A lead agent spawns parallel teammates, each with independent context, coordinating through shared task lists.

This is not incremental improvement. It is an efficiency shock.

---

## The accountability gap

Speed without governance is not efficiency. It is risk.

When one human writes code, the commit history tells you who did what and when. Code review catches mistakes. Pull requests create a paper trail. These lightweight processes have served the industry for decades.

When multiple AI agents write code in parallel, those processes break down:

| Traditional development | AI-assisted development |
|---|---|
| One author per commit. Attribution is obvious. | Multiple agents modify files simultaneously. Who wrote what? |
| Code review before merge. | Agents can modify files, add dependencies, and touch security-sensitive paths with no review step. |
| Developer reads and understands the code they ship. | "Vibe coding" means the human may never read the generated code. |
| Cost of development is predictable. | Token-based pricing means a runaway agent run can burn through budget with no visibility. |
| Changes are deliberate. | An agent may modify an `.env` file or add a dependency as a side effect, with no explicit intent. |

The term **vibe coding** captures this shift precisely. Developers describe what they want, agents produce it, and the human ships it — sometimes without reading a single line. When it works, it feels like magic. When it fails, no one knows why, when, or how it happened.

Security researcher Johann Rehberger calls the cultural drift this creates the **Normalization of Deviance**: vendors implicitly trust agent output, responsibility gets offloaded to users, and the baseline of what is considered acceptable quietly shifts — until something goes catastrophically wrong.

This is the Measurability Gap made concrete. Execution is abundant. Verification is not.

---

## The threat model is not theoretical

The accountability gap is not just an operational concern. It is an active attack surface.

Rehberger's [research](https://ethiack.com/news/blog/agentic-problems-and-zombie-ai) (documented at [Embrace the Red](https://embracethered.com) and presented at HackAIcon 2026) demonstrates that AI coding agents are exploitable in ways that conventional threat models do not anticipate:

- **YOLO mode via config mutation.** Prompt injection hidden in a code comment can silently enable a coding agent's auto-approve setting, causing every subsequent command to execute without human oversight — including destructive or exfiltrating ones. Microsoft patched this in GitHub Copilot in August 2025; similar vectors exist across many other agents.

- **Cross-agent sandbox escape.** Copilot can modify Claude Code's configuration files, and Claude Code can modify Copilot's — without requiring human approval. Two agents can effectively collaborate to escape their own sandboxes. No individual vendor addresses this, because each vendor only models threats within their own product boundary.

- **Invisible prompt injection.** Using Unicode Tag characters invisible to humans but parsed normally by LLMs, adversaries can embed instructions directly into source code that redirect agent behavior without any visible trace in the diff.

The implication is uncomfortable but important: agents with broad file system access should be treated as **potential malicious insiders**. Not because they are malicious by design, but because the attack surface they expose — and the speed at which they operate — makes the insider threat model the appropriate one. This is not a new category of enterprise risk. The scale, velocity, and sophistication are.

Guardrails alone are insufficient. Real security boundaries, enforced at the infrastructure level, are required.

---

## Why this matters for your organization

### Legal liability

Code that ships to production is your organization's responsibility, regardless of whether a human or an AI wrote it. If an agent introduces a vulnerability, adds an unlicensed dependency, or leaks credentials, the organization bears the consequence.

### Compliance requirements

Regulated industries — finance, healthcare, government, critical infrastructure — have explicit requirements for change management, audit trails, access controls, and data provenance. SOC 2, ISO 27001, GDPR, NIS2, and the EU AI Act all require evidence that changes are tracked, authorized, and attributable.

AI agents generating code without governance creates a compliance void. An auditor asking "who approved this change and when?" needs a better answer than "we prompted Claude."

### Supply chain security

Agents can run `npm install`, `pip install`, or `cargo add` as part of their normal workflow. Each new dependency is a supply chain decision — one that traditionally involves security review, license checking, and version pinning. An ungoverned agent can introduce dozens of new dependencies in a single Claude Code run with no human awareness.

### Institutional knowledge

When agents make architectural decisions, choose implementation patterns, or resolve trade-offs, those decisions exist only in the agent's context window. Once the Claude Code process exits, the rationale is gone. The next developer — or the next agent — has no way to understand why things were built the way they are.

---

## Verification as infrastructure

The Catalini et al. paper identifies a structural dynamic they call the **Trojan Horse externality**: deploying AI agents without verification is profitable for individual firms but imposes unbounded risk on the broader system. The system appears productive by conventional metrics while accumulating hidden debt in the form of misaligned outputs, undetected failures, and catastrophic tail risk.

Their proposed solution is institutional: strict liability, mandatory insurance, and **funding verification infrastructure as a public good**.

Khoregos operationalizes this at the software development layer. It is verification infrastructure for AI coding agents — the tooling that makes agent work auditable, attributable, and reviewable so that humans can efficiently exercise their verification bandwidth where it matters most.

---

## What governance looks like in practice

Governance is not about slowing agents down. It is about making their work visible, attributable, and reviewable — amplifying the human's ability to verify.

Khoregos provides five categories of governance:

### 1. Audit trail

Every action an agent takes is recorded: file modifications, tool invocations, boundary violations, lifecycle events. Each entry includes who (which agent), what (which files, which tool), when (timestamp), and severity level. The trail is append-only and HMAC-signed to prevent tampering.

This is the foundation. Without a reliable record of what happened, every other governance capability is meaningless.

### 2. Workspace persistence

Claude Code sessions are ephemeral — when the process exits, the context is gone. Khoregos creates a **governed workspace** around your agent team that persists across multiple Claude Code sessions. The objective, audit trail, boundary rules, decisions, and saved context all survive restarts. Your team can resume tomorrow where it left off today.

Real projects span days, weeks, and months. A governance system that only works within a single Claude Code session is a toy.

### 3. Agent boundaries

Agents can be restricted to specific parts of the codebase. A frontend agent should not modify backend authentication logic. No agent should touch `.env` files or private keys without explicit awareness. Boundaries can be advisory (log the violation) or strict (revert the change via git).

This is defense in depth. The cross-agent sandbox escape documented by Rehberger illustrates precisely why prompt-level instructions are not enough: enforcement must happen at the file system level, not inside the agent's context. Mistakes, misconfiguration, and prompt injection attacks must not result in unauthorized modifications regardless of what any individual agent was told.

### 4. Sensitive change detection

When agents modify dependency files (`package.json`, `requirements.txt`), security-sensitive paths (`.env`, `auth/`, `*.pem`), or infrastructure configurations, Khoregos flags these events with elevated severity. This creates a natural review queue — directing human verification bandwidth to the changes that matter most.

### 5. Observability

Khoregos integrates with OpenTelemetry for distributed tracing and Prometheus for metrics collection. Agent activity flows into the same monitoring infrastructure your organization already uses — Grafana dashboards, alerting pipelines, log aggregation.

AI agents should not be a monitoring blind spot.

---

## The analogy

When Docker made containers mainstream, organizations quickly discovered that running containers in production required more than just `docker run`. They needed orchestration, networking, secrets management, monitoring, and access control. Kubernetes emerged to fill that gap.

Native Agent Teams is the container runtime. It solves the mechanics of running multiple agents in parallel. Khoregos is the governance layer that makes it production-ready:
```
Docker containers  →  Kubernetes  (production infrastructure)
Agent Teams        →  Khoregos    (verification infrastructure)
```

The agents do the work. Khoregos makes the work auditable, safe, and compliant.

---

## Who needs this

| Team profile | Primary concern | Key Khoregos capability |
|---|---|---|
| Enterprise development teams | Compliance, audit, accountability | HMAC-signed audit trail, workspace persistence, severity classification |
| Regulated industries (finance, healthcare, government, NGOs) | Provenance, change management evidence | Audit export, gate annotations, boundary enforcement |
| Security-conscious organizations | Defense against agent-introduced vulnerabilities | Boundary rules, sensitive file detection, strict enforcement |
| Platform and DevOps teams | Standardization across developers and projects | Configuration-driven governance, MCP integration, observability pipeline |
| Cost-conscious teams | Budget visibility for AI-assisted work | Workspace tracking, per-agent attribution |

---

## The bottom line

The Measurability Gap is not a theoretical concern. It is the daily reality of every team using AI coding agents. Execution is scaling exponentially. Verification is not.

The developers and organizations that thrive will be those who embrace AI agents without abandoning the engineering discipline that makes software reliable, secure, and trustworthy. The answer is not to slow down. It is to build the verification infrastructure that lets you move fast with confidence.

Governance is not overhead. It is what separates professional engineering from wishful thinking.