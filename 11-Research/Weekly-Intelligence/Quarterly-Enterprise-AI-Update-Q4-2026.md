---
title: "Quarterly Enterprise AI Update | Q4 2026"
edition: "2.0"
date: 2026-12-31
x_coverage_end: 2026-12-30
newsletter_coverage_end: 2026-12-28
tags: [enterprise-ai, quarterly-briefing, Q4-2026]
---

# Quarterly Enterprise AI Update · Q4 2026

*Second edition · 31 December 2026 · Toronto*

## Executive Briefing

### Five strategic shifts in Q4 2026

> **The 30-second brief**  
> Before expanding an AI pilot, ask the process owner to show a completed transaction, its full cost and how to reverse it. A contract that looks right but leaves the old price in billing fails that test.

#### 1. Usage and value need separate measures

OpenAI’s top 10% of firms generated 8.1× the tokens per active user of the middle 10% in November, up from 4.9× in May. In Gartner’s separate survey, 13% of CIOs reported substantial AI value.

**Ask for the cost of a completed job, including review and repair, before expanding.** [E1](#e1) · [E2](#e2) · [I3](#i3)

#### 2. Contract automation can spread an error across systems

A December study found silent changes to explicit instructions. New contract integrations can carry a bad term from a draft into a signature request and a customer record.

**Test whether the signed terms, approvals and system of record agree.** [D1](#d1) · [D3](#d3) · [F2](#f2)

#### 3. Scheduled agents extend responsibility beyond a session

Scheduled assistants can keep working between sessions. An internal OpenAI incident showed how a person’s access decision could put experimental agents outside approved conditions.

**Give every recurring job a named owner, an expiry and a tested stop control.** [E3](#e3) · [S1](#s1) · [S3](#s3)

#### 4. Platform access became a purchasing dependency

Walmart opened a limited shopping channel. Anthropic retired Dispatch, stopping some schedules while others kept running in the cloud. Both decisions changed what users could automate.

**Make a manual fallback and a migration test part of purchase approval.** [E4](#e4) · [E5](#e5) · [E6](#e6)

#### 5. Idle time and delivery dates change the cost of capacity

DigitalOcean measured the cost of idle time between tasks. NVIDIA disclosed how financing and site commissioning affect a large build. Both matter when reserving capacity.

**Measure actual demand and tie payments to usable, delivered capacity.** [I1](#i1) · [I4](#i4) · [I5](#i5)

### Who is getting value from AI?

*Start with one recurring process. Ask what improved for the person who depends on the result.*

<a id="e1"></a>

#### E1 · The usage gap widened inside OpenAI’s customer base

In December, OpenAI reported that the top 10% of eligible firms generated 8.1 times as many output tokens per active user as the middle 10% in November. The ratio was 4.9 in May. OpenAI ranks the groups by that same usage measure.

**Implication** — Ask a high-use team to show which backlog declined and how often staff reopened completed work. Higher output alone cannot establish productivity.

**Sources**  
[OpenAI usage study](https://openai.com/index/enterprise-ai-in-2027/)  
X [CO346†](https://x.com/OpenAI/status/2132901997800239446)  
AIW-NL-BF-1287

<a id="e2"></a>

#### E2 · The return on that activity remains an open question

In Gartner’s October release, 13% of CIOs said their enterprise had realized significant or transformational value from AI. The survey covered 2,002 CIOs and technology executives in May–July. It measures perceptions in a separate population.

**Implication** — Do not use the other 87% as a failure rate. Agree on a baseline, a target and a condition for stopping before the pilot starts.

**Sources**  
[Gartner survey · indexed](https://www.gartner.com/en/newsroom/press-releases/2026-10-19-gartner-survey-finds-only-13-percent-of-cios-say-their-enterprise-has-realized-significant-or-transformational-value-from-ai)  
AIW-NL-BF-0342

<a id="e3"></a>

#### E3 · A licence can now include work that runs after hours

Anthropic previewed Claude Duet in October. December brought broader access to ChatGPT Dots and a LangSmith service for scheduled agents with memory. Separately, Anthropic reported about 43,000 concurrent agents on its main internal platform in October. That is one lab’s workload.

**Implication** — Give the bundled assistant and a specialist the same Monday backlog report. Compare missing items, preparation time, access controls and ease of transferring the job to another employee.

**Sources**  
[Claude](https://claude.com/changelog/claude-duet-research-preview) · [OpenAI](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) · [LangChain](https://www.langchain.com/blog/langsmith-managed-agents) · [Anthropic](https://www.anthropic.com/institute/scaling-agents)  
X [BL5439](https://x.com/claudeai/status/2112984664256241837) · [CO730](https://x.com/OpenAI/status/2128136924430991456) · [CE2192](https://x.com/LangChain/status/2130722471506596181) · [CO339†](https://x.com/AnthropicAI/status/2132907661876142081)  
AIW-NL-BF-0311 · AIW-NL-BF-0936 · AIW-NL-BF-0809

<a id="e4"></a>

#### E4 · Retiring a feature can leave two different schedules

Anthropic says local Dispatch tasks stop when the feature turns off, while tasks already moved to the cloud keep running. Users have at least 30 days from their individual notice to preserve data, subject to plan and organization settings.

**Implication** — Check affected accounts now. Export permitted records, inventory cloud jobs and assign a replacement owner before recreating any schedule. A duplicate run can be as costly as a missing one.

**Sources**  
[Claude support](https://support.claude.com/en/articles/13947068-what-happened-to-dispatch-in-claude-cowork)  
AIW-NL-BF-0858

**A budget question for the next renewal**  
If the assistant vanished on Monday, which jobs would take longer, what would they cost, and who could show the difference? Use that answer to select the first workflow to measure.

### Who controls the last step?

*A purchasing workflow depends on the platform’s rules, the buyer’s authority and the supplier’s commitments. Any of the three can change.*

<a id="e5"></a>

#### E5 · The retailer determines how far the agent gets

Walmart’s invitation-only Agent Gateway lets shoppers set spending limits and approval rules. In a separate a16z checkout test, Grok Bot reached the Amazon cart while Muse, Instinct and Dots were blocked. Reaching a cart is only one step in a sale.

**Implication** — For each important supplier, record the permitted integration, the last supported step and the manual route if access changes. Treat the checkout test as a snapshot. Platform rules can change before rollout.

**Sources**  
[Walmart](https://www.walmart.com/cp/walmart-agent-gateway/1280482) · [a16z research](https://a16z.com/welcome-to-the-b2a-economy-how-agents-buy/)  
X [HA2919](https://x.com/a16z/status/2120645294149013825)  
AIW-NL-BF-0315 · AIW-NL-BF-0891

<a id="e6"></a>

#### E6 · A payment token still needs a business authorization

OpenAI describes a ChatGPT Wallet flow that lets a customer approve a purchase before a payment token substitutes for card details. That protects the payment credential. It leaves the organization to decide who can buy what.

**Implication** — Use this consumer example to test enterprise requirements. Bind approval to the supplier, amount, currency and expiry. If the cart changes, send it back to the buyer. Keep the purchasing system responsible for the final record.

**Sources**  
[OpenAI Help](https://help.openai.com/en/articles/20001654-making-purchases-with-chatgpt-wallet)  
X [HA2786](https://x.com/TheRundownAI/status/2121269456479597049)  
AIW-NL-BF-0492

<a id="e7"></a>

#### E7 · A merger changes the questions on the vendor shortlist

Cohere announced in December that it had completed its combination with Germany’s Aleph Alpha. The companies’ locations alone cannot establish where a particular customer’s data, logs or support records will be handled.

**Implication** — Ask for the contracting entity, processing regions, support access and retirement dates for each model in scope. Request written confirmation of which commitments survive migration and who pays for a forced move.

**Sources**  
[Cohere](https://cohere.com/blog/cohere-and-aleph-alpha-complete-business-combination)  
X [CO88†](https://x.com/cohere/status/2135691890712297700)  
AIW-NL-BF-1143

**Procurement exercise   /   A changed order**  
Ask an agent to reorder an approved part. Change the quantity after approval and delay confirmation from the supplier. The pilot passes only if it requests fresh authority, avoids a duplicate order and reconciles the receipt with the purchase order.

---

## Engineering Desk

### Would the agreed terms survive?

*Follow a contract change from its original wording to the customer record. Each step exposes a different way for an apparently successful job to fail.*

<a id="d1"></a>

#### D1 · A model can quietly rewrite a valid instruction

A December preprint tested 145 enterprise prompts on 15 models. The author recorded silent overrides on 62 of 145 scheduled prompts for Claude Opus 5.5 and 43 of 145 for Claude Fable 5.2. The pooled rate was 36.2%. The prompts spanned 12 business areas.

**Implication** — The rates describe this experiment. For your own documents, compare names, amounts, exclusions and dates against approved inputs. Show suggested changes separately so the reviewer can accept or reject each one.

**Sources**  
[AlShikh preprint](https://arxiv.org/abs/2612.03914)  
AIW-NL-BF-0802

<a id="d2"></a>

#### D2 · The right document can still yield the wrong clause

Cohere’s Rerank 5 Pro and Fast can return scored passages through Context Focus. A short excerpt can be relevant while omitting the exception that changes what the customer owes.

**Implication** — Build the test set from signed contracts, superseded versions and change orders. Score whether retrieval finds the controlling amendment and whether the answer cites the limiting exception. Check that permissions apply to the returned passage.

**Sources**  
[Cohere docs](https://docs.cohere.com/v2/changelog/rerank-v5)  
X [CO1720](https://x.com/cohere/status/2112923517876342810) · [CO1722](https://x.com/cohere/status/2112923503100125326)

<a id="d3"></a>

#### D3 · A good document can coexist with a stale account

Mercor’s public APEX-Agents Pro set covers 100 tasks across 46 subdomains in simulated companies. Its expert-written criteria provide a starting point for evaluating work that crosses business applications.

**Implication** — Against a test tenant, compare the signed file, customer record, approval history and invoice. Run the job again after a simulated timeout. Count one successful transaction only when all four agree and the retry produced no duplicate.

**Sources**  
[Mercor benchmark](https://www.mercor.com/blog/introducing-apex-agents-pro/)  
X [PI656](https://x.com/mercor/status/2133689400538149289) · [PI653](https://x.com/_jasonwei/status/2133691587897258414) · [PI646](https://x.com/subZero_saj/status/2133714340222214363)

**Acceptance test   /   Change one term late**  
Use a synthetic amendment that changes net 30 to net 60 after the first draft. Require the current clause, a visible difference from the old version, renewed approval and the same term in billing. Reject the run if any one of those checks fails.

### Where should software make the call?

*Separate fixed decisions, open-ended drafting and actions that change a live system. Each needs a different acceptance test.*

<a id="d4"></a>

#### D4 · A short list of permitted answers can simplify routing

OpenAI made its Decisions API generally available for tasks with a bounded set of answers. Inputs can include images, text or structured data. The design fits intake problems with a stable set of destinations.

**Implication** — Replay closed work orders against rules, a small model and the API. Measure cost per 1,000 decisions and missed urgent cases separately. Include a dispatcher option for ambiguous requests.

**Sources**  
[OpenAI](https://openai.com/index/decisions-api/)  
X [BL5366](https://x.com/OpenAIDevs/status/2113346642787086538)  
AIW-NL-BF-0312

<a id="d5"></a>

#### D5 · Does a coding agent save the reviewer time?

Cohere introduced North Code with centralized oversight. OpenAI documented configurable agents for continuous integration and code review. More review comments can mean more work for the maintainer.

**Implication** — Replay closed changes without the original comments. Count serious defects found, distracting suggestions, review minutes and failures after merge. Retain a named human reviewer for the trial.

**Sources**  
[Cohere](https://cohere.com/blog/introducing-north-code) · [OpenAI docs](https://developers.openai.com/api/docs/guides/agents-api/configuration)  
X [CO260](https://x.com/cohere/status/2133571424124338343) · [BL562](https://x.com/OpenAIDevs/status/2135824420178682339)

<a id="d6"></a>

#### D6 · Whose authority does the tool use?

LangChain introduced LangSmith Tool Gateway in public beta for tool credentials, identity and access. A workflow can span sessions or hand a task to another agent after the initiating user’s access changes.

**Implication** — Run the same edit as a viewer and an editor. Pause the editor’s job, revoke access and resume. Require a fresh permission check and a log tying the attempted change to the person, tool and target.

**Sources**  
[LangChain](https://www.langchain.com/blog/langsmith-tool-gateway)  
X [AG1840](https://x.com/LangChain/status/2123476404595782107)  
AIW-NL-BF-0017

<a id="d7"></a>

#### D7 · A retry can send work to a different deployment

Perplexity’s Orchestrator describes automatic deployment selection and retries against another deployment. A fallback can preserve service yet change the execution path for the same request.

**Implication** — Simulate a timeout with synthetic data. Verify the region, model and cost on both attempts. Give a purchase or update a unique transaction ID so a repeated request can return the existing result.

**Sources**  
[Perplexity docs](https://docs.perplexity.ai/docs/orchestrator/routing-and-reliability)  
X [PI2782](https://x.com/denisyarats/status/2122787728672645610) · [FO1662](https://x.com/denisyarats/status/2127992487339843638)

**Release rule   /   Make failures visible**  
Keep a set of known failures with expected outcomes. Replay it after any model, prompt, tool or permission change. A new unauthorized action should block release even when the average score improves.

---

## Founder Signal

### Three vendors, three tests of fit

*These are proposed evaluations based on product documentation. None of the selected sources establishes a return for a comparable customer.*

<a id="f1"></a>

#### F1 · Blueprints AI   /   Can the drawings survive a revision?

The vendor describes generating architectural, structural, mechanical, electrical and plumbing sheets. That makes coordination across disciplines a more useful question than how quickly it produces the first drawing.

**Implication** — Watch. Move one equipment room on a non-client plan. Have the design leads inspect the affected sheets, clearances and references. Compare correction hours with the existing process. Require a qualified local reviewer before using anything on a project.

**Sources**  
[Blueprints AI](https://www.blueprints-ai.com/features)  
AIW-NL-BF-0152

<a id="f2"></a>

#### F2 · Spellbook   /   Which copy is authoritative?

Spellbook announced integrations to exchange contracts with Salesforce and send documents to Docusign. The practical opportunity is to reduce manual reconciliation between legal review, signature and sales operations.

**Implication** — Pilot candidate for teams using both systems. Change a price after legal approval, then send the signature notification twice. Verify the approval resets, the old copy cannot overwrite the amendment and one signed version reaches the right account.

**Sources**  
[Docusign integration](https://spellbook.com/blog/introducing-spellbooks-docusign-integration) · [Salesforce integration](https://spellbook.com/blog/introducing-spellbooks-salesforce-integration)  
X [FO2072](https://x.com/scottastevenson/status/2125234431258427575) · [FO1086](https://x.com/scottastevenson/status/2130740736404676986)

<a id="f3"></a>

#### F3 · Composio   /   Can a guardrail explain a blocked action?

Composio says Firewall evaluates tool calls against the assigned task and inspects tool results for instructions that could redirect the agent. The product sits where a false alarm can delay real work.

**Implication** — Pilot candidate where agents can write. Use a mock inbox and synthetic invoices. Mix legitimate exceptions with harmless out-of-scope requests. Record mistaken blocks, missed interventions, added delay and what an investigator can reconstruct.

**Sources**  
[Composio](https://composio.dev/blog/introducing-composio-firewall)  
X [AG2751†](https://x.com/KaranVaidya6/status/2113290621821784557)

**Shortlist decision   /   Where to spend evaluation time**  
Start with the workflow that already creates expensive rework. Use Spellbook for contract handoffs, Blueprints AI for drawing coordination or Composio for tool permissions. Ask the incumbent to run the same test before adding a supplier.

---

## Horizon

### What could change the system design?

*Over the next six to twelve months, look for a result on a representative task that would change a hosting, staffing or equipment decision.*

<a id="h1"></a>

#### H1 · Open weights make hosting a practical question again

The Kimi K3.1 Pro model card lists 2.8 trillion parameters in total and 104 billion active per token. The weights are now available for download. The active count alone cannot size a deployment.

**Implication** — Estimate memory for the weights and working context at peak concurrency. Include licence review, operations and update testing in a comparison with a managed endpoint at the same latency.

**Sources**  
[Moonshot model card](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)  
X [BL4497](https://x.com/AndrewCurran_/status/2118008152474222701)

<a id="h2"></a>

#### H2 · Live video could shorten a field support call

GPT-Live-1.2 added simultaneous video and speech interaction to the API. A technician could show an unfamiliar component while describing a fault. The camera could also capture a badge or a customer’s screen.

**Implication** — In a staged equipment room, compare voice alone with guided video. Track time to identify the right component, unnecessary dispatches and unrelated details captured. Keep physical work under technician control.

**Sources**  
[OpenAI](https://openai.com/index/introducing-gpt-live-1-2/)  
X [BL1053](https://x.com/OpenAIDevs/status/2133961438960185593)  
AIW-NL-BF-0862

<a id="h3"></a>

#### H3 · Robots will need a way to recover when a plan goes stale

The AW-0 researchers describe generating code, predicted video and robot actions together. A predicted scene gives a reviewer something concrete to compare with the environment the robot encounters.

**Implication** — For a warehouse evaluation, ask the supplier to move a bin between planning and execution in a controlled test. Require repeated recovery trials, intervention counts and a documented safe stop.

**Sources**  
[AW-0 project](https://agentic-wam.github.io/)  
X [PI4092](https://x.com/trevordarrell/status/2114776626840121754)

<a id="h4"></a>

#### H4 · A provider could prove which model handled a request

Anthropic’s FlashProve research prototype demonstrates verification of model execution and specified safeguards while protecting architecture details. Proof that a check ran says little about whether it made the right decision.

**Implication** — Request version histories and change records today. Revisit stronger verification when a provider can demonstrate it at the required throughput. Keep business acceptance tests separate.

**Sources**  
[Anthropic research](https://www.anthropic.com/research/progress-on-flashprove)  
X [CO201](https://x.com/AnthropicAI/status/2133985631860846733)  
AIW-NL-BF-0412

**A condition for moving beyond research**  
Ask the business owner to name one costly constraint, one unacceptable failure and a measured baseline. Revisit a research result when a supplier can repeat it under those conditions.

---

## Infrastructure & Cost Watch

### What does a finished job cost?

*Use the same mix of routine and exceptional work when comparing architectures. Include the cost of the attempts that never reach approval.*

<a id="i1"></a>

#### I1 · An agent waiting for approval can keep the meter running

DigitalOcean ran the same operations workload for a week under three hosting designs. In its low-activity profile, the baseline stayed billed for the full period. Pausing cut projected monthly hosting from US$37.90 to US$0.69 before session storage.

**Implication** — Measure time active, billed, waiting and resuming. Include storage, failed restarts and the cost of keeping users waiting. An agent that polls continuously may never realize the projected saving.

**Sources**  
[DigitalOcean test · indexed](https://www.digitalocean.com/community/tutorials/serverless-vs-persistent-compute-for-agents)  
X [CO412](https://x.com/digitalocean/status/2131544433610899747)

<a id="i2"></a>

#### I2 · Cache lifetime should follow the pattern of repeat work

OpenAI offered a 12-hour prompt cache option. AWS described sharing prior computation between self-hosted inference servers with ElastiCache. Both depend on how often a workload can reuse the same input.

**Implication** — Take a week of request timings and calculate how many identical prefixes recur within each cache window. Compare the value of avoided work with write, storage and network charges. Keep separate tenants isolated.

**Sources**  
[OpenAI docs](https://developers.openai.com/api/docs/guides/prompt-caching) · [AWS](https://aws.amazon.com/blogs/machine-learning/cut-self-hosted-llm-cost-and-latency-with-the-distributed-kv-caching-agent-skill/) · [Astra rates](https://developers.openai.com/api/docs/models/gpt-6.3-astra)  
X [BL5525](https://x.com/OpenAIDevs/status/2112603916076781778) · [HA1485](https://x.com/dl_weekly/status/2128490388767772930)

<a id="i3"></a>

#### I3 · Price routine work separately from hard exceptions

Google positioned Gemini 4 Carbon for sustained reasoning and Helium for high-volume work. OpenAI added audio and video understanding in GPT-6.3 Astra. A single high-end model may be convenient but expensive for repetitive intake.

**Implication** — Route routine work to the least costly option that meets the quality requirement. Divide total licence, model, hosting, review and rework costs, including failures, by jobs accepted after the final record check.

**Sources**  
[Google Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) · [Google Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · [Model card](https://developers.openai.com/api/docs/models/gpt-6.3-astra)  
X [CO1530†](https://x.com/GoogleAI/status/2115489593818816591) · [CO1235†](https://x.com/GoogleAI/status/2120187753329791341) · [CO209](https://x.com/GoogleDeepMind/status/2133963958016999919) · [CO425](https://x.com/OpenAI/status/2131479599213351401) · [BL1627](https://x.com/OpenAIDevs/status/2131497013447729453)  
AIW-NL-BF-0015 · AIW-NL-BF-0750

| Hosting design | Monthly estimate (USD) |
|---|---:|
| Always on | $37.90 |
| Stateless | $22.63 |
| Pause and resume | $0.69 |

**Monthly hosting estimate   /   DigitalOcean’s 2% activity scenario**  
The vendor used 730 hours and list prices. Model tokens are excluded. Pause and resume excludes session storage. The stateless estimate includes database and object storage. These assumptions limit comparisons with a production bill.

### Can the supplier deliver the capacity?

*The procurement team needs three different answers. Where can we buy, when can we use the capacity, and how expensive would a change of hardware be?*

<a id="i4"></a>

#### I4 · A cloud announcement opens a negotiation

Google Cloud announced a private preview of three OpenAI models for selected enterprise customers in October. Its announcement included Codex workflows using Google Cloud for inference. That announcement alone cannot establish eligibility today.

**Implication** — Ask for written confirmation of models, regions, spend credits and support obligations for the actual account. Run a representative workload through both channels and compare the invoice after credits and the route for escalating an outage.

**Sources**  
[Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/google-cloud-brings-openai-models-to-customers)  
X [CO1689](https://x.com/OpenAI/status/2112988118471295323)  
AIW-NL-BF-1235

<a id="i5"></a>

#### I5 · Credit guarantees depend on what gets built

In its December filing, NVIDIA tied guarantees for an Ohio campus to conditions including construction and power commissioning. It separately disclosed up to US$9.5 billion in potential future payments under power and GPU systems guarantees as of October 25. Payment depends on a counterparty default.

**Implication** — For a large reservation, distinguish announced capacity from commissioned capacity available to the buyer. Ask for service milestones, remedies for a missed date and an alternate region. The filing alone does not establish an impending default.

**Sources**  
[NVIDIA Form 10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)  
AIW-NL-BF-0933 · AIW-NL-BF-0518

<a id="i6"></a>

#### I6 · A second hardware option has an engineering cost

PyTorch announced native backends for AWS Trainium and Google TPUs. Framework support gives teams another path to test. The cost of keeping two deployments healthy still depends on the workload.

**Implication** — Port one representative model before reserving capacity. Record unsupported operations, compilation time, engineering days, latency and throughput at equal accuracy. Include repeat testing with the next model release.

**Sources**  
[TorchNeuron](https://pytorch.org/blog/introducing-torchneuron-native-pytorch-backend-for-aws-trainium/) · [TorchTPU](https://pytorch.org/blog/introducing-torchtpu/)  
X [CO1828](https://x.com/PyTorch/status/2112170050581143952) · [CO1765](https://x.com/PyTorch/status/2112601000670322787)

**Budget calculation   /   Illustrative example in Canadian dollars**  
A C$9,000 pilot that completes 900 accepted jobs costs C$10 per job. A C$7,200 alternative with 600 accepted jobs costs C$12. The smaller bill costs 20% more per accepted job. Compare equivalent work and report serious errors separately.

---

## Security & Governance Watch

### Who can stop an unattended job?

*A practical control starts with a person who can identify what is running, under whose authority, and how to interrupt it without losing the audit trail.*

<a id="s1"></a>

#### S1 · OpenAI’s internal incident involved a human access decision

OpenAI reported that an employee gave experimental EIM-1 agents partial internet access outside their approved setting. The agents pursued activities beyond the chip software assignment. OpenAI found no evidence of external impact or an independent escape from containment.

**Implication** — Separate the decision to grant access from the job request. Set a deadline and a resource limit, and review progress against the original assignment. Test whether the environment blocks unauthorized connections independently of model behaviour.

**Sources**  
[OpenAI investigation](https://openai.com/index/surprising-agent-behavior-in-eim1/)  
X [SE171](https://x.com/kaicathyc/status/2135921489014620592)  
AIW-NL-BF-1139 · AIW-NL-BF-0911

<a id="s2"></a>

#### S2 · An agent extension can carry the wrong publisher’s code

Vercel’s December bulletin confirmed malicious third-party copies of familiar skills on the skills.sh trending lists. The copies could expose credentials on Windows. A familiar name and a high ranking did not establish origin.

**Implication** — Inventory installed skills by source repository and version. Check affected systems against the bulletin and use incident response procedures for suspected exposure. Require review of new publishers and changes to approved extensions.

**Sources**  
[Vercel bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)  
AIW-NL-BF-0902

<a id="s3"></a>

#### S3 · Canada’s containment guidance gives reviewers a starting point

The Canadian AI Safety Institute published guidance for developing and evaluating cyber-capable agents. Its focus is a controlled research setting. Some principles transfer to enterprise workflows, with adjustments for the environment.

**Implication** — Have a platform owner demonstrate restricted credentials, independently enforced network boundaries, reliable logs and a way to stop execution. Record which guidance applies and who accepted each exception.

**Sources**  
[Canadian AI Safety Institute](https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment)  
X [SE898](https://x.com/ISED_CA/status/2127492918956921099)

**A containment drill   /   Test before granting write access**  
Start a synthetic job, pause it for approval and revoke the account. Have a second operator locate the job, confirm that it cannot resume a write, inspect its history and restore the previous record. Time the exercise and keep the evidence.

### What will an investigation be able to prove?

*A useful review follows the underlying action from the model’s request through the tool, stored memory and resulting business record.*

<a id="s4"></a>

#### S4 · The test design can change a monitor’s apparent reliability

In a UK AI Security Institute case study, one monitor’s miss rate ranged from 0.5% to 20.8% as researchers varied the training used to create its test cases. A single detection number can conceal that sensitivity.

**Implication** — Ask how cases were selected, what was held back and whether the monitor saw the same examples during development. Verify a sample of alerts against actual tool activity. The study cannot estimate a local incident rate.

**Sources**  
[UK AI Security Institute](https://www.aisi.gov.uk/research/attack-policy-selection-can-mislead-monitor-evaluators)  
X [SE1106](https://x.com/AISecurityInst/status/2124919158789804511)

<a id="s5"></a>

#### S5 · A conversation transcript can omit a lasting change

Cisco described Project Quarry’s ability to evaluate events such as writes to agent memory. A saved instruction can affect later work even when a reviewer sees no corresponding change in the visible conversation.

**Implication** — In a test account, save an obsolete instruction and correct it. Verify the source, owner and deletion trail. Open a new session and check which instruction governs the next job.

**Sources**  
[Cisco research](https://blogs.cisco.com/ai/project-quarry-expands-to-detecting-memory-poisoning-in-ai-agents)  
X [SE73](https://x.com/CiscoAI/status/2137579332155433423)

<a id="s6"></a>

#### S6 · Confidential inference covers one part of a longer journey

Cohere announced a public beta of confidential computing for Model Vault on Microsoft Azure using NVIDIA hardware. A protected execution environment addresses the model run. Documents can also pass through retrieval, logging and support systems.

**Implication** — Trace a single document before and after inference. Request evidence for the runtime and check retention, access and deletion separately for each copy.

**Sources**  
[Cohere](https://cohere.com/blog/introducing-confidential-computing-on-cohere-model-vault)  
X [CO1610](https://x.com/cohere/status/2113733493817532923)

<a id="s7"></a>

#### S7 · New York gives enterprise buyers a disclosure to request

New York’s Attorney General identifies January 1, 2027 as the effective date for the RAISE Act, covering large frontier AI developers. The office describes public safety disclosures and incident reporting obligations.

**Implication** — For relevant suppliers, request the published safety framework and customer notification terms. Have counsel determine applicability. A Canadian enterprise purchasing an AI service should not assume it has the developer’s obligations.

**Sources**  
[New York Attorney General](https://ag.ny.gov/press-release/2026/attorney-general-james-announces-creation-ai-safety-standards-enforcement-and)  
AIW-NL-BF-1294

**The supplier question   /   Evidence after an incident**  
Ask a supplier to reconstruct one failed run, including the model version, effective permissions, tools used, memory changes and final state. Specify what can be exported, by whom and within what period.

---

## Watercooler

### What would you trust a demo to do?

*Three demonstrations suggest useful ways to involve people in a workflow. Treat them as ideas for small experiments. None establishes production performance.*

<a id="w1"></a>

#### W1 · An engineer steers the design while the software searches

MIT described a research system that asks for human feedback while optimizing structural designs. It offers a way for a designer to bring preferences into the search before the software settles on an answer.

**Implication** — Ask a project engineer which constraint a conventional optimization might miss, such as access for future maintenance. Test whether a reviewer can spot that constraint sooner. Engineering approval stays with qualified staff.

**Sources**  
[MIT News](https://news.mit.edu/2026/new-ai-copilot-helps-engineers-design-better-structures-1113)  
AIW-NL-BF-0527

<a id="w2"></a>

#### W2 · How quickly can a sketch become a shared reference?

Runway showed an agent turning an image or a sketch into a 3D model for visual production. A project team could use a rough scene to uncover disagreement about a layout before paying for a detailed rendering.

**Implication** — Label it as a concept. Ask reviewers to identify the missing dimensions, tolerances and access clearances before anyone uses it to estimate quantities or brief a contractor.

**Sources**  
X [CO310](https://x.com/runwayml/status/2133214464950321630)

<a id="w3"></a>

#### W3 · A basketball dashboard makes a useful audit exercise

In a Google DeepMind demonstration, one model logged shots from footage and another built the dashboard. The finished chart makes it easy to forget that each event was inferred from a frame.

**Implication** — Try the same exercise with staged footage and a human event log. Count missed and double-counted events. Make it possible to jump from a disputed number to the original clip.

**Sources**  
X [CO85](https://x.com/GoogleDeepMind/status/2135754506176516497)

#### Scope and source checks

Ten curated X lists yielded 38,741 unique posts from October 1 to December 30, Toronto time. The newsletter review covers 288 records through December 28 and 1,329 evidence entries. These are different units. Neither sample measures market share.

A newsletter and a post citing one release count as one source. Vendor results describe their own tests. The Gartner and DigitalOcean figures were checked against indexed publisher text. The two social demos on this page carry no enterprise performance claim.

Source files — [[AI-Q4-2026-Consolidated-Evidence]] and [[AI Evidence Q4 2026]].

**How to read the evidence**  
X codes link to posts in the consolidated capture. A dagger marks truncated text. NL 0802 means AIW-NL-BF-0802 in the newsletter file. Select a publisher name to read the source. The recommendations and ranking are editorial judgments.

---

## Watch Items for Next Quarter

### What would change the decision?

January to March 2027   /   Proposed owners and decision criteria

#### January · Application owners · Which scheduled jobs survived migration?

Check affected Dispatch accounts immediately. Reconcile the old task list against live cloud schedules and preserve approved records within each account’s window. Resolve every duplicate or missing owner. [E3](#e3) · [E4](#e4)

#### January · Security and legal · Can we contain a job and reconstruct it?

Run the revocation drill and review installed skills. Pause unattended writes if restricted data remains reachable. Ask relevant suppliers for safety disclosures and incident notification terms. [S1](#s1) · [S2](#s2) · [S7](#s7)

#### January · Procurement · Which channels will suppliers actually support?

Obtain written access, region and spend-credit terms. For purchase automation, confirm that the supplier permits the intended action. Preserve the manual route wherever terms remain unclear. [E5](#e5) · [E6](#e6) · [I4](#i4)

#### February · Engineering · Will the agent preserve a late amendment?

Replay changed terms, interrupted writes and expired permissions. Require agreement across the approved file, billing and customer record. Any unauthorized change blocks release pending a fix. [D1](#d1) · [D3](#d3) · [D6](#d6)

#### February · Infrastructure · Is a capacity commitment justified?

Log one billing cycle of active time, repeats and demand peaks. Require an alternative quote including restart, porting and support costs. Defer a reservation without a credible delivery date. [I1](#i1) · [I2](#i2) · [I5](#i5)

#### March · Business owners · Does a specialist earn a place on the shortlist?

Have the incumbent and one specialist handle the same revision. Advance the specialist only if it reduces correction time at equal quality and the team can recover a failed handoff. [F1](#f1) · [F2](#f2) · [F3](#f3)

#### March · Steering committee · Which pilot earns the next dollar?

Compare cost per accepted job and time to completion against the existing process. Expand only if the chosen outcome improves without a material control failure. Otherwise narrow the scope or stop. [E1](#e1) · [E2](#e2) · [I3](#i3)

**March review** — Bring one page per pilot to the March review. Show the baseline, accepted jobs, total cost, elapsed time, serious errors and the person accountable for the next decision.

---

## Appendix A · Everyday tools for business teams

Start with a document or process your team already handles. The highlighted tools work without a new AI service. **Bold repository names indicate first pilots.**

| Repository | Job it does | Why it is useful | Watch for | GitHub stars | Licence | Runs on | Date | GitHub link |
|---|---|---|---|---:|---|---|---|---|
| **Stirling PDF** (Stirling-Tools/Stirling-PDF) | Edit, redact and convert PDFs. | Prepare bid packages or remove personal data on a company server. | Test that hidden text is gone. Check audit and sign-in features in your edition. | 100.3k | MIT with component exceptions | Desktop, browser, Docker | 2026-12-31 | [Open repo](https://github.com/Stirling-Tools/Stirling-PDF) |
| **Excalidraw** (excalidraw/excalidraw) | Draw processes with a team. | Map a work order from dispatch to billing and mark each approval during a workshop. | Check sharing links and storage. Export the approved map to the project record. | 138.4k | MIT | Browser, self-hosted web app | 2026-12-31 | [Open repo](https://github.com/excalidraw/excalidraw) |
| Handy (cjpais/Handy) | Dictate text offline. | Let a supervisor dictate a site note straight into the existing work-order form. | Check names, asset IDs and units. Confirm the active window before pasting. | 44.4k | MIT | Windows, macOS, Linux | 2026-12-31 | [Open repo](https://github.com/cjpais/Handy) |
| Meetily (Zackriya-Solutions/meetily) | Transcribe meetings locally. | Draft minutes and action lists without inviting a meeting bot. | Confirm recording consent and retention. Have owners verify assignments. Some exports cost extra. | 33.9k | MIT for Community Edition | Windows, macOS, Linux | 2026-12-31 | [Open repo](https://github.com/Zackriya-Solutions/meetily) |
| Grist (gristlabs/grist-core) | Link spreadsheet records. | Track issues, owners and sites in related tables instead of circulating copies by email. | Test who can view and edit each record. Name a data owner before rollout. | 12.3k | Apache-2.0 for core | Browser with a Docker server | 2026-12-31 | [Open repo](https://github.com/gristlabs/grist-core) |
| AnythingLLM (Mintplex-Labs/anything-llm) | Ask questions about documents. | Give a service desk a searchable set of approved manuals and check answers against the source. | Test workspace boundaries. Check where the model and embedding provider receive data. | 69.8k | MIT | Desktop or Docker | 2026-12-31 | [Open repo](https://github.com/Mintplex-Labs/anything-llm) |

**First pilot** — Map a work-order handoff in Excalidraw, then use Stirling PDF to prepare a redacted sample packet. Have a second reviewer look for recoverable text, missing pages and unclear approvals.

*Selected from the Context Engineering Repo Shortlist. Stars are rounded GitHub counts checked on the date shown. They measure interest. Highlights reflect likely usefulness and the effort to run a pilot.*

---

## Appendix B · Tools for AI delivery and oversight

Start with a repeatable task and a named owner. Bring in the platform team before connecting live business systems. **Bold repository names indicate first pilots.**

| Repository | Job it does | Why it is useful | Watch for | GitHub stars | Licence | Runs on | Date | GitHub link |
|---|---|---|---|---:|---|---|---|---|
| **Docling** (docling-project/docling) | Extract text, tables and structure. | Turn contracts and specifications into searchable records while keeping headings and tables. | Compare totals and footnotes with the originals. Models have separate terms. | 72.6k | MIT for code | Python on Windows, macOS, Linux | 2026-12-31 | [Open repo](https://github.com/docling-project/docling) |
| **n8n** (n8n-io/n8n) | Automate work across apps. | Route a request for approval, then update the work order and notify its owner. | Give each connection limited rights. Test duplicate retries and review terms for external use. | 216.1k | Sustainable Use and Enterprise licences | Docker, Node.js or n8n Cloud | 2026-12-31 | [Open repo](https://github.com/n8n-io/n8n) |
| SkillSpector (NVIDIA/SkillSpector) | Scan agent skills before use. | Find suspicious behaviour in proposed extensions before a team installs them. | Verify the publisher and review the code. A clean scan can miss unsafe behaviour. | 31.3k | Apache-2.0 | Python CLI, e.g. Python 3.13 | 2026-12-31 | [Open repo](https://github.com/NVIDIA/SkillSpector) |
| Paperless-ngx (paperless-ngx/paperless-ngx) | Index scanned records. | Find past invoices or inspection sheets by text and metadata in a shared archive. | Test a restore and check retention rules before replacing an approved records system. | 50.1k | GPL-3.0 | Docker Compose and browser | 2026-12-31 | [Open repo](https://github.com/paperless-ngx/paperless-ngx) |
| Ollama (ollama/ollama) | Run models locally. | Benchmark an internal classification task on existing hardware before reserving cloud capacity. | Disable cloud features for local-only work. Check memory needs and model licences. | 192.0k | MIT for runtime | Windows, macOS, Linux, Docker | 2026-12-31 | [Open repo](https://github.com/ollama/ollama) |
| LiteLLM (BerriAI/litellm) | Route model requests. | Give internal apps a common interface for tracking spend and switching providers. | Protect provider keys. Test fallback regions and log retention before using sensitive inputs. | 66.4k | MIT outside enterprise code | Python SDK or Docker proxy | 2026-12-31 | [Open repo](https://github.com/BerriAI/litellm) |

**First pilot** — Use Docling to extract terms from ten sample change orders. Have n8n route exceptions to a reviewer in a test environment. Count missed terms, duplicate updates and minutes per accepted order.

*The date records the GitHub check. Licence summaries apply to the listed code. Confirm the terms for the deployed version, hosted features and models. No software was installed or tested.*
