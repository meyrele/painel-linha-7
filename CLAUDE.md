# Painel da Linha 7 — SoU_Ciência / Unifesp

## Nome do painel

- **Título público (desde 12/11):** Universidades em rede pela Economia Solidária Feminista Ecológica: mapa, memória e movimentos. Título anterior: "Universidades em rede pela Economia Solidária" — ainda citado entre aspas em textos de corpo da equipe (página O projeto), que só mudam com aprovação.
- **Nome de pesquisa:** Universidades e movimentos sociais por uma Economia Solidária Feminista Ecológica: construindo agendas de futuros

## Propósito deste repositório

Site estático que funciona como **hub** do painel de pesquisa da Linha 7 do SoU_Ciência (Unifesp). A home reúne e aponta para os produtos do painel. Dois produtos vivem em repositórios próprios e **não** fazem parte deste repo:

- Mapa de iniciativas: https://meyrele.github.io/Linha_7/
- Linha do tempo: https://meyrele.github.io/linha-do-tempo-linha-7/

Publicado em: https://meyrele.github.io/painel-linha-7/

## Regras de engenharia

- **Sem build.** HTML/CSS/JS puros. Nada de bundler, framework ou gerenciador de pacotes.
- **Deploy = branch `main`, pasta raiz**, via GitHub Pages. O que está na `main` está no ar.
- **Caminhos sempre relativos** (`assets/...`, `pages/...`), nunca começando com `/`: o site vive no subdiretório `/painel-linha-7/` do domínio, e um caminho absoluto quebra no ar.
- **Fonte Aquawax Pro não pode ser versionada** (licença pendente). Nenhum `.woff`, `.woff2`, `.otf` ou `.ttf` entra no repo (já bloqueado no `.gitignore`). Até a licença sair, usar Plus Jakarta Sans (interface) e DM Sans (texto) via Google Fonts, além da Playfair Display (display).
- **`assets/css/base.css` é compartilhado por todas as páginas** (home e `pages/`): reset, tokens de tipografia, navbar e menu mobile, botões, rótulos e títulos de seção, etiqueta "Em construção", `.rule`/`.rows` e rodapé. Estilos só da home vão em `home.css`; só das páginas internas, em `pages.css`. Navbar e rodapé são repetidos em cada HTML: ao mudar um, mudar em todos.
- **Os números da home — 134 iniciativas — são fixos no HTML**; atualizar junto com o mapa (faixa de indicadores e título da seção Mapa em `index.html`).
- **A home copia as cores dos sites publicados do mapa e da linha do tempo, nunca o contrário.** As cores dos ciclos vêm de `ALL_DATA.cycles` da linha do tempo; as dos tipos de instituição, da legenda do mapa. Ficam em `tokens.css` (`--ciclo-*`, `--mapa-*`).
- **Licença exibida: CC BY 4.0, a confirmar com a equipe.**
- A imagem original `linha-do-tempo-aprovada.jpg` (~11 MB) fica só local (`.gitignore`); o site usa a versão `.webp`. **Cuidado ao mesclar em `main` branches antigas**: o merge que tirou o .jpg do git apagou a cópia local; se sumir, restaurar com `git show a6deb38:assets/img/linha-do-tempo-aprovada.jpg > assets/img/linha-do-tempo-aprovada.jpg`.

## Estrutura

```
index.html          home do painel
pages/              o-projeto, estudos-tematicos, glossario, biblioteca, agenda-de-futuros
                    (equipe.html e metodologia.html só redirecionam para o-projeto.html)
assets/css/         tokens.css (variáveis :root) + base.css (compartilhado) + home.css + pages.css
assets/js/          main.js (compartilhado: menu mobile, submenu Sobre, fios e entradas, contadores, pôster da prévia da linha do tempo, barra de âncoras)
assets/img/         logos SoU_Ciência (normal e claro), favicons, imagem da linha do tempo (.webp) e ilustração do hero (hero-ilustracao-*: cena inteira 1600/2880px e recorte 800/1600px, WebP + JPG)
assets/img/parceiros/  logos de 11 dos 12 parceiros de Quem somos (MST Leste 1 em texto) (WebP, nomes em minúsculas sem espaços)
content/            documento-guia, Ajustes_linha_7.docx, Painel LP 7 - Ajustes Gerais.docx, textos-rodada-2.md e os logos originais dos parceiros, SÓ LOCAL
```

