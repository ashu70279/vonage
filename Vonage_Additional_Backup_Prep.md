# Vonage — Additional / Backup Interview Prep
## (Kubernetes, Terraform, CI/CD, Compliance Domain, Round 1 Playbook)

This is a supplementary document to `Vonage_SDE3_COMPLETE_Prep_Plan.md`. It covers real signal that surfaced from an actual Vonage Senior Software Engineer's LinkedIn profile and a related job posting — technology and domain context (Kubernetes, Terraform, telecom compliance/registration systems, AI-driven review frameworks) that sits outside the core Journey Builder JD but could plausibly come up, plus a general playbook for whatever your actual first round turns out to be.

---

# Round 1 Playbook — Vonage / Jumper AI (Journey Builder Team)

This section covers the general shape of a first-round conversation — whether it turns out to be a recruiter screen, an HR round, or a hiring-manager technical screen — so you're not caught flat-footed regardless of format.

---

## 1. "Tell Me About Yourself" — Template (60-90 seconds)

**Structure: Present (20%) → Past (50%) → Future (30%)**

> ⚠️ **This is a fill-in-the-blank template with a plausible generic example, not a claim about your real history.** Swap in your actual companies, systems, and numbers before using it.

**Present** — who you are today, one concrete anchor:
> "I'm a backend engineer with [5+] years of experience, mostly working in Go and distributed systems. Right now I'm focused on [building/owning] backend services that coordinate multi-step workflows across [messaging/event-driven systems] — things like retry logic, state machines, and integration with queues like SQS/Kafka."

**Past** — one or two milestones, framed as problem → action → result (STAR-lite, no rambling):
> "A couple of years ago I was on a team that needed to [move a monolithic notification pipeline to an event-driven architecture / rebuild a rules engine that was timing out under load]. I designed the service around [Go + Postgres + SQS], introduced [idempotency keys / a state-machine model for step transitions], and we cut [processing latency by X% / failure rate by X%]. That project got me interested in workflow orchestration specifically — the challenge of making sure a multi-step process is reliable, observable, and recoverable when a step fails halfway through."

**Future** — tie it to *this* company's actual work, so it lands as intentional rather than generic:
> "That's what drew me to this role — Jumper AI's Journey Builder is solving exactly that problem at scale for conversational commerce, and I'd like to bring my background in Go and distributed workflow systems to a product that's already live and iterating fast, especially now as part of a larger platform like Vonage/Ericsson."

Keep total time under 90 seconds. If the interviewer wants more depth on any piece, they'll ask — don't pre-empt by cramming in extra detail.

---

## 2. "Why Vonage / Why This Team" — Answer

Keep this to 3-4 sentences, conversational, not a fact-dump. Weave in only what's natural:

> "A few things drew me in. First, the product itself — Jumper AI's Journey Builder is a real workflow-orchestration engine for conversational commerce, which is exactly the kind of problem space I want to go deeper on: multi-step state, retries, branching logic, all under real production load. Second, the scale of ownership — Vonage acquired Jumper AI and has been investing in it as part of a broader communications platform, and with engineering happening out of the India hub alongside global teams, it feels like a product still being actively shaped rather than a legacy system on maintenance mode. And third, being part of Vonage under Ericsson gives it a stability and infrastructure backbone — AWS, Kubernetes, the observability and compliance maturity of a telecom-scale company — that a lot of smaller conversational-AI startups don't have. So it's the combination of an interesting technical problem plus the platform to actually scale it."

Adjust tone/length to match whether you're talking to a recruiter (keep it shorter, more enthusiasm-forward) or the hiring manager (can go slightly deeper on the technical draw).

---

## 3. Handling Salary Expectations

Early screens (recruiter or HR) often ask this. Goal: stay professional, avoid anchoring low, avoid refusing outright (which can read as evasive).

**Safe framing:**
> "I don't have a fixed number — I'm flexible and want to make sure we're a strong mutual fit first. Based on my research for a Software Engineer III / Senior Backend Engineer role in [location] with this scope, I'd expect something in the [broad market range] band, but I'm open to discussing based on total comp, level, and the specifics of the role."

Rules of thumb:
- Research market range *before* the call (levels.fyi, Glassdoor, comparable London/India SWE III bands) so your range is credible.
- Give a range, not a single number — and make it wide enough to not corner yourself.
- If pushed for a hard number, it's fine to say: "I'd rather get further into the process and understand the full scope and level before locking in a number — is that okay for now?"
- Never say "whatever you think is fair" — it reads as lacking self-awareness of market value.

---

## 4. Bridging Generic Screen Questions into JD-Relevant Depth

These three are **confirmed-reported real Vonage questions** from this round. The skill being tested isn't the answer itself — it's whether you can connect a generic prompt to concrete, relevant depth without rambling. Use a **"answer the generic version briefly, then pivot with one concrete example"** structure.

**"What is a good API?"**
> Generic answer (15-20 sec): "A good API is predictable, versioned, has clear error semantics, and hides implementation detail behind a stable contract."
> Pivot to depth: "For something like a workflow orchestration engine, that also means the API needs to expose state transitions clearly — e.g., a journey's current step, retry count, failure reason — so consumers (dashboards, other services) can reason about in-flight work without polling internals. I'd also lean toward idempotent endpoints for anything that can be retried, since retries are a given in distributed workflow systems."

**"How do you handle conflict with the team?"**
> Generic answer: Brief STAR — one specific disagreement (e.g., over an architecture choice or a code review disagreement), how you resolved it (data/tradeoffs, not authority), the outcome.
> Pivot to depth (optional, only if natural): "Especially on something like an orchestration engine where multiple teams might own downstream steps, I've found the fastest way to resolve disagreement is to get specific about failure modes and observability — data usually settles the debate faster than opinion."

