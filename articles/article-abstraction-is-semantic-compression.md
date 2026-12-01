---
layout: article
title: "No Abstraction, No Compression: Why Boilerplate Taxes Brains, Bankrupts GPUs, and Manufactures Tail Risk"
description: "True abstraction is semantic compression. Why committing decompressed YAML, templates, and AI-generated glue into Git multiplies cognitive load, GPU KV-cache and attention cost, and silent production tail risk — with five rules for compressing source and keeping systems partitionable."
permalink: /articles/article-abstraction-is-semantic-compression/
date: 2026-11-30
author: "Gary Yang"
tags: ["abstraction", "compression", "information-theory", "yaml", "gitops", "kubernetes", "infrastructure-as-code", "ai", "cognitive-load", "tail-risk"]
---

# No Abstraction, No Compression: Why Boilerplate Taxes Brains, Bankrupts GPUs, and Manufactures Tail Risk

**How checking decompressed YAML, templates, and AI-generated glue into Git turns simple logic into compounding cognitive load, KV-cache bloat, and silent production time bombs**

A dangerous fallacy has quietly become conventional wisdom across software engineering:

*"Abstraction and conciseness don't matter anymore. AI writes boilerplate at a hundred tokens a second, and frontier context windows hold a million tokens."*

That belief gets information theory, cognitive psychology, GPU hardware physics, and distributed-systems reliability backwards.

AI made *emitting* verbose text nearly free. It did not repeal the cost of **reading, linking, caching in GPU memory, attending across, and preserving invariants inside** verbose text. All four costs grow at least linearly with uncompressed length — and two of them (cross-reference checking and self-attention scores) grow quadratically.

In two earlier essays, we traced how level-triggered Kubernetes Operators replaced deterministic workflows with reconcile loops, and how YAML GitOps killed branch-as-environment and collapsed cloud delivery onto a Concurrency = 1 conveyor belt. Underneath both failures sits an even deeper blind spot: **true software abstraction is semantic compression.** Without real abstraction, there is no compression — and without compression, **even logically trivial work** exhausts human brains, wastes frontier GPU memory and attention, and plants unpredictable production tail risk.

---

## 1. What Abstraction Actually Is: Semantic Compression

In his 1972 ACM Turing Award lecture, [*The Humble Programmer* (EWD340)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html), Edsger Dijkstra cited a suggested "law of nature" that the intellectual effort needed to design a program grows with the **square of program length (L²)** — and then rejected its inevitability: *"thank goodness, no one has been able to prove this law. And this is because it need not be true."*

The intuition behind that L² trap is straightforward: in an unmodularized representation of length L, any line can implicitly couple to any other line, so doubling length quadruples the potential interactions a mind must police. Dijkstra pointed to the one tool that breaks quadratic blowup back down to proportional effort:

> *"The only mental tool by means of which a very finite piece of reasoning can cover a myriad cases is called 'abstraction'... the purpose of abstracting is *not* to be vague, but to create a new semantic level in which one can be absolutely precise."*

Read that through an information-theoretic lens. Given a shared construct library, **software abstraction acts as semantic compression:**
- **The authored source in Git** holds compact domain intent (essential complexity).
- **The compiler or build-time synthesizer** performs deterministic decompression into verbose target manifests — type-checking cross-resource references along the way.

Take a genuinely simple cloud workload: *"An `order-worker` container service consumes messages from a durable queue with a dead-letter retry policy across four environments (`dev`, `test`, `stage`, `prod`)."*

Its essential complexity is **two nouns and one verb**. Compare how two engineering paradigms store that exact workload in Git:

