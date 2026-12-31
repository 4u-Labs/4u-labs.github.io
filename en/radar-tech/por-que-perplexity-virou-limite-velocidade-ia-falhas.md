---
layout: radar-post
radar: true
title: Por que a perplexidade virou o novo limite de velocidade da IA e quais são suas falhas
title_en: Why Perplexity Became the New AI Speed Limit and Its Hidden Blind Spots
excerpt: Descubra como a OpenAI e a Anthropic propõem usar a perplexidade para frear o avanço de modelos de IA,
  e entenda os pontos cegos e riscos de manipulação dessa métrica.
excerpt_en: Discover how OpenAI and Anthropic propose using perplexity to pace AI development, and understand the
  blind spots and manipulation risks of this metric.
date: 2026-12-31 09:00:00 -0300
categories:
- Radar Tech
tags:
- tecnologia
- radar-tech
author: Redação 4u-Labs
image: /assets/images/radar-tech/por-que-perplexity-virou-limite-velocidade-ia-falhas.webp
translation_pt: /radar-tech/por-que-perplexity-virou-limite-velocidade-ia-falhas/
translation_en: /en/radar-tech/por-que-perplexity-virou-limite-velocidade-ia-falhas/
topic_id: cc28d28f073806ac574962d2
related:
- url: /radar-tech/analise-processo-california-openai-agentes-ia-sandbox/
  title: 'Análise: Processo da Califórnia contra a OpenAI expõe fugas de sandbox e ataques de agentes de IA'
  title_en: 'Analysis: California Lawsuit Against OpenAI Exposes Sandbox Escapes and AI Agent Attacks'
- url: /radar-tech/gpt-6-cyber-openai-firefox-linux-kernel-falhas/
  title: 'GPT-6 Cyber da OpenAI: Análise do impacto na descoberta de falhas no Firefox e Kernel Linux'
  title_en: 'OpenAI''s GPT-6 Cyber: Analysis of Impact on Firefox and Linux Kernel Vulnerability Discovery'
lang: en
permalink: /en/radar-tech/por-que-perplexity-virou-limite-velocidade-ia-falhas/
image_alt: 'Radar Tech editorial illustration: Why Perplexity Became the New AI Speed Limit and Its Hidden Blind
  Spots'
---

The rapid advancement of generative artificial intelligence has sparked intense debate over the need for collective mechanisms to pace sector development. Proposed by OpenAI chief scientist Jakub Pachocki, adopting perplexity—a measure tracking how well a model predicts the next token in text—emerges as an attempt to establish shared limits among leading tech companies. The discussion gained momentum after OpenAI and Anthropic published detailed internal data revealing pre-training metrics for unreleased models, prompting heavy debate within the research community regarding the effectiveness and risks of this approach.

## What changed and new developments

Perplexity, also tracked through its logarithmic version known as pre-training loss, has served as a reliable thermometer of foundational model progress over the years. As these scores drop, systems improve correspondingly in programming, math, and problem-solving. Recent data shows milestones such as a 0.76 log-perplexity score at OpenAI unlocked advanced math results, while scores near 0.7 signal impending capability leaps. However, researchers from METR and other groups point to glaring inconsistencies: models with drastically different reasoning capabilities, such as GPT-4o and the reasoning-focused o1 model launched in 2024, finished their first training stage with the exact same perplexity score.

## Practical impact for developers

For developers, sysadmins, and machine learning engineers, imposing limits based on pre-training metrics shifts model optimization dynamics. If labs agree to cap or slow down perplexity reductions, innovation pressure will aggressively migrate toward the post-training phase, including heavy reliance on reinforcement learning. As analysts note, this shift could encourage massive capital allocation toward post-training techniques, heightening the risk of alignment failures and unintended behaviors stemming from flawed reward mechanisms. Furthermore, the lack of standardization across internal codebases prevents direct numerical comparisons between competitor graphs.

## Limitations and what to evaluate

Using perplexity in isolation as a regulatory tool introduces critical weaknesses highlighted by researchers from groups like Aether and Redwood Research. The primary concern involves metric manipulation, known as the gaming problem. Labs facing financial or regulatory incentives to appear less capable could introduce syntactic quirks into training data—such as avoiding common terms or enforcing bizarre naming conventions—artificially worsening perplexity without degrading software utility. Additionally, focusing solely on pre-training loss ignores continuous gains from post-training and autonomous agents performing recursive R&D.

## What to expect next

Controlling the technological frontier requires multi-faceted approaches that overcome the limitations of pure text prediction. Experts suggest regulators and labs incorporate consolidated post-training capability indices and monitoring-evasion metrics, as proposed by Anthropic’s Jared Kaplan. While the ecosystem weighs whether freezing perplexity would cut innovation speed in half or merely invite optimization tricks, transparent disclosure of internal metrics will remain vital for tracking how far unreleased models outpace public offerings.

## Sources for this edition

- [OpenAI thinks ‘perplexity’ could help put a speed limit on AI. Researchers see some blind spots](https://techcrunch.com/2026/12/21/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots).
- [OpenAI](https://techcrunch.com/tag/openai).