**"What KPIs would you track?"**
> Generic answer: Reliability (error rate, retry rate), performance (p99 latency, step-completion time), and business-facing (throughput, completion rate of workflows).
> Pivot to depth: "For a workflow orchestration system specifically, I'd want to track things like: percentage of journeys stuck/stalled beyond expected SLA, dead-letter queue growth, step-level failure rates by type, and time-to-recovery after a downstream dependency fails — since those are the metrics that tell you whether the orchestration layer itself is healthy, not just whether individual requests succeed."

**General rule:** answer the generic question in 2-3 sentences first (don't skip it — it's still being evaluated), *then* pivot into one concrete, JD-relevant example. Never lead with the deep-dive; it can look like you're dodging the actual question.

---

## 5. Framework for Unexpected/Out-of-Prep Questions

If something comes up outside prep (e.g., unexpectedly probing Kubernetes, Terraform, or the "registration systems / compliance" domain surfaced in this research):

1. **Clarify** — ask a short clarifying question if the ask is ambiguous ("Are you asking more about how I'd design that, or my hands-on experience with it specifically?"). This buys thinking time legitimately, not as a stall tactic.
2. **Restate** — briefly restate the question in your own words before answering. Confirms understanding and organizes your own thinking.
3. **Structure the answer** — even for unfamiliar territory, impose a structure out loud: "I'd think about this in a few parts: first the failure modes, then how I'd instrument it, then how I'd roll it out safely." Structure signals seniority even when depth is thin.
4. **Bridge honestly to adjacent experience** — if you genuinely don't have direct experience (e.g., Terraform, Kubernetes-specific ops), say so plainly and immediately pivot to the closest real experience: "I haven't run Terraform in production myself, but I've worked closely with infra teams that used it for our AWS resources, and I understand the core IaC principles — I'd be comfortable ramping up quickly." Honesty here reads far better than bluffing, and interviewers routinely probe adjacent-team tech (as this Vonage research shows — Kubernetes/Terraform/GitHub Actions are live in other Vonage backend teams) specifically to see how you handle not-knowing.
5. **Never fabricate specifics** — if asked about something like "registration systems for messaging/voice compliance" and you don't know Vonage's actual implementation, it's fine to reason from first principles (A2P 10DLC, STIR/SHAKEN, campaign registry-style flows) as general domain knowledge rather than claiming direct experience with their system.

---

## 6. Closing Checklist — Logistics to Confirm

Before the call ends, make sure you know:

- [ ] **Round format** — was this the full loop, or is there a separate technical/system-design round still to come?
- [ ] **Who you spoke with** — recruiter, HR, or the actual hiring manager for Journey Builder? (Affects how to calibrate follow-up.)
- [ ] **What's next** — next round type (coding screen, system design, panel), and roughly when to expect scheduling.
- [ ] **Timeline** — is there a target decision date or other candidates in parallel process (useful context, not something to over-ask about)?
- [ ] **Team/role scope** — confirm this is specifically the Jumper AI / Journey Builder team, and get the actual leveling title if it wasn't stated (Software Engineer III vs. Senior — job postings and internal titles sometimes diverge).
- [ ] **Your own questions asked** — leave 2-3 minutes to ask something substantive (e.g., "What does the Journey Builder roadmap look like over the next 2 quarters?" or "How is the team split between India and other engineering hubs?") — shows genuine engagement, not just passive interest.

---

# Domain Knowledge You Might Get Probed On (Vonage / Ericsson Adjacent Signal)

This is *not* core to the Journey Builder JD, but it surfaced from a real Senior SWE posting's skills list (Kubernetes, Terraform-adjacent AWS/SQS/Docker) and a real Vonage engineer's LinkedIn profile describing "registration systems for messaging and voice services" with "AI-driven review frameworks." Vonage engineers rotate across platform teams, so a first-round or later-round interviewer could plausibly probe general platform/domain awareness even outside your team's immediate scope. Treat this as breadth, not depth you need to defend under pressure.

---

## 1. Why messaging/voice platforms need registration & compliance systems

CPaaS providers like Vonage sit between enterprise customers and mobile carriers. Carriers police their networks aggressively against spam, fraud, and robocalls, so **every major channel (SMS, voice) now requires some form of pre-registration or cryptographic proof of legitimacy before traffic is allowed through** — and increasingly, before it isn't outright blocked.

- **A2P 10DLC (Application-to-Person, 10-Digit Long Code)**: The US carrier-mandated registration system for any application-originated SMS/MMS sent from a standard 10-digit number to a consumer. It exists purely so carriers can filter/throttle unregistered or spammy traffic. It's a two-layer registration: **brand registration** (verifies the legal entity behind the traffic) and **campaign registration** (approves the specific use case — e.g., 2FA, marketing, customer care — with sample messages and documented opt-in/opt-out flow). As of **Feb 1, 2025, carriers moved from throttling to outright blocking 100% of unregistered 10DLC traffic** ([Twilio, "What is A2P 10DLC"](https://help.twilio.com/articles/1260800720410-What-is-A2P-10DLC-)). Registered traffic sees delivery rates as high as ~95%.

- **The Campaign Registry (TCR)**: The independent "reputation authority" the major US carriers designated to collect and vet brand/campaign data for 10DLC. A CSP (Vonage, Twilio, etc.) submits on the brand's behalf — brands can't register directly. TCR checks identity, website, opt-in process, sample messages, opt-out handling, and privacy policy language against carrier expectations. There's a one-time vetting fee plus small recurring fees, and non-compliance risks both carrier blocking and TCPA fines cited at **$500–$1,500 per message** ([campaignregistry.com](https://www.campaignregistry.com/); [Twilio A2P 10DLC quickstart](https://www.twilio.com/docs/messaging/compliance/a2p-10dlc/quickstart)). Campaign registration is where most applications fail — vague use-case descriptions are the top rejection cause, and review currently runs 10–15 days.