O conteúdo de `content/` **não é versionado** (`.gitignore`): o documento-guia tem links internos (planilhas, formulário de edição, gravações e transcrições de entrevistas) e o repositório é público. Usar como referência local; não mover para outra pasta versionada nem copiar links internos para páginas do site.

## Arquitetura do conteúdo

- **`<title>`:** home "Universidades em rede pela Economia Solidária Feminista Ecológica: mapa, memória e movimentos"; páginas internas "<Página> · Universidades em rede pela Economia Solidária Feminista Ecológica".
- **Subtítulo no plural:** "Mapa, memória e movimentos" (nunca "movimento").
- **Título em dois níveis (desde 10/12), na home e em O projeto:** um único `<h1>` com `<span class="titulo-n1">Universidades em rede</span> <span class="titulo-n2">pela Economia Solidária Feminista Ecológica</span>` (o espaço entre os spans mantém a leitura de uma frase só). Nível 1 em Playfair 400 numa linha só: a frase mede ~9,94 vezes o corpo, então o tamanho segue a largura da coluna — home `min(68px, (100vw − 240px) × 0,056)` acima de 1024px (67px em 1440, 63 em 1366, 58 em 1280), `min(64px, (100vw − 80px) × 0,097)` até 1024px, `clamp(32px, (100vw − 40px) × 0,099, 48px)` até 720px (34,6px em 390; em 320px quebra em duas linhas); O projeto `clamp(32px, (100vw − 40px) × 0,099, 60px)`. Nível 2 a 46% do nível 1 (`max(17px, .46em)`), uma linha de 390 a 1440px. Navbar e `<title>` não mudam.
- **Hero (desde 10/12, d):** coluna única à esquerda — título em dois níveis → subtítulo "Mapa, memória e movimentos" (Playfair itálico, cada palavra na sua cor de produto; vírgula e "e" em cinza; continua maior que o nível 2) → rótulo "O painel" → parágrafo único da rodada de 10/12 (Mapa interativo, Linha do tempo, Estudos temáticos, Glossário, Biblioteca Básica e Agenda de futuros em negrito; DM Sans 16px, entrelinha 1,7, coluna de 500px, cor `--texto-corrido`) → links "Quem somos" e "Metodologia" lado a lado numa linha (`.hero-links`, duas colunas, cada um com fio em cima e embaixo e seta). O título pode passar dos 500px. Sem linha de apoio. Fundo do hero `--papel-hero` (`#f3f2ed`, cor do papel colhida na borda esquerda da ilustração). **A partir de 1177px**, a ilustração da equipe (`<picture class="hero-ilustracao">`, cena inteira) fica ao fundo, ancorada no canto inferior direito, sem opacidade nem animação; largura `min((100% − pad-x − 548px) / 0,585, cover)`, para a borda esquerda do grupo de pessoas (41,5% da imagem) ficar 48px à direita da coluna de texto; quando fica menor que o hero, uma máscara funde as bordas esquerda e superior (só papel) ao fundo liso. Medido em 10/12 (d): folga mínima de 48px entre texto e figuras/canteiros/casas de 1177 a 1440px; contraste mínimo sobre o fundo real 14,4:1 (título) e 8,5:1 (parágrafo); em 1440×900 navbar e hero inteiro cabem (padding 36px). **Abaixo de 1177px** (hambúrguer): texto sobre fundo liso; a ilustração (recorte do grupo de pessoas) vira faixa de largura inteira depois dos links e antes dos indicadores, altura `clamp(240px, 41vw, 420px)`, `object-fit: cover` ancorado embaixo à direita; padding do topo 72px (sem faixa vazia antes do título). Imagem com `fetchpriority="high"` e `width`/`height`; texto alternativo da equipe. Ilustração é versão provisória (TODO.md).
- **Faixa de indicadores** (`section.indicadores`, desde 10/12, d): entre o hero e a seção Mapa, largura inteira, fundo branco, fio em cima e embaixo (a seção Mapa seguinte perde o seu fio de cima), três colunas iguais nas margens do site; em cada uma, número (Playfair 40px) à esquerda e legenda à direita: "134 — Iniciativas mapeadas em universidades", "30+ — Anos de história" com complemento em linha própria ("da redemocratização à construção de agenda de futuros", DM Sans 13px, peso 300) e "3 — Estudos temáticos em parceria com movimentos sociais"; legendas em `--cinza`. Legendas e complemento em até duas linhas de 1177 a 1440px (medido em 1440, 1366, 1280 e 1177). Até 720px empilham (número à esquerda, coluna de 84px). Os contadores sobem ao entrar na viewport.
- **Textos corridos da home** (apresentação, chamadas das seções, textos dos estudos e dos recursos) usam `--texto-corrido` (`#3d3832`): ≥ 7:1 sobre branco, areia e sobre o fundo do hero (8,5:1 no pior ponto do parágrafo, medido em 10/12, d).
- **Botões das seções da home:** Mapa — "Abrir mapa completo" (principal, mapa), "Cadastre ou atualize sua iniciativa" (secundário, formulário, nova aba), "Saiba mais" (link de texto, `o-projeto.html#mapa`). Linha do tempo — "Abrir linha do tempo completa" (principal) e "Saiba mais" (`o-projeto.html#linha-do-tempo`). Estudos — "Ler estudo completo" em cada coluna (`estudos-tematicos.html#…`); com as colunas lado a lado (acima de 720px), rótulo, título, espaço de vídeo ("Videoanimação em breve"), texto e botão ficam alinhados linha a linha (`grid-template-rows: subgrid`). Os "Saiba mais" e "Ler estudo completo" têm nome acessível distinto via `<span class="sr-only">` (`base.css`).
- **Formulário de cadastro/atualização** (desde 10/12): https://docs.google.com/forms/d/e/1FAIpQLSex3QhvUmTL-be5IvUq5Yb4nfTl-Wy2j2xrz0ZjE5uqnxF7RA/viewform?usp=header — usado na seção Mapa da home, no bloco Mapa de O projeto e no rodapé (Cadastre / Atualize sua iniciativa). O endereço antigo (forms.gle) não deve voltar.
- **Rodapé:** texto institucional do SoU_Ciência (com *think tank* em itálico) e, abaixo, quatro ícones de redes em SVG embutido de traço único — Instagram, Facebook, X, YouTube —, cor dos links do rodapé, alvo de 44×44px, foco visível, nova aba, nome acessível "SoU_Ciência no …". Colunas: Sobre · Painel · Atualização. "Exclua sua iniciativa" e "Contato" aguardam a equipe.
- **Títulos oficiais dos produtos** (aprovados em 29/10; "nas Universidades" passou a "nas Instituições de Ensino Superior" em 10/12), a aplicar DENTRO dos sites do mapa e da linha do tempo (repositórios próprios), não na home: 'Economia Solidária Feminista Ecológica — Mapa de iniciativas nas Instituições de Ensino Superior' e 'Economia Solidária Feminista Ecológica — Linha do tempo nas Instituições de Ensino Superior (1993-2025)'. Os títulos das seções Mapa e Linha do tempo da home são outros e não seguem estes.
- **Cores de produto** (`tokens.css`): `--cor-mapa` (azul, Mapa), `--cor-memoria` (magenta, Linha do tempo), `--cor-movimentos` (verde, Estudos temáticos). Usadas no subtítulo e nos itens correspondentes do menu.
- **Navbar:** logo · nome do painel · Sobre · Mapa · Linha do tempo · Estudos temáticos · Glossário · Biblioteca · Agenda de futuros. "Sobre" é link para `o-projeto.html` (topo) e abre um submenu (Apresentação, Quem somos, Metodologia) ao passar o mouse ou focar pelo teclado; ↓/↑ percorrem os subitens, Esc fecha. Hambúrguer até 1176px (desde 10/12; antes 1100px), com os subitens sempre visíveis e indentados; o corte está em `base.css` e em `main.js` (`matchMedia`). Navbar compacta (padding 24px, logo de 36px, itens a 15px) até 1231px. Nome do painel ao lado do logo (desde 10/12), com a mesma divisão do título do hero e quebra fixa: linha 1 "Universidades em rede" (Plus Jakarta 600), linha 2 "pela Economia Solidária Feminista Ecológica" (400), 12px nas duas, entrelinha 1,25, centralizado na altura do logo. Leitor de tela lê a frase inteira num `.sr-only`; as linhas visuais são `aria-hidden`. Com o menu horizontal a linha 2 não quebra: nome e sete itens cabem a partir de 1177px sem encolher letra nem logo (medido). Com o hambúrguer, duas linhas sempre que houver espaço; no celular (≤720px, 11,5px) a linha 2 pode quebrar só entre "Solidária" e "Feminista" (três linhas a partir de ~490px para baixo); sem espaço, quem encolhe é o logo (76px de largura em 320px). Altura da navbar: 64px em todas as larguras.
- **Sem viúvas:** títulos com `text-wrap: balance` e textos com `text-wrap: pretty` (`base.css`); fallback em `main.js` para navegadores sem suporte.
- **Caixas sobre fundo areia são brancas** (borda 1px `--areia-borda`, raio 4px).
- **Página "O projeto"** (`pages/o-projeto.html`): reúne o conteúdo institucional em blocos com âncora — `#apresentacao`, `#quem-somos`, `#metodologia`, `#mapa`, `#linha-do-tempo`, `#estudos-tematicos` — e uma barra de botões-âncora fixa sob a navbar (seis itens; Glossário, Biblioteca e Agenda de futuros ficam em páginas próprias). Links para equipe e metodologia apontam para esses blocos.
- **Legibilidade (desde 10/12):** O projeto, Glossário, Biblioteca e Agenda de futuros têm `<main class="texto-leitura">`: texto corrido em `--texto-corrido` a 17px (abertura 18px, fichas 14px, perguntas e caixas 16px), coluna de 660px (60–80 caracteres por linha em 1440px). Estudos temáticos também, desde 10/12 (c): abertura com `bloco-intro`, textos dos estudos a 17px dentro das caixas; o aviso "Texto completo e vídeo-animação em breve" mantém o estilo de rótulo (11px, cor do estudo).
- **Parágrafo introdutório em destaque:** o primeiro parágrafo de Quem somos, Metodologia, O Mapa, Linha do Tempo e Estudos Temáticos, e do Glossário, da Agenda de futuros e da página Estudos temáticos, tem a classe `bloco-intro`: 20px, cor `--carvao`, sem caixa, fundo nem negrito (mesmo quando o texto da equipe vem todo em negrito).
- **Notas de referência (Metodologia):** cada citação ("artigo de 2023", "Holliday, 2006; Falkembach, 2007", "CFES, 2012", "Centro SoU_Ciência, 2021") é um `<button class="nota-ref-btn" aria-controls>` que abre a referência completa num painel `.nota-ref` logo abaixo do parágrafo (não cobre o texto). `aria-expanded`, clique/toque/Enter/Espaço alternam, Esc fecha e devolve o foco (`main.js`); sem JS os painéis ficam visíveis. "artigo de 2023" mantém o link e ganha a marca "ref." ao lado; a citação dupla abre as duas referências. A citação fica com parênteses e pontuação num `.cita` sem quebra.
- **Grade de parceiros (Quem somos):** `ul.parceiros`, três colunas (duas até 720px), caixas brancas; cada logo com largura própria (inline) para equilibrar a altura visual (quadrados a 64px, largos mais baixos), `height: auto`, sem recorte. Nome completo no `alt`; abaixo, o nome em 12px com `aria-hidden` (não repete na leitura). Logo só entra se o arquivo tiver ao menos o dobro da altura exibida; originais em `content/`, aparados só nas margens brancas/transparentes. Parceiro sem logo íntegro aparece só pelo nome (`li.parceiro.parceiro--texto`, nome legível, sem `aria-hidden`, centralizado na célula): desde 10/12 (c), MST Leste 1, cujo arquivo tinha o texto cortado e saiu do repositório (11 logos + 1 nome).
- **Acordeão das estratégias de pesquisa (Metodologia):** o título de cada item fica só no cabeçalho (`<summary>`); o texto de dentro começa logo depois, com inicial maiúscula, sem repetir o título em negrito (desde 10/12, c). Outros negritos do texto permanecem.
- **Nomenclatura oficial:** "Quem somos" (não "Equipe") e "Metodologia" (não "Como o painel foi construído").
- **Conteúdo editorial:** desde a rodada de 10/12 (b), os textos de O projeto, Glossário, Biblioteca e Agenda de futuros vêm de `content/textos-rodada-2.md` (revisado pela equipe a partir de `content/Painel LP 7 - Ajustes Gerais.docx`; onde divergirem, vale o .md). Linhas "[INSTRUÇÃO: …]" e marcas "[NOTA-REF-n]" nunca são publicadas. Publicar os textos exatamente como estão (sem corrigir, resumir ou reordenar). Antes, a fonte era `content/ajustes.md`, convertido de `content/Ajustes_linha_7.docx` (`pandoc -t gfm --wrap=none`). Os textos do prompt da rodada prevalecem sobre os arquivos.

