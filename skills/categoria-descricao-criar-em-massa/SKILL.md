---
name: categoria-descricao-criar-em-massa
description: Escreve a descrição de VÁRIAS categorias ainda sem descrição, na rede ou num site (--site), com a régua da categoria-descricao-escrever. Só categoria com ao menos 1 artigo finalizado; as outras saem como fila de artigos no relatório. Não reescreve descrição existente e não faz deploy.
---

## Parse de input

- sem args → todos os alvos da rede
- `--site melhoresporte` → só aquele site
- `--dry` → roda o pré-flight, imprime o plano e PARA (não gera nada)

## O que esta skill É (e não é)

Orquestrador leve. **O trabalho editorial é da `categoria-descricao-escrever`** — os sub-agents LEEM aquela SKILL.md inteira e aplicam a régua dela. Esta aqui só coordena: pré-flight, agrupamento, ordem, escrita centralizada, commit e relatório.

**Nunca resumir a régua editorial aqui dentro.** É a mesma disciplina da `artigo-clonar-em-massa` (v1.54.0): resumo inline vira drift silencioso quando a skill individual evolui. Sub-agent do Agent tool não invoca Skill tool, então ele **lê o arquivo** `.claude/skills/categoria-descricao-escrever/SKILL.md`.

## Invariantes

<!-- comum:lote-ajudantes -->
- **Ajudante em primeiro plano; o que morre é refeito no mesmo turno.** Os sub-agents da leva vão com `run_in_background: false`, todos no mesmo bloco de chamadas `Agent(...)`. Se a ferramenta Agent da sessão devolver assíncrono mesmo assim, espere as notificações ou os arquivos de saída, sem polling em loop curto. Não encerre o turno para esperar ("te aviso quando voltar" é defeito: o lote só anda com o turno vivo). Sub-agent que morre (HTTP 429 ou 403, conexão perdida, timeout) ou devolve resultado incompleto: dispare outro para o mesmo item, no mesmo turno, com o mesmo prompt e as mesmas entradas do primeiro (o isolamento não muda). Nunca pule o item nem o conte como feito. Se vários morrerem na mesma leva (em 23/08/2026, 8 de 10 numa leva de 10; com 5 por leva, nenhum), as próximas levas vão com 5.
<!-- /comum:lote-ajudantes -->
- **Só categoria com ≥1 artigo FINALIZADO.** `complete` do `loaders.ts`, não "tem artigo". O pré-flight já filtra; a skill não recalcula.
- **Sub-agent NÃO escreve arquivo e NÃO faz git.** Devolve `{site, categorySlug, html}`. A mãe grava. Motivo técnico: as descrições de um site vivem TODAS no mesmo `config.ts` — N sub-agents escrevendo ali se sobrescrevem. Motivo de projeto: REGRA ZERO (sub-agent não faz git).
- **Paralelismo por GRUPO, sequencial dentro dele.** Ver "Por que agrupar" abaixo.
- **Não toca em categoria que já tem descrição.** Reescrever é trabalho da skill individual, sob pedido.
- **Não faz deploy.** Para em commitado + pushed + VPS pull.
- **Site com `contentLocked`** (chave-mestra) é pulado — o pré-flight já exclui.

## Por que agrupar por categoria, e não por site

A mesma categoria se repete em vários sites da rede:

```
glutamina     7 sites   ← 0 descrições existentes pra semear
termogenico   6 sites   ← 0
bicicletas    3 sites   ← 0
whey-protein  3 sites   ← 5 irmãs existentes
creatinas     3 sites   ← 6
```

Sete sub-agents gerando "glutamina" **ao mesmo tempo não veem o que os outros escreveram**. Todos leem o mesmo disco, todos aplicam o mesmo esqueleto, e saem sete textos irmãos — duplicate content fabricado em série, exatamente o que a régua anti-clone da skill individual existe pra impedir, e fatal pra estratégia SERP-monopoly (2+ sites do MESMO nicho).

Por isso: **grupos em paralelo entre si, sequencial dentro do grupo**, cada item recebendo o HTML que os anteriores acabaram de gerar, além das irmãs que já existem no disco.

Os grupos **sem semente** (glutamina, termogênico, bicicletas) são os mais arriscados: o 1º gera às cegas e cada seguinte só tem os anteriores. Não paralelizar ali de jeito nenhum.

## Pipeline

### Etapa 0 — pré-flight (aborta cedo)

```bash
bash scripts/git-pull-seguro.sh "skill-categoria-descricao-criar-em-massa" || exit 1
bun scripts/categoria-desc-alvos.ts --json   # com `--site {site}` no pedido: acrescente `--site {site}`
```

