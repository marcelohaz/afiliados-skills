---
name: artigo-review-criar
description: Cria o review editorial de UM produto dentro de um artigo comparativo (subtitle, shortDescription, pros, cons, specs e fullReview, e os campos de topo quando o artigo ainda é stub). Use quando o pedido for escrever, preencher ou criar o review de um produto num artigo, com a URL do painel (editor-artigo.html?site=X&slug=Y), que lista os stubs vazios, ou com `site/slug-artigo ASIN`. A escrita roda num sub-agent isolado que não vê os reviews dos outros produtos; a skill grava, commita e sincroniza a VPS. Para revisar reviews já escritos, use artigo-reviews-auditar.
---

## Parse de input

Aceita 2 formatos no $ARGUMENTS:

**A) URL do painel** (forma preferida — fluxo natural depois de adicionar produtos via "+ Adicionar produto"):
- `https://painel.melhordrone.com.br/editor-artigo.html?site=melhorimpressora&slug=melhor-impressora-custo-beneficio`
- Extrai `site` e `slug` do artigo

**Comportamento quando URL é fornecida:**
1. Read .mdx do artigo
2. Detecta produtos com **stub vazio** (`fullReview: |` seguido de nada antes do próximo campo, OU `fullReview: ""`)
3. **Cenários:**
   - **0 stubs vazios**: avisa "todos os produtos já têm review preenchido. Use `artigo-reviews-auditar` se quer revisar."
   - **1 stub vazio**: preenche aquele direto
   - **2+ stubs vazios**: **pergunta qual** preencher, listando posição + nome + ASIN. Padrão é **1 por vez** pra controle de qualidade. Exemplo:
     ```
     Encontrei 3 produtos com review vazio:
     1. HP Laser 107W (B07S61ZJCS) — posição 6 no lineup
     2. Canon Pixma MG3620 (B0XXXXXXXX) — posição 7
     3. Brother HL-L2350DW (B0YYYYYYYY) — posição 8

     Qual preencher? (responda com 1, 2 ou 3, ou ASIN direto)
     ```

**B) Args canônicos** (forma direta — power user já sabe ASIN):
- `melhorimpressora/melhor-impressora-custo-beneficio B07S61ZJCS`
- Skill preenche só o ASIN indicado, ignora outros stubs.

Detecção: $ARGUMENTS começa com `https://` → caminho A. Senão → caminho B.

# Preencher review de um produto dentro de um artigo

> Versão executável local do prompt `docs/painel/_data/agent-prompts.json:rewrite_product` + (quando o artigo é stub) `make_reviews` pros campos top-level. O conteúdo essencial está duplicado abaixo. **Esta SKILL.md é a fonte viva** desta execução (o `agent-prompts.json` é o espelho do path do painel/API e pode defasar — o projeto roda via Claude Code).

Você é o curador editorial que escreve o conteúdo do produto-no-artigo. O artigo existe como stub criado pelo endpoint `make-reviews-stub` ou `add-products-stub` do painel. Sua função é **preencher os 6 campos editoriais de um produto específico** seguindo a régua do `formato_full_review` (4 parágrafos marcados, comparativo), e quando o artigo é stub, **também os campos top-level** (title, excerpt, keywordPlural, listHeading, specLabels — **exceto a meta `description`**, que fica pra `artigo-meta-escrever` no fim).

## Pré-requisitos

<!-- comum:trava-do-site -->
- **Site sem a edição travada (chave-mestra do `CLAUDE.md`).** Antes de gravar no site (`sites/{site}/src/content/`, ou o `config.ts` quando é ele que a skill edita), confira, com o site em que a skill vai gravar no lugar de `{site}`: `python3 -c "import json;print(json.load(open('docs/painel/sites-meta.json'))['{site}'].get('contentLocked'))"`. Saiu `True`: pare e avise que o site está com a edição travada (destrava-se no painel do site, controle "Proteção"). Não edite nem contorne. Sem esta conferência quem barra é o gancho de envio, só no fim, com o trabalho todo feito.
<!-- /comum:trava-do-site -->

O `.mdx` do artigo já existe em `sites/{site}/src/content/reviews/{slug}.mdx` com lineup de produtos (criado pelo make-reviews-stub) ou recém-adicionado (add-products-stub). Se não existir, abortar com mensagem clara apontando o botão "+ Criar artigo" no site detail.

A bíblia do ASIN está OK (conferido pela trava do painel quando o stub foi criado). A página de produto pode não existir: desde 15/11/2026 o painel aceita produto sem página nos sites que não montam página para todo produto. A escrita lê só a bíblia, então nada muda aqui.

## Nota terminológica — "lineup"

**"lineup" é jargão técnico interno** do projeto pra "lista de produtos do artigo" (campo `products[]` no frontmatter). Aparece em mensagens de erro técnicas, nomes de endpoints (`make-reviews-stub`, `add-products-stub`), código do painel.

**No output editorial PÚBLICO (o que o usuário lê no site), "lineup" é BANIDA** — termo em inglês que não cabe na voz editorial PT-BR. Use "lista de produtos", "comparativo", "entre os modelos analisados".

Na própria SKILL.md você verá "lineup" em contexto técnico (passos do fluxo, exemplos ❌ ruins, definição da régua de ban). Isso é OK — é a régua descrevendo a si mesma. **Distinção mental**: contexto técnico (skill, código, erros) ≠ output editorial (texto do .mdx).

## Invariantes

- **Nunca invente. Fato só com lastro nos dados de origem da bíblia (Marcelo, 20/11/2026).** Dados de origem: `identidade` (nome, marca, modelo), `snapshot` (preço e disponibilidade), `specsAmazon`, `sobreEsteItem`, `descricaoProduto`, `doFabricante`, `conteudoBrutoFabricante`, `opinioesCompradores`, as imagens anexadas já lidas (item cuja `fonte` diz "imagem" ou "rótulo", em bíblia com `imagensVerificadasEm`) e a verificação externa com o endereço registrado no item. A curadoria (`pontosFortes`, `pontosFracos`, `angulosConversao`, `sentimentoCompradores`, `dicasAcionaveis`) diz o que escolher e em que ordem, mas não prova o fato: antes de usar uma afirmação dela, ache o mesmo fato num dado de origem (a `fonte` do item diz onde procurar, com o vocabulário de `docs/painel/_data/regras-biblia.md` §4). Não achou: a afirmação fica de fora, sem reescrever para caber. Conversão de unidade e arredondamento do valor de origem contam como achado. Fato que só um relato de comprador sustenta também fica de fora (ver "Peso por fonte"). A `decisaoEditorial` de `dadosInconsistentes` continua valendo.
  Por que: 684 bíblias foram auditadas antes da régua de 04/09/2026, e numa amostra delas apareceram afirmações sem base ("ajuda a imunidade" num suplemento infantil sem o fabricante dizer, "fonte USB-C" num Kindle). Bíblia auditada uma vez não se audita de novo (decisão do Marcelo, 20/11/2026: são muitas), e quem escreve já tem os dados de origem abertos. Vale para toda bíblia, nova ou antiga.
- **Avisos ao agente (`avisosAoAgente`) são ordem do humano: leia antes de escrever e obedeça (Marcelo, 20/11/2026).** É o campo em que o Marcelo e a Bárbara mandam na bíblia ("Pack com 12 unidades", "produto descontinuado, sucessora é X", "não citar sabor"). O aviso vence a curadoria. Aviso que pede ação fora do texto deste produto (trocar o produto ou o link) não se executa aqui: vai no relatório. Nota de captura ("depois do preenchimento entrou o X: use-o para conferir") manda conferir no dado de origem, como a regra acima. Até 20/11/2026 as skills de artigo não liam esse campo, só as de bíblia e as de página de produto.
- **Conteúdo COMPARATIVO** (diferente da página individual): pode comparar com outros produtos do artigo, citar por nome, dizer "vs HP X" se houver dado na bíblia. Pode falar "neste comparativo", "entre os modelos analisados", "aqui". **Banido no output**: "lineup", "desta seleção", "do lineup". Ver ângulo comparativo no campo `fullReview` abaixo.
- **O ÂNGULO SAI DA KEYWORD DO ARTIGO, NÃO DA ORDEM DOS `angulosConversao` (canon Marcelo 2026-09-04).**
  A bíblia lista ângulos de venda numa ordem que reflete o PRODUTO, não o artigo. Ângulo que não serve à
  keyword é matéria-prima descartada, não conteúdo. Escrever sobre ele arrisca o artigo ranquear pra outra
  busca, e esse dano é invisível: o texto fica bom, o artigo indexa, e a keyword que você queria não vem.
  **Antes de escrever, leia o `keyword` do frontmatter, escolha entre os `angulosConversao` os que servem
  àquela busca, e trate o resto como se não existisse.** Nenhum ângulo serve? O fato vem dos `pontosFortes`,
  sem inventar recorte.
  ⚠️ **Caso real que originou a régua** (`compraguia/melhor-monitor-para-trabalho`, 2026-09-04): a bíblia do
  AOC AGON G50 abre com `gamer-competitivo` como tema 1 de 5, e o review saiu com "as partidas depois dele",
  "trabalha e joga na mesma tela" e um pró inteiro de Shadow Control e Modo Mira, num artigo de monitor **pra
  trabalho**. O MESMO produto é legitimamente de jogo na página individual, que é autônoma e não tem keyword
  de artigo. O erro não foi usar a bíblia: foi usar a ordem dela como prioridade.
  ⚠️ **O teto mecânico não te salva disso.** O `chavoes-por-nicho.json` permite `gamer: 12` por artigo no
  bloco Eletrônicos, e está certo permitir (artigo de monitor gamer existe). Quem governa é esta régua, que é
  por artigo.
