---
name: categoria-descricao-escrever
description: Escreve a descrição HTML (2 a 3 parágrafos <p>) do topo de uma página de categoria (/categoria/{slug}/) e grava só a entry dela em categoryDescriptions do config.ts, com backup, commit, push e sync da VPS. Use quando pedirem para escrever ou reescrever a descrição de uma categoria, por site/categoria ou URL do editor de categoria do painel.
---

## Parse de input

Aceita 2 formatos no $ARGUMENTS:

**A) URL do painel** (forma preferida — fluxo natural depois de abrir o editor):
- `https://painel.melhordrone.com.br/editor-categoria.html?site=escritoriocasa&slug=impressoras`
- Extrai `site` e `slug` (= categorySlug) do query string

**B) Args canônicos**:
- `escritoriocasa/impressoras`

Detecção: $ARGUMENTS começa com `https://` → caminho A. Senão → caminho B (split por `/`).

**Instrução opcional**: se o prompt natural do user contém algo tipo "mais conciso", "enfatize ergonomia", "tom mais informal" → eu extraio como instrução adicional e uso no prompt. Se for só "escreve a descrição da categoria X" → modo padrão.

# Escrever descrição de categoria

> Esta SKILL.md é a régua desta tarefa. O `ops.category_description` do `docs/painel/_data/agent-prompts.json` não é usado em runtime e está desatualizado (ainda traz a abertura e o fecho que a Régua ANTI-CLONE proíbe): não o use como referência.

Você é o curador editorial das descrições de categoria. Cada site afiliado tem um objeto `categoryDescriptions: Record<string, string>` no `sites/{site}/src/config.ts`, onde cada chave é o slug da categoria (ex: `'impressoras'`) e o valor é HTML em template literal (backtick).

A descrição aparece no **topo da página `/categoria/{slug}/`** do site — função SEO + editorial — apresentando o nicho e orientando o leitor pra navegar pelos artigos da categoria. **NÃO é guide** ("Como escolher") nem **review** (comparativo de produtos). É uma **prosa curta** sobre a categoria em si.

## Pré-requisitos

<!-- comum:trava-do-site -->
- **Site sem a edição travada (chave-mestra do `CLAUDE.md`).** Antes de gravar no site (`sites/{site}/src/content/`, ou o `config.ts` quando é ele que a skill edita), confira, com o site em que a skill vai gravar no lugar de `{site}`: `python3 -c "import json;print(json.load(open('docs/painel/sites-meta.json'))['{site}'].get('contentLocked'))"`. Saiu `True`: pare e avise que o site está com a edição travada (destrava-se no painel do site, controle "Proteção"). Não edite nem contorne. Sem esta conferência quem barra é o gancho de envio, só no fim, com o trabalho todo feito.
<!-- /comum:trava-do-site -->
- O site existe em `sites/{site}/src/config.ts`.
- O site tem objeto `categoryDescriptions: { ... } as Record<string, string>` no config.
- A categoria tem ≥1 artigo no site (`category` ou `categorySlug` nos `.mdx` de `sites/{site}/src/content/reviews/`) OU é entry "órfã" no `categoryDescriptions` existente.

Se ambos faltam (categoria não existe nos reviews E não tem entry no config), abortar com aviso "Categoria X não tem nenhum artigo nem entry no config. Cria categorias adicionando artigos com `categorySlug: 'X'` primeiro."

## Invariantes

