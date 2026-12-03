---
name: mapa-skills-editoriais
description: Índice COMPLETO das skills do ProjetoAfiliados (as do marketplace afiliados-skills e as que só existem no repositório) — qual usar para cada objeto (bíblia, página de produto, artigo e suas partes, categoria, institucionais, linkagem, clone, lineup, migração, port, leilão, lista e relatórios da Amazon, Analytics, troca de produtos indisponíveis), com pré-requisitos de painel e forma de invocação. Invoque quando estiver em dúvida sobre QUAL skill chamar. Não substitui as skills em si — é o índice delas.
---

# Mapa das skills editoriais

**Regra nº 1:** quando o pedido casa com uma skill, invoque a Skill tool antes de qualquer outra ação. Se o usuário usou slash-command, a SKILL.md já veio carregada: siga-a etapa por etapa como está escrita, sem trocar etapa por execução de memória.
Regra nº 2: curadoria e auditoria só com a SKILL.md correspondente carregada; cada uma documenta armadilhas que o improviso repete.

**Namespace:** prefira a cópia do repo quando ela aparece na lista de skills (o nome sem prefixo de plugin); `afiliados-skills:<nome>` é o cache do plugin, que fica atrás do repo até o `claude plugin update`. Nunca `{hash}:*` (cache fixo de uma máquina; fragmenta versão entre Marcelo e Bárbara). O gate de invocação do `clone-log.ts` aceita os três nomes.
**Frescor:** trabalhando NO repo, a fonte da verdade é
`.claude/skills/{nome}/SKILL.md` (regra completa no CLAUDE.md, seção
"IA editorial"). Fallback pra "Unknown skill": `Read` do arquivo do repo.

Args: as skills de objeto (bíblia, página, artigo e partes, categoria, institucionais, linkagem) aceitam URL do painel OU args canônicos; clone/fila/lineup/leilão/migração aceitam só args canônicos. User falou informal
("preenche a L3250 no melhorimpressora") → mapear pro canônico antes; ambíguo → perguntar.

## Bíblia v2

| Skill | Quando |
|---|---|
| `biblia-preencher` | curar os 7 campos editoriais de UMA bíblia (aceita `--enriquecer` = backfill sem sobrescrever) |
| `biblia-preencher-em-massa` | idem pra VÁRIAS em paralelo (≤10 sub-agents isolados); botão roxo "✨" do produtos.html |
| `biblia-auditar` | auditar+corrigir UMA (aplica sem pedir aprovação; carimba lastAuditedAt + push R2 sempre) |
| `biblia-auditar-em-massa` | idem pra VÁRIAS, isoladas, auto-fix de direção conhecida; 2ª etapa do `--audit` ou sozinha |
| `biblia-criar` | (piloto, só com o Marcelo, só no repo) criar os campos BRUTOS de produto sem bíblia, lendo a Amazon sem conta e o site do fabricante; rascunho por padrão, grava só com o sim dele |
| `biblia-opinioes-revisar` | (piloto, só com o Marcelo, só no repo) revisar as opiniões dos compradores antes do preenchimento; só propõe o que tirar e não grava na bíblia (na criação pela `biblia-criar`, a revisão é aplicada no mesmo lote) |

Pré-requisito das quatro primeiras: bíblia criada + dados brutos + imagem no editor-v2.

## Página individual de produto

| Skill | Quando |
|---|---|
| `pagina-produto-criar` | preencher os 6 campos de UM stub |
| `pagina-produto-criar-em-massa` | todos os stubs vazios de um site (ou subset por ASIN), paralelo; flag `--audit` |
| `pagina-produto-auditar` | audit de UMA página (27 categorias, cruza com bíblia); julgamento é só relatório, o mecânico é aplicado direto |
| `pagina-produto-auditar-em-massa` | VÁRIAS páginas, isoladas (≤10 por leva): mecânica na mãe (audit-editorial + guardas), sub-agents no julgamento; auto-aplica só conserto de FATO; descobre as pendentes sem `-last.md` |

Pré-requisito: stub criado via "+ Nova página de produto" no site detail.
**Página nova parou em 15/11/2026 (decisão do Marcelo: focar em artigos):** estas skills seguem para as páginas que já existem; página nova só com pedido explícito dele.

## Artigo comparativo — partes

| Skill | Quando |
|---|---|
| `artigo-lineup-montar` | escolher QUAIS produtos entram, ordem e papel (`--aplicar` cria o artigo no painel) |
| `artigo-review-criar` | review de UM produto no artigo (6 campos; a escrita vai a um sub-agent isolado que não vê os reviews dos irmãos — v1.128.0) |
| `artigo-intro-escrever` | intro (body markdown) + conserta title fora do padrão |
| `artigo-guia-escrever` | guideContent (5 H2 + extras SERP) — EXIGE concorrentes da keyword EXATA |
| `artigo-meta-escrever` | meta description (última coisa do artigo) |

Pré-requisito: stub via "✦ Criar artigo" / produtos via "+ Adicionar produto". O produto precisa de bíblia pronta; página de produto só no site que monta página para todo produto (desde 15/11/2026; `bun scripts/produto-sem-pagina.ts {site} --so-checar` diz o tipo).
Ordem típica: lineup → reviews → guia → intro → meta → audits.