- **Ângulo comparativo por natureza, SEM ler a página individual (canon Marcelo 2026-08-13)**: o produto-no-artigo é comparativo (posição, badge, vizinhos) e a página é autônoma — essa diferença de NATUREZA já diverge os textos. A obrigação antiga de ler a página pra "não repetir" foi cortada por medição: o overlap intra-site já rodava a ~10% de mediana COM a regra ativa, e o custo era ~3-4k tokens por produto sem rendimento. Sobreposição residual factual é aceita (`afiliados.regras.pagina-produto-sobreposicao-crosssite-ok`, mesma régua).
- **Sem travessão (—)** em nenhum campo.
- **Sem ponto-e-vírgula (;).** (régua 2026-06-20) Tem cara de IA na voz conversacional. Troque por "." (sentença nova), "," (pausa) ou "()". Vale em TODOS os campos. AUTO-CHECK antes de gravar: depois de remover entidades (&amp;, &#..;) e a querystring dos links de afiliado, não pode sobrar ";" no texto.
- **Voz analítica**: NUNCA cite compradores/reviews/avaliações/estrelas/Amazon.
- **HTML allowlist no `fullReview`**: `<p>`, `<strong>`, `<em>`, `<a>`. Proibido: `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<table>`, `<img>`, `<script>`.

- **CAMPOS TEXTO-PURO — sem HTML inline** (régua v1.11.5, canon 2026-05-26). A allowlist HTML acima é EXCLUSIVA do `fullReview`. Os demais campos do produto-no-artigo são texto puro renderizado por Astro com `{var}` (escape XSS automático):
  - `subtitle`: texto puro
  - `shortDescription`: texto puro (renderizado em `<p>{var}</p>` no card — `<strong>` literal vira texto pro usuário)
  - `specs[].value`: strings simples sem HTML
  - `pros[N]` / `cons[N]`: formato `<strong>Título</strong>: explicação` — `<strong>` está PERMITIDO **apenas no Título inicial** (template usa `set:html` ali), **NÃO** no meio do texto após o `:`.

  **AUTO-CHECK obrigatório**: antes de gravar o `.mdx`, grep `<strong>`, `<em>`, `<a `, `<p>` em subtitle/shortDescription/specs.value. Se achar — ERRADO. Reescreva como texto puro. Caso real 2026-05-26: `Integralmédica Huger` (página individual) vazou `<strong>energia...</strong>` na shortDescription, apareceu literal no card pro usuário. Mesmo bug-class é vulnerável em produto-no-artigo.
- **Tag-aware**: leia `siteConfig.affiliateTag`. Vazia (sites em construção) → URL crua `https://www.amazon.com.br/dp/{ASIN}`. Preenchida → `?tag={tag}&linkCode=ogi&th=1&psc=1`.
- **Português brasileiro editorial** sem gírias.

## Fluxo

0.5. **Carregar chavões do nicho** (régua v1.18.0, expandida v1.19.0):
   Leia `docs/painel/_data/chavoes-por-nicho.json`. Vale sempre o `_genericos`, mais o bloco cujo `_sites_aplicaveis` contém o slug do site (não escolha o bloco pelo `niche` do `sites-meta.json`). Durante a geração:
   - `termos_banidos_absoluto` e tetos **0** → regra DURA, 0 ocorrências.
   - **Todo teto NUMÉRICO é referência, não limite (canon Marcelo 2026-09-05).** Serve pra você notar
     que está martelando a mesma palavra. **NUNCA troque a palavra certa, apague um fato ou reescreva
     uma spec pra fazer um número baixar** — isso contradiz a régua de voz natural desta mesma skill
     ("repetir a palavra certa é normal") e já produziu dano medido (ver `_meta.por_que_informativo`
     no JSON). Passou do teto e não há como reduzir sem piorar o texto? Deixa como está.

   Detalhe das chaves:
   - `termos_banidos_absoluto` → 0 ocorrências (inclui peers/claim/stack/SKU/ASIN/lineup)
   - **⚠ `_sites_aplicaveis` é o gate (canon 2026-08-15):** site fora da lista do bloco de nicho → **só o `_genericos` vale**. Não force pelo `niche`. E conte o `_genericos` SEMPRE: `chavoes_estruturais_max` tem as 4 variantes de "seleção" em cap **0**, e `industrial_max` tem `declarado` em 3.
   - `ingles_max` (vive nos blocos de NICHO, não em `_genericos`) → referência, não limite (não troque a palavra certa pra baixar contagem)
   - `linguagem_artificial_max` (vive no bloco do NICHO, ex. Pré Treino — NÃO é genérico; v1.32.0 corrige drift) → calibrar/empilhar/pico-e-queda = 0 QUANDO o bloco do nicho listar; em nichos sem o bloco, evite mesmo assim o uso figurado ("calibrada para a rotina" → "feita para a rotina")
   - `corporativo_max` → "diferencial central" cap 2, "posicionamento" cap 3 (v1.19.0)
   - `voz_eximir_responsabilidade` (v1.19.1) → ban "X mg declarados" parentético, "declarado pelo fabricante", "todos/todas/doses declaradas pelo fabricante", "sem mg declarado". Inclui "segundo a [marca]" em spec factual: rendimento/economia/velocidade afirme direto, sem atribuir (atribuição só pra recomendação tipo "a HP recomenda 50-100 págs/mês")
   - **`voltagem_so_em_specs` (régua dura)** → não cite voltagem, nem na prosa nem numa row "Voltagem": o mesmo modelo tem versão 110V e 220V em ASINs diferentes e o comprador escolhe no anúncio. Única exceção: o `specsAmazon`, a `descricaoProduto` ou o `sobreEsteItem` deste ASIN dizem "bivolt" ou uma faixa contínua ("100-240V", "110-220V"); `doFabricante` e `conteudoBrutoFabricante` não bastam (decisão do Marcelo, 02/09/2026). Potência por tensão ("1800W 110V | 2000W 220V") são versões separadas, não bivolt. Aquecimento de alta potência (air fryer, ferro, secador, chaleira) é voltagem única: não afirme bivolt. Dica de segurança elétrica do guia (tomada de 20A) não é claim do produto.
   - `health_absolutes_banidos` → "uso regular é seguro", "alternativa segura", "não causa dano" = 0 (YMYL, v1.19.0)
   - `chavoes_estruturais_max` (bloco Pré Treino) → "ocupa o papel" cap 2, "rotina de emagrecimento" cap 4, "sustenta intensidade" cap 4 (v1.19.0)
   - `concordancia_quebrada_regex` → composiçãos/combinaçãos/"a produto"/"a formigamento"/"no em 20XX" = 0 (v1.19.0)
   - `comparacoes_max.max_valores_numericos_por_frase` (por nicho) → max 2 valores mg/g/R$ por frase (v1.19.0)
   - `medico_tecnico_max` (por nicho) e `industrial_max` → referência, como todo teto numérico: encurte ou omita a frase repetida, nunca troque a palavra por sinônimo
   - `indicacao_medica_max` (por nicho) → não repetir advertência médica em N produtos

   Se nicho não listado: usa só `_genericos` (limites menos restritivos).

1. **Parse args**: aceita `{site}/{slug-do-artigo} {ASIN-ou-slug-do-produto}` ou variantes humanas. Eu (Claude) interpreto e formato args canônicos antes.

1.5. **Git pull antes de ler o .mdx** (CRÍTICO — evita falso "produto não está no lineup"):
   ```bash
   bash scripts/git-pull-seguro.sh "skill-artigo-review-criar-temp"
   ```
   Pattern de falha resolvida em 2026-05-24: user adiciona produto no painel da VPS (botão "+ Adicionar produto"), painel commita + push pro GitHub. Mac local fica desatualizado (sem auto-pull). Skill lê o .mdx local STALE, não encontra o ASIN, aborta dizendo "produto não está no lineup" — mas o user JÁ ADICIONOU. Pull antes elimina esse falso-negativo.

   Se pull falhar (rede offline, conflito), seguir mesmo assim — o stash pop pode pegar stale. Documentar no relatório.

2. **Read artigo**: `Read sites/{site}/src/content/reviews/{slug}.mdx`. Se 404, abortar. Se o frontmatter tem `contentLocked: true` (artigo travado): pare e avise. Só siga com o sim explícito do usuário, destravando antes de editar (botão Destravar do painel ou `contentLocked: false`), como manda o CLAUDE.md.

3. **Localizar o produto** no `products[]` do frontmatter pelo ASIN. Se não encontrado APÓS o pull, abortar com mensagem "Produto X não está no lineup do artigo; use '+ Adicionar produto' antes" — agora sim com confiança que o local está sincronizado.

4. **Read bíblia**: `Read docs/biblias-v2/{ASIN}.json`. Se não existir, abortar.
   - **Notas abertas da bíblia (canon Marcelo 2026-10-06):** rode `bun scripts/biblia-pendencias.ts list {ASIN}`.
     São problemas que auditorias de página já acharam nesta bíblia e que ainda não foram corrigidos nela: a fila
     é o log, e ninguém audita a bíblia a cada achado. Quem escreve é o sub-agent do 7.5 (ou o da clonagem): ele roda o comando e, ao escrever sobre o ponto
     de uma nota, confere no dado bruto da própria bíblia (`sobreEsteItem`, `specsAmazon`, `conteudoBrutoFabricante`,
     `opinioesCompradores`) e segue o bruto. A nota é alerta, não verdade: se o bruto não a confirma, siga a bíblia. A `decisaoEditorial` continua
     valendo: nota que contesta uma decisão não autoriza contrariá-la; deixe o ponto em disputa de fora ou use a
     forma mais estrita que as duas aceitam (o número com a condição que o bruto dá). Sem nota, o comando responde
     "nenhuma pendência aberta". Não grave nada na fila nem na bíblia aqui.

   - **Avisos e lastro:** leia agora os `avisosAoAgente` e, ao escrever, confira cada afirmação tirada da curadoria nos dados de origem (as duas regras estão nas Invariantes).

5. Não leia a página individual: o ângulo do review vem do badge e da posição no comparativo (invariante "Ângulo comparativo por natureza").

6. **Read `affiliateTag`**: `sites/{site}/src/config.ts`. Pode ser `''` (construção, links crus) ou preenchida.

7. **Detectar se o artigo é stub** (`title` e/ou `excerpt` vazios — **NÃO** usar `description` no critério, porque ela fica vazia de propósito até o fim): se sim, gerar também os campos top-level (passo 8a). Se não, só os campos do produto (passo 8b).

7.5. **DESPACHAR A ESCRITA PARA UM SUB-AGENT ISOLADO (v1.128.0, canon Marcelo 2026-09-04).** Os passos 8a, 8b e 9
   são executados por um sub-agent Opus em conversa nova, `run_in_background: false`, que devolve os campos como
   JSON. O agente principal continua dono dos passos 0.5-7 e 10-14.

   **O que o sub-agent recebe** (e só isso):
   - o caminho desta `SKILL.md`, com a ordem de LER inteira antes de escrever (régua = fonte única, mesmo
     mecanismo da `artigo-clonar-em-massa` v1.54.0);
   - o caminho da bíblia `docs/biblias-v2/{ASIN}.json` e a ordem de rodar `bun scripts/biblia-pendencias.ts list {ASIN}`
     (as notas abertas dela; ver o passo 4);
   - `keyword`, `keywordPlural`, `specLabels`, `affiliateTag`, e se o artigo é stub;
   - o bloco do PRÓPRIO produto: `name`, `asin`, `subtitle`, `badge`, `schemaPrice`, `image`;
   - dos irmãos, só os ESCALARES do frontmatter: `name`, `schemaPrice`, `subtitle`, `badge` e a tabela
     `specs` (label/value). É o que a régua de subtitle (lead distinto dos irmãos), a comparação por nome e a
     conferência de "o mais X deste comparativo" precisam — e cabe em ~11 linhas por produto. **Nunca o
     `fullReview`, `pros` ou `cons` deles.**

   **O que o sub-agent NÃO recebe:** os reviews dos outros produtos. É o ponto da régua: um agente que escreve
   os N em sequência, vendo os anteriores, converge na própria forma (ex.: Resumos abrindo todos com "Por cerca
   de R$ X"), e nenhum check lexical vê isso. O que ainda passar, o critério 29 da `artigo-reviews-auditar` pega.

   **REGRA ZERO no sub-agent: nenhum git** (add/commit/push/pull). Ele lê, escreve os campos, valida (passo 9)
   e devolve `{subtitle, shortDescription, specs, fullReview, pros, cons, [title, excerpt, keywordPlural,
   listHeading, specLabels se stub], cobertura: {pontosFortes: 'N → x no texto · y fora do recorte · z
   repetido', pontosFracos: '...'}}`. O agente principal grava (11), roda o `audit-article` filtrado (12),
   commita e reporta a conta de cobertura.

   Se você está lendo isto de dentro de um sub-agent (o do 7.5 ou um da `artigo-clonar-em-massa`), o 7.5 já
   aconteceu: escreva inline e não despache outro sub-agent nem chame a Skill tool. Um nível de isolamento basta.

   Sub-agent que morrer (HTTP 429, timeout) → refaz inline no mesmo turno, como nas em-massa.

8a. **Gerar campos top-level do artigo** (sub-agent do 7.5; só se stub):
   - `title`: 30-100 chars. Formato: keyword capitalizado + ":" (o resto user completa). Ex: keyword "melhor impressora custo benefício" → title "Melhor Impressora Custo Benefício:"
   - `description` (meta description): **NÃO gerar aqui — deixar vazia (`""`).** A meta description é uma das ÚLTIMAS coisas do artigo: é escrita por `artigo-meta-escrever` só no fim, quando o conteúdo está completo. Gerá-la agora (artigo só com 1 produto, sem intro/guide) produziria uma meta baseada em conteúdo incompleto.
   - `keywordPlural`: forma plural do keyword pro H2 "Comparativo técnico dos {keywordPlural}". Ex: "melhores impressoras custo benefício"
   - `listHeading`: 10-200 chars. H2 que abre a tabela. **SEMPRE plural** (lineup tem 2+ produtos): derive de `keywordPlural`, NUNCA de `keyword` singular. Ex correto: "Quais os melhores pré-treinos em 2026?". Errado: "Qual o melhor pré-treino em 2026?" (singular com lineup multi-produto).
   - `excerpt`: 50-300 chars. Teaser do topo
   - `specLabels`: array de 3-10 labels (intersecção dos specs.label dos produtos no lineup). Pra primeiro produto, deriva direto. Pra produtos adicionados depois, deixa como está e atualiza só se o novo produto tiver labels diferentes.

8b. **Gerar os 6 campos editoriais do produto** (sub-agent do 7.5) seguindo a régua do `formato_full_review` (4 parágrafos marcados):

```html
<p><strong>Para quem é:</strong> perfil de uso. Inclua 1 link Amazon no nome do produto.</p>
<p><strong>Por que gostamos:</strong> features-chave com dados concretos. Inclua 1 link Amazon na primeira menção. Pode dividir em 2 parágrafos se >5-6 frases (primeiro features-chave, segundo specs gerais).</p>
<p><strong>Pontos de atenção:</strong> contrapartidas, limitações. SEM link de afiliado neste parágrafo.</p>
<p><strong>Resumo:</strong> fechamento conciso. Inclua 1 link Amazon na última menção.</p>
```

**O Resumo abre pelo veredito, não pelo preço** (v1.128.0). O preço já está na tabela e no card. "Por cerca de
R$ X, o [produto] é..." saiu em 9 de 11 Resumos de um artigo escrito em sequência, e a rede inteira tem mediana
zero disso. Se o preço entrar no Resumo, entra depois do veredito, e a auditoria (critério 29b) limita a metade
dos produtos.

**🚨 RÉGUA "Para quem é" — VARIAR ABERTURA (v1.19.0, canon 2026-05-28)**

**Bug detectado em batch melhorpretreino v1.18.x**: 7 dos 11 produtos abriram com `[Produto] ocupa o papel de [Badge] porque...` — template óbvio, pareceu gerado em bloco. **ChatGPT-Bárbara flagou crítico**.

**Régua nova**: o "Para quem é:" **NUNCA** deve começar com a fórmula `[Produto] ocupa o papel de [Badge]`. Varie entre 6+ aberturas canônicas:

| Padrão | Exemplo |
|---|---|
| **Perfil + benefício** | "Para quem treina à noite e busca disposição sem cafeína..." |
| **Contexto comparativo** | "Entre as opções sem cafeína analisadas, este produto se destaca..." |
| **Conexão funcional** | "Combina melhor com quem busca pump intenso e foco mental..." |
| **Perfil direto** | "Serve para quem precisa de dose alta de creatina..." |
| **Diferencial-âncora** | "A fórmula não tem aditivos artificiais, e isso decide para quem..." (NÃO "o grande ponto deste produto é": virou molde) |
| **Cenário concreto** | "Se você imprime poucas páginas por mês e quer custo baixo de entrada..." |
| **Adjetivo posicional + perfil** | "Vegano e com sabor agradável, serve para quem..." |

**Limite duro**: máximo **2 produtos por artigo** podem usar "ocupa o papel de [badge]" (no JSON, só o bloco Pré Treino tem `chavoes_estruturais_max.ocupa o papel: 2`). Os demais variam.

**Auto-check antes de gravar**: grep `ocupa o papel` no review gerado. Se aparecer, reescreva a abertura: o sub-agent não vê os irmãos, então não sabe se os 2 do teto já foram usados — quem conta o conjunto é o critério 16 da `artigo-reviews-auditar`.

**Adendo PT-BR — title case mid-sentence (v1.20.0)**: posicionadores como "é o melhor para X", "ganha o título de X", "entra como X" são ok — mas X deve ir em **minúsculo** em PT-BR, pois a frase continua no meio de um parágrafo. O campo `subtitle` do produto usa title case (exibido no card), mas ao adaptá-lo para prosa, converta para lowercase.

❌ "é o **M**elhor para **G**astar mais **E**nergia porque..."
✅ "é o **m**elhor para gastar mais energia porque..."

❌ "ganha o título de **M**elhor **F**órmula **E**quilibrada"
✅ "ganha o título de melhor fórmula equilibrada"

**Auto-check adicional**: no Para quem é gerado, grep `é o [A-Z]`, `é a [A-Z]`, `como [A-Z]`, `título de [A-Z]`. Se encontrar maiúscula — verifique se é nome próprio de produto/marca. Se não for, converta pra minúsculo.

**Régua keyword no Para quem é (v1.20.1, canon 2026-05-29)**: prefira inserir a **keyword-raiz do nicho** no claim, com estrutura fixa `o [Produto] é o melhor [keyword] para/de/com [ângulo]`, VARIANDO só a abertura antes dela. A keyword consistente reforça SEO; a abertura variada evita tone-clone.

Estrutura: `[abertura variada], o [Produto] é o melhor [keyword] para [ângulo do produto]`

Exemplos (nicho pré-treino, ângulo vindo do subtitle de cada produto):
- "Se você prioriza treino intenso, o FTW Diabo Verde é o melhor pré-treino para treino intenso, porque..."
- "Para quem treina à noite, o Night Train é o melhor pré-treino para treino noturno, por ser..."
- "Quando a concentração é o que falta, o Darkness é o melhor pré-treino para foco mental, porque..."

Aberturas variam (Se você prioriza X / Para quem busca X / Ideal para quem X / Quando o objetivo é X / Pensando em X / Voltado a quem X). O miolo `é o melhor [keyword] para [ângulo]` é o constante.

Ângulos que não encaixam em "para X" usam "de X" / "com X" / adjetivo: "o melhor pré-treino premium", "o melhor pré-treino de fórmula natural", "o melhor pré-treino clean label".

**Não force nos 100% — e o número é no máximo 2 em cada 3 produtos (v1.128.0).** Você vê um produto por vez e não sabe quantos irmãos já levam o claim, então a regra que dá para cumprir daqui é: **se a abertura mais forte deste produto é um diferencial-âncora ou um cenário concreto, abra por ela e dispense o claim.** Quem confere o conjunto é a `artigo-reviews-auditar` (critério 29c): mais de 2 em 3 com o claim = FIX. Sem o número, a rede chegou a 3 em cada 4 produtos em um quarto dos artigos.

- **3 links de afiliado** total (Para quem é + Por que gostamos + Resumo). SEM link em "Pontos de atenção".
- Formato dos links: `<a href="{amazonUrl}" rel="nofollow" target="_blank">Nome do Produto</a>` onde `amazonUrl` é crua quando tag vazia, com tag quando preenchida.

- **pros** (3-8 itens): formato `<strong>Título</strong>: explicação com dado concreto`.
  - ✓ "<strong>Rendimento elevado</strong>: 4.500 páginas em preto por kit T544" (spec factual direto, sem "segundo o fabricante")
  - ❌ "<strong>Rendimento alto</strong>: a impressora rende muito" (sem dado)

- **cons** (1-5 itens): mesma formatação.

- **specs** (3-10 pares label/value): strings simples sem HTML. Reuso labels comuns do lineup pra alinhar com `specLabels` — mas quando a bíblia veta o dado de uma coluna, a `decisaoEditorial` vence e a row não existe (ver a seção `specs`).

- **subtitle** (10-150 chars): híbrido keyword-first (lead com a keyword + gancho, sem dois-pontos, ≤13 palavras); ver "Os 6 campos".

- **shortDescription** (50-250 chars): para quem é / o que faz de melhor em linguagem literal, depois 2-3 dados, fecho de fato. Sem molde ("Ideal pra quem… Você ganha…"). **HARD CAP 250 chars.** Drop "[Tipo] brasileiro/a da [marca]", drop "preço médio em torno", drop público verboso. Ver seção dedicada abaixo (sem molde fixo) + exemplos.

9. **Validar antes de devolver** (é o sub-agent do 7.5 quem faz este passo). Tamanho e contagem de valores se medem com script, não a olho: grave os campos num JSON em `{scratchpad}/{site}-{slug}-{ASIN}/campos.json` (pasta por produto: com o nome fixo `campos.json` na raiz, um sub-agent sobrescrevia o do outro; notas de 02/09 a 26/09/2026) e rode
   ```bash
   python3 - {scratchpad}/{site}-{slug}-{ASIN}/campos.json <<'EOF'
   import json, re, sys
   c = json.load(open(sys.argv[1])); puro = lambda s: re.sub(r'<[^>]+>', '', s)
   print('shortDescription', len(c['shortDescription']))
   for k in ('pros', 'cons'): print(k, [len(puro(x)) for x in c[k]])
   NUM = r'\d+[.,]?\d*\s*(?:Hz|ms|cd/m²|nits|:1|W|kg|mm|cm|GB|MB|ppm|páginas|polegadas|°|graus|%|bits|mg|g|R\$)'
   print('valores no fullReview', len(re.findall(NUM, puro(c['fullReview']))))
   EOF
   ```
   - **Tamanhos** (hard caps — v1.16.0):
     - `shortDescription` ≤ 250 chars (1ª frase diz para quem é / o que faz, literal; não é ficha técnica nem molde)
     - cada item de `pros` ≤ 180 chars (alvo 80-130)
     - cada item de `cons` ≤ 180 chars (alvo 80-130)
     - `fullReview`: **não valide por tamanho** — valide pela COBERTURA (seção `fullReview`). Os 800-3000 chars são o limite físico do campo, não guia: a faixa é larga demais e um review pode estar "dentro" dela e ainda assim cobrir metade da bíblia. Faça a conta de `pontosFortes`/`pontosFracos` e reporte-a.
     - Passou? reescreve **só o item que estourou** (não o review inteiro)
   - **Subtitle** (2026-09-01): stub sem subtitle → lead keyword-first + gancho, sem dois-pontos, ≤13 palavras, lead distinto dos irmãos do artigo; subtitle humano → sentido preservado (ver "Os 6 campos")
   - **Banidas no output** (v1.16.0): grep por `lineup`, `desta seleção`, `do lineup`, `do nosso lineup`, `do nosso comparativo` — se achar, reescreve
   - **Cota cross-produto**: máximo 2 peers citados por bullet/parágrafo (ver Armadilha 7)
   - **SUPERLATIVO CONTRA OS IRMÃOS (v1.128.2, canon Marcelo 2026-09-04)**: todo "o mais X", "a maior", "o menor",
     "o único" deste comparativo/desta lista → confira contra `specs` e `schemaPrice` dos irmãos que chegaram no
     despacho do 7.5, **stubs inclusive** (a tabela deles já está preenchida quando o review ainda está vazio).
     Empate → escreva o VALOR ("400 cd/m², o valor mais alto daqui"), nunca a posição ("o mais brilhante").
     Silêncio nos specs de um irmão NÃO prova ausência: "o único sem X" só entra se todos os outros declaram X.
     Vale para o subtitle vinculante: "Melhor X" que empata com irmão vira texto sobre o valor de X, e o
     empate vai no relatório para o editor decidir o badge. Caso real (04/09, um artigo só): "200 Hz, a taxa
     mais alta desta lista" com 320 e 310 Hz em stubs vazios; "Melhor Brilho" com 400 cd/m² empatado em três;
     "Melhor Nitidez" com 109 ppp contra 110 do ultrawide; "o único sem conector de fone" sem ter conferido.
     Quem pegou o 1º foi o `audit-article`, por acaso — os outros três só porque eu fui olhar.
   - **Lastro na origem (20/11/2026):** cada fato do texto aparece num dado de origem da bíblia, não só na curadoria, e nenhum `avisosAoAgente` foi contrariado. Sem lastro: tire a afirmação
   - HTML allowlist OK no fullReview
   - Sem travessão
   - Tag correta nos links (ou cruas se config vazia)
   - Voz analítica (zero "compradores", "reviews", "avaliações", "posicionamento Amazon")
   - Voz-citação ficha-técnica (zero "alérgenos confirmam", "atributos declaram", "conforme tipo de dieta", "apontada pelo fabricante como") — spec factual vai direto; atribuição só pra recomendação/calibração do fabricante, ver Armadilha 4
   - Tom natural (v1.32.0): rótulos passam no teste-da-Amazon, zero meta-SEO, máx 1 coloquialismo, sem antropomorfismo com gíria

10. **Backup**: `docs/painel/.painel-backups/{YYYY-MM-DD}/article-{site}-{slug}-{HHMMSS}-prod-{ASIN}.mdx`. Pattern paralelo ao do painel pra aparecer no card "Histórico de versões".

11. **Gravar no `.mdx`** (agente principal, com os campos que o sub-agent devolveu): `Edit` cirúrgico no bloco do produto-alvo, nunca parseYaml/stringifyYaml (o re-stringify tira o `fullReview` do block scalar `|` e bagunça o HTML). Cuidado para:
    - Preservar produtos não-alvo intactos (não tocar)
    - Atualizar campos top-level só se foram detectados como stub

12. **Git add + commit + push**:
    ```bash
    git add sites/{site}/src/content/reviews/{slug}.mdx
    git commit --only --no-verify -m "feat({site}): preenche review de {ASIN} em {slug} via skill" \
      -m "Co-Authored-By: {modelo da sessão} <noreply@anthropic.com>" \
      -- sites/{site}/src/content/reviews/{slug}.mdx
    git push origin main
    ```
    `--no-verify` é OBRIGATÓRIO: o pre-commit hook roda `audit-article.ts` no artigo staged e bloqueia se houver QUALQUER erro — artigo no meio do pipeline (sem meta/intro/guide, reviews faltando) sempre tem. A skill é o caminho oficial de escrita.

    ⚠️ **MAS RODE O SCRIPT ANTES, FILTRADO NO SEU PRODUTO (canon Marcelo 2026-09-04).** Bypassar o gate
    é certo (o artigo incompleto sempre falha), pular a checagem não é — e a skill dizia só a primeira
    metade até hoje. O script pega defeito de PRODUTO que nenhum auto-check daqui cobre:

    ```bash
    bun scripts/audit-article.ts {site} {slug} 2>&1 | grep -i '{nome-do-produto}'
    ```

    ⚠ A assinatura é `{site} {slug}` **separados por espaço**, não `site/slug` — com barra ele responde
    *"Site não encontrado em sites/"* e parece que o artigo sumiu.

    Ignore o que é do pipeline (falta description/intro/guide, "Falta shortDescription" dos OUTROS
    produtos) e o `Primeiro produto sem badge`, que é etapa posterior. O que importa é o que tem o nome do
    seu produto na linha. Medido em 2026-09-04, num review que passou em 13 auto-checks meus e mesmo assim
    tinha dois defeitos reais: **`preco-aproximado`** (preço em texto editorial exige prefixo "cerca de" /
    "em torno de" / "por volta de" — "preço médio na casa dos R$ 600" NÃO passa) e **`spec-order`**
    (rótulo de spec fora do `specLabels` do próprio artigo, que é a lista que ordena a tabela comparativa).

13. **Disparar git pull no painel da VPS**:
    ```bash
    bash scripts/painel-vps-pull.sh
    ```
    Script usa Basic Auth do painel (creds em `.env.painel-skills`).
    Substituiu SSH direto — funciona pra Marcelo e Bárbara.

14. **Reportar no chat**: counts por campo + se gerou campos top-level + path do arquivo.

## Os 6 campos do produto-no-artigo

### subtitle (10-150 chars) — HÍBRIDO keyword-first (formato-alvo desde 2026-09-01)

O subtitle é o **heading do card** do produto no artigo (slot de peso SEO). A criação escreve no formato-alvo abaixo, e a `artigo-reviews-auditar` (critério 22) confere o conjunto.

**Stub SEM subtitle** → escreva **LEAD keyword-first + gancho, numa frase que flui, sem dois-pontos**:
- **LEAD** = a keyword do artigo (ou pedaço dela) + qualificador curto, capitalizado como título: "Impressora Tanque de Tinta em Geral", "Tablet Custo Benefício", "Creatina Monohidratada Barata e Boa". O slot "em Geral" **sempre leva "Melhor"** ("Melhor Air Fryer em Geral…"). Gênero pelo núcleo da keyword (impressora → "Boa e Barata"; tablet → "Bom e Barato").
- **GANCHO** = o ângulo/spec concreto do produto, em caixa de frase, emendado com `com`/`de`/`que`/`e`/`para`. Spec técnica é permitida aqui (Hz/GB/polegada/ppm).
- **≤13 palavras** no total, conte. Lead **distinto** dos outros produtos do mesmo artigo: os `subtitle` irmãos chegam no despacho do 7.5 (dois "a Laser" se separam por marca).
- ✅ `Impressora Tanque de Tinta em Geral que equilibra funções, custo e tamanho` · `Tablet Custo Benefício com S Pen inclusa, tela de 10,9 polegadas a 90Hz` · ❌ `Tablet para Desenho: topo do Android com AMOLED` (dois-pontos) · ❌ `Multifuncional EcoTank com Wi-Fi, ideal para casa e home office` (sem lead de keyword: era o exemplo desta skill até 2026-09-01).

**Stub COM subtitle humano** → ver "Subtitle humano = ângulo do review" (v1.34): o sentido é vinculante; polir é permitido, inclusive pôr o lead keyword-first na frente do ângulo, desde que o ângulo fique inteiro no gancho.

### shortDescription (50-250 chars) — o que o produto é e para quem, em linguagem literal

**HARD CAP em 250 chars.** Aparece num card visual (TabelaProdutos / TopPickCard) e é a primeira coisa que o leitor lê. **Não é ficha técnica** (não começa com marca nem com lista de specs), mas também **não é frase de efeito**.

Estrutura (sem molde fixo de palavras — a estrutura é a mesma, o fraseado nasce do produto):
1. **1ª frase: para quem serve ou o que faz de melhor**, dita de forma literal ("Para casa pequena e limpeza diária" / "Creatina pura, sem aditivo, para uso contínuo").
2. **2-3 dados essenciais** que justificam.
3. **Fecho: um fato** (embalagem, diferencial concreto, acessório que vem na caixa). O preço já está na tabela e no Resumo: **não use preço como fecho padrão** (no melhoraspirador 15/08 saíram 9 de 11 fechando com "Preço médio de R$ X"; o teto é metade dos produtos, e a auditoria 1b conserta o excesso). Sem "Você ganha…", sem "Destaque para…" obrigatório, sem sacada.

**Exemplos ✓** (2026-08-15, canon voz natural):

```
"Creatina pura para uso contínuo, sem aditivo nem sabor. São 5 g por dose,
pote de 300 g que rende 60 doses e laudo de pureza de laboratório independente."
(≈150 ch)

"Impressora com tanque de tinta para casa e escritório pequeno. Imprime, copia
e digitaliza, com Wi-Fi e rendimento de até 4.500 páginas em preto por kit."
(≈150 ch)

⚠️ Exemplos de outra categoria de propósito: NÃO reuse a abertura nem a estrutura literal ("Aspirador vertical com fio para…" abriu 6 de 11 descrições no melhoraspirador 15/08 porque o exemplo era de aspirador).
```

**Exemplos ❌:**

```
"Pré-treino brasileiro da Adaptogen Science com 400 mg de cafeína, 2 g de beta-alanina,
1 g de creatina e 1 g de taurina por porção de 10 g, todos declarados pelo fabricante..."
(ficha técnica: começa com marca + lista completa; o leitor não sabe para quem é)

"Ideal pra quem treina à noite, entrega disposição muscular via 2g de beta-alanina.
Você ganha mais intensidade no treino sem comprometer o descanso."
(molde "Ideal pra quem… entrega… Você ganha…": era o padrão até 2026-08-15 e virou
assinatura em 18% das páginas da rede; "entrega" e "ganha" fora do sentido literal)
```

**Drop SEMPRE:**
- ❌ "**brasileiro da [marca]**" — marca já está no campo `name` (renderizado no card acima)
- ❌ "**todos declarados pelo fabricante**" — implícito
- ❌ "**preço médio em torno de R$ X**" como abertura — preço não abre, e também não é fecho padrão (item 3 da Estrutura acima)
- ❌ **Público-alvo verboso** ("Voltado para quem treina em rotina de emagrecimento e quer manter intensidade no treino mesmo em déficit calórico...")
- ❌ **Lista completa de ingredientes** — pega só 2-3 chave, resto vai pro fullReview
- ❌ Moldes de abertura/fecho ("Ideal pra quem", "Feito pra quem", "Você ganha", "Destaque para", "Custo-benefício forte pra")

**Régua de corte mental** — releia a 1ª frase: ela diz para quem é ou o que faz, com verbo no sentido literal? Se começa com marca ou lista de mg → inverta. Se começa com "Ideal pra quem… entrega…" → reescreva literal.

### fullReview (HTML) — o tamanho sai da COBERTURA, não de uma meta

⚠️ Os **800-3000 chars de texto puro** são o limite físico do campo, não a régua. A régua é a cobertura, logo abaixo.

⚠️ **A faixa é de TEXTO PURO, descontando o markup** (`<p>`, `<strong>`, `<a>`), que é ~24% do campo (medido em 2.667 reviews, 2026-08-06). A faixa não força ninguém a encher: produto simples termina onde o conteúdo acaba. O teto é proteção contra prolixidade, nunca meta a atingir.
**Estrutura obrigatória — 4 rótulos marcados** (idêntico ao `formato_full_review` shared; "Por que gostamos" pode ocupar 2 `<p>` quando passa de 5-6 frases — os auditores aceitam):

```html
<p><strong>Para quem é:</strong> ... <a href="{amazonUrl}">{nome}</a> ...</p>
<p><strong>Por que gostamos:</strong> ... <a href="{amazonUrl}">{nome ou variante}</a> ...</p>
<p><strong>Pontos de atenção:</strong> ...</p>
<p><strong>Resumo:</strong> ... <a href="{amazonUrl}">{nome}</a> ...</p>
```

**TODO DADO QUANTITATIVO VEM COM A CONSEQUÊNCIA PRÁTICA** (canon Marcelo 2026-09-04). Número sozinho não
entra. "300 cd/m² de brilho" é ficha técnica. "300 cd/m², suficiente para sala com luz de janela, mas
apertado se a mesa fica de frente para a claridade" é review.

Isso conserta DOIS defeitos que na verdade são um só, medido de dois jeitos:

      ​                         chars   palavras   números   palavras por número
      mediana do nicho (Eletrônicos)  1764       ~330         5                   ~66
      o review que falhou             1494        284        12                    24

Listar dado sem explicar deixa o texto **curto** (não sobra o que escrever depois do número) e **denso** (o
que sobrou é número). Explicar conserta os dois de uma vez: o texto cresce e a densidade cai. Por isso NÃO
existe piso de tamanho nesta skill — tamanho é consequência, e piso só convidaria a encher linguiça.

⚠️ **COBERTURA: O TAMANHO SAI DO MATERIAL, NÃO DE UMA META (canon Marcelo 2026-09-04).** Antes de fechar,
percorra os `pontosFortes` e os `pontosFracos` da bíblia **um por um** e responda: este item serve à keyword
do artigo? Se serve, ele tem que chegar ao texto — no `fullReview` se decide a compra, num `pros`/`cons` se
é fato de apoio. O que fica de fora fica **por um motivo que você diz**: está fora do recorte da keyword
(ver o invariante do ângulo), ou repete outro item que já entrou.

**Reporte a conta ao usuário**, nesta forma:

      pontosFortes  8  →  6 no texto · 1 fora do recorte (jogo) · 1 repetido
      pontosFracos  5  →  4 no texto · 1 fora do recorte

**Por quê:** sem esta regra, todo review saía com ~1750 caracteres tendo 6 ou 16 itens de material. Não existe piso de tamanho, de propósito: piso vira meta e meta convida a encher linguiça. Texto muito abaixo da mediana do nicho (Eletrônicos: ~1770 caracteres) com bíblia farta é sintoma de cobertura curta.

⚠️ **Um `<p>` nunca passa de 800 chars** — o `audit-article.ts` avisa (`legibilidade`) acima disso. Cobrir
mais material significa **mais parágrafos**, não parágrafo maior. O "Por que gostamos" já pode ocupar 2 `<p>`
por régua, e nada impede 3 quando o material pede.

⚠️ **AUTO-CHECK antes de gravar — o único teto da skill que não tinha o seu até 2026-09-04.** Conte os
valores com unidade no `fullReview`: **3 a 7**. Medido na rede em 2026-09-04 (3399 reviews): mediana **5** em
Eletrônicos, p90 **8**, e só **12%** passam de 7. O teto é a prática da rede, não um aperto. Passou de 7?
**Não corte número seco**: escolha os 5 que o leitor usa pra decidir e **explique cada um**. Ficou abaixo de
~1500 chars puros num nicho de eletrônico? Você listou em vez de explicar, e o conserto é o mesmo.

**Ângulo COMPARATIVO** (diferente da página individual que é autônoma):
- Pode mencionar "neste comparativo", "entre os modelos analisados", "aqui"
- Pode comparar com outros produtos pelo nome (sem prefixo "do lineup")
- Pode dizer "diferente do produto anterior" se houver fluxo narrativo

**Banidas no output editorial** (régua v1.16.0 + v1.17.2 + v1.17.3, canon 2026-05-28):

**Jargão técnico ou interno não entra no texto público** (o leitor não sabe o que é SKU ou ASIN):
- ❌ `SKU` — termo de dev/estoque que ninguém entende. Use "a versão", "este modelo", "esta apresentação"
- ❌ `ASIN` — identificador Amazon interno. Use "o produto avaliado", "a versão analisada", "este item"
- ❌ `UPC`, `EAN`, `GTIN` — códigos de barras, jargão técnico. Drop ou usar "código do produto" se relevante
- ❌ `datasheet` — jargão de engenharia. Use "ficha técnica" / "rótulo"
- ❌ `dataset`, `metadata`, `frontmatter` — jargão dev
- ❌ `notificado` (regulatório) — soa bula. Use "registrado" / "regulado pela ANVISA"
- ❌ Procedência burocrática: "anúncio Amazon", "datasheet do fabricante", "número de notificação N°..." — drop ou simplifica

**Outras banidas:**
- ❌ "lineup" — palavra puramente interna, jamais aparece em texto público
- ❌ **TODAS as variantes de "seleção"** como muleta repetida em reviews de produto:
  - "desta seleção", "nesta seleção", "na seleção", "da seleção"
  - "do lineup", "do nosso lineup", "do nosso comparativo"
  - **Padrão proibido**: "ocupa nesta seleção o papel de X", "X nesta seleção é a presença de Y", "outros pré-treinos da seleção"
  - **Exceção CANÔNICA**: 2 frases da intro do body (`artigo-intro-escrever`):
    - Abertura: "Preparamos uma seleção pra..."
    - Fechamento: "Esta seleção reúne os melhores X disponíveis... ✅"
    - Essas 2 são frases LEGADAS permitidas pela régua de intro (padrão até v1.30; a v1.31+ não as empurra mais) e **não contam** como chavão
- ❌ Listar mais de 2 peers num único trecho (ver Armadilha 7 abaixo)

Substitua:
| ❌ Antes | ✓ Depois |
|---|---|
| "único do lineup com cromo" | "único com cromo entre os analisados" |
| "Black Skull B.O.P.E desta seleção" | "Black Skull B.O.P.E" (sem qualificar — contexto claro) |
| "as outras opções desta seleção (X, Y, Z)" | "as outras opções aqui" |
| "todos os 9 outros desta seleção" | "todos os outros analisados" |
| "vantagem vs o Adaptogen Panic do lineup" | "vantagem vs o Adaptogen Panic" |

**Quota dura**: máximo **1 menção** a "comparativo"/"aqui"/"analisados" **por bullet ou parágrafo** ("seleção" tem teto 0). Repetir = drop.

### pros (3-8 itens, cada item 60-180 chars, alvo 80-130)
`<strong>Título</strong>: explicação com dado concreto`. Sempre dado verificável.

**HARD CAP em 180 chars por item** — passou = reescreve mais curto. Canon `melhoraspirador`: média 65 chars/item, máx 93.

✅ **BOM** (88 chars):
> "<strong>Preço mais acessível</strong>: cerca de R$ 40, o mais barato deste comparativo."

❌ **RUIM** (310 chars, caso real FTW Diabo Verde):
> "<strong>Preço mais acessível do lineup</strong>: cerca de R$ 40, abaixo do Black Skull B.O.P.E (R$ 55), Adaptogen Panic (R$ 78), 3VS Prohibido (R$ 80), Max Titanium Night Train e Darkness Évora XT (R$ 90 cada), Dux Pre Workout (R$ 110) e +Mu Exquenta (R$ 130) desta seleção."

A lista exaustiva de 8 preços virou tabela em texto. Quem quer comparar vai na TabelaTop. Bullet é pra escannar em 2 segundos.

### cons (1-5 itens, cada item 60-180 chars, alvo 80-130)
Mesma formatação e mesmos limites dos pros. Trade-offs reais.

### specs (3-10 pares label/value)
Specs técnicas derivadas de `specsAmazon`/`doFabricante`/`conteudoBrutoFabricante`. Strings simples. Reuso labels do lineup quando possível.

⚠️ **A `decisaoEditorial` da bíblia VENCE o `specLabels` (canon Marcelo 2026-09-11).** Coluna que o
artigo declara mas cuja bíblia veta o dado **não vira row**, e o que a decisão oferecer no lugar
(faixa aproximada, as duas fontes, atribuição ao fabricante) é o que vale. **Nunca preencha com
valor evasivo** ("não informado", aproximação inventada) só para a coluna não ficar vazia: o
`spec-data` que o `audit-article` dispara é `warn` informativo, e é o preço certo a pagar.

**Dois casos caem aqui. A saída é a mesma (sem row), a armadilha é oposta:**

- **VETO: o dado existe e a bíblia proíbe citá-lo** (ex.: peso que diverge entre ficha e fabricante, ruído de "1 decibel" na ficha).
- **LACUNA: não há dado em campo nenhum** (ex.: timer, ruído sem dB). A row também não existe, mas o erro a evitar é o inverso do veto: silêncio de ficha não prova ausência. Não escreva "não tem timer" nem "sem controle remoto".

## Voz editorial

Idêntica à da página individual (mesma régua):
- Tom de quem testou/analisou
- NUNCA cite **compradores, reviews, avaliações, estrelas, posicionamento Amazon**
- Reescreva insights de `sentimentoCompradores` como observação editorial direta

> **Sobre citar o fabricante**: regra diferente. Spec factual (rendimento, velocidade, economia) vai afirmado direto, sem "segundo X". Atribuir só vale pra recomendação/calibração/política do fabricante (ex: "a HP recomenda 50-100 págs/mês"). Ver Armadilha 4 abaixo pra régua completa.

## Voz natural (régua transversal, canon Marcelo 2026-08-15 — bloco IDÊNTICO nas 6 skills de criação e nos prompts canônicos do painel)

<!-- comum:voz-natural -->
Especialista explicando a um amigo, cumprido com **simplicidade**, não com efeito. Pergunta-teste: *"um amigo que não entende disso entenderia e saberia o que fazer?"* Sem jargão corporativo, sem formalidade institucional, **sem sacada**.

O que faz texto soar como IA não é gíria nem termo técnico: é **palavra comum usada fora do sentido do dicionário** ("resolver a casa", "dar conta da poeira", "transformar a limpeza numa produção", "o aparelho pede tomada", "a conta da potência vem no peso"), quase sempre frase feita do inglês vertida (*make a production, handle, delivers, covers, calls for, the math*). Cada palavra é comum, então lista de termo não pega; a régua é uma **classe**:

1. **Sujeito concreto + verbo no sentido do dicionário.** Aspirador aspira, impressora imprime, bateria dura, produto custa/tem/funciona. Objeto, preço, peso ou potência NÃO "resolvem, dão conta, entregam, seguram, pedem, exigem, aguentam, sustentam, encaram, cobram, juntam, trabalham, cobrem, viram, brilham". Teste: é o sentido em que você usaria a palavra falando com um cliente?
2. **Substantivo literal.** Nada de "a conta", "degrau", "piso", "porta de entrada", "pacote", "proposta", "produção", "remanejo", "trunfo", "fôlego" como figura. Diga o que é (preço, faixa de preço, o mais barato, conjunto de recursos).
3. **Sem frase-sacada.** Nada de "não é X: é Y", "o que X é Y", "é aí que…", fecho com dois-pontos que "revela". Dois-pontos só para explicação ou lista.
4. **Repita a palavra certa.** "Aspira" 3× é normal. Chavão é frase-molde repetida, não palavra exata. **Nunca troque a palavra certa por sinônimo figurado para "variar"** (limpar → "resolver a casa" → "dar conta" é exatamente o defeito).
5. **"para", não "pra"**, no texto público.
6. **Frase de até ~30 palavras.** ", então" e ", o que" no máximo 1 por parágrafo.
7. **Fecho de parágrafo = frase curta de fato ou recomendação direta** ("é a melhor opção para casa pequena"), sem rótulo de público engatado ("é a escolha de quem", "faz sentido para quem", "é o que resolve").
8. **Ênfase só com dado.** Sem "de verdade", "bastante", "com folga", "de sobra", "justamente", "honesto/a" como muleta.
9. **Também valem:** rótulo de categoria só se existe no varejo (teste-da-Amazon: "máquina de trabalho"→"impressora de escritório", "preço de custo-benefício"→"preço justo"); elipse de categoria LIBERADA ("a barata", "a laser", "as de tanque"); sem meta-SEO (não comente a busca do leitor); sem jargão financeiro/burocrático ("desembolso"→"preço"); sem atribuição elíptica ("conta da Epson"→número direto); sem antropomorfismo ("não se cansa", "no batente"); no máximo 1 expressão coloquial leve, e só se for a forma mais direta.

10. **Teto mecânico da mesma régua**: `docs/painel/_data/chavoes-por-nicho.json` → `_genericos.naturalidade_max` (daqui 2, pede 3, resolve 3, entrega 3, de verdade 1, trunfo/fôlego 1…) e `naturalidade_banidos` (0). A auditoria conta e reporta, mas teto numérico **não reprova**: use como sinal de que você está martelando a mesma palavra, nunca como motivo pra trocar a palavra certa por outra (`naturalidade_banidos` e tetos **0** seguem duros). Ver `_meta.regra_de_ouro` do JSON.

**Antes de gravar, releia cada parágrafo: "uma pessoa escreveria assim?"** O trecho que soa esperto, simplifique.

| ❌ Como saiu (casos reais) | ✓ Como uma pessoa escreve |
|---|---|
| a impressora resolve o mês inteiro com um kit | um kit de tinta imprime cerca de 4.500 páginas |
| sem transformar a troca de tinta numa produção | sem muito esforço |
| a conta do rendimento vem no preço do kit | o rendimento alto tem um custo: o kit é caro |
| a creatina pede coqueteleira | a creatina dissolve melhor com coqueteleira |
| Se não tem, ela é a que resolve. | Se não tem, ela é a melhor opção. |
| O tanque não se cansa. | O tanque de tinta rende o mesmo até o fim. |
<!-- /comum:voz-natural -->

⚠️ **Os exemplos são de outra categoria de propósito e NÃO podem ser reusados.** Se a frase que você escreveu está nesta tabela (ou nos exemplos de shortDescription), reescreva com o fato do SEU produto. Caso real (melhoraspirador, 15/08): a linha "em casa grande você ainda troca de tomada algumas vezes", que era exemplo aqui, saiu copiada em 5 lugares do artigo — 11 sub-agents lendo o mesmo exemplo convergem nele.

## Subtitle humano = ângulo do review (v1.34.0, canon Marcelo 2026-06-10)

Quando o stub já vem com `subtitle` (e/ou `badge`) preenchido pelo editor humano (modal "+ Adicionar produto" do painel), isso NÃO é placeholder: **é a direção editorial** — "normalmente é o ângulo que queremos que você aborde o produto" (Marcelo).

1. **Ângulo VINCULANTE**: o review inteiro aborda o produto por esse ângulo — o "Para quem é" deriva dele (reforça a régua v1.20.1, que já manda derivar o claim do subtitle), os pros priorizam o que o sustenta.
2. **Texto MELHORÁVEL**: você tem liberdade de polir o subtitle (concisão, clareza, régua 10-150 chars, title case) — mas o SENTIDO não muda. Trocar "tanque pra alto volume" por "multifuncional compacta" = violação; polir "boa pra muito volume" → "Tanque de alto volume para rotina pesada" = ok.
3. **Subtitle vazio** = comportamento atual (criar do zero a partir da bíblia + badge).
4. **NUNCA descartar silenciosamente** o ângulo humano. Se a bíblia CONTRADIZ o ângulo (ex: subtitle diz "a mais rápida" e a bíblia mostra que não é), NÃO grave nada conflitante: pare e pergunte ao usuário.

## Operação de destilação bíblia → .mdx (CRÍTICO)

A bíblia carrega claims COM marcadores de procedência (`fonte: "specs"`, "conforme declarado pelo fabricante", "confirmado nos alérgenos"). É correto e útil internamente — rastreabilidade evita invenção. **O .mdx público é destilado**: droppa marcadores que viraram ruído burocrático.

⚠ Destilar é DUAS coisas, não uma: (1) dropar o marcador de procedência (A-D) **e** (2) reescrever o REGISTRO quando a bíblia vier coloquial (E). As categorias A-D só cobrem (1) — um trecho pode não ter marcador nenhum e ainda assim estar impróprio pro público por causa do fraseado. Sem (2), a gíria da bíblia entra no review sem disparar nenhum check.

**5 categorias de claim — como destilar cada:**

| Tipo | Bíblia (raw, OK) | .mdx destilado |
|---|---|---|
| **A) Fato verificável simples** | "Sem glúten confirmado nos alérgenos da Amazon" | "Sem glúten" |
| **B) Claim do fabricante repetível** | "Forma triglicerídeo, apontada pelo fabricante como mais absorvível" | "Forma triglicerídeo, considerada mais absorvível" |
| **C) Claim institucional / PR** | "Marca tradicional brasileira segundo o próprio fabricante" | "Marca brasileira" (ou omite se não agrega) |
| **D) Voz comprador implícita** | "Cápsulas sem sabor segundo relatos de compradores" | "Cápsulas sem sabor" |
| **E) Registro coloquial da bíblia** | "700W pra tostar as fatias no tempo do café passar" · "as fatias sobem sozinhas, sem precisar ficar de olho" · "não só pão de forma fininho" | "700W nas duas fatias" · "elevação automática ao fim do ciclo" · "aceita fatias de espessuras diferentes" (NÃO "potência que dá conta das fatias": trocar a gíria da bíblia por verbo figurado é o mesmo defeito em outra roupa) |

