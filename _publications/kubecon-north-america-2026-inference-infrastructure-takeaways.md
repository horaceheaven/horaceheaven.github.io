---
title: "KubeCon North America 2026: Inference Infrastructure Takeaways"
collection: publications
type: "Publications"
date: 2026-12-28
permalink: /publications/kubecon-north-america-2026-inference-infrastructure-takeaways
---

I attended KubeCon + CloudNativeCon North America 2026 in Salt Lake City. My focus for the week was AI inference infrastructure: how models are served, routed, scheduled, and operated on Kubernetes in production. That sits directly alongside my work in platform engineering on AWS and Kubernetes, where the recurring problems are reliability, cost efficiency, and operating distributed systems at scale.

The central conclusion from the sessions below is straightforward. Inference is becoming the dominant cost and reliability problem in AI systems, and the cloud native ecosystem is building the control plane for it. Scheduling, routing, KV cache management, autoscaling, and sandboxing are converging into one platform discipline.

## Sessions attended

**Rolling out LLM inference engines on Kubernetes, OpenAI (Meng Dong and Zihan Zheng).** At hyperscale, serving a model is a rollout safety problem as much as a performance problem. Engine upgrades need the same discipline platform teams apply to any critical production system: staged rollouts, health signals that reflect user-visible latency, and fast rollback.

**Simulating LLM inference without GPUs, IBM (Dipanwita Guhathakurta and Mert Toslali).** BLIS, a simulator for LLM inference, addresses a practical capacity planning problem: learning how traffic will behave without burning GPU hours to find out. Simulation before provisioning is a cost control, not an academic exercise.

**Shared KV cache for vLLM, IBM (Dipanwita Guhathakurta and Mert Toslali).** Replicas in a serving fleet routinely recompute prefix work another replica has already done. A shared KV cache attacks that waste directly and improves time to first token for repeated or shared context.

**Kueue, DRA, and WAS, Red Hat and Google (Sohan Kunkerkar and Michal Wozniak).** The cleanest framing of the week: quota decides whether a job may run, the scheduler decides where it can and should run. Conflating admission with placement produces clusters that are both expensive and slow.

**llm-d autoscaling, Anthropic and IBM Research (including Jiazhou Gao and Abhishek Malvankar).** Autoscaling inference on CPU signals measures the wrong constraint. The signals that matter are KV cache pressure, queueing delay, and token latency. llm-d ties scaling decisions to those inference-native metrics.

**Cache-aware LLM inference in production, AWS and LG Uplus (YoungJoon Jeong).** A telecom operator running cache-aware, feedback-driven routing in production for a year, at carrier scale, using the open source llm-d pattern. This is the strongest production proof point of the week: the pattern works outside hyperscaler walls.

**Inference load balancing, OpenAI (Qianru Lao and Lu Zhang).** A frontend proxy forwards requests while a controller outside the request path sets routing weights from time to first token, time between tokens, load, KV cache match, error rate, and network cost, with error penalties, capped retries, and load shedding. The most useful detail was an honest one: an early periodic feedback loop oscillated. Production routing needs damped control, not just good signals.

**Topology-aware scheduling.** Quota decides whether a job may run, filtering decides where it can run, scoring decides where it should run: NVLink domain first, then node, then rack, with binding all or nothing. Coupled jobs queue rather than scatter, while single-GPU jobs fill gaps so clean domains stay available for workloads that need them.

Additional sessions covered Volcano for batch and gang scheduling, an Agents on the Platform panel, and keynote projects including OpenShell for governance, Modelplane for fleet-level inference across clusters, Agent Substrate for running agents, and OpenRL for training them.

## Takeaways

**1. The control loop is the product.** Launching a model server is the easy part. Production inference quality comes from the loop around it: routing to the replica that already holds the cache, shedding load before latency collapses, and rolling out new engine versions safely. That is platform engineering applied to the most expensive workload most companies will run.

**2. Cache awareness is a first-order routing signal.** Both OpenAI and LG Uplus described routing decisions driven by KV cache match. When a replica already holds the prefix, time to first token drops and GPU work is avoided. Load balancers that ignore cache state leave performance and money on the table.

**3. Scheduling and admission are separate decisions.** Kueue-style quota, DRA resource claims, and topology-aware placement each answer a different question. Mature GPU platforms keep those layers distinct, which is what makes multi-tenant clusters predictable.

**4. Inference-native metrics beat generic signals.** CPU utilization does not describe an inference fleet. Time to first token, time between tokens, queue depth, and KV cache utilization do. Autoscaling, alerting, and capacity planning should be built on those.

**5. The stack is assembling in the open.** llm-d for serving, Kueue and Volcano for scheduling, OpenShell for governance, Modelplane for fleet management. The components are maturing in public, which means platform teams can build on them now rather than waiting for a single vendor platform.

## The stack, as drawn at KubeCon

gVisor isolates the agent. Agent Substrate runs it. OpenRL trains it. llm-d serves the model it thinks with. OpenShell governs it. Modelplane manages it fleet-wide. Underneath, Kueue, Volcano, and topology-aware scheduling decide where work runs, and the KV cache decides whether it runs fast.

## What this means for platform teams

For teams running Kubernetes platforms, whether on Amazon EKS or self-managed clusters, the practical agenda is already clear:

- Treat GPU capacity as a scheduled, multi-tenant resource, with quota, topology awareness, and gang scheduling where workloads require it.
- Build serving platforms on inference-native signals: time to first token, time between tokens, KV cache utilization, queue depth, and cost per million tokens, wired into autoscaling, observability, and latency SLOs.
- Design routing to be cache-aware and load-aware, with damped feedback control, capped retries, and load shedding as standard reliability mechanisms.
- Apply production platform discipline to model serving: staged rollouts of inference engines such as vLLM, llm-d based routing, sandboxing and governance for agents, and simulation-driven capacity planning before committing GPU spend.

None of this requires a research lab. It requires platform engineering rigour applied to a new class of workload.

## Closing

KubeCon 2026 made one thing clear: the next phase of platform engineering runs through inference. Model quality gets the headlines, but operators will determine the economics, by extracting the most useful tokens from every GPU owned or rented. The sessions above show the tooling and the production patterns are ready to build on.

*Horace Heaven is a senior platform engineer based in Toronto. His work covers AWS, Amazon EKS, Kubernetes platform engineering, distributed systems reliability, and AI inference infrastructure, including GPU scheduling, inference optimization, and cost-efficient model serving with vLLM and llm-d.*
