---
title: "NVIDIA Announces Nemotron 4: Open Models for Long-Running Coding and Enterprise Agents"
summary: "At GTC Washington, D.C. on 1 December 2026, NVIDIA announced the Nemotron 4 family of open, frontier multimodal models for long-running coding and enterprise agents — led by Nemotron 4 Super, expected in early 2027 with up to 5x higher throughput — alongside the 8-billion-parameter Nemotron 3.5 Decision model planned for mid-December, a new Model Risk Bench, and open models for biology, finance, robotics and autonomous mobility."
date: "2026-12-07"
category: "ai-tools"
tags:
  - "NVIDIA"
  - "Nemotron 4"
  - "Open models"
  - "AI agents"
  - "GTC Washington"
sourceName: "NVIDIA Newsroom — NVIDIA Open Models Advance Frontier for Enterprises and Industries"
sourceUrl: "https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries"
---

## What NVIDIA announced

At GTC Washington, D.C. on 1 December 2026, NVIDIA announced a new wave of open models and tools, led by the Nemotron 4 family — open, frontier multimodal models built for long-running coding and knowledge-work agents. The announcement also covers specialised open models for finance, robotics, autonomous vehicles and healthcare, plus a new Model Risk Bench for evaluating model safety.

For engineering students, this matters because Nemotron is NVIDIA's open-model line: the weights, training datasets, tools and techniques are shared so developers can post-train their own models, keep their data private, and run models on their preferred infrastructure — including their own machines. The headline model is not downloadable yet, but the nearest release lands within weeks, and the announcement shows where open models for agents are heading.

## Nemotron 4: three sizes, one first release

Nemotron 4 is built for agents that work for hours, not seconds — software that plans a task, calls tools, checks its own output and keeps going. NVIDIA describes the family as spanning complex planning, specialised workflows and high-volume routine tasks.

- **Nemotron 4 Super** — the first model to debut, expected in early 2027.
- **Nemotron 4 Ultra** — a larger model that follows Super, right-sized for optimal accuracy.
- **Nemotron 4 Lightning** — a cheaper, high-volume model that follows Super, right-sized for performance and compute flexibility.

The family uses a new architecture that NVIDIA says keeps agents running fast as context grows and serves more users per GPU. NVIDIA claims Nemotron 4 Super achieves up to 5x higher throughput across coding, math and multilingual benchmarks while retaining frontier-class accuracy. That figure is NVIDIA's own claim for a model that has not shipped yet — no parameter counts, benchmark scores or licence terms for Nemotron 4 itself were published in the announcement, so treat the 5x number as a target to test when the weights arrive, not a measured result.

NVIDIA also reports that partners including CrowdStrike, Microsoft, Rockwell Automation and Salesforce have seen accuracy gains of up to 60% and up to 3x faster inference by post-training Nemotron models with their own data.

## Built by the Nemotron Coalition

Nemotron 4 is being developed with datasets, agent traces, training environments and expertise from the global Nemotron Coalition. The partners named in the announcement include Baseten, H Company, Mistral, NAVER, Nous Research and Perplexity. New cybersecurity partners ReversingLabs and Veracode are joining to contribute data and domain expertise for cybersecurity tasks, and software and data partners Applied Compute, Cartesia, Cognition, Databricks, Inferact and RadixArk are joining to contribute across model development, training and deployment.

"Open models are essential to American leadership. They give developers the freedom to build with their own data and tailor technology to their needs," said Kari Briski, NVIDIA's vice president of open models and software. "From accelerating scientific breakthroughs to advancing autonomous vehicles, NVIDIA's open models are supercharging innovation across every industry."

## Nemotron 3.5 Decision: the model that ships this month

While Nemotron 4 Super waits for early 2027, one model in the announcement lands much sooner. Nemotron 3.5 Decision is planned for release in mid-December 2026, and it is the first decision model in the Nemotron open model family.

It is a compact 8-billion-parameter model designed to make fast, accurate choices from a defined set of options: classify a document or ticket, pick which model or tool to call, check whether a proposed action meets defined criteria, or decide when to escalate to a larger model or a person for deeper reasoning. Developers can post-train it on examples from their own workflows, and because the weights are open, organisations can run it on premises or in the cloud with control over model versions, customisation and data handling.

## Model Risk Bench: a shared safety checklist

NVIDIA also introduced the Model Risk Bench, a framework to help organisations evaluate and address model risk, covering cybersecurity, data protection, content, human-AI interaction and bias. It draws on contributions from Microsoft, members of the Open Secure AI Alliance and the broader ecosystem, including Alice, Cisco, Gray Swan, Hugging Face, MITRE, Reflection and Scale AI. Enterprises can apply mitigations, including post-training where appropriate, and re-evaluate the resulting model behaviour. Separately, Artificial Analysis is aligning its Safety Index to the Enterprise Model Risk Management Taxonomy now being introduced across the industry.

## Open models for biology, finance, robotics and driving

The announcement bundles several specialised open models alongside Nemotron 4:

- **CodonFM 5B** — an open model for digital biology, developed with Arc Institute and available now through NVIDIA BioNeMo. It is a 5x scale-up from the previous 1-billion-parameter release and is designed to unlock silent RNA mutations that can affect human health, supporting precision medicine, diagnostics and therapeutic design, including CAR-T immunotherapy, antibody design, vaccine development and peptide manufacturing.
- **Kumo Transaction** — a new foundation model in the expanded Kumo collection of open predictive models for structured business data, available this week, with Kumo Engine libraries on GitHub. Companies can train custom models with their own data to spot suspicious transaction patterns, reduce fraud losses, provide personalised recommendations, predict credit risk and forecast demand. DoorDash, Expedia Group and PayPal are working with Kumo models and tools.
- **GR00T 2** — an open frontier world action model built on NVIDIA Cosmos that helps robots learn dexterous skills from human demonstrations and perform complex, multistep manipulation tasks lasting several minutes. In NVIDIA's evaluations, pairing it with a reasoning agent let a robot successfully assemble each of three different toys in at least 97% of trials, up from 71–84% without the reasoning agent. Early access is coming soon.
- **Alpamayo 2 Edge** — a 2-billion-parameter model that brings autonomous mobility beyond passenger cars to industrial vehicles, humanoids, mobile robots and quadrupeds, letting them perceive their surroundings, understand instructions and reason about what to do next. It is available now, with a robotics variant arriving this week. Caterpillar is using it for autonomous tasks across its construction equipment fleet, and Serve Robotics is testing it for sidewalk delivery robots.

## Availability and pricing

NVIDIA says its open models are available on Hugging Face, OpenRouter and other platforms. Nemotron 4 Super is expected in early 2027, Nemotron 3.5 Decision is planned for mid-December 2026, CodonFM 5B is available now, Kumo Transaction and the latest blueprint are available this week, GR00T 2 early access is coming soon, and Alpamayo 2 Edge is available now. No pricing was stated in the announcement — these are open models, so the cost is the compute to run and post-train them, not a licence fee.

## What to watch next

The nearest test of the whole programme is Nemotron 3.5 Decision in mid-December: the first downloadable piece of this announcement. After that, watch for the Nemotron 4 Super model card on NVIDIA's Hugging Face page — parameter counts, context length, licence terms and honest benchmark scores will tell whether the 5x throughput claim holds up.

## Sources

- [NVIDIA Newsroom — NVIDIA Open Models Advance Frontier for Enterprises and Industries](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries)