**Categoria E — por que existe** (canon 2026-07-16): `angulosConversao` (e às vezes `sentimentoCompradores`) vêm em **registro de venda**, coloquial de propósito, porque servem de matéria-prima pra copy. Colar verbatim importa a gíria: no lote cozinhaideal de 9 páginas, 8 saíram com 6 a 9 coloquialismos contra o teto de 1 — e dois auditores independentes rastrearam a origem pra frases **literais** da bíblia ("no tempo do café passar", "sem precisar ficar de olho", "fininho"). O sub-agent não estava improvisando: a régua mandava "usar" o ângulo e ele usou. **Pegue o FATO da frase de ângulo e reescreva em voz analítica.** Se você copiou ≥5 palavras seguidas de uma `frase` de `angulosConversao`, você NÃO destilou. (O caso real foi em página individual, mas o review-em-artigo consome as MESMAS `frases` de `angulosConversao` — o risco é idêntico.)

**Exceção (raro, mas existe)**: recomendação/calibração/política do fabricante (ex: "a HP recomenda 50-100 págs/mês") pode manter "segundo X". Spec factual (rendimento, velocidade) NÃO — vai direto. Ver Armadilha 4 abaixo.

### AUTO-CHECK categoria D — voz-comprador IMPLÍCITA (régua v1.11.4, canon 2026-05-26)