- **Toll-Free Verification (TFV)**: A separate, mandatory manual review before a toll-free number can send SMS in the US/Canada. Requires legal business name, a business registration number, use-case category, and — critically — a **publicly hosted screenshot proving the actual opt-in/consent capture flow**. Review takes ~3–7 business days; the single most common rejection reason is a non-compliant privacy policy that fails to explicitly disclose phone numbers won't be shared for third-party marketing ([Twilio TFV docs](https://www.twilio.com/docs/messaging/api/tollfree-verification-resource)).

- **Sender ID registration**: Rules vary wildly by country — this is the real "why a CPaaS needs its own compliance product" driver. The US disallows alphanumeric sender IDs entirely (must be a registered long code or short code); Singapore has its own SSIR regime blocking unregistered sender IDs; several markets (India-style DLT platforms) require registering business name, message templates, and even pre-whitelisting any links inside SMS content ([Infobip, "A Guide to Global SMS Compliance Laws"](https://www.infobip.com/blog/a-guide-to-global-sms-compliance-laws)). This patchwork is exactly why CPaaS vendors build dedicated registration tooling rather than handling it ad hoc per customer.

- **STIR/SHAKEN**: The FCC-mandated framework for authenticating the *origin* of a phone call, to combat caller-ID spoofing and illegal robocalls. It uses public-key cryptography: the originating carrier signs a token (carried in the SIP INVITE header) asserting an **attestation level** — **A (Full)**: carrier knows the caller and their right to the number; **B (Partial)**: carrier knows the customer but not their right to that specific number; **C (Gateway)**: no verifiable relationship (e.g., international gateway traffic). The terminating carrier verifies the signature before deciding what trust signal to show the called party ([FCC, "Call Authentication"](https://www.fcc.gov/call-authentication)). Voice equivalent of what 10DLC/TCR does for SMS.

**Vonage productizes this problem directly**: their platform advertises a "global Compliance Engine" that auto-adheres to shifting country-specific rules and registers sender IDs with local regulators on the customer's behalf, plus a self-service Global Sender ID Portal covering local numbers in 76 countries ([vonage.com/communications-apis/platform/compliance-engine](https://www.vonage.com/communications-apis/platform/compliance-engine/); confidence: search-snippet only, page blocked direct fetch).

---

## 2. Connecting this to "cloud-native registration systems... AI-driven review frameworks"

The LinkedIn profile phrase — *"designing data pipelines and AI-driven review frameworks to enhance regulatory accuracy and throughput"* — maps naturally onto a specific, describable system shape. **This is a plausible inferred architecture for a talking point, not a confirmed description of Vonage's actual internal system:**

**Problem**: Every brand/campaign/sender-ID/toll-free submission needs to be checked against carrier and regulatory rules (privacy policy language, opt-in evidence, sample message content, use-case category consistency) before forwarding to TCR/carriers — but pure manual review doesn't scale, and pure automation risks costly false approvals (carrier blocking, TCPA fines) or false rejections (customer churn, revenue loss).

**Plausible architecture**:
1. **Ingestion/pipeline layer**: registration submissions land via API/queue (Kafka fits — matches the profile's stated stack), get normalized into a canonical schema regardless of channel (SMS brand, campaign, toll-free, sender ID, voice attestation request).
2. **Rules engine pass**: deterministic checks first (required fields present, business registration number format valid, privacy policy URL reachable and contains required disclosure language) — cheap, fast, no AI needed, filters obvious pass/fail cases.
3. **AI/LLM classifier pass**: for the ambiguous middle (does this sample message match the declared use case? does this privacy policy actually cover SMS consent sharing? is this brand name suspiciously similar to a known abusive sender?), an LLM or ML classifier scores confidence.
4. **Confidence-threshold routing**: high-confidence pass → auto-approve; high-confidence fail → auto-reject with reason codes; **mid-confidence band → routed to human reviewer queue** — this triage pattern is the core value of "AI-driven review," not full automation.
5. **Audit trail**: every decision (rule-based or AI-assisted) needs an immutable record — what data was submitted, what the model scored, what threshold was applied, who (or what) made the final call — both for internal QA and because regulators/carriers can audit registration decisions after the fact.
6. **Feedback loop**: human reviewer overrides (agree/disagree with the model) get logged and periodically used to retrain/recalibrate the classifier and adjust confidence thresholds, closing the loop between automation and human judgment — this is the "improving throughput while maintaining regulatory accuracy" trade-off the profile alludes to.

If asked "how would you design a compliance review system," this shape (deterministic-rules-first, AI-in-the-loop-for-ambiguity, human-review-for-mid-confidence, immutable-audit-trail, feedback-driven-recalibration) is a strong, defensible answer regardless of whether it matches Vonage's actual implementation — frame it explicitly as *"a reasonable way I'd approach it"* rather than claiming inside knowledge.

---

## 3. Vonage + Ericsson: what's actually true

- Ericsson **completed its acquisition of Vonage** for **~$6.2 billion on July 21, 2022**, as part of a strategy to expand from mobile network infrastructure into enterprise CPaaS/UCaaS/CCaaS and to build a "Global Network Platform" exposing 5G/network capabilities to developers via Vonage's developer ecosystem. Vonage became "Business Area Global Communications Platform" within Ericsson and kept its brand name ([Ericsson press release, 2022-07-21](https://www.ericsson.com/en/press-releases/2022/7/ericsson-completes-acquisition-of-vonage)).
- The deal has **not gone smoothly financially**: Ericsson took a large impairment charge in 2023 (~SEK 32bn per reporting) and a further **SEK 11.4bn (~$1.1bn) non-cash impairment mainly related to Vonage in Q2 2024**, citing "lower anticipated market growth rates" ([Ericsson press release, 2024-07](https://www.ericsson.com/en/press-releases/2024/7/ericsson-announces-non-cash-impairment-charge-mainly-relating-to-vonage)). Reporting also cites a cumulative operating loss of roughly $450M across 2022–2025 under Ericsson, prompting a "revival"/turnaround plan reorienting toward enterprise-focused CPaaS and 5G network APIs rather than broader consumer/UCaaS use cases (Lightreading, confidence: search-snippet only).
- **Leadership just changed (July 2026)**: Christophe Van de Weyer (ex-Telesign/Proximus CEO, previously led Vonage's "Business Unit API") became the new Head of Global Communications Platform and Vonage CEO, succeeding Niklas Heuveldop ([Ericsson press release, 2026-07](https://www.ericsson.com/en/press-releases/2026/7/ericsson-announces-change-to-the-executive-team)).
- Despite the writedowns, Vonage is still shipping and marketing actively as "part of Ericsson" — e.g., expanding AWS Marketplace presence for Communications APIs/Network APIs/Contact Center, achieving SOC 2 Type II for Network APIs, and being named a Leader in the 2026 IDC MarketScape for Communications Engagement Platforms.

**How to reference this naturally if asked "what do you know about Vonage" (without overclaiming):**
1. *"Vonage's been part of Ericsson since the 2022 acquisition — I know Ericsson's been investing in it as the CPaaS/network-API layer for their broader 5G/Global Network Platform strategy, exposing telecom capabilities as developer-friendly APIs."*
2. *"I saw there's been some public reporting about Ericsson refocusing Vonage's strategy more toward enterprise and network APIs rather than broader consumer use cases — I'd be curious how that shift has shown up in day-to-day engineering priorities on your team."*
3. *"I know messaging/voice compliance — things like A2P 10DLC registration and STIR/SHAKEN for voice — is a big part of what a platform like Vonage has to solve for customers operating across different countries and carriers, which seems like a genuinely hard distributed-systems-plus-regulatory problem."*

Keep these light — they signal homework, not insider knowledge you don't have.

---

## 4. Smart questions to ask the interviewer

1. "I noticed Vonage has a global Compliance Engine for things like sender-ID registration and carrier rules — does the Journey Builder team ever need to be compliance-aware (e.g., respecting opt-out/consent state per channel), or is that fully abstracted away by another service?"
2. "For a workflow orchestration engine like Journey Builder, how do you handle a step that depends on an external, sometimes-slow API — like a carrier or registration status callback — without blocking the rest of the journey?"
3. "Given Ericsson's stated push toward network APIs and 5G-powered use cases, is Journey Builder expected to eventually orchestrate against network-quality signals (e.g., verified calling, number verification) in addition to messaging/voice channels?"
4. "How does the team think about multi-tenancy and rate limiting when a journey fans out across SMS, voice, and WhatsApp for the same customer — especially with carrier-side throttling being outside your control?"
5. "Since Jumper AI is focused on conversational commerce, how do you draw the line between conversation-state logic living in the AI/NLU layer versus the workflow orchestration layer itself?"
6. "Is there shared infrastructure/tooling (e.g., around Kafka, SQS, or observability) between the Journey Builder team and other Vonage platform teams, or is each product area fairly siloed post-acquisition?"
7. "With the recent leadership change and the reported strategic refocus under Ericsson, has that shifted priorities for backend teams — more toward reliability/cost efficiency, or still mostly feature velocity?"
8. "For a step in a journey that fails or times out, what's the retry/idempotency contract look like — is that something individual step handlers own, or is it a guarantee the orchestration engine provides centrally?"

---

**Sources cited inline above.** Several Vonage-specific pages (compliance-engine, sender-ID guide, STIR/SHAKEN attestation detail) returned 403 on direct fetch — those claims are marked "search-snippet-only confidence" in the underlying research and should be treated as directionally correct rather than verbatim-verified.

---

# New Tech Stack Backup Prep — Kubernetes, Terraform, GitHub Actions/CI-CD

Context: none of these three appear in the core Journey Builder JD, but a real Vonage Senior SWE's LinkedIn (registration systems for messaging/voice, compliance/regulatory automation team) confirms Kubernetes and Terraform are live tech in Vonage backend orgs, with GitHub Actions as the likely CI/CD layer. Treat this as **breadth insurance, not depth investment** — a Go engineer who owns a service is expected to reason about how their service behaves *inside* these systems, not to write Helm charts or debug etcd. Calibrate answers accordingly: "here's how my Go service needs to cooperate with this system" beats reciting platform-team trivia.

---

## 1. Kubernetes

### Why this matters for a backend engineer owning services end-to-end
You don't manage the cluster, but your Go binary runs *inside* it, and its behavior at startup/shutdown, its resource requests/limits, and its health-check endpoints directly determine whether deploys are zero-downtime, whether the autoscaler behaves sanely, and whether on-call gets paged. Interviewers testing this angle care most about: "does this candidate know how to make their own service a good citizen of the cluster and debug it when it isn't" — not cluster administration.

### Most likely interview questions

1. **What is a Pod, and why not just run containers directly?** [GeeksforGeeks]
   A Pod is the smallest deployable unit in Kubernetes — one or more tightly-coupled containers sharing network namespace/IP and storage volumes. It exists because some containers (e.g., app + sidecar) need to be scheduled, scaled, and networked together as one unit.

2. **Explain the Deployment → ReplicaSet → Pod ownership chain.** [techinterview.org]
   A Deployment declares desired state (image, replica count, update strategy) and owns a ReplicaSet, which owns and reconciles the actual Pods to match the desired count. Deployments manage rolling updates/rollbacks by creating new ReplicaSets and shifting traffic gradually.

3. **What's the difference between a Service and an Ingress?** [spacelift.io, techinterview.org]
   A Service is a stable virtual IP + label-selector-based L4 load balancer routing traffic to a set of Pods (ClusterIP/NodePort/LoadBalancer/Headless). Ingress is an L7 router (host/path-based HTTP routing) that typically sits in front of Services.

4. **Liveness vs Readiness vs Startup probes — what's the difference, and what should each check?** [kubernetes.io, medium.com, designgurus.io]
   Liveness answers "is the process alive/unstuck?" — failure triggers a container **restart**; keep it cheap and dependency-free (just process health) to avoid restart storms when a downstream dependency is slow. Readiness answers "should this pod receive traffic right now?" — failure **removes the pod from Service endpoints** without killing it; this is where you check DB/cache/broker connectivity and shutdown-draining state. Startup delays liveness checks for slow-booting apps. Soundbite: "liveness for recovery, readiness for routing."

5. **What causes CrashLoopBackOff, and how would you debug one?** [techinterview.org, oneuptime.com, GeeksforGeeks]
   It means a container is repeatedly failing and Kubernetes is restarting it with exponential backoff (up to 5 min). Debug sequence: `kubectl describe pod` (check Events, Last State, exit code) → `kubectl logs <pod> --previous` (logs from the already-dead instance, since the current container may not have started yet). Exit code 137 = SIGKILL (almost always OOMKilled); exit codes 1–2 usually mean application startup failure (bad config, missing env var/secret, panic on boot).

6. **What does an OOMKilled pod look like, and how do you fix it?** [oneuptime.com, sysdig.com]
   Confirm exit code 137 in pod status. Compare actual usage via `kubectl top pod` against the configured memory limit. Fix by either raising the limit based on observed P99 usage + ~20% headroom, or fixing an actual memory leak — don't just blindly raise the limit.

7. **Explain resource requests vs limits, and why CPU and memory behave differently when exceeded.** [sysdig.com, techinterview.org]
   Requests are the minimum reservation the scheduler uses for node placement/bin-packing (not enforced at runtime). Limits are hard ceilings. CPU is compressible — exceeding the limit causes throttling, not termination. Memory is non-compressible — exceeding the limit gets the container OOM-killed.

8. **What are QoS classes and how do they affect eviction?** [sysdig.com]
   Guaranteed (requests == limits) is evicted last; Burstable (requests < limits) is evicted based on how far over its request it is; BestEffort (no requests/limits set) is evicted first under node pressure.

9. **What's the difference between a ConfigMap and a Secret?** [cloudtruth.com, GeeksforGeeks]
   ConfigMap stores non-sensitive key-value config; Secret stores sensitive data (credentials, tokens, TLS certs). Interview gotcha: Secrets are **base64-encoded, not encrypted**, by default — encryption at rest requires enabling encryption providers/KMS integration or using something like Sealed Secrets/Vault.

10. **How does a rolling update work, and how do you roll back?** [medium.com/rackbrains, spacelift.io]
    A Deployment incrementally replaces old Pods with new ones; readiness probes gate the rollout — new Pods only receive traffic (and the rollout only proceeds) once they report ready, and old Pods are only terminated after enough new ones are healthy. Rollback: `kubectl rollout undo deployment/<name>`, which reverts to the prior ReplicaSet revision.

11. **What is a Horizontal Pod Autoscaler (HPA) and how does it decide to scale?** [sreschool.com, GeeksforGeeks]
    HPA scales replica count on a Deployment/StatefulSet based on observed CPU/memory or custom metrics (via metrics-server or Prometheus Adapter), re-evaluating on a default 15s cycle. Nuance: if you manually `kubectl scale` while HPA is active, HPA overrides your value on its next cycle — it's the source of truth once enabled. If metrics-server goes down, HPA freezes at the current replica count rather than scaling blind.

12. **What's a Pod Disruption Budget (PDB) and why would a backend engineer care?** [spacelift.io]
    A PDB caps how many pods of your app can be voluntarily disrupted at once (node drains, cluster upgrades), protecting availability during maintenance — relevant if your service has strict minimum-replica-for-correctness requirements.

13. **What happens to a Pod in a rolling deploy that fails its readiness probe?** [designgurus.io, medium.com/rackbrains]
    Kubernetes never routes traffic to it and the rollout stalls/fails rather than proceeding — this is a deliberate safety mechanism, not a bug, so a bad readiness check design (e.g., checking too much) can block deploys entirely.

14. **[LIKELY] Why might a container never receive SIGTERM even though Kubernetes sent it?**
    If the container's entrypoint is a shell script wrapping the real process rather than `exec`'ing it (or running as PID 1 without a proper init/signal-forwarder), the signal may never reach the app process — a common real-world gotcha for containerized Go binaries.

15. **[LIKELY] Namespace / ResourceQuota purpose?** [GeeksforGeeks]
    Namespaces logically partition a cluster (multi-tenant isolation, naming scope); ResourceQuota caps aggregate CPU/memory/object count per namespace to stop one team from starving others.

### Gotchas / trick questions
- **"Just increase the memory limit" is not automatically correct** — interviewers want you to distinguish "limit too low for legitimate usage" from "there's an actual leak"; jumping straight to raising the limit without checking `kubectl top` history is a red flag.
- **Liveness probes checking downstream dependencies** (DB, cache) is a classic anti-pattern — it causes cascading restarts when the *dependency*, not your app, is unhealthy. That check belongs in readiness.
- **Removal from Service endpoints and SIGTERM delivery are not perfectly synchronized** — a pod can still receive a request in the brief window right after entering `Terminating`. Don't stop serving instantly on signal receipt.
- **Secrets ≠ encrypted** — base64 is encoding, not encryption; this trips up many candidates.
- **HPA vs manual scaling conflict** — manually scaling a Deployment under active HPA is silently overwritten on the next reconcile.
- **`terminationGracePeriodSeconds` default is 30s**, not infinite — if your graceful shutdown logic (drain, close DB pool, etc.) takes longer, Kubernetes SIGKILLs you regardless.

### Go service graceful shutdown on Kubernetes (high-probability probe)
The expected orchestration order, cited across multiple sources [packagemain.tech, oneuptime.com, devopscube.com]:

1. Kubernetes marks the Pod `Terminating` and begins removing it from Service endpoints (in parallel with, not strictly after, sending the signal).
2. Optional `preStop` hook runs (can be used to add a deliberate delay so endpoint removal propagates before the app stops accepting connections).
3. SIGTERM is delivered to the container's PID 1 — **only if your process actually is PID 1 or the entrypoint properly forwards signals** (a shell-wrapped entrypoint can swallow it).
4. Your Go app should, on receiving SIGTERM:
   - **Immediately flip the readiness probe to "not ready"** — this is the step developers most often miss, and it's the coordination point interviewers probe for. Flip it *before* calling shutdown logic, since Service/iptables endpoint removal isn't instantaneous.
   - Optionally wait a short fixed delay (a few seconds) to let the readiness change propagate through kube-proxy/Service endpoints before actively refusing new work.
   - Call `http.Server.Shutdown(ctx)` to stop accepting new connections while letting in-flight requests **drain** to completion.
   - Close downstream resources last: DB connection pool, Kafka/SQS clients, etc.
5. All of this must complete within `terminationGracePeriodSeconds` (default 30s) — size your shutdown timeout context to fit comfortably inside it, or the container gets SIGKILLed mid-drain.

Idiomatic Go pattern: use `signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)` to get a cancellable context on signal, flip an atomic "ready" flag consumed by `/readyz`, then call `srv.Shutdown(ctx)` with a bounded timeout.

---

## 2. Terraform

### Why this matters for a backend engineer owning services end-to-end
Even if a platform team owns the Terraform repo, a service owner is commonly expected to add/modify resources for their own service (a new SQS queue, an RDS read replica, IAM permissions, a new ECS task def) via PR, and to reason about *why* a plan wants to destroy-and-recreate something before merging it. The interview bar here is "do you understand state and the plan/apply safety model," not "can you write a multi-cloud module library."

### Most likely interview questions

1. **What is the Terraform state file and why does it exist?** [DataCamp, GeeksforGeeks, Turing]
   `terraform.tfstate` is the single source of truth mapping your configuration to the real-world resources it manages, enabling Terraform to compute precise diffs on the next plan. It can contain sensitive data, so it needs to be stored securely.

2. **Why use a remote backend instead of local state?** [DataCamp, GeeksforGeeks]
   Remote backends (S3+DynamoDB for AWS, Terraform Cloud, GCS) give a team a shared, versioned, lockable, and optionally encrypted place for state, instead of one engineer's laptop holding the only copy.

3. **What is state locking and why does it matter?** [DataCamp, GeeksforGeeks, Turing]
   Locking prevents two people/processes from running Terraform against the same state simultaneously, which would otherwise cause races and state corruption. S3 backends historically use a DynamoDB table for locking; Terraform Cloud handles it natively. (Terraform 1.10+ also supports native S3 locking without DynamoDB, but DynamoDB is still the most commonly cited answer.)

4. **`terraform plan` vs `terraform apply` — why does the separation matter?** [DataCamp, GeeksforGeeks]
   `plan` is a read-only dry run comparing desired config vs current state and showing exact create/update/destroy actions; `apply` executes those changes. The separation exists so humans (or CI gates) can review a diff before anything destructive happens — never apply without reviewing plan output first.

5. **What is drift, and how do you detect/resolve it?** [DataCamp, GeeksforGeeks, oneuptime.com]
   Drift is divergence between real infrastructure and what's recorded in state/config, usually from manual console changes. Detect with `terraform plan` (or `plan -refresh-only` to see drift without proposing config changes); resolve by either reverting the manual change, or updating your Terraform config to match reality and re-applying.

6. **What's a module, and why use them?** [DataCamp, GeeksforGeeks, Turing]
   A module is a reusable, self-contained package of related resources (root module = your working directory; child modules invoked via `module` blocks) — reduces duplication and standardizes how resources are provisioned across environments/teams.

7. **What are workspaces, and how do they differ from separate environment directories?** [DataCamp, GeeksforGeeks, oneuptime.com]
   Workspaces let one configuration maintain multiple named state files (e.g., dev/staging) without duplicating code — good for lightweight/ephemeral environments. But all workspaces share the same config, and switching is error-prone (`terraform workspace select` can accidentally apply dev changes to prod). The more robust production pattern is separate directories/state per environment with shared modules and different variables.

8. **What are providers?** [DataCamp, Turing]
   Plugins that translate Terraform config into calls against a specific API (AWS, GCP, Kubernetes, etc.); `alias` lets you use multiple instances of the same provider (e.g., multi-region or multi-account).

9. **How do you prevent Terraform from accidentally destroying a critical resource (e.g., a production database)?** [GeeksforGeeks]
   Use a `lifecycle { prevent_destroy = true }` block; also review `plan` output carefully for unexpected `-/+` (destroy-and-recreate) on stateful resources, since some attribute changes force replacement ("ForceNew" behavior in the provider).

10. **What's `create_before_destroy` for?** [GeeksforGeeks]
    A lifecycle setting that creates the replacement resource before destroying the old one, reducing/eliminating downtime for resources that must be replaced rather than updated in place.

11. **How would you recover from a corrupted or lost state file?** [GeeksforGeeks, oneuptime.com]
    Restore a prior state snapshot from S3 bucket versioning (if using S3 backend), or reconstruct via `terraform import` for individual resources as a last resort. Manual hand-editing of the JSON state file is strongly discouraged — use `terraform state` subcommands instead.

12. **What does `terraform force-unlock` do, and when is it safe to use?** [GeeksforGeeks, oneuptime.com]
    Manually clears a stuck state lock (e.g., after a crashed run left an orphaned lock). Only safe after confirming no other Terraform process is genuinely still running — forcing an unlock during an active operation can corrupt state.

13. **[LIKELY] What's `terraform import` for?**
    Brings an already-existing, manually-created cloud resource under Terraform management by mapping it to a resource block in state, without recreating it.

14. **[LIKELY] What's the difference between a resource and a data source?**
    A `resource` block is something Terraform creates/manages/destroys; a `data` block is a read-only lookup of something that already exists (e.g., an existing VPC ID) that your config references but doesn't own.

15. **[LIKELY] How do you keep secrets out of state/config?**
    Mark variables `sensitive = true` (suppresses them in CLI output, though they still land in state in plaintext by default), pull actual secret values at runtime from AWS Secrets Manager/Vault rather than hardcoding them in `.tf` files, and restrict state file access via IAM/encrypted backend.

### Gotchas / trick questions
- **`terraform taint`/`untaint` are deprecated** (removed in 1.0+) — the modern equivalent is `terraform apply -replace=<resource>`. Mentioning the old commands as "current" is a small but real red flag.
- **Some resources are "synthetic"** and don't map 1:1 to a real cloud object (e.g., an `aws_volume_attachment` corresponds to zero standalone EC2 objects) — refactoring how a resource is *represented* in config (not its actual infra) can still force a destroy/recreate of something stateful. This is a classic "why did my plan want to destroy my database" trap.
- **Workspaces are not environment isolation** — they're commonly misunderstood as a full substitute for separate prod/dev state, but they share config and are easy to `select` into by mistake.
- **Marking a variable `sensitive = true` hides it from CLI/plan output but does not encrypt it in the state file** — the state itself still needs an encrypted/access-controlled backend.
- **`-target` flag bypasses full dependency graph evaluation** — useful for narrow fixes but should be used sparingly since it can leave your state inconsistent with what a full plan would produce.

### State file management in a team setting
- **Local backend (default)** stores state as a plain JSON file on disk — fine solo, unsafe for teams (no locking, no shared visibility, risk of loss).
- **Remote backend** (commonly S3 + DynamoDB for AWS shops) stores state centrally so the whole team/CI reads the same source of truth, with versioning (S3 bucket versioning) enabling rollback to a prior state snapshot if corruption occurs.
- **Locking** (via the DynamoDB table, or Terraform Cloud natively) prevents two concurrent `apply` runs — without it, two engineers or two CI jobs racing to modify the same resources can corrupt state or produce conflicting real-world changes.
- **Why it matters practically**: in a multi-engineer or CI-driven workflow, uncoordinated local state means engineer A's apply doesn't know about engineer B's just-applied change, so the next plan either silently reverts B's work or produces a dangerous diff. Remote state + locking + PR-gated `plan` review is the standard mitigation, often enforced via a tool like Atlantis that runs `plan` automatically on PRs and `apply` on approval/merge.

---

## 3. GitHub Actions / CI-CD

### Why this matters for a backend engineer owning services end-to-end
You are expected to read, and often modify, the pipeline that tests/builds/deploys *your own service* — adding a test stage, fixing a broken caching step, or understanding why a deploy didn't roll back automatically. This is squarely within a backend service-owner's remit, unlike deep Kubernetes/Terraform platform work.

### Most likely interview questions

1. **What's the structure of a GitHub Actions workflow?** [Medium/Atmaramani, Razorops]
   A YAML file in `.github/workflows/`, triggered by events (`push`, `pull_request`, `schedule`, `workflow_dispatch`), containing one or more **jobs**, each running on a **runner** (GitHub-hosted or self-hosted) and made up of sequential **steps** (individual commands or reusable actions).

2. **How do you run jobs in a specific order, or in parallel?** [Medium/Atmaramani]
   Jobs run in parallel by default; use `needs: [job_a]` to create a dependency so a job waits for another to succeed first — this is how you chain test → build → deploy.

3. **How are secrets handled?** [Medium/Atmaramani, Razorops, StepSecurity]
   Stored as repository/environment secrets in GitHub settings, referenced via `${{ secrets.NAME }}`, automatically redacted from logs. Best practice: least-privilege `GITHUB_TOKEN` permissions, environment-scoped secrets with required reviewers for prod deploys, and rotating secrets periodically.

4. **What's OIDC-based cloud auth and why is it preferred over static AWS keys in Actions?** [GitHub Docs]
   GitHub's OIDC provider issues a short-lived signed token identifying the specific workflow run; the cloud provider (AWS via an IAM role trust policy) validates it and issues a temporary, job-scoped credential that auto-expires — eliminating the need to store long-lived AWS access keys as GitHub secrets, reducing blast radius if leaked.

5. **What's a matrix build?** [Medium/Atmaramani, Razorops]
   Runs the same job across multiple configuration combinations (e.g., Go 1.21/1.22 × linux/darwin) in parallel, defined via `strategy.matrix`.

6. **Reusable workflows vs composite actions — what's the difference?** [dev.to/n3wt0n]
   A **reusable workflow** packages one or more jobs, invoked at the job level (`uses:` under a job), cannot be called from inside a job's steps, and cannot chain to another reusable workflow; it doesn't inherit the caller's env vars — everything must be passed via `inputs`/`secrets`. A **composite action** packages a sequence of steps, runs as a single step inside a job, inherits the caller job's environment automatically, and can nest up to 10 layers. Rule of thumb: reusable workflows standardize a whole pipeline across repos; composite actions share a reusable step sequence.

7. **How does dependency caching work (`actions/cache`)?** [GitHub Docs]
   Matches on an exact `key` first, then falls back to `restore-keys` (most-to-least specific partial matches); typically keyed with `hashFiles('go.sum')` so cache invalidates when dependencies change. Default 10GB cache storage per repo; entries unused for 7+ days auto-evict. PRs can't write to the default branch's cache scope.

8. **What deployment/rollback strategies would you use from a pipeline?** [NotHarshhaa/DevOps-Interview-Questions]
   Rolling (gradual instance replacement — native to K8s Deployments/ECS), blue-green (new version deployed alongside old, traffic flipped, rollback = flip back), canary (small-subset release first), and feature flags as a redeploy-free "off switch." Automated rollback can be triggered by post-deploy monitoring crossing an error-rate/latency threshold.

9. **How do you roll back a bad deployment on Kubernetes from CI?** [NotHarshhaa/DevOps-Interview-Questions]
   `kubectl rollout undo deployment/<name>` reverts to the previous ReplicaSet revision; for code-level rollback, `git revert` plus re-running the pipeline is the safer, auditable alternative to force-pushing history changes.

10. **How do you enforce a quality gate (tests must pass, coverage threshold, lint clean) before merge?** [Graphite]
    Run fast checks (unit tests, lint, coverage) as parallel jobs, then have a single downstream "gate" job read their outputs via `needs`, enforced through branch protection requiring that gate job to be green before merge is allowed.

11. **What's the typical flow for deploying a containerized Go service (build → registry → deploy)?** [Medium/madhuchilipi, aggregate CI/CD sources]
    Build the Go binary and Docker image, push to a registry (ECR/GHCR), then deploy — to ECS via a new task definition/service update, or to Kubernetes/EKS via `kubectl apply`/Helm/GitOps (e.g., ArgoCD). ECS is simpler for pure-Docker workloads with less operational overhead; EKS/K8s is more portable but more complex.

12. **[LIKELY] What's `GITHUB_TOKEN` and how does it differ from a PAT?**
    An auto-generated, workflow-scoped token with permissions limited to the repo and configurable per-workflow (`permissions:` block); safer default than a broadly-scoped personal access token, and it expires when the job ends.

13. **[LIKELY] How would you prevent a slow/hung job from blocking the pipeline indefinitely?**
    Set `timeout-minutes` on the job (GitHub's own default ceiling is 360 minutes, far too generous for most stages — teams typically cap around 10–30 min); use `continue-on-error` for genuinely non-blocking steps only.

14. **[LIKELY] How would you avoid wasting CI minutes on superseded pushes to the same PR?**
    Use a `concurrency` group keyed on the branch/PR ref with `cancel-in-progress: true`, so a new push cancels the previous in-flight run for that ref.

15. **[LIKELY] Why pin third-party actions to a commit SHA instead of a tag like `@v4`?** [StepSecurity]
    Tags can be moved/re-pointed by the action's maintainer (or an attacker who compromises their repo), silently changing what code runs in your pipeline with access to your secrets; pinning to a full commit SHA guarantees immutability (supply-chain hardening), often paired with Dependabot to manage SHA bumps.

### Gotchas / trick questions
- **Secrets in logs**: GitHub auto-redacts known secret values, but structured data (JSON/XML embedded in a secret) can leak partially — don't rely on redaction as your only safeguard.
- **Reusable workflows can't chain** to other reusable workflows, and don't inherit caller env vars — a common cause of "why isn't my env var set" bugs when refactoring pipelines.
- **PRs from forks can't write to the default branch's cache scope** and by default run with restricted token permissions — a frequent source of confusing "works on push, fails on PR" cache/permission issues.
- **`act` (local runner)** exists for testing workflows locally, but doesn't perfectly emulate GitHub-hosted runner environments — don't claim total parity.
- **No native blue-green/canary primitive in vanilla Kubernetes** — that requires a controller like Argo Rollouts; claiming "Kubernetes does canary out of the box" is a common overclaim to avoid.
- **Rollback is a safety net, not a substitute for a real pre-merge testing/quality-gate strategy** — interviewers may probe whether you'd lean on rollback instead of catching issues pre-merge.

### Realistic pipeline sketch: test → build → push image → deploy

```yaml
name: ci-cd
on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-go@<sha>
        with: { go-version: '1.22' }
      - uses: actions/cache@<sha>
        with:
          path: ~/go/pkg/mod
          key: go-${{ hashFiles('go.sum') }}
      - run: go vet ./...
      - run: go test ./... -race -coverprofile=coverage.out
      - run: go tool cover -func=coverage.out   # enforce coverage gate

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # for OIDC
      contents: read
    steps:
      - uses: actions/checkout@<sha>
      - uses: aws-actions/configure-aws-credentials@<sha>   # OIDC, no static keys
        with:
          role-to-assume: arn:aws:iam::<acct>:role/gha-deploy
          aws-region: eu-west-2
      - run: |
          docker build -t $ECR_REPO:${{ github.sha }} .
          docker push $ECR_REPO:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production   # gated by required reviewers
    steps:
      - name: Update ECS service / kubectl rollout
        run: |
          # e.g. aws ecs update-service --force-new-deployment
          # or: kubectl set image deployment/my-svc app=$ECR_REPO:${{ github.sha }}
```

Key points to be able to narrate verbally: `needs` chains the stages; the `test` job gates everything downstream; `build-and-push` only runs on `main` (PRs just get `test`); OIDC (`id-token: write`) avoids storing long-lived AWS credentials; `environment: production` enables a manual-approval gate before deploy; rollback in this setup is either `kubectl rollout undo` / ECS "roll back to previous task definition," or simply re-running the pipeline against a prior commit SHA's already-pushed image.