Devolve `{ total, grupos: [{categorySlug, alvos, irmasExistentes}], pulados }`.

O script usa o `loadSite` REAL do painel pra decidir "artigo finalizado". **Não reimplementar por regex.**

Se `total === 0`, encerra dizendo que não há o que fazer e imprime os `pulados`.

### Etapa 1 — imprimir o plano

Grupos, alvos por grupo, quantas irmãs de semente cada um tem. Marcar os de semente zero. **Dispara direto, sem confirmação S/N** (paridade com as outras skills em massa). Com `--dry`, para aqui.

### Etapa 2 — gerar (paralelo por grupo, sequencial dentro)

Um "runner" por grupo, todos em paralelo (cap 10 grupos simultâneos). Dentro do runner, um sub-agent por vez.

O prompt de cada sub-agent leva **só os deltas** — a régua vem da skill individual, que ele lê:

1. **Leia `.claude/skills/categoria-descricao-escrever/SKILL.md` INTEIRA e aplique a régua dela.** Especialmente a seção "Régua ANTI-CLONE".
2. Alvo: `{site}` / `{categorySlug}` ("{categoryName}").
3. **Não escreva em arquivo nenhum. Não rode git.** Devolva só o HTML. Rascunho ou script que você precisar vai em `{scratchpad}/{site}-{categorySlug}/`, nunca com nome fixo na raiz: os sub-agents dos grupos rodam juntos (o `cand.html` do termogênico foi sobrescrito por outro, 23/09/2026).
4. Contexto de leitura: `sites/{site}/src/config.ts` (nome do site, voz), e os `.mdx` de `content/reviews/` cujo `categorySlug` bate — são os artigos que o §2 tem que refletir.
4.5. Passe o nicho do site (`sites-meta.json`) no prompt. A régua de saúde é a da skill individual ("Health absolutes YMYL banidos"), igual para todas as categorias de suplemento do site; categoria de equipamento em site de suplemento segue sem ressalva de saúde.
5. **Anti-clone — divergir de TODAS estas** (colar o HTML inteiro de cada):
   - irmãs já existentes no disco (`irmasExistentes` do pré-flight)
   - **as que os itens anteriores DESTE grupo acabaram de gerar** (colar o HTML)
   - as outras categorias do MESMO site
6. Retorne JSON: `{ "site": "...", "categorySlug": "...", "html": "<p>…</p>" }` — **tags LITERAIS**, não escapadas.

⚠ Mesmo pedindo, o sub-agent costuma devolver o HTML **escapado** (`&lt;p&gt;`). A mãe tem que desescapar na coleta (`html.unescape` se contiver `&lt;p&gt;` e não `<p>`), senão o gate reprova por "0 parágrafos" — ou pior, gravaria entidade literal no config. Aconteceu nos 7 itens da 1ª execução real. Alguns também vêm com prosa antes do JSON: extrair com regex `\{"site".*\}`.

### Etapa 3 — gate mecânico (por item, antes de escrever)

Reprova e manda o sub-agent refazer (máx 3 tentativas):

- 100-2000 chars · 2-3 `<p>` · zero tag de bloco fora da allowlist
- **zero backtick** e **zero `${`** — o helper joga exceção, e `${` dentro do template literal é interpolação JS que corrompe o `config.ts`
- sem travessão, sem `<!--`, sem `[TODO`
- **zero sequência de ≥6 palavras** igual a qualquer irmã (existente ou gerada no grupo). Contra as que já estão no disco, com ferramenta: `bun scripts/categoria-desc-sobreposicao.ts {site} {categorySlug} <item.html>` (outras categorias do site, sites do mesmo nicho e a mesma categoria nos outros sites da rede; sai 1 se achar). As geradas no grupo ainda não estão no disco: essas a mãe compara pelo HTML que tem na mão.

Não convergiu em 3 → registra no relatório e segue. Nunca grava item reprovado.

### Etapa 3.5 — colisão INTRA-SITE (obrigatória, achada rodando)

O agrupamento por categoria resolve o eixo **cross-site** (mesma categoria em sites diferentes). Ele **não** resolve o eixo **intra-site**: as N categorias de um mesmo site rodam em grupos DIFERENTES, portanto em paralelo, e não veem umas às outras. Num site sem descrição nenhuma, todas geram às cegas entre si.

Não é hipótese. Na 1ª execução real (melhoresporte, 7 categorias, 2026-07-31) deu **2 colisões**:

```
creatinas × whey-protein   mesma família de abertura "Se o seu objetivo é…"
bcaa × pre-treino          8 palavras iguais: "o que realmente muda de um pote para"
```

Então, DEPOIS de gerar e ANTES de escrever, cruzar **todos os itens do mesmo site entre si**:

- zero sequência de ≥6 palavras compartilhada
- famílias de abertura §1 distintas entre todas, olhando também a IDEIA da abertura e não só as palavras
- famílias de fecho §3 variadas: o mesmo movimento de fecho em mais de 1/3 dos itens do site é colisão

As duas últimas foram achadas na 2ª execução real (melhorcozinha, 12 categorias, 02/10/2026), que passou limpa nos 6-gramas contra a rede. O cruzamento entre as 12 achou:

```
micro-ondas × liquidificador   mesma ideia de abertura: os litros da caixa não são o volume útil
10 dos 12 fechos               "O guia do comparativo explica…" (descrever o guia do artigo)
```

Num site sem descrição, cada sub-agent foge das irmãs cross-site e cai no fecho mais à mão, que é resumir o guia do próprio artigo. Ao pedir a reescrita, **dê a cada item um movimento de fecho diferente**, como dica de instalação, cuidado de uso, contraste entre dois tipos ou omitir o §3. Mande também uma lista curta de frases a evitar, tiradas das colisões ("Antes de comprar, confira", "costumam bastar"). Sem isso, a reescrita converge num fecho novo igual em todos.

**Reescrita traz fato novo: confira contra o artigo antes de gravar.** Para fugir da colisão, o sub-agent troca a frase por outra com outro fato, e esse fato ninguém conferiu. No melhorcozinha, a lava-louças reescrita saiu com "a maioria é de embutir, uma é de instalação livre". O artigo diz de embutir para 3 das 9 máquinas e não fala em instalação livre. Ninguém viu antes da publicação. Para cada item reescrito, leia as contagens e os recursos citados nos produtos do `.mdx` (nome, `badge`, `shortDescription`) antes da Etapa 4.

Colidiu → regerar **um** dos dois, passando as OUTRAS do site como material anti-clone explícito (além das irmãs cross-site). Repetir até zerar. A régua individual já manda divergir de "(a) outras categorias do mesmo site" — o que faltava era a mãe **ter o material**, que só existe depois da geração. No fecho repetido, a reescrita é só do §3, e o sub-agent que gerou o item pode fazê-la sem recomeçar (SendMessage).

Sequenciar o site inteiro resolveria na origem, mas custa o paralelismo todo. Gerar em paralelo e consertar a colisão é mais barato e converge: nas 2 ocorrências reais, uma regeração resolveu cada.

### Etapa 4 — escrever (centralizado, 1x por site)

Grava os resultados num `.json` e chama o aplicador. **Não escrever à mão** — é o passo que corrompe `config.ts` se errar, e o script é o mesmo toda vez:

```bash
bun scripts/categoria-desc-aplicar.ts <resultados.json> --dry   # confere
bun scripts/categoria-desc-aplicar.ts <resultados.json>         # grava
```

Formato: `[{ "site": "...", "categorySlug": "...", "html": "<p>…</p>" }]`

O aplicador refaz os checks de forma do gate (slug, backtick, `${`, tamanho, parágrafos, tags, travessão, comentário, placeholder), faz backup por site, encadeia `writeCategoryDescription` em memória com 1 gravação por site e roda o sanity pós-transformação. A sobreposição de 6+ palavras não está no aplicador: fica com a mãe nas Etapas 3 e 3.5, e com o controle depois de gravar (Etapa 5).

Item reprovado não derruba os outros: sai no relatório e o resto grava. Exit 1 se algum site falhou.

**Quem roda é a Bárbara? O aplicador só no `--dry`, e a gravação pelo painel.** O `config.ts` é protegido: a Action `guard-editorial-paths` reverte o envio dela inteiro, com os outros arquivos do commit (18 notas no skill-log de 15/09 a 24/09/2026), e o commit do painel passa. Confira o dono (`bun -e "import { resolverDono } from './scripts/lib/dono.ts'; console.log(resolverDono(process.cwd()))"`); se for `barbara`, rode o aplicador com `--dry` para os checks de forma e grave cada item aprovado pelo painel, que faz backup e commita:

```bash
python3 -c 'import json,sys; [json.dump({"html": r["html"]}, open(sys.argv[2] + "/" + r["site"] + "-" + r["categorySlug"] + ".json", "w"), ensure_ascii=False) for r in json.load(open(sys.argv[1]))]' <resultados.json> <pasta-temporária>
bun scripts/painel-api.ts POST /category-desc/{site}/{categorySlug} <pasta-temporária>/{site}-{categorySlug}.json   # um por item, 200 com "ok": true
bash scripts/git-pull-seguro.sh "categorias-lote"
```