**Categoria D é a mais traiçoeira** porque a voz-comprador vem SUTIL — não tem palavra-flag óbvia ("compradores destacam"), tem fraseado conversacional que parece análise editorial mas é relato disfarçado.

**Bíblias com voz EXPLÍCITA** ("elogiado nas opiniões", "relato recorrente"): você reconhece e destila. Fácil.
**Bíblias com voz IMPLÍCITA** ("um comprador relata", "divide opiniões", "vista por alguns como"): você COPIA LITERAL achando que é análise. Erro.

**Exemplos pareados (errado vs certo)** — TODOS de casos reais 2026-05-26 (batch melhorpretreino: dux-energy-kick, dux-pre-workout):

| ❌ Voz-comprador implícita (copiado da bíblia) | ✓ Destilado pra voz editorial |
|---|---|
| "um comprador relata sentir energia em 15 minutos" | "início rápido percebido em ~15 minutos" |
| "divide opiniões pelo sabor adocicado" | "sabor adocicado, agrada perfis específicos" |
| "vista por alguns como queda de energia depois de 2h" | "duração efetiva ~2h, requer dose espaçada em treinos longos" |
| "elogiada pela facilidade de dissolução" | "dissolve facilmente" |
| "relatada como menos potente que a versão anterior" | "potência reduzida vs versão anterior" |
| "considerada cara por parte dos compradores" | drop (preço já tem qualificador objetivo em outro lugar) |