## Artigo comparativo — auditorias

| Skill | Quando |
|---|---|
| `artigo-reviews-auditar` | TODOS os reviews como conjunto (33 critérios cross-produto; normaliza subtitle/badge) — a cada 3 produtos ou antes de travar |
| `artigo-guia-auditar` | só o guideContent, correção cirúrgica por seção + faq-shuffle |
| `artigo-auditar` | artigo INTEIRO read-only (41 categorias + estruturais + readyToLock) — gate final antes de `contentLocked` |

## Escala / rede

| Skill | Quando |
|---|---|
| `artigo-clonar-em-massa` | clonar um artigo pra site irmão, conteúdo 100% novo das bíblias (full-auto, não deploya, não trava) |
| `artigo-clonar-fila` | N clones em sequência (lista do botão "▶ Agendar fila" do painel) |
| `linkagem-auditar` | linkagem interna do SITE inteiro (propor→aprovar; 2-4 peers/artigo, hub isento) + slug × histórico do GSC (`audit-slugs.ts`) |
| `categoria-descricao-escrever` | descrição de UMA categoria (`/categoria/{slug}/`) |
| `categoria-descricao-criar-em-massa` | várias categorias, agrupadas por categorySlug cross-site (anti-duplicata entre irmãs) |
| `preencher-institucionais` | /sobre/ + /author/ de um site, distintas, E-E-A-T, mais os textos da home (subtítulo, selos, "Como trabalhamos", descrição para o Google) e o modelo novo do autor nos sites criados pelo port (não cobre contato/termos/privacidade) |

## Operação / infra editorial

| Skill | Quando |
|---|---|
| `site-migrar-dominio` | migrar site de domínio com 301 catch-all (5 fases com gate; não registra domínio nem aponta NS) |
| `site-portar-wordpress` | portar WordPress para Astro com o mesmo texto e virar a cadeia inteira para um herdeiro (decisão, conversão, dados de produto, virada, painel, medição de 8 semanas; domínio novo só com decisão do Marcelo) |
| `produtos-indisponiveis-trocar` | trocar o link dos produtos que não se compram mais (página inexistente ou "Não disponível"), mantendo texto, nome e foto do card: leitura, busca, conferência da página, troca, registro, publicação e conferência no ar (leitura mensal dos sites no ar e depois de port) |
| `leilao-garimpar` | analisar a lista mensal de liberação do Registro.br (read-only; registro é decisão do Marcelo) |
| `amazon-lista-sites-auditar` | recomendar quem entra/sai da Lista de Sites do Associados (teto de 50 por conta; lê pelo Chrome da pessoa e só aplica a troca com o sim dela) |
| `analytics-ligar` | ligar o Google Analytics, uma propriedade por site: cria pela API, grava o código no site, confere, publica pelo painel e confere no ar (`conferir` para o que já está ligado) |
| `amazon-relatorios-analisar` | baixar os CSVs mensais do Associados da própria conta (Chrome, com o sim), guardar fora do repositório, consolidar num arquivo único e analisar o que vende e o que caiu (`scripts/amazon-relatorios.ts`) |
| `rede-analisar` | analisar o desempenho da rede (Search Console, Analytics, vendas do Associados, quedas, atualizações do Google, nichos de época) com as regras e os erros já vistos, gravando em `docs/analises/` para os dois lados reverem; modo `conferir` para conferir uma análise só com os arquivos (`scripts/rede-ler.ts`, `scripts/analises-indice.ts`) |

Skills locais do repo (fora do marketplace): `backup-monorepo`,
`painel-launchagent`, `site-criar-workflow` — procedimento de máquina, não editorial.
E `ahrefs-backlinks` (backlinks por endereço no Ahrefs grátis, para onde cada link
chega hoje e o conserto dos que caem na home; usa o Ahrefs logado no Chrome do Marcelo),
`amazon-relatorios-ler` (leitura rápida da tela de relatórios do Associados, no Chrome do Marcelo),
`gsc-pedir-indexacao` (pedido de indexação dos artigos fora do Google pela tela do Search Console, no Chrome do Marcelo, com registro e conferência),
`serp-rodada` (rodada de buscas no Google como no Brasil, com a VPN e o perfil do Chrome sem conta, guardada com data, a coleta dos concorrentes para a página Concorrentes do painel e o guia dos 5 primeiros blogs de uma busca para a `artigo-guia-escrever`, testado em 23/11/2026)
e `autor-trocar` (troca de autor nos sites pequenos: régua, textos sem repetir a rede e a troca mecânica; não publica).

## Por que via Skill tool e não os botões do painel

Decisão Marcelo 2026-05-16: IA editorial roda no Claude Code (assinatura) em
vez dos botões "✦" do painel (API key). Economiza a `ANTHROPIC_API_KEY` e
mantém paridade com os prompts canônicos (`docs/painel/_data/agent-prompts.json`).
Modelo: **o Opus mais novo disponível — nunca Sonnet/Haiku.**
Contexto completo: memória `afiliados.fluxo.preencher-auditar-via-claude-code.md`.
