---
title: "FlashRetrieve: Searching 100M+ documents in 56 microseconds"
area: nlp
kind: blog
authors: [Sean MacAvaney, Maik Fröbe, Ferdinand Schlatt, Antonio Mallia, Benno Stein, Nicola Tonellotto]
year: 2026
priority: 2
effort: weekend
tags: [retrieval, sparse-retrieval, bm25, splade, gpu, information-retrieval]
related: []
url: https://retrieval.blog/flash-retr/
saved: 2026-12-10
origin: telegram
status: triaged
---

> **Resumo:** O post apresenta o FlashRetrieve, um motor em GPU para busca top-k exata sobre vetores esparsos (BM25, SPLADE) usando índice BlockMax e limiar crescente para pular blocos. Segundo os autores, atinge latência de dezenas de microssegundos por consulta em coleções de >100M passagens, bem abaixo de baselines em CPU (resultados reportados; só a página do blog foi lida, não o paper).

## Contribuição principal

Busca exata (mesmos resultados dos métodos exatos em CPU) em GPU: um índice BlockMax guarda o peso máximo por bloco; um primeiro estágio calcula limites superiores por bloco em paralelo, e um segundo pontua blocos em ordem decrescente de limite, acumulando em memória compartilhada e descartando blocos abaixo de um limiar global estimado por histograma. Os autores reportam 56 µs por consulta BM25 em 134M passagens do MS MARCO v2 (contra 4.121 µs do PISA MaxScore em CPU) e vantagem sobre baselines em GPU, CPU e aproximados no MS MARCO dev. O principal limite citado é a memória da GPU.

## O que dá para replicar ou testar

Instalar o pacote (`pip install flash-retr`, segundo o post) e comparar latência e throughput com um baseline BM25 em CPU (por exemplo PISA ou PyTerrier) no MS MARCO v1, usando os índices pré-construídos citados no Hugging Face Hub.

## Por que me interessa

Retrieval esparso rápido e exato é um componente útil de pipelines de busca e RAG, e vale entender o trade-off entre custo de GPU e CPU.

## Estimativa de esforço

- **Leitura:** 30 min no post; mais 1h no paper, se confirmado.
- **Protótipo:** fim de semana, 1 GPU.

## Pontos a verificar

- (a verificar) Todos os números vêm do post, via resumo de WebFetch; não foram conferidos com o paper (arXiv 2612.04332, segundo o post) nem reproduzidos.
- (a verificar) Autoria e afiliações conforme o post.
- (a verificar) Hardware usado (RTX PRO 6000) e a comparação de tamanho de índice (~213 B/doc BM25, ~859 B/doc SPLADE-v3) contra embeddings densos.
- (a verificar) Existência e estado do repositório github.com/seanmacavaney/flash-retr e do pacote no PyPI.
- Nenhuma duplicata encontrada em `sources/`.

## Log

- 2026-12-10: fonte triada (automático, via Telegram).