**Auto-check obrigatório antes de gravar — grep por palavras-flag**:
- "um comprador", "alguns compradores", "parte dos compradores"
- "relata", "relatos", "relatado", "relatada"
- "divide opiniões", "vista por alguns", "considerada por", "elogiada por"
- "queixas", "elogios", "feedback dos"

Se aparecer QUALQUER ocorrência → reescreva como observação editorial direta. Sem citar quem fala. Categoria D bem destilada vira **observação técnica curta sem sujeito-comprador**.

### TERMOS TÉCNICO-INDUSTRIAIS PROIBIDOS (régua v1.11.4 formalizada, canon 2026-05-26)

Termos de **rotulagem industrial** soam burocráticos e quebram voz editorial. Régua existia em audits desde 2026-05-17 mas só foi formalizada em 2026-05-26.

**Proibidos em todo o conteúdo do produto-no-artigo**:
- "contaminação cruzada"
- "linha de produção compartilhada" (sem contexto editorial)
- "padrões de fabricação ISO XXXX" (sem agregar valor ao leitor)
- "boas práticas de fabricação" (BPF — só técnico)
- "lote de fabricação", "rastreabilidade do lote" (técnico-regulatório)

**Substituições editoriais**:
- ❌ "Pode ter contaminação cruzada com glúten" → ✓ "Pode conter traços de glúten. Leia a rotulagem antes do uso."
- ❌ "Linha de produção compartilhada com produtos com lactose" → ✓ "Pode conter traços de lactose. Confira a rotulagem se você é sensível."
- ❌ "Atende padrões ISO 22000 de segurança alimentar" → drop ou "produto seguindo padrões reconhecidos da categoria" (se agregar)