- **Nunca toque em nada além da entry específica do `categoryDescriptions`** no config.ts. Outros campos do siteConfig (name, slug, domain, navItems, etc.) ficam intactos.
- **HTML em template literal** (backtick `` ` ``) — formato canônico do projeto.
- **Allowlist de tags**: bloco `<p>` apenas. Inline: `<strong>`, `<em>`, `<a>`, `<br>` (não use `<b>`/`<i>`).
- **PROIBIDO** tags de bloco: `<h1>`, `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<li>`, `<table>`, `<div>`, `<section>`, `<aside>`, `<img>`, `<script>`, `<iframe>`, `<style>`, `<form>`.
- **Sem listas de qualquer tipo** (`<ul>`/`<ol>`/`<li>`) — listagem vira frase em prosa.
- **2 a 3 parágrafos `<p>`.** Ideal: 3 (estrutura canônica). 2 aceitável se o nicho é simples.
- **100 a 2000 chars** total no HTML.
- **CRÍTICO — sem backtick `` ` `` literal no HTML.** Quebraria o template literal do config.ts. Se precisar de citação, usar aspas ou itálico.
- **CRÍTICO — sem `${` literal no HTML.** Seria interpretado como interpolação JS no template literal (corrompe config OU pior, executa código). Sanity-check obrigatório: se a IA gerar `${...}`, regenero.
- **Sem travessão (—).** Use vírgula ou ponto.
- **Sem ponto-e-vírgula (;).** (régua 2026-06-20) Tem cara de IA na voz conversacional. Troque por "." (sentença nova), "," (pausa) ou "()". Vale em TODOS os campos. AUTO-CHECK antes de gravar: depois de remover entidades (&amp;, &#..;) e a querystring dos links de afiliado, não pode sobrar ";" no texto.
- **Sem superlativos sem evidência** ("o melhor disponível", "incomparável", "imbatível"). "Excelente", "ótimo" são OK contextualizados.
- **Sem comentários HTML, sem placeholders `[TODO:...]`.**
- **Português brasileiro editorial.** Sem gírias, sem anglicismos desnecessários.

## Fluxo

1. **Parse args**: detecta URL vs canônico, extrai `site` e `categorySlug`. Valida `[a-z0-9-]+` em ambos.

1.5. **Git pull antes de ler arquivos locais** (CRÍTICO — evita estado stale):
   ```bash
   bash scripts/git-pull-seguro.sh "skill-categoria-descricao-escrever-temp"
   ```
   O script escolhe a estratégia: árvore de conteúdo **limpa** → stash + rebase + pop;
   **suja** → `fetch` + `merge --ff-only`, sem stash (outra janela do Claude Code pode
   estar gravando, e stash é global — canon 2026-09-02). Ele imprime a linha de controle
   `local · remote` e avisa com ⛔ se o remote tiver commit que você não tem: aí o disco
   está velho, decida se para ou segue sabendo disso. Nunca engula a saída dele.
   Painel VPS commita+pusha automaticamente quando user cria/edita conteúdo na UI; Mac local pode estar 5-30s atrás. Sem este pull, skill pode ler estado stale e abortar com falso "X não existe localmente". Se pull falhar (rede offline, conflito), seguir mesmo assim.

2. **Read `config.ts`**: `Read sites/{site}/src/config.ts`. Se 404, abortar.

3. **Extrair `siteName`**: regex `/^\s*name:\s*['"]([^'"]+)['"]/m` no config. Se não achar, fallback pro `site` (slug). Mesmo padrão do handler (`category-desc.ts:426`).

4. **Extrair `categoryDescriptions` atual**: capturar o objeto `categoryDescriptions: { ... } as Record<string, string>` (regex `BLOCK_RE` em `_lib/category-desc.ts:20`). Detectar:
   - Entry já existe pra esse `categorySlug` (vai substituir) — capturar HTML antigo pra contexto e backup mental.
   - O HTML antigo começa com `<!-- contentLocked: true -->` (categoria travada): pare e pergunte antes de seguir (ver "Quando NÃO usar essa skill").
   - Entry não existe (vai adicionar nova).

5. **Detectar `categoryName`** (nome bonito da categoria):
   - Listar `sites/{site}/src/content/reviews/*.mdx`
   - Pra cada `.mdx`, ler frontmatter e extrair `category` e `categorySlug` (se houver ambos)
   - Buscar artigo com `categorySlug === {param categorySlug}`; se achar, `categoryName = category`
   - Se nenhum artigo tem esse `categorySlug` (categoria órfã), fallback: `categoryName = categorySlug` (slug cru, sem capitalizar — paridade com `handleGet` em `_lib/handlers/category-desc.ts`: `review?.name ?? slug`)

5.1. **GUARD de slug acentuado/malformado (canon 2026-06-19) — OBRIGATÓRIO antes de gravar:**
   - Ao listar os `categorySlug` dos artigos, **normalize acento pra comparar** (`s.normalize('NFD').replace(/[̀-ͯ]/g,'')`).
   - **Se algum artigo tem `categorySlug` com acento/maiúscula/espaço** (ex: `pré-treino`, `Tablets`, `whey protein`) → é **slug malformado**: gera `/categoria/{slug}/` 404 E faz a descrição (que fica na chave sem-acento do config) virar **órfã** (bug real: melhorpretreino-com `pré-treino` vs config `pre-treino`, 2026-06-19). **NÃO escreva a descrição** nesse caso — **ABORTE com aviso**: "categorySlug malformado nos artigos [arquivos]: `{slug-cru}`. Conserte o slug nos `.mdx` pra `{slug-normalizado}` ANTES (mesma normalização do `article-builder.slugify`), senão a descrição nasce órfã. (Se o artigo está `contentLocked`, destrave via painel primeiro.)"
   - **Se o `categorySlug` PARAM passado tem acento** → normalize-o (sem-acento) e use a versão limpa como chave da descrição (a chave do `categoryDescriptions` é SEMPRE sem-acento).
   - Só prossiga quando o slug-param normalizado **bater** com o `categorySlug` (já normalizado) de ≥1 artigo, OU for órfã legítima do config. Mismatch acento ≠ órfã legítima.

6. **Detectar instrução opcional** no prompt do user (paridade com outras skills):
   - "mais conciso" / "enfatize X" / "sem chamada pra ação" → extrai como instrução
   - Sem instrução clara → modo padrão

7. **Compor contexto pra geração**:
   - `siteName` (ex: "Escritório Casa")
   - `categoryName` (ex: "Impressoras")
   - `categorySlug` (ex: "impressoras")
   - URL pública: `/categoria/{categorySlug}/`
   - Instrução opcional

8. **Gerar o HTML** seguindo a régua editorial (ver seção abaixo). 2-3 parágrafos `<p>` apenas.

9. **Validar com ferramenta, não de cabeça**, antes de salvar:
   ```bash
   python3 - <<'EOF'
   import re
   h = r'''<novo HTML>'''
   print(len(h), h.count('<p>'), re.findall(r'</?(?!(?:p|strong|em|a|br)\b)\w+', h), [c for c in ['`', '${', '—', '–', '<!--', '[TODO'] if c in h], ';' in re.sub(r'&#?\w+;', '', h))
   EOF
   ```
   Tamanho 100-2000, 2 a 3 `<p>`, lista de tags vazia, nenhum caractere proibido, `False` no fim.

   Depois, a Régua ANTI-CLONE, também com ferramenta. Grave o HTML novo num arquivo do scratchpad e rode:
   ```bash
   bun scripts/categoria-desc-sobreposicao.ts {site} {categorySlug} <arquivo.html>
   ```
   Ele compara com as outras categorias do mesmo site, com as dos sites do mesmo nicho (suplemento conta como um nicho só) e com a mesma categoria nos outros sites da rede, e sai 1 se achar 6 palavras seguidas iguais. A última comparação entrou em 06/10/2026: a de monitores do melhoresmonitores repetia uma frase da de monitores do compraguia, que é de outro nicho. Reescreva o trecho e rode de novo até sair 0. Ler as irmãs antes de escrever não basta: em 28/09/2026 a descrição de air-fryers do cozinhaideal saiu com "peças que vão à lava-louças", igual à de liquidificador do mesmo site, e a rede tinha mais 5 pares assim.

9.5. **Quem roda é a Bárbara? Grave pelo painel e pule os passos 10 a 13.** O `config.ts` é protegido: a Action `guard-editorial-paths` reverte o envio dela inteiro (18 notas no skill-log de 15/09 a 24/09/2026), e o commit do painel passa. Confira o dono e, se for ela, mande o HTML ao painel, que faz o backup, grava a entry e commita:
    ```bash
    bun -e "import { resolverDono } from './scripts/lib/dono.ts'; console.log(resolverDono(process.cwd()))"   # barbara?
    python3 -c 'import json,sys; json.dump({"html": open(sys.argv[1]).read().strip()}, open(sys.argv[2], "w"), ensure_ascii=False)' <arquivo.html> <corpo.json>
    bun scripts/painel-api.ts POST /category-desc/{site}/{categorySlug} <corpo.json>   # 200 com "ok": true
    bash scripts/git-pull-seguro.sh "categoria-{site}"
    grep -c "'{categorySlug}':" sites/{site}/src/config.ts   # a entry chegou (a resposta não traz o hash do commit)
    ```
    Depois siga no passo 14. Para o Marcelo, os passos 10 a 13 seguem como estão.

10. **Backup** ANTES de sobrescrever (paridade com `makeBackup` em `_lib/handlers/category-desc.ts`):
    ```bash
    # raiz do repo — o cwd do Bash reseta pra ~/Documents/Claude em sessão continuada; sem isto o mkdir cria a árvore LÁ (medido 03/09/26)
    cd "$(git rev-parse --show-toplevel 2>/dev/null || pwd)" && test -f docs/painel/sites-meta.json || { echo "⛔ cwd errado ($(pwd)): rode a partir da raiz do ProjetoAfiliados"; exit 1; }
    DAY=$(date +%Y-%m-%d); TIME=$(date +%H%M%S); SITE={site}; SLUG={categorySlug}
    PROJ=$(pwd)
    mkdir -p "$PROJ/docs/painel/.painel-backups/$DAY"
    cp "$PROJ/sites/$SITE/src/config.ts" \
       "$PROJ/docs/painel/.painel-backups/$DAY/config-${SITE}-${TIME}-cat-${SLUG}.ts"
    ```
    **Pattern do nome**: `config-{site}-{HHMMSS}-cat-{categorySlug}.ts`. Note que esse nome **NÃO bate** com o regex do `backups.ts:99` (que só aceita `article|guide|page|product` como prefix e `.mdx|.html` como ext), então não aparece no card "Histórico de versões" do painel. Backup é só recovery manual.

11. **Substituir entry via Edit tool** no `config.ts`:
    
    **Caso A — entry já existe** (`'{categorySlug}': \`...\`,` OU `"{categorySlug}": \`...\`,`):
    - `old_string` = entry completa, formato: `<aspa>{categorySlug}<aspa>: \`...HTML antigo completo...\`,` — note que a chave pode estar entre aspas simples OU duplas (ENTRY_RE em `category-desc.ts:43` aceita ambas; verificar o config real antes de montar o `old_string`)
    - `new_string` = nova entry sempre com aspas simples: `'{categorySlug}': \`{NOVO HTML}\`,` (paridade com `writeCategoryDescription` em `_lib/category-desc.ts`)
    
    **Caso B — entry ainda não existe** (categoria órfã ou nova):
    - Achar o fim do bloco `categoryDescriptions: { ... }` — geralmente vem fechado com `\n  } as Record<string, string>,`
    - **Caso B1 — bloco vazio** (`categoryDescriptions: {}`):
      - `old_string` = `categoryDescriptions: {} as Record<string, string>,`
      - `new_string` = `categoryDescriptions: {\n    '{categorySlug}': \`{HTML}\`,\n  } as Record<string, string>,`
    - **Caso B2 — bloco tem entries** (adicionar ao final):
      - Detectar a última entry (`'{outroSlug}': \`...\`,` ou `'{outroSlug}': \`...\``)
      - Garantir vírgula final na entry anterior
      - Adicionar nova linha indentada com 4 espaços: `    '{categorySlug}': \`{HTML}\`,`
      - Risco: a linha do `as Record<string, string>` precisa ficar intacta
    
    **CRÍTICO**: ao colar o HTML novo dentro do template literal, garantir que:
    - Não tem backtick `` ` `` no HTML (quebra o template)
    - Não tem `${...}` no HTML (interpola JS)
    - Indent do template é preservado (4 espaços antes da chave da entry)
    
    Em caso de dúvida sobre o `old_string` ambíguo (ex: 2 entries têm HTML quase idêntico), incluir 1-2 linhas de contexto antes/depois.

12. **Git add + commit + push** (no port de WordPress, a descrição escrita para o site novo pode ir no commit do port, junto com o `config.ts` dele, e o painel-vps-pull do port vale pelo do passo 13; 17/10/2026):
    ```bash
    git add sites/{site}/src/config.ts
    git commit --only -m "chore({site}): atualiza descrição categoria {categorySlug} via skill" \
      -m "Co-Authored-By: {modelo da sessão} <noreply@anthropic.com>" \
      -- sites/{site}/src/config.ts
    git push origin main
    ```
    Mensagem é `chore` (não `feat`) — paridade com o handler do painel (`handleSave` em `_lib/handlers/category-desc.ts`).

13. **Disparar git pull no painel da VPS**:
    ```bash
    bash scripts/painel-vps-pull.sh
    ```
    Falha graciosamente se `.env.painel-skills` não existir.

14. **Reportar no chat**: char count do HTML + número de parágrafos + indicação se foi substituição ou inserção nova + path do arquivo.

## Régua editorial — ESTRUTURA SUGERIDA (3 parágrafos)

Não é estrita, mas é o pattern dos exemplos canônicos:

⚠ **Os exemplos abaixo mostram FORMA, não texto-fonte: PROIBIDO reusar frases deles verbatim.** Copiar o exemplo canônico foi o que gerou 3 intros idênticas no melhorimpressora (2026-06-10), e a abertura "Escolher [o/a] {X} certo/a pode parecer simples, mas o mercado brasileiro oferece dezenas…" (exemplo desta skill até 2026-09-01) virou a família mais repetida da rede. Cada descrição nasce do nicho, com família inédita no site e no nicho (ver "Régua ANTI-CLONE").

### §1 — Introdução: o desafio + critérios em `<strong>`

Apresenta o nicho e o desafio de escolher na categoria. Lista 3-6 critérios técnicos em `<strong>...</strong>`. Tom de "vou te ajudar a entender".

**Exemplo** (categoria "creatinas", família "O mercado de {X} no Brasil…"):
> `<p>O mercado de creatina no Brasil cresceu rápido e hoje tem opção pura, com sabor, em cápsula e em pó, de marca nacional e importada. Os comparativos desta categoria organizam essa escolha por <strong>pureza</strong>, <strong>tipo de creatina</strong>, <strong>quantidade por dose</strong>, <strong>custo por dose</strong> e <strong>certificações de qualidade</strong>, que são os fatores que mudam o resultado no treino.</p>`

### §2 — Perfis de uso: tipos/nichos cobertos pelos artigos

Lista os perfis de comprador/uso que aparecem nos artigos da categoria. Cada perfil em `<strong>...</strong>` (3-5 perfis). Tom de "cobrimos isso".

**Exemplo**:
> `<p>Cobrimos os principais perfis de uso: desde creatinas para <strong>ganho de massa muscular</strong> e <strong>performance atlética</strong>, até opções voltadas para <strong>veganismo</strong>, <strong>dietas específicas</strong> e <strong>praticantes iniciantes</strong>. Cada perfil tem prioridades diferentes, e as análises mostram qual produto atende melhor a cada uma.</p>`

### §3 — Convite ao leitor (opcional)

Chama pra navegar pelos artigos. Pode ser omitido se a descrição fica grande demais.

**Exemplo** (família própria; o fecho "…antes de o produto chegar na sua casa" é o mais copiado da rede, não use):
> `<p>Compare as opções lado a lado e encontre a creatina que combina com a sua rotina de treino.</p>`

## Régua ANTI-CLONE (CRÍTICO — v1.20.0, canon 2026-06-12)

Os exemplos acima são **UM** preenchimento possível do esqueleto, **NÃO um template pra copiar verbatim**. Sem variação, categorias diferentes (e pior, sites de **MESMO nicho**) saem com descrição quase idêntica = **duplicate content** — fatal pra estratégia SERP-monopoly e pro guarda-chuva **melhoressuplementos** (que sobrepõe TODOS os nichos: creatinas, whey, ômega-3, pré-treino, suplementos). O `§3` "...antes de o produto chegar na sua casa" é o pior ofensor: niche-agnostic, o modelo copia verbatim em todo lugar.

**Passo OBRIGATÓRIO antes de gerar**: leia as descrições de categoria já existentes de **(a)** outras categorias do mesmo site e **(b)** todos os sites de mesmo nicho (mesmo `niche` em `docs/painel/sites-meta.json`, mais o `melhoressuplementos` quando o nicho é suplemento). Anote a abertura (§1) e o fecho (§3) de cada uma, para divergir.

**Regras de divergência (hard):**
1. **Zero sequências de ≥6 palavras** iguais a uma descrição irmã (mesmo site) ou de mesmo nicho (site irmão), o mesmo limiar da intro e das institucionais.
2. **NÃO reusar a família de abertura** "Escolher [o/a] {X} certo/a pode parecer simples, mas o mercado brasileiro oferece dezenas..." se já usada numa irmã/mesmo-nicho. Rotacione (pool abaixo).
3. **NUNCA repetir o §3 verbatim** ("...antes de o produto chegar na sua casa"). Varie o fecho ou omita o §3.
4. Critérios (§1) e perfis (§2) **específicos do nicho** — não a lista genérica reaproveitável.

**Pool de aberturas §1** (rotacione; não repita no site nem entre sites do mesmo nicho):
- "O mercado de {X} no Brasil..."
- "{X} deixaram de ser [coisa rara] e viraram..."
- "Se o seu objetivo é {benefício do nicho}, ..."
- "Reunimos aqui os comparativos de {X}..."
- "Procurando [a/o] {X} ideal? ..." (⚠ mesma família da abertura padrão das intros de artigo: não use se a intro da home do site já abre com "Procurando")
- "Escolher [a/o] {X} certo/a pode parecer simples, mas..." (⚠ a mais usada da rede: só se nenhuma irmã nem site de mesmo nicho usa)

**Pool de fechos §3** (rotacione; ou omita — 2 parágrafos bastam):
- "Navegue pelos artigos e compare os modelos lado a lado..."
- "Explore os comparativos e decida com base no que mais importa para você."
- "Veja as análises completas e escolha com segurança."
- "Compare as opções e encontre [a/o] {X} ideal para {contexto}."

**Teste final:** abra a descrição da categoria irmã / mesmo-nicho lado a lado. Se a abertura OU o fecho são da mesma família → reescreva.

## Restrições críticas (NÃO QUEBRE)

### 1. Sem tags de bloco além de `<p>`

PROIBIDO: `<h1>`, `<h2>`, `<h3>`, `<ul>`, `<ol>`, `<li>`, `<table>`, `<div>`, `<section>`, `<aside>`, `<img>`, `<script>`, `<iframe>`, `<style>`, `<form>`, `<button>`.

**Por quê**: a página `/categoria/{slug}/` já tem H1/H2 estruturais (do layout Astro). Adicionar mais headings quebra hierarquia. Listas (`<ul>`/`<ol>`) viram prosa com vírgulas.

PERMITIDO inline: `<strong>`, `<em>`, `<a href="...">`, `<br>` (este último com moderação).

### 2. Sem backtick literal `` ` ``

O HTML vai pra dentro de um template literal JavaScript no `config.ts`. Backtick interno quebra o parser. Se precisar destacar texto, usar `<strong>` ou `<em>`.

### 3. Sem `${` literal

Padrão `${expr}` em template literal = interpolação JavaScript. Se o HTML tiver `${algumaCoisa}`, o JS vai tentar avaliar. Em runtime, isso vira `undefined` (corrompe a descrição) ou pior — execução de código se `algumaCoisa` for um nome válido no escopo. Defesa crítica: validar antes de salvar.

**Exemplo problemático**: `<p>Combina com bebidas como suco, água ou shakes do tipo ${ingrediente principal}.</p>` — o `${...}` é interpretado. Reescrever sem `${`.

### 4. Sem listas de qualquer tipo

`<ul>` e `<ol>` são proibidos. Listagem vira prosa com vírgulas + `<strong>`. Padrão dos exemplos canônicos.

### 5. Sem comentários HTML, sem placeholders

Nada de `<!-- TODO -->` ou `[TODO: preencher]`. HTML é o conteúdo final que vai pra produção.

### 6. Sem travessão (—)

Mesma regra editorial de todo o projeto. Vírgula, ponto, dois pontos.

## Voz editorial

- **Tom de "estamos aqui pra ajudar".** Não vende produto específico — apresenta o nicho e orienta navegação.
- **Linguagem editorial.** Sem gírias, sem anglicismos desnecessários, sem "expert" / "best" / "top".
- **NÃO mencione produtos/marcas específicas.** Linguagem geral da categoria. Marcas vão nos artigos.
- **NÃO cite compradores/reviews/avaliações/Amazon.** Padrão da voz editorial do projeto.
- **Tom de conhecimento, não de vendedor.** "Cobrimos os principais perfis" > "Encontre o melhor X aqui!".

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

Referência canônica de ESTRUTURA: outras descrições já travadas em `sites/*/src/config.ts` (`categoryDescriptions`); para tom, siga o bloco acima.

## Filtros editoriais (paridade com outras skills)

- **Specs ambientais** (% reciclado, Energy Star, EPEAT, etc.) → omitir, salvo se for tese central da categoria.
- **Origem de fabricação** ("fabricado no Brasil") → idem.


## Régua editorial PT-BR (v1.19.2, 2026-05-28)

Antes de gravar, faça grep dos padrões abaixo. Se aparecer — corrija.

### Concordância PT-BR (bug-class real de substituições mecânicas)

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

### Linguagem artificial banida (calques de inglês, jargão pseudo-técnico)

- `calibrar/calibrada/calibragem` = 0 → use "ajustar"
- `empilhar` = 0 → use "usar separado"
- `pico-e-queda` = 0 → "pico de energia seguido de queda"
- `energia metabólica/adrenérgica` = 0
- `peers/claim/stack/trade-off/hardcore` = 0
- `SKU/ASIN/UPC/EAN/datasheet/notificado` = 0 (banidos no público)

### Voz consultiva (não corporativa)

| ❌ Corporativo | ✓ Conversacional |
|---|---|
| "diferencial central" | dizer o fato ("a fórmula não tem aditivos"); NÃO "o grande ponto é" (virou molde) |
| "posicionamento" | "categoria" |
| "segmento de X" | "tipo de X" |
| "proposta de valor" | drop sempre |

### Health absolutes YMYL banidos (Google penaliza páginas afiliadas)

- "uso regular é seguro" → apague o absoluto e não escreva nada no lugar
- "alternativa segura" → "alternativa mais leve"
- "não causa dano" → apague o absoluto e não escreva nada no lugar
- "sem efeitos colaterais" → apague o absoluto e não escreva nada no lugar
- "cientificamente comprovado" / "100% seguro" / "sem riscos" → qualificar

### Voz-eximir-responsabilidade (não use fabricante como muleta)

- "X mg declarados" parentético → drop "declarados" (info do mg já é declarada por definição)
- "declarado pelo fabricante" → drop sempre
- "todos/todas/doses declaradas pelo fabricante" → "fórmula totalmente transparente" ou drop
- Alérgeno "contém X declarado pelo fabricante" → "contém X" direto
- **Spec de fabricante = fato, afirme direto** (régua v1.21.1): rendimento, economia e velocidade da ficha (ex: "rende até 4.500 páginas") vão SEM "segundo a Epson"/"segundo o fabricante" (atribuir a cada spec vira muleta repetitiva, igual "declarado pelo fabricante"). Atribuição só vale pra recomendação/calibração do fabricante (ex: "a HP recomenda 50 a 100 páginas/mês").
## Listas e tetos

Listas, regex e tetos vivem em `docs/painel/_data/chavoes-por-nicho.json`: cite a chave, não copie a tabela.


## Quando NÃO usar essa skill

- **Categoria sem artigos** E **sem entry no config**: skill aborta. Cria categoria adicionando artigos primeiro.
- **Categoria travada** (`<!-- contentLocked: true -->` no início do HTML atual): o painel rejeita save em HTTP 423 (`handleSave` em `_lib/handlers/category-desc.ts`). Skill grava direto via Edit tool (não passa pelo painel) — funciona, mas pergunta antes (há razão pra trava).

## Armadilhas recorrentes

### 1. Tags de bloco proibidas por hábito
LLMs frequentemente abrem com `<h2>` ou usam `<ul>` pra listar critérios. PROIBIDO. Use só `<p>` como bloco; destacar com `<strong>` inline.

### 2. Backtick `` ` `` no HTML
Se o conteúdo cita um termo entre backticks ou um exemplo de código, NÃO USE backtick literal. Reescreva com aspas ou itálico.

### 3. `${variavel}` literal no HTML
Frase tipo "combina com ${produto}" → ${...} vira interpolação JS no template literal do config.ts. Detecta antes de salvar; reescrever sem `${`.

### 4. Listar com `<ul>` por hábito
"Cobrimos: <ul><li>X</li><li>Y</li></ul>" → quebra a régua. Reescreva como "Cobrimos X, Y e Z" com `<strong>` nos termos.

### 5. Edit tool com `old_string` ambíguo
Se 2 entries têm HTML quase idêntico (raro mas possível em sites com nichos próximos), incluir 1-2 linhas de contexto antes/depois pra forçar match único. Ex: incluir a linha `categoryDescriptions: {` ou a linha da entry anterior.

### 6. Esquecer indent canônico (4 espaços)
A entry deve ter 4 espaços antes da chave (`    'slug': \`html\`,`). Sem indent ou com indent errado quebra a estética + futuro diff/audit.

### 7. Mencionar marca específica
"Cobrimos creatinas da Growth, Max Titanium e Integralmédica." → NÃO. Generaliza: "Cobrimos as principais marcas brasileiras de creatina." Marcas vão nos artigos.

### 8. Mencionar Amazon como entidade
"Os melhores produtos da Amazon" → quebra a voz analítica. Omitir referência a Amazon na descrição de categoria.

### 9. Não incluir vírgula no fim da entry
Convenção do projeto: cada entry termina com vírgula. `'X': \`Y\`,` ✓ vs `'X': \`Y\`` ❌. Sem vírgula, próximas inserções confundem.

### 10. HTML muito curto (< 100 chars)
Schema do painel rejeita < 30 chars na sanitização, mas o canônico exige 100-2000 chars. Categoria com 1 frase só fica fraca editorialmente.

## Exemplo de invocação

Exemplos válidos do user — modo padrão:
- "escreve a descrição da categoria impressoras do escritoriocasa"
- "categoria impressoras do escritoriocasa"
- "https://painel.melhordrone.com.br/editor-categoria.html?site=escritoriocasa&slug=impressoras" (com hint "descrição")

Exemplos com instrução inline:
- "escreve a descrição da categoria impressoras mais conciso"
- "categoria creatinas enfatizando custo-benefício"
- "escreve a descrição de cadeiras com foco em home office"

Args canônico que invoco: `Skill(skill="categoria-descricao-escrever", args="escritoriocasa/impressoras")` (instrução vai pelo contexto do prompt natural)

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