Na Etapa 5, rode a sobreposição e o build depois desse pull e pule o `git add`/`commit`/`push` (o painel já commitou). Conferir que cada entry chegou ao `config.ts` (`grep -c "'{categorySlug}':" sites/{site}/src/config.ts`): a resposta do painel não traz o hash do commit.

### Etapa 5 — validar e commitar

```bash
# controle anti-clone depois de gravar: agora TODAS as descrições do lote estão no disco,
# então o script cruza cada uma com as do mesmo site, do mesmo nicho e da mesma categoria
# nos outros sites, inclusive as do lote.
# Saiu 1 → regerar o item, gravar de novo e repetir antes do commit.
bun scripts/categoria-desc-sobreposicao.ts {site} {categorySlug}   # por item gravado
pnpm --filter {site} build     # por site tocado; Zod + template literal do config
# ⚠ lista EXPLÍCITA dos sites que ESTE lote tocou — nunca o glob sites/*/
git add sites/{site-1}/src/config.ts sites/{site-2}/src/config.ts ...
git commit --only --no-verify -m "feat(categorias): descrição de N categorias em M sites via skill" \
  -- sites/{site-1}/src/config.ts sites/{site-2}/src/config.ts ...
git push origin main
bash scripts/painel-vps-pull.sh
```

Build falhou → reverte aquele site do backup e reporta. `--no-verify` porque o pre-commit bloqueia edição direta de conteúdo.

⚠ **Lista explícita, nunca o glob `sites/*/src/config.ts`, e `--only -- <paths>`.** Duas janelas do Claude Code e o painel da VPS compartilham disco, `.git` e índice: o glob estagia `config.ts` de site que o lote não tocou, e o commit nu leva o índice inteiro.

⚠ **Push rejeitado com outra sessão escrevendo: não resolva por stash** (o stash
é global e varre o trabalho em voo alheio). `git fetch origin && git merge
origin/main --no-edit`, depois empurre.

### Etapa 6 — relatório

- escritas por site/categoria
- reprovadas no gate (com o motivo)
- **`pulados` do pré-flight, agrupado por motivo** — é a fila de artigos a escrever, sai de graça

## Armadilhas

**Não reimplementar "artigo finalizado".** É `complete` do `loaders.ts` (3+ produtos ∧ guide ∧ intro ∧ meta, ou `contentLocked`). O pré-flight importa a função de verdade.

**Slug malformado é abortar o ITEM, não o lote.** `categorySlug` com acento/maiúscula (ex: `pré-treino`) gera `/categoria/{slug}/` 404 **e** deixa a descrição órfã, porque a chave do config é sempre sem acento (bug real 2026-06-19). O pré-flight já manda esses pra `pulados`.

**Categoria só com página de produto NÃO recebe descrição.** A página existe e está no sitemap desde 2026-07-31, mas o texto é ancorado nos artigos — sem eles ele promete o que não existe. Melhor ausente que mentindo, e a página degrada bem (o bloco não renderiza e a linha abaixo já diz "N produtos analisados"). Canon Marcelo 2026-07-31.

**O `§3` é o pior ofensor de clone.** "...antes de o produto chegar na sua casa" é niche-agnostic e o modelo copia verbatim em todo lugar. A régua individual manda variar ou omitir — respeitar.

**Nomes de categoria divergem entre sites** ("Pré Treino" vs "Pré-Treino"). Usar o `categoryName` do pré-flight, que vem do `.mdx` daquele site, e não normalizar por conta própria.

## Registrar desvio de execução (obrigatório quando houver)

SE você (a) executou diferente do que esta skill manda, (b) **criou um passo que ela
não tem**, (c) achou a régua ambígua/contraditória, ou (d) topou com bug numa
ferramenta dela — ENTÃO registre antes de fechar:

```bash
bun scripts/skill-log.ts note <skill> <desvio|ambiguidade|bug|inventou-passo> "<o que fugiu e por quê>" [--ctx=site/slug] [--alvo=<etapa>]
```

Execução limpa **não gera linha** — vazio é dado. O que se lê depois é
`bun scripts/skill-log.ts report`, que conta por skill e destaca o que já bateu
mais de uma vez. Sem `--alvo` a nota cai em `geral` e sai do detector de
reincidência, então **nomeie a etapa** quando ela existir.