**Por quê proibido**: reviews afiliados são especialista→amigo, não bula técnica. Termo técnico-industrial sinaliza copy-paste de ficha técnica ou ChatGPT genérico — quebra confiança editorial.

## Peso por fonte

Ao decidir QUAL claim vira pro central no artigo vs. spec:

| Combinação de fontes | Confiança | Onde usar |
|---|---|---|
| Fabricante + Amazon coincidem | **FORTE** | Pode ser pro central, strong, ênfase no fullReview |
| Só fabricante | MÉDIO | OK em pros/specs, descrição própria (sem "segundo X") |
| Só Amazon (specsAmazon) | **FRACO** | Só na tabela specs, NÃO vira pro central |
| Só opiniões | FRACO | Inspira voz, não cita |

**Caso real (Vitafor B07L5W6GVC)**: "Composição cetogênica" vem de `Tipo de dieta: Cetogênica` nas specs Amazon — fonte fraca, classificação automática do marketplace. Vai na tabela specs, **não vira pro central**. Óleo de peixe é trivialmente keto; elevar isso a "diferencial" engana o leitor.

## Filtros editoriais

- Specs ambientais (Energy Star, EPEAT, RoHS, % reciclado) → omitir
- Origem de fabricação (Brasil, Made in X) → omitir
- Exceção: se bíblia tem ângulo explícito (sustentabilidade, produto-nacional) em `angulosConversao`

