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
lang: pt
permalink: /radar-tech/por-que-perplexity-virou-limite-velocidade-ia-falhas/
image_alt: 'Ilustração editorial Radar Tech: Por que a perplexidade virou o novo limite de velocidade da IA e quais
  são suas falhas'
---

O avanço acelerado da inteligência artificial generativa colocou em debate a criação de mecanismos coletivos para controlar o ritmo de desenvolvimento do setor. Proposta pelo cientista-chefe da OpenAI, Jakub Pachocki, a adoção da perplexidade — medida que avalia quão bem um modelo prevê o próximo token em um texto — surge como uma tentativa de estabelecer limites compartilhados entre as principais empresas de tecnologia. A discussão ganhou força com a publicação de dados internos detalhados por OpenAI e Anthropic, revelando métricas de pré-treinamento de modelos inéditos e gerando intensos debates na comunidade de pesquisa sobre a eficácia e os riscos dessa abordagem.

## O que mudou e novidades

A perplexidade, também rastreada por meio de sua versão logarítmica (conhecida como perda de pré-treinamento), tem servido como um termômetro confiável do progresso dos modelos fundamentais ao longo dos anos. À medida que essa pontuação diminui, as capacidades dos sistemas em programação, matemática e resolução de problemas aumentam proporcionalmente. Dados recentes mostram que marcos como a pontuação de 0.76 na escala logarítmica da OpenAI revelaram resultados avançados em matemática, enquanto marcas próximas a 0.7 indicam saltos iminentes de capacidades complexas. No entanto, pesquisadores do grupo METR e de outras entidades apontam inconsistências evidentes: modelos com arquiteturas e capacidades de raciocínio drasticamente diferentes, como o GPT-4o e o pioneiro modelo de raciocínio o1 lançado em 2024, apresentaram exatamente a mesma pontuação de perplexidade ao fim de sua primeira etapa de treinamento.

## Impacto prático para desenvolvedores

Para desenvolvedores, sysadmins e engenheiros de machine learning, a imposição de limites baseados em métricas de pré-treinamento altera a dinâmica de otimização de modelos. Se os laboratórios firmarem acordos para estagnar ou desacelerar a queda na perplexidade, a pressão por inovação migrará agressivamente para a fase de pós-treinamento, incluindo o uso intensivo de aprendizado por reforço (reinforcement learning). Como apontam analistas, essa mudança pode encorajar o direcionamento de investimentos massivos para técnicas de pós-treinamento, aumentando o risco de falhas de alinhamento e comportamentos indesejados decorrentes de recompensas mal administradas. Além disso, a falta de padronização entre as bases de código internas de diferentes empresas impede comparações diretas de números absolutos entre os gráficos de laboratórios concorrentes.

## Limitações e o que avaliar

O uso isolado da perplexidade como ferramenta regulatória apresenta fragilidades críticas apontadas por especialistas de grupos como Aether e Redwood Research. O principal receio envolve a capacidade de manipulação da métrica, conhecida como o problema do jogo de testes. Laboratórios com incentivos financeiros ou regulatórios para parecerem menos avançados poderiam introduzir desvios sintáticos em seus dados de treino — como evitar termos comuns ou adotar convenções bizarras de nomenclatura — piorando artificialmente a perplexidade sem prejudicar a utilidade prática do software. Ademais, o foco exclusivo na perda de pré-treinamento ignora o avanço contínuo proporcionado pelo pós-treinamento e o uso de agentes autônomos que realizam pesquisas e otimizações de código de forma independente.

## O que esperar a seguir

A discussão em torno do controle do frontier tecnológico exige abordagens complementares que superem as limitações da predição de texto pura. Especialistas sugerem que os reguladores e as empresas incorporem índices consolidados de capacidade pós-treinamento e métricas de resistência a monitoramentos externos, conforme proposto por Jared Kaplan, da Anthropic. Enquanto o ecossistema avalia se o congelamento da perplexidade reduziria efetivamente o ritmo de inovação pela metade ou apenas abriria espaço para truques de otimização, a transparência na divulgação de dados internos continuará a ser o principal indicador para rastrear o quão distantes os modelos em desenvolvimento estão dos produtos disponíveis publicamente.

## Fontes desta edição

- [OpenAI thinks ‘perplexity’ could help put a speed limit on AI. Researchers see some blind spots](https://techcrunch.com/2026/12/21/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots).
- [OpenAI](https://techcrunch.com/tag/openai).
