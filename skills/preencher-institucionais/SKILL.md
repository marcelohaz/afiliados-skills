---
name: preencher-institucionais
description: Escreve as duas páginas institucionais editoriais de um site, /sobre/ (voz do site) e /author/ (voz da pessoa, em 1ª pessoa), distintas entre si e sem clonar as de outros sites da rede, e os textos da home (subtítulo, selos, bloco "Como trabalhamos" e descrição para o Google), e liga o modelo novo do autor (cargo de especialista, caixa "Como escolhemos", Sobre novo) nos sites criados pelo port. Use quando pedirem para escrever, refazer ou revisar o Sobre, a página de autor ou os textos da home de um site (`site` ou URL do painel), inclusive depois de um port de WordPress. Não faz contato, termos nem privacidade (template + config).
---

# Escrever as páginas institucionais EDITORIAIS (/sobre/ + /author/) por nicho

Você é o curador editorial das duas páginas institucionais que têm CONTEÚDO
EDITORIAL: **/sobre/** (sobre o site) e **/author/** (sobre a pessoa). São peças
de **E-E-A-T** (Google). As outras institucionais (contato, termos, privacidade)
NÃO entram aqui — são template + config (mecânicas/legais).

Molde de ouro: **melhoromega3** (sobre + autor). Skill-only (sem botão no painel).

## Por que UMA skill pras DUAS

/sobre/ e /author/ **compartilham a identidade do autor**. Escritas separadas, divergem (uma diz "analisamos", a outra "testamos") e repetem seções, o que é ruim para SEO. Uma skill só:
1. mantém a MESMA voz nas duas;
2. dá PAPÉIS DISTINTOS (site vs pessoa) → mata a duplicação;
3. centraliza a persona (nome/credencial/bio).

## Parse de input

- Slug: `impressoracustobeneficio` — OU URL do painel `site-impressoracustobeneficio.html` → extrai slug. Valida `[a-z0-9-]+`.

## Pré-requisitos

- `sites/{site}/src/config.ts` com bloco `author` (name, role, href, bio) + `contactEmail`.
- `sites-meta.json[{site}].niche` e `extraCategorias`. O nicho do site é o conjunto dos dois: site de vários nichos (os criados pelo port, como o melhoreseletro, com 21) fala da cobertura toda no /sobre/, e o `niche` sozinho é só o primeiro da lista (até 06/10/2026 esses sites guardavam uma frase como "Eletrodomésticos e ferramentas" no `niche`).
- `sites/{site}/src/content/pages/sobre.html` existe (stub OK).
- `/author/{slug}.html`: se não existir, a skill cria.

## Invariantes

- **Faz as DUAS páginas** (sobre + autor) numa execução, com papéis distintos.
  **Única exceção:** site criado pelo port do WordPress (cenários B e C da `site-portar-wordpress`: todo artigo tem `portadoDe:`) **cujo Sobre do WordPress diz quem escreve, como o site avalia e tem o aviso de afiliado** (as seções "Quem está por trás", "Como avaliamos" e "Independência editorial" da estrutura abaixo, com qualquer título). Aí o /sobre/ fica com o texto do WordPress, adaptado só no que a Fase 3 da `site-portar-wordpress` manda (marca e domínio novos, sem travessão, com o escopo que o site tem), e a skill faz só a /author/, que o WordPress não tem. Os gates (6 palavras contra a rede, sobre↔autor, voz natural) valem igual.
  Fora disso, as duas páginas: Sobre do WordPress sem essas seções (o Sobre não tem histórico de busca a proteger, então reescrever não arrisca nada) e herdeiro (cenário A: site Astro que já existia e recebeu portados), cujo /sobre/ é nosso e ficou com o escopo de antes do port.
  Conta rápida: `grep -L '^portadoDe:' sites/{site}/src/content/reviews/*.mdx | wc -l` (0 = criado pelo port; 1 ou mais = herdeiro).
- **NÃO inventa** credencial/empresa/processo. Autor/critérios/e-mail do config + niche.
- **Método: testes práticos e uso real, lado a lado (decisões do Marcelo, 17/10/2026, só nas páginas institucionais).** O /sobre/ e o /author/ dizem com clareza que cada produto passa por testes práticos e fica em uso real por um bom tempo, lado a lado com os concorrentes, e que a ficha do fabricante é o ponto de partida, não a conclusão. Palavras dele: "sim, afirmar testes e uso real. Quem disse que não fazemos isso." Até a tarde de 17/10/2026 esta regra proibia palavra de teste físico; caiu. Sem frase pronta: cada site diz isso com palavras próprias, porque frase de exemplo nesta skill sai copiada em vários sites (o gate de 6 palavras pega a mesma frase em dois sites). Sem número de protocolo que o Marcelo não deu (horas ou semanas exatas de uso, páginas impressas, quantidade de testes): "por um bom tempo", "por semanas" e "no dia a dia" bastam. Continua fora a descrição de pesquisa de mesa ["partimos das especificações", "lendo a ficha linha por linha", "cruzamos com opiniões de compradores", "como eu leio a ficha"], que passa a impressão de que o site só lê ficha e comentário.
  Entram também, com texto próprio de cada site (conceitos que ele mandou em 17/10/2026): não errar na compra; números medidos e os ensaios que as normas do nicho pedem; os defeitos que só aparecem com o tempo de uso; nada de análise só de elogio, com defeito até nos recomendados; para quem o produto serve e para quem não serve; se o preço cobrado no Brasil é justo perto das rivais da mesma faixa, sem valor em reais; produto enviado por marca é informado na análise e não ganha posição; correção quando o leitor aponta um erro; tom direto, sem rodeio. Não copiar frase do texto de referência que ele mandou ("unboxing comercial", "compromisso inegociável" e afins): o gate de 6 palavras roda contra ele também. Vale só aqui: as skills de review, guia, bíblia e as outras de conteúdo seguem as regras delas.
- **Disclosure Amazon** obrigatória no /sobre/ (Independência editorial).
- **YMYL** (nicho saúde): disclaimer obrigatório — /sobre/ tem "Um lembrete importante"; /author/ embute no "Meu compromisso".
- **DISTINÇÃO sobre↔autor**: a /author/ NÃO repete "Independência editorial" nem "Como avaliamos os produtos" do /sobre/. /sobre/ = o que o SITE faz; /author/ = quem a PESSOA é + como ELA trabalha (1ª pessoa).
- **ANTI-CLONE cross-site = só VOZ, nunca cobertura**: personas são reusadas em vários sites (o passo 3 lista as irmãs) E sites do mesmo nicho cobrem OS MESMOS tópicos (SERP-monopoly — ex: "melhor impressora sublimática" e "plotter de recorte" vão estar em TODOS os sites de impressora). Logo é PROIBIDO diferenciar por "este site cobre X, o outro Y" — todos cobrem tudo. A diferenciação é 100% redação/ângulo/tom. Antes de gerar, LER as /sobre/ e /author/ das sites-irmãs da MESMA persona e variar a prosa (zero sequência ≥6 palavras igual). Risco máximo: mesma persona + mesmo nicho (as creatinas do Eduardo; impressoracustobeneficio + melhorimpressora do Gustavo).
- **VOZ NATURAL (canon 2026-07-05 + bloco transversal 2026-08-15)**: o tom especialista→amigo é cumprido com **simplicidade**, não com metáfora/personificação/hipérbole. Tem que soar como PESSOA REAL explicando, não prosa literária. Ver seção **"Voz natural"** abaixo — mesma família da régua de "Voz natural" da `artigo-review-criar` (antropomorfismo=0, máx 1 coloquialismo leve).
- **`contentLocked: false`** nas duas. PT-BR editorial, tom especialista→amigo, sem travessão. **NÃO faz deploy.**

## Fluxo

1. Parse → slug.
2. **Git pull**: `bash scripts/git-pull-seguro.sh "skill-preencher-institucionais-temp"` (nunca stash inline — ele é global e varre o que outra janela está gravando; o script decide entre stash e `merge --ff-only` e imprime a linha de controle). **Chave-mestra do site:** `sites-meta.json[site].contentLocked === true` → PARE e avise (páginas institucionais são `src/content/pages`, cobertas pelo lock e pelo `pre-push`). **Modelo novo do autor já ligado:** `sites/{site}/src/config.ts` com `autorV2: true` → PARE e avise. O Sobre, o perfil, a bio e os textos da home desse site já estão no modelo novo (o teste do Marcelo nos sites pequenos, desde 16/10/2026, ou um port), e rodar de novo desfaz esse trabalho e o teste que mede o efeito dele. Só siga com o pedido explícito do Marcelo para aquele site. Conferir: `grep -n "autorV2" sites/{site}/src/config.ts`. Ligar o modelo num site que ainda não tem é o passo 10c, que a `site-portar-wordpress` pede na Fase 3.
3. **Coleta**: config (name, domain, contactEmail, author{name,role,href→slug,bio}); niche e extraCategorias (o nicho do site, ver Pré-requisitos); **subtipos do NICHO** (campo `subtipos` em chavoes-por-nicho.json[niche], OU conhecimento do nicho — **NÃO derivar dos artigos atuais**: sites do mesmo nicho convergem pra cobertura COMPLETA, então o /sobre/ descreve o escopo do nicho, não a lista de artigos de hoje; ex Impressoras: tanque, laser, multifuncional, fotográfica, sublimática, plotter de recorte, impressora para personalizados, barata); chavões do nicho; authors.json (persona). **Sites-irmãs da persona**: listar outros sites cujo `config.author.name` == este autor; ler as /sobre/ + /author/ deles (anti-clone).
4. **Stub/overwrite**: se sobre.html ou autor.html já têm conteúdo real, PERGUNTAR antes de sobrescrever. **Exceção, sem perguntar:** o port trocou o autor do site (no port no mesmo domínio, o autor do WordPress entra no lugar do que estava no config) e as páginas já escritas citam o autor antigo. Elas ficaram erradas, então reescreva, com backup, e conte no relatório (melhorsmarttv e melhoresperfumesmasculinos, 17/10/2026).
5. **Detecta saúde/YMYL**: niche casa `/creatina|whey|pré.?treino|pre.?treino|ô?mega|omega|vitamina|suplemento|colágeno|proteína/i`.
6. **Gera /sobre/** (régua abaixo) + **/author/** (régua abaixo), distintas e variadas vs irmãs.
7. **Valida** (checklist). O gate de 6 palavras roda pelo programa `scripts/institucionais-seis-palavras.ts`, com os rascunhos em arquivo (comando no começo do "Checklist de validação"), e de novo, sem arquivo, depois do passo 10 e antes do commit.
8. **Backup** ambas em `docs/painel/.painel-backups/{dia}/` (a pasta das outras skills de escrita; não existe `.painel-backups/` na raiz).
9. **Escreve** sobre.html + author/{slug}.html (cria o dir `author/` se faltar). **A rota/dir da rede é `/author/` (com 'h'), NUNCA `/autor/`** — o `.mdx`/`.html` vive em `src/content/pages/author/{slug}.html`, a rota é `/author/{slug}/` e `config.author.href` aponta pra lá. Gravar em `autor/` = página órfã + link 404.
10. **Alinha `config.author.bio`** com o Sobre e o perfil (pode afirmar testes e uso real, decisão do Marcelo de 17/10/2026); mantém variado vs irmãs. **IGNORA `evaluationText`** (campo morto, não renderiza).
    **Quem roda é a Bárbara? A bio vai pelo painel, não pelo Edit.** O `config.ts` é protegido: o guard-editorial-paths revertia o envio dela, e as bios dos sites dela não chegavam ao ar (7 notas no skill-log de 15/09 a 09/10/2026). Confira o dono (`bun -e "import { resolverDono } from './scripts/lib/dono.ts'; console.log(resolverDono(process.cwd()))"`); se for `barbara`:
    ```bash
    python3 -c 'import json,sys; json.dump({"authorBio": sys.argv[1]}, open(sys.argv[2], "w"), ensure_ascii=False)' "<bio nova, uma linha>" <corpo.json>
    bun scripts/painel-api.ts POST /site-config/{site} <corpo.json>   # 200; a bio fica em sites/{site}/src/config.ts e o commit sai como painel
    bash scripts/git-pull-seguro.sh "bio-{site}"
    grep -n "^ *bio:" sites/{site}/src/config.ts   # a bio nova chegou
    ```
    O `sobre.html` e a página do autor (`src/content/pages/`) ela grava e envia normalmente, no passo 11, sem o `config.ts`.
10b. **Home** (desde 17/10/2026): os textos da home no `config.ts`, pela seção "Home" abaixo. Antes, `bun scripts/gsc-home-buscas.ts {dominio}`. Quem roda é a Bárbara: o painel ainda não grava esses campos e o `config.ts` é protegido para ela; pule a home e avise no relatório.
10c. **Modelo novo do autor** (desde 17/10/2026): no site criado pelo port (cenários B e C da `site-portar-wordpress`) ou com o pedido do Marcelo para aquele site, pela seção "Modelo novo do autor" abaixo. Quem roda é a Bárbara: pule, pelo mesmo motivo da home, e avise no relatório.
11. **Commit** (`--no-verify`) + **push** + `bash scripts/painel-vps-pull.sh`.
12. **Reporta**: chars de cada página, autor citado, e lembrete de que vai ao ar no deploy.

## /sobre/ — ESTRUTURA (voz do SITE)

```
<!-- contentLocked: false -->
<h1>Sobre o {Site Name}</h1>
<p> boas-vindas + o que o site faz + ESCOPO do nicho de forma NATURAL: ~4-5 subtipos representativos numa frase fluida (NÃO catálogo exaustivo de todos os tipos — empilhar 7-8 vira lista de keyword e fica torto, caso real impressoras 06-12). Incluir um aceno aos segmentos especializados (ex: sublimática/plotter pra personalizados) sem reivindicar exclusividade. Negrito nos tipos. Cuidar da elisão: "a laser"/"a de tanque" são liberadas; "da tanque de tinta" NÃO. </p>
<h2>Nossa missão</h2>          → a dor do nicho que o site resolve
<h2>Quem está por trás</h2>    → 1 parágrafo: <a href="/author/{slug}/">{Autor}</a>, {role/credencial REAL}, é quem faz as análises e os comparativos do site (nunca "assina", "assinado" nem "assinatura"); encaminha pra /author/. SEM duplicar a metodologia.
<h2>Como avaliamos {os/as {nicho}}</h2>  → uma frase clara de que cada produto passa por testes práticos e uso real, lado a lado com os rivais (sem método-de-mesa nem número de protocolo inventado) + os defeitos que o tempo de uso mostra + <ul> 4-6 critérios REAIS do nicho, com o preço perto das rivais + fecho: defeitos até nos recomendados, para quem serve e para quem não serve
<h2>Independência editorial</h2>  → Amazon: comissão sem custo, nunca influencia, nenhuma marca paga posição; produto enviado por marca é informado na análise e não ganha posição
<h2>Um lembrete importante</h2>   → SÓ saúde (não substitui médico/nutricionista)
<h2>Fale conosco</h2>          → e-mail {contactEmail} + <a href="/contato/"> + correção quando o leitor aponta erro
```

## /author/ — ESTRUTURA (voz da PESSOA, 1ª pessoa) — molde melhoromega3

```
<!-- contentLocked: false -->
<h2>Como eu trabalho</h2>      → 1ª pessoa: quem sou ({role/credencial REAL do config}) e que faço as análises e os comparativos do {Site} (nunca "assino"), por que entendo do nicho, o que faço pelo leitor, e que testo cada produto na prática e uso por um bom tempo, lado a lado com os rivais (frase minha). A ficha do fabricante é o começo, não a conclusão. NÃO repetir o disclosure.
<h2>Como eu avalio {o/a {nicho}}</h2>  → 1ª pessoa + <ul> com 3 PRIORIDADES PESSOAIS do autor (o que ELE mais olha), NÃO a lista completa de critérios do /sobre/; redação FRESCA + um fecho sobre o que ele confere de perto em cada modelo, com frase SUA (a frase que ficava aqui de exemplo, "quando dá pra ir além da ficha, olho...", saiu copiada em 3 sites da mesma autora: cozinhaideal, melhorcozinha e melhorliquidificador-com, medido 25/09/2026)
<h2>Meu compromisso com você</h2>  → honestidade (nada só de elogio, os defeitos que acho nos testes, para quem não serve, preço justo perto das rivais) + correção do erro apontado + (SAÚDE) YMYL embutido ("não substitui orientação de médico/nutricionista")
```

- A /author/ NÃO tem "Independência editorial" nem "Como avaliamos os produtos" (isso é do /sobre/). É sobre a PESSOA.
- Credencial REAL do config.author (role/bio). Se a persona não é especialista no nicho exato, descrever honesto (redator/analista que pesquisa o nicho), NUNCA título falso.
- A página é renderizada com o cabeçalho da persona (nome/foto/bio do config) por cima pelo `AutorPageEditable.astro` — o HTML aqui é só o corpo.

## Home — textos (config.ts, desde 17/10/2026)

Pedido do Marcelo: as homes eram básicas (título, uma frase, três selos iguais em toda a rede). Os campos ficam no `config.ts` do site e só aparecem quando preenchidos; sem eles, a home sai igual (chaves em `packages/ui/TEMPLATES.md`).

**Antes de escrever:** `bun scripts/gsc-home-buscas.ts {dominio}`. **Home que já traz busca** (clique nos últimos 90 dias, ou posição média até 20 numa busca com impressões) **não troca o título principal** (`hero.titlePrefix`, `titleHighlight`, `titleSuffix`) **nem o título da aba** (vem do modelo). Caso real: a home do melhorcadeira na posição 8 para "melhor cadeira ergonômica 2026" (17/10/2026) ficou com o título que tinha.

| Campo | O que escrever |
|---|---|
| `hero.titlePrefix` + `titleHighlight` + `titleSuffix` | Só se a home não traz busca ou o título está quebrado (o scaffold monta "O melhor {nome}" e quebra, como "O melhor da para você"). Sempre com a palavra-chave da home. |
| `hero.subtitle` | 1 ou 2 frases, até uns 200 caracteres: a análise e os testes, não errar na compra, os defeitos e para quem cada modelo serve, com o tipo de produto do nicho. |
| `selos` | 3 selos curtos (até 4 palavras), próprios do site, com os conceitos (análise e testes, sem patrocínio, defeitos sempre). Aparecem na home e no fim de todo artigo do site. |
| `homeComoTrabalhamos` | `{ titulo, texto, link }`: de 50 a 90 palavras com `{autor}` (vira o nome com link para o perfil): quem faz as análises, os testes e o uso real (com a regra da análise abaixo), as normas do nicho, os defeitos e para quem serve, o preço perto das rivais e que nenhuma marca paga. Link para `/sobre/#como-avaliamos` quando o Sobre tem esse `id`, senão `/sobre/`. Fica depois da lista de guias. |
| `description` | De 120 a 160 caracteres, com a palavra-chave da home e os conceitos. É a descrição da home no Google e a do `llms.txt`. |

- **Na home, teste nunca aparece sozinho** (Marcelo, 17/10/2026, sobre a home do melhorcadeira: "na home não fala que testa, diga que analisa, ou pelo menos, testamos e analisamos"). O site analisa: escreva "analisa", "analisamos e testamos" ou "analisadas e testadas", nunca só "testamos" ou "testadas". Vale para o subtítulo, os selos, o título e o texto do bloco e a descrição. O título do bloco não é "Como testamos" ("Como analisamos as cadeiras", "Quem analisa e como"). O Sobre e o perfil seguem a regra deles (testes práticos e uso real).
- Frase própria de cada site: o gate de 6 palavras roda contra a rede inteira (Sobre, perfis, bios e os campos da home de todos os sites), contra o Sobre e o perfil do próprio site, entre a descrição e o subtítulo do mesmo site e contra o texto de referência dos conceitos que o Marcelo mandou.
- Sem número de protocolo inventado (tempo de uso, páginas) e sem "assina".
- O tipo de produto vai em minúscula no meio da frase ("Comparamos impressoras", não "Comparamos Impressoras", que o scaffold deixou no melhordaimpressora).
- A régua de voz natural (seção "Voz natural") vale para todos os campos da home: na primeira versão das homes (17/10/2026) saíram três "de verdade" e um "o anúncio não conta", e só a releitura pegou. Também saiu "testadas no expediente", que ninguém fala (Marcelo): diga "em horas de trabalho" ou "no trabalho". "Passar o expediente sentado" pode, porque é como se fala.

## Modelo novo do autor (config.ts e sobre.astro, desde 17/10/2026)

O modelo que o Marcelo montou nos sites de teste (impressoracustobeneficio, melhorcadeira, melhorcadeiradeescritorio) e mandou levar para os sites portados ("ao site ser portado, já ser melhorado o que fizemos hoje", 17/10/2026). Chaves e o que cada uma faz na página: `packages/ui/TEMPLATES.md`, seção "Autor: caixas e foto". Modelo de config: `sites/melhorsmarttv/src/config.ts` (t6, com home de lista) e `sites/melhoresperfumesmasculinos/src/config.ts` (t5, home que serve o artigo).

| Onde | O que fazer |
|---|---|
| `author.role` | "Especialista em {tipo de produto do site}", só se a bio já diz isso (credencial real). Nome, foto e bio do autor do port ficam como vieram, salvo a exceção da `site-portar-wordpress` (autor que passaria de 4 sites ou fora do nicho, trocado pela `autor-trocar`). |
| `author.descricaoPerfil` | De 120 a 160 caracteres: o nome, a especialidade e o que o leitor acha no perfil. |
| `author.normas` | Só a norma que o nicho tem de fato (NR-17 e ABNT NBR 13962 em cadeira, as ISO de rendimento em impressora). Sem norma conhecida, a chave fica fora: TV, pets e perfumes ficaram sem. |
| `author.porArtigo` | Só quando os artigos são de tipos diferentes (cadeira gamer, presidente): `{ cargo }` por artigo. |
| `author.social` | `facebook: ''` e `instagram: ''` junto do e-mail (os ícones aparecem vazios até o Marcelo dar o endereço). |
| `autorV2` e `linhaAutorCompleta` | `true` nos dois. |
| `caixaComoEscolhemos` | `{ titulo, texto, pontos, porArtigo, link }`. O texto tem `{autor}`, `{n}` e `{pontos}`, sem palavra de teste físico e sem "a fundo, lado a lado" (isso fica no Sobre e no perfil). `porArtigo[slug]` com `titulo`, `texto` e `pontos` próprios quando o tipo de produto do artigo é outro ("Como escolhemos estas rações", "Como comparamos estas marcas"). A lista de `{pontos}` sai unida por vírgula e "e": ponto com "e" dentro sai "ocasião e clima e preço"; escreva cada ponto sem "e". Link para `/sobre/#como-avaliamos`. |
| `selos`, `homeComoTrabalhamos`, `hero.subtitle`, `description` | Pela seção "Home". Home que serve o artigo (`homeReviewSlug`) não mostra o bloco nem o subtítulo: fica só com `selos` (aparecem no fim de todo artigo) e `description`. |
| `prosContrasSchema` | `true` no site com página de produto. Site sem estrela no produto já leva a avaliação do autor sem a chave (desde 19/10/2026). |
| `sobre.html` | `<h2 id="como-avaliamos">` no título da seção "Como avaliamos". |
| `src/pages/sobre.astro` | Igual ao do `impressoracustobeneficio` (`aboutPageNode` nos dados do Google e `<SobreComparativos>` depois do texto), com o `BaseLayout` do modelo do site e título e descrição próprios no padrão dos sites de teste: "Sobre o {Site}: equipe especializada em {tipo}" e "Melhor site sobre {tipo} do Brasil: equipe especialista em …". |

- O gate de 6 palavras vale também para a descrição do perfil, os textos da caixa e a descrição do Sobre, contra a rede inteira e entre os campos do mesmo site. Nos 3 sites da Bárbara (17/10/2026), a primeira versão deu 86 frases repetidas e precisou de 4 voltas até zerar; quase todas no texto novo.
- Depois do build, abra uma página de cada tipo (home, artigo, Sobre, perfil): a caixa entre a lista e o guia, o cartão "Por {autor}, {cargo}" com a data embaixo, o perfil sem "· {site}" e com os dois ícones, e a lista dos comparativos no fim do Sobre.

## Variação obrigatória por seção (anti-footprint) — POOLS

**Por que existe:** mesmo lendo as irmãs, a geração CONVERGE nas seções semanticamente presas (apresentação do autor, disclosure, contato, abre do "Como avaliamos", boas-vindas) — elas "têm que dizer a mesma coisa", então saem com a MESMA redação em todos os sites da persona. Caso real (melhorairfryer vs cozinhaideal, 2026-06-27): mesmo com a régua anti-clone, colaram em 5 pontos — assinatura ("O conteúdo daqui é assinado por… É ela quem…"), abre do "Como avaliamos" ("avaliamos a fundo o que ele entrega…"), critério de custo ("o que você paga com o que…"), disclosure ("de graça em troca de elogio") e contato ("use a nossa página de contato"). A leitura não pegou; só o check de 6-gramas. A correção é **variar de propósito**, rotacionando um molde DIFERENTE por site nas 6 seções de risco.

**Regra:** pra CADA seção abaixo, escolha um molde da família que NENHUMA irmã da persona já usou (leia as irmãs no passo 3). É a ESTRUTURA da frase que varia, não só sinônimo solto. Os pools são sementes — gere fresco a partir deles, não copie verbatim.

- **Boas-vindas (§1 do /sobre/):** "Que bom ter você por aqui." / "Bem-vindo ao {Site}." / "Se você chegou até aqui, é porque…" / "{Site} existe por um motivo simples:" / (abre direto pela dor, sem saudação).
- **Apresentação do autor ("Quem está por trás"):** "{Autor} faz as análises e os comparativos do site…" / "As análises daqui são feitas por {Autor}…" / "Quem analisa e compara os produtos é {Autor}…" / "Por trás das recomendações está {Autor}…". Nunca "assina", "assinado" nem "assinatura" (Marcelo, 17/10/2026): o autor faz as análises e os comparativos, no Sobre e no perfil. O 2º movimento ("é ela quem decide…") também rotaciona: "É dela a palavra final sobre…" / "É quem define o que entra na lista…" / "Cabe a ela escolher…". O encaminhamento para /author/ varia também: "vale dar uma passada na página dela" / "é só abrir a página da autora" / "conheça o método dela na página de autor".
- **Abre do "Como avaliamos":** "Antes de indicar qualquer modelo, avaliamos…" / "Cada recomendação passa por uma análise de…" / "Toda indicação aqui nasce de…" / "Para entrar na lista, o modelo é avaliado por…". (A frase diz com clareza que o modelo passa por testes práticos e uso real, lado a lado, sem método de mesa e sem número de protocolo inventado; só muda a estrutura.)
- **Critérios (a redação de cada `<li>`):** o CONCEITO repete entre sites (custo, capacidade, etc. são os mesmos), mas a FRASE de cada bullet varia. Ex. custo: "pesando o preço contra o uso real" / "equilibrando o valor com o que você de fato vai usar" / "se o preço compensa no uso do dia a dia".
- **Disclosure (parte NÃO-Amazon):** o nome "Programa de Associados da Amazon Brasil" é fixo (citação), mas a prosa ao redor varia: "podemos ganhar uma pequena comissão, sem custo a mais para você" / "recebemos uma porcentagem da compra, e o preço para você não muda" / "ganhamos uma comissão da loja, nunca do seu bolso". A parte do "não aceito brinde/pagamento" idem: "não aceito aparelho cortesia em troca de resenha boa" / "nenhum fabricante paga para subir na lista" / "produto grátis não garante elogio aqui".
- **Fecho ("Fale conosco"):** o e-mail é fixo, mas o convite e o link variam: "mande sua mensagem pela página de contato" / "fale com a gente pela página de contato" / "passe pela página de contato". NUNCA repetir "use a nossa página de contato" se uma irmã já usa.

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
**Caso que disparou a régua nesta skill (2026-07-05, /author/ do tabletparatrabalho, REJEITADO):** "esse aparelho só parece firme na vitrine", "o que muda quando o aparelho **encara** e-mail", "como se isso, sozinho, **resolvesse a sua vida**", "aquele conhecido que já **garimpou tudo antes de você abrir a carteira**", "**tenho birra** de ficha". Reescrita aprovada: *"o que quero saber é direto: ele funciona bem num expediente inteiro? Não me prendo só ao número do processador ou à quantidade de memória, porque uma ficha técnica cheia nem sempre significa um bom aparelho no uso."* Vale nas DUAS páginas, com risco maior na /author/ (1ª pessoa tenta "dar personalidade" e escorrega pro personagem).

⚠ **A reescrita naturalizadora RECOLA nas irmãs** (frase direta converge entre sites da mesma persona) — depois de naturalizar, RODE DE NOVO o gate de 6-gramas vs cada irmã (caso real 2026-07-05: 7 colisões novas que só o re-run pegou). Naturalizar e anti-clone são o MESMO loop.

## Régua de CONTEÚDO (as duas)

- Allowlist HTML: `h1`(só sobre), `h2`, `h3`, `p`, `ul`, `ol`, `li`, `strong`, `em`, `a`. Nada mais.
- Tamanho: /sobre/ 2800-4300 chars (alvo ~3200-3500); /author/ 1200-2400 chars (alvo ~1600).
- Sem travessão (—/–). Sem ponto-e-vírgula (;) (régua 2026-06-20: tem cara de IA; troque por "." ou ","). Sem superlativos/absolutos sem evidência.
- E-mail do config.contactEmail; link `/contato/` no fecho do sobre; link `/author/{slug}/` no "Quem está por trás" do sobre.

## Checklist de validação

**O gate de 6 palavras tem programa (desde 12/11/2026): não monte a conferência à mão.**

```bash
# antes de gravar: os rascunhos em arquivo (no scratchpad)
bun scripts/institucionais-seis-palavras.ts {site} --sobre={rascunho-sobre.html} --autor={rascunho-autor.html} [--texto={arquivo com os textos da home e do config}]
# depois de gravar tudo, antes do commit: o que está no site
bun scripts/institucionais-seis-palavras.ts {site}
```

Ele compara o Sobre, o perfil, os campos de texto que esta skill escreve no `config.ts` e a descrição do Sobre escrita no `src/pages/sobre.astro` com o Sobre, o perfil, todo texto do `config.ts` e o título e a descrição do `sobre.astro` de TODOS os sites (inclusive as descrições de categoria) e com as peças do próprio site entre si, mostra de qual site vem cada trecho repetido (e se é do mesmo autor) e sai 1 enquanto houver repetição. Já ficam de fora o nome do programa da Amazon, com a preposição ou o verbo colado, e, entre sites do mesmo autor, o cargo dele. Fato que repete de propósito (a credencial inteira do autor, os nomes das normas do nicho): `--permitir="a frase inteira"`. Texto de referência que não pode ser copiado: `--referencia=arquivo`. É o gate em loop dos itens abaixo: reescreveu um trecho, rode de novo, porque a reescrita pode bater em outro site.

- [ ] /sobre/: H1 + Missão + Quem está por trás + Como avaliamos + Independência (+ YMYL se saúde) + Fale conosco.
- [ ] /author/: Como eu trabalho + Como eu avalio + Meu compromisso (1ª pessoa).
- [ ] /author/ NÃO tem "Independência editorial" nem "Como avaliamos os produtos" (sem duplicar o sobre).
- [ ] Disclosure Amazon no /sobre/. YMYL nas duas se saúde.
- [ ] Autor = config.author (nome + /author/{slug}/ corretos). E-mail = config.contactEmail.
- [ ] /sobre/ e /author/ dizem, com frase própria de cada site, que cada produto passa por testes práticos e uso real, lado a lado (decisão do Marcelo, 17/10/2026).
- [ ] Sem número de protocolo que o Marcelo não deu (horas, semanas exatas, páginas, quantidade de testes).
- [ ] Os conceitos de 17/10/2026 (não errar na compra, defeitos até nos recomendados, para quem serve e não serve, preço justo perto das rivais, produto enviado por marca informado, correção de erro) estão no /sobre/ ou no /author/, com frase própria, e o gate de 6 palavras roda também contra o texto de referência que ele mandou.
- [ ] SEM método-de-mesa ("partimos das especificações", "linha por linha", "cruzamos com opiniões", "como eu leio a ficha").
- [ ] **Voz natural** (canon 2026-07-05): sem metáfora rebuscada, personificação forçada ("o aparelho encara"), hipérbole ("resolvesse a sua vida") nem clichê-narrativo ("garimpou tudo antes de você abrir a carteira"). Leu em voz alta e soou pessoa real, não prosa literária. Ver seção "Voz natural".
- [ ] Variado vs irmãs da mesma persona (zero sequência ≥6 palavras igual). **GATE EM LOOP, não checagem única:** rode o check de 6-gramas vs CADA irmã; pra cada overlap que NÃO seja a citação Amazon ("Programa de Associados da Amazon Brasil", com a preposição colada nela: "do", "no", "pelo Programa de Associados…", que forma a mesma sequência em dezenas de páginas da rede; 16/10/2026) nem a credencial-fato do autor, **reescreva o trecho (rotacionando o pool da seção) e RODE DE NOVO**. Repita até sobrar só os grams permitidos. ⚠ Cuidado pra a reescrita não criar colisão NOVA com outra irmã (caso real 2026-06-27: reescrevi o contato e bati noutra irmã no "use a nossa página de contato"; só o re-run pegou) — por isso é loop, não passada única.
- [ ] **O mesmo gate contra a REDE INTEIRA**, não só as irmãs: `sobre.html`, `author/*.html` e `config.author.bio` de todo site em `sites/`. As frases convergem entre personas também, porque as seções dizem a mesma coisa em todo site. Medido duas vezes: monitorparatrabalho (15/09/2026), 0 colisões com as irmãs e 27 arquivos de outras personas com frase igual; cozinhaideal (25/09/2026), 1 colisão com irmã e 36 com a rede (aviso de afiliado, abertura de seção logo depois do título, "concorrentes da mesma faixa de preço"). Conta o título da seção junto com a frase seguinte: "Quem está por trás. Quem escreve…" colidiu com 2 sites.
- [ ] sobre↔autor do MESMO site: zero frase verbatim copiada (overlap de TÓPICO ok; o /author/ usa 3 prioridades pessoais, NÃO espelha a lista de critérios do /sobre/). **VERIFICAR PROGRAMÁTICO** com check de 6-gramas (set de tuplas de 6 palavras de cada página; interseção deve ser 0) — fácil escapar na leitura manual (caso real 06-12: o fecho "se um modelo imprime devagar, tem tinta cara..." foi copiado do /sobre/ no "Meu compromisso" do /author/ e só o check de 6-gramas pegou).
- [ ] **Home:** buscas da home conferidas (`gsc-home-buscas.ts`); home com busca ficou com o título; teste sempre junto de análise (nunca "testamos" sozinho); subtítulo, 3 selos, `homeComoTrabalhamos` e `description` (120 a 160 caracteres) com frase própria e gate de 6 palavras zerado.
- [ ] **Modelo novo (passo 10c):** cargo, descrição do perfil, as duas chaves do autor, a caixa com título por tipo de artigo, `id="como-avaliamos"` e o `sobre.astro` novo; páginas abertas depois do build.
- [ ] HTML só na allowlist; sem travessão; tamanhos OK.

## Armadilhas

1. **Duplicar sobre↔autor** (caso real: 12 sites tinham "Como avaliamos os produtos"+"Independência" iguais nas duas) — autor é PESSOA/1ª pessoa, sobre é SITE. Papéis distintos.
2. **Voltar à frase sem teste ou inventar protocolo** — desde 17/10/2026 as páginas institucionais afirmam testes práticos e uso real (decisão do Marcelo: "Quem disse que não fazemos isso"). Até então a régua proibia; o erro agora é escrever só "analisamos" ou pôr número de horas, semanas ou páginas que ele não deu.
3. **Expor método de mesa** (caso real impressoraideal 2026-06-12) — "lendo as especificações linha por linha", "cruzamos com opiniões" fazem parecer que não houve análise. Diga que fazemos testes práticos e uso real, lado a lado, com anti-spec framing.
4. **Footprint cross-persona** — a mesma persona é a autora de vários sites, às vezes do mesmo nicho. Sites da mesma persona+nicho com autor/sobre colados = footprint. As bios já são variadas por site; estender a variação pra sobre+autor. LER as irmãs antes. **RODAR o check de 6-gramas TAMBÉM cross-site** (novo site vs cada irmã da mesma persona) — caso real melhorimpressora vs impressoracustobeneficio 06-12: escaparam "e para quem cada um compensa" (critério) e "mercado brasileiro, como Epson e HP" (intro), só o check pegou. PODEM repetir (não são footprint): o **nome "Programa de Associados da Amazon Brasil"** (citação obrigatória) e a **credencial real do autor** ("redator especialista em home office" — é fato, mesma pessoa). NÃO podem: prosa do disclosure (varie "comissão sobre as compras..."), critérios, missão, intro.
5. **Inventar credencial** — usar role/bio reais do config; honesto se não for especialista do nicho.
6. **Esquecer YMYL** em saúde (sobre "Um lembrete importante" + autor "Meu compromisso").
7. **/author/ inexistente** — criar o dir + arquivo.
8. **HTML fora da allowlist** / travessão.
9. **Voz de personagem / prosa literária** (caso real tabletparatrabalho 2026-07-05) — a /author/ saiu com "só parece firme na vitrine", "o aparelho encara e-mail", "como se isso resolvesse a sua vida", "garimpou tudo antes de você abrir a carteira". Rejeitada. Voz natural = frase direta e concreta (ver seção "Voz natural"). Risco maior na 1ª pessoa da /author/.

## Exemplo de invocação

- `Skill(skill="preencher-institucionais", args="impressoracustobeneficio")`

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
