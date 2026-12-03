---
title: Causal Representations for Generalisable Recommendation (blog do Spotify Research)
area: recsys
kind: blog
authors: [Ciarán Gilligan-Lee, Michael O'Riordan, Oriol Corcoll]
year: 2026
priority: 2
effort: 1h
tags: [causal-inference, representation-learning, distribution-shift, recsys]
related: []
url: https://research.atspotify.com/2026/12/causal-representations-for-generalisable-recommendation
saved: 2026-12-03
origin: telegram
status: triaged
---

> **Resumo:** Post de blog que resume dois papers sobre aprender embeddings de itens que mantêm o sinal causal de engajamento e descartam a informação correlacionada ao usuário, para que a recomendação resista a mudanças na distribuição de itens. Li apenas o post (não os papers); ele relata ganhos em dados sintéticos, na KuaiRand semi-sintética e num teste A/B.

## Contribuição principal

Segundo o post, embeddings aprendidos por co-ocorrência misturam sinal causal com sinal ligado à exposição do recomendador anterior e ao comportamento do usuário, o que enviesa estimativas de efeito sob shift. O objetivo proposto combina um termo de utilidade (limite inferior via InfoNCE) e uma penalidade sobre quanto a representação revela do usuário (limite superior via NCE-CLUB), com um parâmetro de trade-off. Na prática, um crítico adversarial com gradient reversal entra como perda extra num ranker supervisionado, sem dados randomizados, e o crítico não é usado em serving.

Resultados relatados pelo post: na KuaiRand com atalho plantado, o AUC do DeepFM cai de 0,725 para 0,691 sob shift, enquanto o método fica em 0,722 → 0,721. O teste A/B reporta +0,75% em streams de faixas e -0,61% em skips (números do post, não verificados nos papers).

## O que dá para replicar ou testar

Reproduzir o cenário semi-sintético na KuaiRand (dataset público): plantar uma feature atalho correlacionada ao usuário no treino, randomizá-la no teste e comparar um ranker base contra o mesmo ranker com crítico adversarial e gradient reversal. Não há código linkado no post.

## Por que me interessa

Robustez a mudança de distribuição e viés de exposição em recomendação.

## Estimativa de esforço

- **Leitura:** 30 min pelo post; mais 1h se for ler o paper do NeurIPS
- **Protótipo:** fim de semana, 1 GPU (a verificar)

## Pontos a verificar

- (a verificar) Os papers originais não foram lidos; detalhes do método e dos números vêm só do post.
- (a verificar) Links dos papers no site do Spotify Research: "Causal Representation Learning for Generalisable Recommendation" (NeurIPS 2026) e "Contrastive Representations of Structured Treatments" (npj AI, 2026).
- (a verificar) Não há código público linkado.

## Log

- 2026-12-03: fonte triada (automático, via Telegram).