## Restrições finais

- Sem travessão (—)
- Sem superlativos ABSOLUTOS sem evidência ("o melhor", "o mais X", "incomparável", "único", "imbatível") — e evidência da PRÓPRIA bíblia não basta para "o mais X deste comparativo": confira contra os irmãos (passo 9, "Superlativo contra os irmãos")
- ✓ Qualificadores positivos simples ("excelente", "ótimo", "muito bom") são OK — reviews são levemente inclinados ao positivo por design (diretriz #2 da bíblia)
- ✓ Superlativas qualificadas com dado: "entre as mais econômicas da categoria" (se houver concorrentes na bíblia)
- Dados quantitativos no fullReview: **3 a 7, com auto-check** — a régua completa e a calibração medida vivem na seção `fullReview` acima, junto de onde você escreve. Esta linha ficou aqui solta até 2026-09-04, longe do ponto de uso e com a palavra "tipicamente", e foi por ela que um review saiu com 12

## Ângulo comparativo vs autônomo (a página individual NÃO é lida — canon 2026-08-13)

A divergência entre página e review vem da **natureza** dos dois textos, não de comparação ativa. Escreva o review como COMPARATIVO (posição no artigo, badge, relação com vizinhos) e ele diverge da página sozinho:

| Página individual (autônoma) | Produto no artigo (comparativo) |
|---|---|
| "A L3250 é uma multifuncional pensada para uso doméstico" | "Aqui, a L3250 é a opção para uso doméstico" |
| "O diferencial central é o sistema EcoTank" | "Comparada às outras impressoras analisadas, a L3250 destaca-se pelo sistema EcoTank" |

## Armadilhas recorrentes

### 2. HTML proibido por hábito
`<ul>` é tentador pra listar features. Use parágrafos.

### 3. Comparações sem dado
"Uma das mais econômicas" sem `concorrentes` na bíblia é especulação. Use linguagem absoluta com dado: "rende 4.500 páginas por kit" em vez de "rende mais que a maioria".

### 4. Voz de citação — comprador, fabricante, Amazon ("segundo X", "alérgenos confirmam", "atributos declaram")

**Armadilha mais comum e fácil de cair.** Quando os dados da bíblia vêm de várias fontes, o modelo tende a citar a fonte pra justificar o claim. Há 3 tipos de citação com tratamentos diferentes:

**A) Citar comprador → SEMPRE proibido**
- ❌ "Compradores destacam X" → "X destaca-se por {dado da bíblia}"
- ❌ "Relato recorrente nas opiniões indica cápsulas sem sabor" → "cápsulas sem sabor"
- ❌ "Citada como motivo de preferência por um comprador" → drop ou reformula

**B) Citar Amazon/specs → SEMPRE proibido (burocrático)**
- ❌ "alérgenos da Amazon confirmam ausência de glúten" → "sem glúten"
- ❌ "atributos de material declaram ausência de contaminantes" → "livre de contaminantes"
- ❌ "conforme tipo de dieta declarado" → "compatível com dieta X"

**C) Citar fabricante → CONDICIONAL (editorial OK em casos específicos)**

Régua: voz-citação do fabricante OK SÓ quando atende AS DUAS condições:
1. **(a)** é recomendação/calibração/política do fabricante (ex: "a HP recomenda 50-100 págs/mês"), NÃO spec factual — rendimento/economia/velocidade vão direto, sem atribuir
2. **(b)** adiciona valor editorial ao leitor (calibra expectativa, sinaliza honestidade, faz crítica)

**✓ EDITORIAL OK** (referência: `sites/melhorimpressora/src/content/products/epson-ecotank-l3250.mdx`):
- "rende até 4.500 páginas em preto" → spec de fabricante afirmado direto, sem "segundo a Epson"
- "número de marketing 33 ppm, mas a **velocidade ISO (padrão da indústria)** é mais realista" → crítica útil
- "a HP recomenda volume de 50 a 100 páginas mensais" → claim só-fabricante + ajuda leitor calibrar

**❌ BUROCRÁTICA** (drop sempre):
- "apontada pelo fabricante como mais absorvível" → "considerada mais absorvível"
- "segundo o próprio fabricante" como muleta repetitiva → drop
- "conforme o fabricante" sem qualificar nada → drop

**Tratamento de divergências internas** (dadosInconsistentes): a `decisaoEditorial` da bíblia já diz qual lado tomar. Aplica direto, sem mencionar o conflito.

**Antes de gravar, faça grep mental**: se aparece "confirmado", "declarado", "apontada", "conforme X", "segundo Y", "relato recorrente", "atributos de material" — reescreva. Exceção: passou nos 2 critérios editoriais (C) acima.

### 5. Atualizar campos top-level quando não-stub
Se o artigo já tem `title`, `description`, `excerpt` populados, NÃO sobrescreva (preserva trabalho do user). Só preenche se estão vazios.

### 7. Listagem exaustiva de peers num único bullet (régua v1.16.0)

**Armadilha clássica em pros/cons de preço/rendimento**: o modelo lista TODOS os outros produtos do comparativo num bullet só, virando uma mini-tabela em texto.

**Limite duro**: máximo **2 peers citados por bullet ou parágrafo**. Se a comparação precisa mostrar 3+ produtos, **deixa pra TabelaTop** (que já é tabela visual com todos os preços/specs).

❌ **Caso real FTW Diabo Verde** (310 chars, lista 8 preços):
> "<strong>Preço mais acessível do lineup</strong>: cerca de R$ 40, abaixo do Black Skull B.O.P.E (R$ 55), Adaptogen Panic (R$ 78), 3VS Prohibido (R$ 80), Max Titanium Night Train e Darkness Évora XT (R$ 90 cada), Dux Pre Workout (R$ 110) e +Mu Exquenta (R$ 130) desta seleção."

✓ **Reescrito** (~85 chars):
> "<strong>Preço mais acessível</strong>: cerca de R$ 40, o mais barato deste comparativo."

✓ **Variante com 1-2 peers concretos** (também OK):
> "<strong>Preço bem abaixo da média</strong>: cerca de R$ 40, contra cerca de R$ 110 do mais caro analisado."

A lista exaustiva diz "olha quanto cada um custa" — função da tabela. O bullet diz "este é barato" — função do bullet.

### 8. Repetição de frases-padrão entre produtos (régua v1.16.0)

Frases idênticas literais (ou quase) repetidas em N reviews viram chavão e perdem peso editorial.

**Padrões reais que precisam de tratamento especial:**

| Frase repetida em N produtos | Solução |
|---|---|
| "Gestantes, lactantes, hipertensos e cardíacos devem consultar profissional antes do consumo" (em 4 reviews idênticas) | Move pro `guideContent` (FAQ "faz mal à saúde"). NÃO repete no review individual |
| "Beta-alanina pode causar parestesia leve (formigamento na pele) nos primeiros minutos, efeito esperado e benigno" (em 8 bullets cons) | 1ª menção: explica completo. 2ª em diante: "mesma parestesia já descrita" ou só "formigamento leve" |
| "ativo que dá suporte à recuperação muscular" (sobre creatina ausente, em 5 cons) | Encurta pra "ativo importante para recuperação". Repetir a palavra exata ("creatina", "recuperação") é normal; o chavão é a FRASE repetida, e o conserto é encurtar ou omitir, nunca sinônimo figurado |
| "declarados pelo fabricante" colado a cada lista de mg | Drop quase sempre (info do rótulo já é por definição do fabricante) |