## Paleta

SoU_Ciência (variáveis em `assets/css/tokens.css`):

| Nome     | Hex       |
|----------|-----------|
| verde    | `#00a086` |
| magenta  | `#c4245a` |
| azul     | `#1e7ec8` |
| laranja  | `#e85d1a` |

Cores dos ciclos históricos:

| Ciclo | Hex       |
|-------|-----------|
| C1    | `#C97C3E` |
| C2    | `#BD3838` |
| C3    | `#7CA9A0` |
| C4    | `#7E4E34` |
| C5    | `#A7B74C` |

## Linguagem visual

Editorial, não de template: tipografia, fios horizontais, numeração e a ilustração da equipe ao fundo do hero.

- **Tipografia:** Playfair Display 400 (e itálico) para display — H1, H2, números grandes, numeração 01/02/03 e citações. Plus Jakarta Sans para navbar, rótulos, botões e H3. DM Sans para o corpo. Tokens: `--f-display`, `--f-ui`, `--f-body`.
- **Fios e numeração em vez de cards:** listas usam `.rows` (linhas separadas por `.rule`, grade rótulo 120px · título · texto · ação 120px). Nada de cards com borda colorida no topo, ícones em quadrados pastel, badges com bolinha ou sombras.
- **Raio único de 4px** (`--radius`) para botões, iframes e o que tiver canto. Botões não são pílulas.
- **Rótulos de seção:** só texto em caixa-alta (Plus Jakarta 11px, `.14em`), na cor da seção.
- **Cor em texto:** usar os tons `--texto-*` de `tokens.css` (contraste ≥ 4,5:1 sobre branco e areia). As cores puras do SoU ficam para elementos que não são texto. O magenta passa nos dois fundos e é usado direto.
- **Ilustração do hero** (`assets/img/hero-ilustracao-*`) é elemento de identidade: imagem fornecida pela equipe (versão provisória), substituiu a aquarela em 10/12 (d). Original `content/Imagem-Home-2.jpg` (5824×3264, sRGB) fica fora do git. Só redimensionar, recortar e converter — nunca editar o desenho. Recorte para telas pequenas: x 36–100%, y 30–92% do original. Qualquer mudança de posição ou escala exige medir de novo a folga entre texto e figuras e o contraste (parágrafo ≥ 7:1, título ≥ 12:1).