- **With semantic compression ([typed AWS CDK L2/L3 constructs](https://docs.aws.amazon.com/cdk/v2/guide/constructs.html)):** Backed by a ~60-line shared `DurableQueue` construct written once, each service writes **~25 lines (~300 tokens)** of TypeScript (`const q = new DurableQueue(this, "Orders")`, `const worker = new WorkerService(this, "W")`, and `q.grantConsumeMessages(worker)`). At build time (`cdk synth`), the compiler expands those 25 lines into **~3,200 lines** of CloudFormation JSON across the four isolated environment stacks — wiring queue ARNs, dead-letter redrive policies, KMS key grants, least-privilege IAM `PolicyDocument` actions, and container task definitions. No human or AI agent ever hand-edits, reviews, or feeds those 3,200 synthesized lines into a prompt.
- **Without semantic compression (hand-maintained YAML GitOps + templates + overlays):** You check a partially decompressed representation directly into Git as human-maintained source — **~1,500 lines (~15,000 tokens) scattered across 14 files**: Crossplane or Terraform queue definitions, Helm `deployment.yaml` / `_helpers.tpl` / `values.yaml` templates, Flux substitution manifests, four Kustomize stage overlays, four per-stage IAM/IRSA policy files, and Go `os.Getenv` wiring.

Nobody in 2026 runs `gcc -S` on a 25-line C function, commits a few hundred lines of `.s` x86 assembly into Git, deletes the `.c` file, and forces engineers and AI agents to maintain the assembly by hand. Yet checking hand-maintained YAML, overlays, and generated glue into Git commits that exact mistake one layer up.

---

## 2. Why Templates, Overlays, and Boilerplate Generators Are *Fake* Compression

![Abstraction Is Semantic Compression — Same Simple Logic, Opposite Entropy](/images/abstraction-compression-vs-entropy.png)

Defenders of Helm, Kustomize, and scaffolding tools immediately object: *"Wait — one Helm chart plus four `values` files removes duplication too! Isn't `helm template` or `kustomize build` deterministic decompression just like CDK?"*

Notice the crucial difference. Typed Kubernetes generators like `cdk8s`, `Pkl`, `CUE`, and `Timoni` exist precisely because raw Helm and Kustomize fail at **semantic** compression in three ways:

1. **String interpolation (`Helm`) and `${VAR}` substitution (`Flux`) use an untyped text codec that leaks every internal path.** Yes, `{{ .Values.worker.queueUrl | nindent 8 }}` factors out a scalar string, but it hides zero representation (Parnas, 1972): callers remain coupled to raw serialization layout, and no compiler checks whether the queue ARN in `values.yaml` matches the IAM policy in another folder. The moment structural options interact, nested `{{- if }}` text blocks rot without a type checker in sight.
2. **Directory overlays (`Kustomize`) create *negative* compression at edit and review time.** A JSON 6902 patch (`/spec/template/spec/containers/0/env/2/value`) saves bytes on disk via delta encoding against raw YAML paths while multiplying cognitive work. Running `kustomize build` or `flux diff` shows what rendered output changed, *not* which other twelve files share an unwritten string contract with that field. To verify an edit safely, both humans and LLMs must load `base/`, Helm values, Flux `${VAR}` substitutions, and `overlays/prod/` together.
3. **Checked-in codegen and AI boilerplate dumps optimize minute zero and tax the next five years.** Generating 600 lines of repetitive Go reconciler plumbing or test scaffolding and committing all 600 lines into Git compresses *typing effort* at creation time (`t = 0`), while permanently inflating repository surface area on every read, review, refactor, and AI agent run (`t > 0`).

Real compression shrinks **what minds and models must load to reason safely about a change**. Fake compression scatters one decision across fourteen files and forces the reader to be the linker.

---

## 3. Penalty #1: Extreme Cognitive Drain on Logically Trivial Work

Why can a platform engineer spend an entire Tuesday changing one timeout or adding one queue permission — a task with zero algorithmic difficulty — and close their laptop at 5 p.m. mentally drained?

Cognitive psychology gives a clean answer.

In [*The Magical Mystery Four: How is Working Memory Capacity Limited, and Why?*](https://pmc.ncbi.nlm.nih.gov/articles/PMC2864034/) (*Current Directions in Psychological Science*, 2010), Nelson Cowan synthesized decades of experiments showing that adult central working memory holds roughly **3 to 5 independent chunks (~4 chunks)** at once.

Whether each chunk represents a high-level domain contract or a low-level plumbing string determines how far a single mind can see:

- **In a compressed codebase,** one chunk is `q.grantConsumeMessages(worker)`. Within four working-memory slots, an engineer can hold a subsystem's key invariants — ingress, workflow state, queue delivery, and storage — on one screen at the same time.
- **In an uncompressed codebase,** Slot 1 holds `ORDER_QUEUE_URL` in `deployment.yaml`; Slot 2 holds `.Values.worker.queueUrl` in `_helpers.tpl`; Slot 3 holds `${STAGE_QUEUE_NAME}` in `flux-sync.yaml`; Slot 4 holds `/spec/template/spec/containers/0/env/2/value` in `overlays/stage/patch.yaml`. **Working memory saturates on file #4 of 14 before you even reach the IAM policy.**

That is why uncompressed systems feel exhausting even when the domain logic is elementary. You spend nearly all of your four working-memory slots emulating a human `ld` linker, string `grep` engine, and YAML path resolver — leaving almost nothing for architectural judgment.

---

## 4. Penalty #2: Burning Tokens, GPU KV-Cache VRAM, and Model Attention

*"Fine,"* says the optimist, *"human working memory holds four chunks — that's why we have AI agents with 200K-to-1M token context windows!"*

Look at what actually happens inside GPU hardware when you trade a 300-token typed module for 15,000 tokens of hand-maintained YAML — or 100,000 tokens once an agent pulls in surrounding charts, CRD schemas, rendered diffs, and reconciler glue across a task:

1. **GPU HBM KV-cache bloats linearly (O(L)), decode bandwidth stalls, and attention scores scale quadratically (O(L²)).** Check the exact arithmetic on a representative open-weights 70B architecture ([Meta's Llama 3.1 70B](https://arxiv.org/abs/2407.21783): 80 layers, 8 grouped-query key-value heads, 128 head dimension, 2 bytes per BF16 element). Every token in context occupies **320 KiB of GPU KV-cache memory** (`2 × 80 × 8 × 128 × 2 = 327,680` bytes):
   - At **3,000 tokens** (a compressed TypeScript stack plus prompt), KV-cache uses **~0.92 GiB** (937.5 MiB) of VRAM.
   - At **15,000 tokens** (the 14-file uncompressed slice alone), KV-cache jumps to **~4.58 GiB**; across a realistic **100,000-token** multi-chart + CRD + reconciler agent session, KV-cache consumes **~30.5 GiB (32.8 GB) of HBM VRAM for a single session** — roughly 38% of an 80GB H100's usable memory spent caching repeated `apiVersion`/`metadata` boilerplate, slashing concurrent agent capacity per GPU node by an order of magnitude.
   - Meanwhile, inflating a module 50× (300 → 15,000 tokens) expands its self-attention score matrix **50² = 2,500×** (and total prefill compute more than 50×). Worse, even when prompt caching skips redundant prefill across agent turns, **every generated output token during autoregressive decode must still stream that entire multi-gigabyte KV-cache out of HBM memory bandwidth.**
2. **Long context windows suffer measurable attention degradation.** Advertising a 1M-token window does not mean a model reasons over 100,000 tokens of repetitive YAML as accurately as 1,000 tokens of dense code. Three well-cited studies demonstrate why:
   - Nelson Liu et al.'s [*Lost in the Middle* (*TACL*, 2024)](https://aclanthology.org/2024.tacl-1.9/) showed U-shaped accuracy drops when relevant information sits buried in the middle of long inputs.
   - Freda Shi et al. ([*ICML*, 2023](https://proceedings.mlr.press/v202/shi23a.html)) showed that adding irrelevant surrounding context measurably degrades LLM reasoning accuracy (`GSM-IC`).
   - Cheng-Ping Hsieh et al.'s [*RULER* benchmark (*COLM*, 2024)](https://arxiv.org/abs/2404.06654) found that half of tested long-context models fell below effective accuracy thresholds by 32K tokens — degrading sharply on multi-hop variable tracking, the direct analogue of tracing `${STAGE_QUEUE_NAME}` → `values.yaml` → `_helpers.tpl` → `overlays/prod/patch.yaml`.

**Semantic compression is the highest-leverage context optimization available.** Shrinking representation 50× slashes KV-cache footprint and HBM bandwidth per token while keeping every invariant inside the sharp, high-accuracy region of model attention.

---

## 5. Penalty #3: Shattered Invariants and Unpredictable Tail Risk

Cognitive fatigue and GPU bills are visible taxes. The third penalty is what pages engineers at 3 a.m.: **without compression, trivial changes carry unpredictable tail risk.**

Why *unpredictable*? Because hand-maintained decompression **shatters one compile-time contract into N untyped string coincidences.**

In typed code, `q.grantConsumeMessages(worker)` binds queue ARN, IAM actions, KMS permissions, and worker wiring in **one expression**. Rename a typed property or pass the wrong grantee type, and `tsc` fails before anything deploys; the string-mismatch class of silent partial update cannot occur.

Now count where that exact same relationship lives across our **14 hand-maintained files**:
- `1` queue definition in `infra/orders-queue.yaml`
- `3` Helm chart files (`charts/worker/templates/deployment.yaml`, `_helpers.tpl`, `values.yaml`)
- `1` Flux substitution manifest (`clusters/flux-sync.yaml`)
- `4` stage patches in `overlays/{dev,test,stage,prod}/patch.yaml`
- `4` stage IAM policy manifests in `iam/irsa-{dev,test,stage,prod}.yaml`
- `1` Go lookup `os.Getenv("ORDER_QUEUE_URL")` in `cmd/worker/main.go`

**Zero compiler symbols connect those 14 files.** Every link relies on raw strings and array indices (`/spec/template/spec/containers/0/env/2/value`) staying aligned by human discipline.

Watch how a routine five-minute ticket turns into an outage:
1. An engineer (or AI agent) updates **13 of the 14 files**, missing one override in `overlays/prod/patch.yaml` or one ARN suffix in `iam/irsa-prod.yaml`.
2. **`yamllint` passes** — every file is valid YAML.
3. **`helm template` and `kubeconform` pass** — every rendered object satisfies its individual Kubernetes schema (unless someone hand-authored a custom cross-file OPA/Kyverno rule for that exact string).
4. **Unit and mocked integration tests pass** — mocks stubbed the queue client in memory and never evaluated `iam/irsa-prod.yaml`.
5. **Code review passes** — the human reviewer's four working-memory slots saturated on file #4, and the AI review bot missed the omitted 14th file.
6. Weeks later, promotion reaches `prod` and the worker's `ReceiveMessage` calls fail with `AccessDenied`, piling messages into the dead-letter queue.

When invariants are policed by string coincidence across fourteen files instead of one compiler symbol, **operational risk decouples from logical difficulty**. Even a trivial rename rolls dice against production.

---

## 6. From Configuration-as-Data to Disorder — and How Chaos Engineering Became Its Crutch

Why did cloud infrastructure normalize fourteen-file sprawl in the first place?

Connect this back to the design choice we traced in the previous essays: **elevating configuration-as-data (flat YAML manifests, directory overlays, untyped key-value maps) to be the primary human authoring interface, instead of keeping it as a compiled output.**

When software engineers work in typed languages, seeing five copies of a pattern triggers a trained reflex: factor the shared invariant into one parameterized module and hide internal wiring behind an interface (Parnas, 1972). When teams work in flat configuration-as-data without typed composition, capabilities that belonged inside **one** 30-line construct diverge across stage folders, cluster repos, and wrapper layers — Helm output post-rendered by Kustomize, applied by Flux, feeding Crossplane, policed by admission webhooks.

Stop flattering the resulting twenty-repo swamp by calling it *"a complex distributed system."* A Raft consensus state machine or a query optimizer is **complex**: deep behavior governed by compact rules you can state on one whiteboard. What unabstracted config sprawl produces is the exact opposite. Strip away the repeated `apiVersion` headers (which `gzip` compresses easily), and what remains after two years of ad-hoc hotfixes, inconsistent key names (`queue_url` in `dev`, `queueUrl` in `_helpers.tpl`, env index `3` instead of `2` in `overlays/prod/`), and one-off overrides is **incompressible, indescribable clerical tedium and disorder** — what Murray Gell-Mann and Seth Lloyd termed high raw information with near-zero *effective complexity* ([Kolmogorov complexity](https://en.wikipedia.org/wiki/Kolmogorov_complexity)): no compact rule generates it, so the shortest complete specification of the system *is* the entire pile of arbitrary exceptions itself. Both human brains and frontier LLMs stumble on it because pattern-reasoning engines cannot deduce ruleless historical accidents.

And notice how that disorder reshaped **Chaos Engineering**.

Netflix's original 2011 `Chaos Monkey` solved a legitimate infrastructure problem: killing cloud VMs to verify stateless hardware resilience. Yet as configuration sprawl overtook enterprise stacks, look at what the [*Principles of Chaos Engineering* manifesto](https://principlesofchaos.org/) expanded to cover:

1. **Scattered config defects reframed as "systemic weaknesses."** The manifesto writes: *"Systemic weaknesses could take the form of: improper fallback settings when a service is unavailable; retry storms from improperly tuned timeouts; outages when a downstream dependency receives too much traffic; cascading failures when a single point of failure crashes; etc."* Feedback dynamics under load are real — yet in day-to-day enterprise postmortems, most *"improperly tuned timeouts"* and *"improper fallback settings"* are plain config disorder caused by scattering client timeouts and retry counts as untyped numbers across twenty YAML files instead of binding them in one typed contract.
2. **Black-box observation replacing deductive clarity.** Choosing steady-state metrics, the manifesto states: *"By focusing on systemic behavior patterns during experiments, Chaos verifies that the system does work, rather than trying to validate how it works."* Measuring steady-state output is valuable, yet in bloated config stacks *"not trying to validate how it works"* quietly becomes a necessity rather than a choice — poking your own software like an unknown biological specimen because nobody can trace its behavior from source anymore.
3. **Production poking compensating for stage drift.** The manifesto notes: *"Systems behave differently depending on environment and traffic patterns."* Real traffic patterns always vary; **structural** differences between `dev`, `stage`, and `prod`, however, are self-inflicted whenever hand-patched YAML overlays replace `f(envId)` parameterized code.

Physical fault injection is sound engineering. Using production chaos experiments to hunt down mismatched YAML timeouts that a compiler should have outlawed at build time is paying an entropy tax on missing abstraction.

---

## 7. The AI Decompression Ratchet: Why Industry Defaults Are Moving Backwards

If lacking compression hurts human brains, GPU budgets, and production reliability simultaneously, why are many codebases growing *more* bloated right now?

Two incentives reinforce each other:

1. **Uncompressed work looks bigger on naive scorecards.** Deleting 1,500 lines of Helm templates and glue into a 25-line typed construct takes real design skill — yet on a superficial activity dashboard it reads as *"25 lines."* Touching 14 files across three repositories generates impressive diff counts and visible coordination theatre.
2. **AI lowers the friction of *writing* bloat while compounding the tax of *owning* it.** Before AI, typing 1,500 lines of repetitive YAML and glue by hand was painful enough that engineers occasionally stopped to build a real abstraction. Today, an LLM emits all 1,500 lines in about two minutes. Teams celebrate the day-one speedup — unaware that they just committed permanent decompression debt into Git that will tax every human review, every GPU KV-cache, and every multi-file edit for years.

Using frontier AI to shovel uncompressed YAML and boilerplate into Git is like bolting a jet engine onto an ox cart instead of building wings.

---

## 8. Architectural Garbage Collection: You Cannot Stop Entropy, So Build Systems That Can Die and Be Reborn

A seasoned pragmatist will still raise a fair point: *"Even in a clean typed codebase, business requirements shift and edge cases accumulate. You cannot stop entropy from growing over time!"*

**True — you cannot stop entropy. That is why resilient systems rely on *death and rebirth*, not immortal in-place patching.**

Biology does not keep one organism's cells patched forever; organisms die and new generations are born clean from compressed DNA. Runtime engineers solved heap fragmentation in 1969–1970 the same way with **[semi-space copying garbage collection](https://en.wikipedia.org/wiki/Cheney%27s_algorithm)** (Fenichel & Yochelson; Cheney's non-recursive collector): instead of defragmenting dead bytes in place, copy only live reachable objects via forwarding pointers into `To-Space`, swap the semi-spaces, and **abandon the entire fragmented `From-Space` wholesale — reclaiming all garbage at zero per-dead-object cost.**

Apply copying garbage collection to software architecture and legacy rewrites stop being terrifying — **provided your architecture enforces two strict preconditions:**

1. **A hard boundary contract:** Every subsystem hides its internals behind a narrow API, event schema, or routing interface. Nothing outside reaches into its internal tables, queues, or config files.
2. **A partitionable slice key (*must* be partitionable):** Nobody cuts 100% of production over to a rewrite in one gamble. When traffic and state partition cleanly (by `tenantId`, `cellId`, or `region`), you don't spend six months mutating decayed `v1` code in place. **You write a clean, compressed `v2` slice from scratch against the same contract, deploy `v2` beside `v1`, cut over partition by partition — [Blue/Green](https://martinfowler.com/bliki/BlueGreenDeployment.html) within each slice, [canary](https://martinfowler.com/bliki/CanaryRelease.html) across slices (1 canary partition → 5% → 50% → 100%) with instant per-partition rollback — and delete the entire entropic `v1` stack in one step.**

Notice what frontier AI unlocks *here*: when a subsystem sits behind a 50-line contract and partitions cleanly, **AI makes architectural garbage collection cheap** — synthesizing a clean 200-line `v2` replacement in an afternoon so two years of accumulated scar tissue can simply be dropped.

Now look at why YAML-and-operator stacks almost never achieve clean generational rebirth:

**Without typed encapsulation boundaries, cluster configuration sprawls like batter poured onto one flat griddle (*borderless pancake sprawl*).**
- **Cluster-scoped CRD singletons couple `v1` and `v2`:** A Kubernetes `CustomResourceDefinition` is a cluster-wide singleton per `<plural>.<group>` — enforcing one `etcd` storage version and one shared conversion path across the cluster — so a redesigned `v2` must either stay chained to `v1`'s schema lineage or mint a brand-new API group.
- **Internal structures become global pointers:** Operator A watches Operator B's CRDs, mutates annotations on Secret C, and patches ConfigMap D across namespaces, tangling `From-Space` and `To-Space` together.
- **Unpartitioned singleton stages (`dev → stage → prod`):** Kustomize overlays, Helm globals, and shared cluster state smear assumptions horizontally across repositories with no partition key to evacuate one slice at a time.

When an architecture is one unpartitionable pancake, **nothing is allowed to die.** Every 2019 mistake, every 2021 workaround, and every deprecated field must be kept alive and mutated in place indefinitely.

---

## 9. Five Engineering Rules for Compression and Generational Rebirth

Escaping both uncompressed bloat and immortal pancake rot comes down to five rules:

1. **Never commit decompressed output as hand-maintained source.** Author infrastructure, workflows, and schemas in statically typed or type-checked languages (`TypeScript`, `Go`, `Rust`, `Java/C#`, or type-checked `Python` with build-time graphs like AWS CDK or `cdk8s`). Treat CloudFormation JSON, Kubernetes YAML, and IAM policy documents as disposable build artifacts — never human-edited inputs.
2. **Enforce "One Contract, One Lexical Locus."** Apply a simple litmus test: *If I rename this resource or tighten its permissions, does a type checker fail every dependent site at build time — or do I have to `grep` strings across YAML folders and pray I caught all 14 files?* Wherever the answer is `grep`, replace string coincidence with a typed reference.
3. **Draw hard contracts and keep every slice *partitionable* for Blue/Green rebirth.** Fence subsystems behind explicit interfaces and partition state and routing (`tenantId`, `cellId`, `region`) so entropic `v1` implementations can be rewritten cleanly as `v2`, drained slice by slice, and deleted whole.
4. **Budget for ~4 human chunks and lean GPU KV-cache.** Keep each replaceable module compact enough to fit on **one screen (~50–60 lines / under 1,000 tokens)**. Fitting a unit inside four mental chunks and ~312 MiB (≈0.31 GiB) of 70B KV-cache instead of ~30.5 GiB lets both engineers and AI models reason — or rewrite from scratch — with speed and precision.
5. **Use AI to *build compressors and clean `v2` generations*, never to subsidize boilerplate.** Whenever an AI agent is about to dump 800 lines of YAML patches or defensive glue onto a decaying module, **stop the prompt** and ask: *"What 30-line typed construct — or clean partitioned `v2` rewrite — lets us delete these 800 lines instead?"*

---

## Compress the Source — Let Compilers Decompress the World

For fifty years, every real leap in software leverage — from assembly to C, from manual memory to garbage collection, from raw SQL strings to typed query builders, from hand-edited JSON to typed cloud constructs — has been a leap in **semantic compression**: packing more mechanically checked meaning into fewer symbols so finite minds can build reliable systems.

The AI era does not end that law; it **amplifies** it. Transformers remain bounded by quadratic attention scores and KV-cache bandwidth just as engineers remain bounded by ~4 working-memory chunks, and production remains merciless toward contracts shattered across fourteen untyped files.

Stop flattering incompressible tedium and disorder by calling it "enterprise complexity" — and stop measuring velocity by how many lines of boilerplate AI can dump into Git today. Compress your abstractions, fence your contracts, and keep every slice partitionable, so simple ideas stay simple in code, light in memory, and replaceable when their time comes.