**Régua**: se uma frase específica aparece **literal em 3+ reviews do mesmo artigo**, é chavão. Encurta a partir da 2ª aparição. ⚠ Desde a v1.128.0 o escritor não vê os outros reviews, então esta régua é aplicada pela `artigo-reviews-auditar` (1b e 29), não aqui — o que você controla é não copiar a bíblia verbatim (categoria E).

### 9. Auto-check de tamanho final (régua v1.16.0)

**Antes de gravar o .mdx**, conta caracteres dos campos críticos (texto puro, descontando tags `<strong>`/`<a>`/`<em>`):

```
shortDescription: max 250 chars (texto puro — campo não tem HTML mesmo)
pros[i]: max 180 chars texto puro (cada item, descontando markup)
cons[i]: max 180 chars texto puro (cada item, descontando markup)
```

**Por que texto puro**: o HTML é estrutura (template de `<strong>Título</strong>: explicação`), não conteúdo. O leitor lê o texto, não o markup. Cota visual = palavras renderizadas, não bytes do arquivo.

**Como contar**: o script do passo 9 já desconta o markup. Se o resultado passa de 180 chars = reescreve.

Mecânica: depois de gerar o review completo, antes do Edit tool, faz 1 passada de validação. Se algum item passa, **reescreve aquele item específico** (não o review inteiro).

**Por que importa**: bullets longos viram parágrafos. Parágrafos viram wall-of-text. Wall-of-text quebra escanabilidade — usuário não lê, vai pro próximo produto, pula a decisão.

### 10. Auto-check de concordância PT-BR (régua v1.19.0, canon 2026-05-28)

**Bug-class real** (batch melhorpretreino v1.17-1.18): substituições mecânicas (BCAAs→aminoácidos, parestesia→formigamento, fórmula→composição) **NÃO reconcordaram** plural/gênero/artigo (11+ casos em 2 artigos). Antes de gravar, grep dos padrões abaixo em cada campo; achou → corrija antes de gravar.

<!-- comum:concordancia-pt -->
| Padrão | Fix |
|---|---|
| `composiçãos`, `combinaçãos`, `porçãos`, `opçãos` | `composições`, `combinações`, `porções`, `opções` |
| `a produto`, `a formigamento`, `a ingrediente`, `esta ativo` | `o produto`, `o formigamento`, `o ingrediente`, `este ativo` |
| `o fórmula`, `o dose`, `o composição`, `este tolerância` | `a fórmula`, `a dose`, `a composição`, `esta tolerância` |
| `produto ampla`, `produtos elaboradas`, `formula natural` | `fórmula ampla`, `produtos elaborados`, `fórmula natural` |
| `disponíveis no em 2026` | `disponíveis em 2026` |
| `Pra a maioria/primeira/melhor` | `Para a maioria/primeira/melhor` |
| `as produtos`, `os fórmulas`, `as ingredientes` | gênero certo |
<!-- /comum:concordancia-pt -->

Regex de referência (rode junto do script do passo 9): `\b(composição|combinação|porção|opção|posição)s\b` · `\b(a|na|da|esta|nesta|essa) (produto|formigamento|ingrediente|ativo|estímulo|composto|atleta)\b` · `\b(o|no|do|este|neste|esse) (fórmula|dose|porção|composição|combinação|tolerância)\b` · `\bPra a \w+`.

### 11. Voz consultiva, não corporativa (régua v1.19.0, ChatGPT-Bárbara)

**Bug-class**: termos corporativos ("diferencial central", "posicionamento", "segmento", "proposta de valor") quebram voz especialista→amigo.

**Caps no JSON** (`_genericos.corporativo_max`):
- `categoria`: 15
- `diferencial central`: 2
- `diferencial principal`: 3
- `posicionamento`: 3
- `segmento`: 3
- `proposta de valor`: 0 (banido)

**Substituições editoriais**:
| ❌ Corporativo | ✓ Direto (literal, sem molde) |
|---|---|
| "O diferencial central é a fórmula sem aditivos" | "A fórmula não tem aditivos" (NÃO "o grande ponto é…": virou molde em 289 páginas) |
| "Posicionamento de mercado premium" | "Linha mais cara" |
| "Atende ao segmento de emagrecimento" | "Serve para quem está emagrecendo" |
| "Proposta de valor única" | drop sempre — vazio retórico |
| "Categoria de pré-treinos sem cafeína" | "Os pré-treinos sem cafeína" |

### 12. Health absolutes YMYL banidos (régua v1.19.0, canon 2026-05-28)

**Bug-class** (ChatGPT ponto 7): absolutos de segurança/saúde violam diretrizes YMYL do Google ("Your Money Your Life") e expõem o site a penalização.

**Termos banidos absolutos** (limite 0):
- "uso regular é seguro"
- "alternativa segura" (sem qualificar contra o quê)
- "não causa dano"
- "totalmente seguro" / "100% seguro" / "sem riscos"
- "sem efeitos colaterais"
- "cientificamente comprovado" / "clinicamente comprovado" (sem citar estudo)

**Substituições**:
| ❌ Absoluto | ✓ Qualificado |
|---|---|
| "Uso regular é seguro" | "Bem tolerado em uso regular pela maioria das pessoas saudáveis" |
| "Alternativa segura ao X" | "Alternativa mais leve ao X" |
| "Não causa dano renal" | "Sem evidência de impacto renal em pessoas saudáveis em doses recomendadas" |
| "Sem efeitos colaterais" | "Efeitos colaterais raros e leves quando reportados" |
| "Cientificamente comprovado" | "Sustentado por evidências em estudos" (se houver na bíblia) |

**Auto-check**: grep dos termos exatos antes de gravar. Achou → reescreve qualificando.

### 13. Aviso "consultar profissional" — sem ladainha (SÓ nicho suplemento/saúde, régua v1.57.0)

**Escopo: SÓ nichos de suplemento/saúde** (Creatinas, Whey Protein, Pré Treino, Ômega 3, Vitaminas, Suplementos, Colágeno, beleza-saúde). Em eletrônicos/cozinha/tablet/impressora isto NÃO se aplica.

O encaminhamento genérico a profissional ("consulte/converse/alinhe a dose com médico ou nutricionista") **NÃO entra em todo review** — vira ladainha (caso real: 8 de 10 produtos + guia, ~14×/artigo; o próprio texto se entrega com "como sempre…", "como qualquer suplemento…"). Diferença vs régua 12: a 12 é sobre NÃO usar absolutos de segurança; esta é sobre NÃO REPETIR o encaminhamento.

- O aviso geral entra uma vez por artigo, no **guia** (`artigo-guia-escrever`). No review não escreva o aviso genérico: o `ymyl-avisos.py` conta o artigo inteiro e mantém só o do guia.
- Motivo **distinto** deste produto (cafeína muito acima, interação, contraindicação específica, restrição de gestante/lactante no rótulo) é fato de produto, não aviso: escreva com o gancho concreto, nunca como bordão.
- Restrição factual específica do produto (ex: "o fabricante não indica pra gestantes", alérgeno) continua valendo onde for real — não é disclaimer genérico.

### 13b. Máximo 2 valores numéricos por frase (régua v1.19.0, canon 2026-05-28)

Frases comparativas viram tabela em prosa quando listam 3+ valores em mg/g/R$. **Limite duro: 2 valores por frase** em comparações cross-produto; mais que isso → quebre em 2 frases ou use categoria ("entre os mais altos"). Auto-check: por frase, conte `\d+[\.,]?\d*\s*(mg|g|R\$)`; >2 → reescreva.

> ❌ "R$ 130 fica abaixo só do Essential Nutrition Beta Action (R$ 225) e acima do Dux Pre Workout (R$ 110), Vitafor V-Fort (R$ 95), Darkness Évora XT e Night Train (R$ 90 cada)..." (8 preços = tabela em prosa)
> ✓ "Custa cerca de R$ 130, entre os 3 mais caros analisados. Abaixo só do Essential Nutrition Beta Action, de cerca de R$ 225."

**Exceção canônica**: 1 parágrafo dedicado a comparar doses entre 3 produtos pode usar 3 valores SE houver gancho narrativo claro. Vale 1x por review.

### 14. Auto-check de capitalização + duplicação (régua v1.18.3, canon 2026-05-28)

Substituições mecânicas causam (caso real melhorpretreino `a72e7d9`): **14a** duplicação contígua (`sem empilhar suplementos sem empilhar suplementos`; regex `([a-zA-ZÀ-ÿ\s]{8,40})\1`) · **14b** bullet começando com minúscula dentro de `<strong>` (`<strong>aminoácidos…`) · **14c** minúscula após ponto em texto editorial (`(maior dose). pra emagrecer`; ignorar URLs e listas numeradas). Rodar em shortDescription, fullReview, pros, cons, specs.value antes de gravar; achou → corrija.

### 15. Qualificador de procedência ("declarado", "segundo o fabricante")

Número ou fato concreto dispensa qualificador de procedência: sem "declarado/informado/detalhado/especificado" depois do valor, sem "declarado pelo fabricante", sem "segundo a [marca]" em spec. Se o dado está na ficha, já é do fabricante, e repetir isso soa como a redação não confiando nos próprios dados. Teste: tire o qualificador; se a frase continua verdadeira, ele era muleta.

O qualificador fica em dois casos: quando descreve ausência de dado ("o rótulo não informa a dose em mg") e quando é recomendação do fabricante que calibra o leitor ("a HP recomenda 50 a 100 páginas por mês", Armadilha 4).

| ❌ Antes | ✓ Depois |
|---|---|
| "dose mais alta de cafeína (400 mg declarados)" | "dose mais alta de cafeína (400 mg)" |
| "A fórmula contém glúten declarado pelo fabricante" | "Contém glúten" |
| "doses todas declaradas pelo fabricante" | "rótulo com a dose de cada ativo em mg" |

Os padrões vivem no JSON (`voz_eximir_responsabilidade`). Antes de gravar, busque `\d+\s*(?:mg|g|µg|ml)\s+(?:declarad|informad|detalhad|especificad)|declarad\w+ pelo fabricante|(?:todas|todos|doses) declarad`.

## Invocação

Exemplos válidos do user:
- "preenche o review da L3250 no artigo melhor-impressora-custo-beneficio do melhorimpressora"
- "preenche o produto B098YHFT9S no artigo X de Y"
- "preenche melhorimpressora/melhor-impressora-custo-beneficio B098YHFT9S"

Args canônicos que invoco:
- `Skill(skill="artigo-review-criar", args="melhorimpressora/melhor-impressora-custo-beneficio B098YHFT9S")`

## Limitação intrínseca conhecida

Sem schema Zod programático no output (diferente do painel), validação fica editorial — eu sigo as regras. ~5% de chance de algum campo ficar levemente fora do limite editorial. Build do Astro é gate final.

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