### Movimento

- Durações: 200–400 ms para interação, até 700 ms para entrada.
- Easing: `cubic-bezier(.2,.8,.2,1)` (`--ease-entrada`) para entradas; `ease-out` para hovers.
- Animar só `transform` e `opacity` (os fios animam `transform: scaleX`).
- Sem parallax e sem elementos flutuando; nenhum loop (a deriva da aquarela saiu com ela em 10/12, d).
- Hover com movimento só em `@media (hover: hover) and (pointer: fine)`.
- Tudo desligado com `prefers-reduced-motion: reduce`.
- Ferramenta: a skill **emilkowalski/skill** (`animate` para construir, `review-animations` para revisar, `find-animation-opportunities` para procurar). Fica instalada em `.claude/skills/` (fora do git); o `skills-lock.json` é versionado; para reinstalar: `npx skills experimental_install`.

## Disciplina de git

- Um commit por mudança lógica.
- Mensagens de commit em português.
- Rodadas de conteúdo em branches `rodada-[data]` (ex.: `rodada-2026-10-15`), mescladas na `main` quando aprovadas.

## Preview local

```bash
python -m http.server 8000
```

Abrir http://localhost:8000/

## Como trabalhar com a pessoa responsável

- A pessoa **não usa terminal**: todo comando (git, servidor local, conversões) é executado pelo Claude.
- **Sempre pedir confirmação antes de qualquer decisão de design** (cores, tipografia, layout, textos, hierarquia visual).
