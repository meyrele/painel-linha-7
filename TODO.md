# TODO — Painel da Linha 7

## Fonte

- [ ] Licença da Aquawax Pro pendente. Quando liberada, decidir como servir a fonte (hoje é proibido versionar; `.gitignore` bloqueia `.woff/.woff2/.otf/.ttf`). O comentário com o `@font-face` previsto está no `<head>` do `index.html`. Até lá: Plus Jakarta Sans + DM Sans via Google Fonts.

## Licença

- [ ] Confirmar com a equipe a licença exibida no rodapé (hoje "CC BY 4.0", em todas as páginas).

## Conteúdo pendente

- [ ] Estudos temáticos: textos completos e vídeo-animações dos três estudos (`pages/estudos-tematicos.html`, seções `#cuidado`, `#soberania-alimentar`, `#moradia`). Os textos existem no documento-guia como links internos do Google Docs, que não podem ir para o site público; publicar o texto na própria página ou em PDF público.
- [ ] Glossário: verbetes (`pages/glossario.html`).
- [ ] Agenda de futuros: texto com as proposições "Por uma extensão transformadora" (`pages/agenda-de-futuros.html`; documento-guia 2.7 ainda marca "incluir proposições").
- [ ] Biblioteca: lista de referências bibliográficas e audiovisuais (hoje só um aviso) e link público do e-book Comunicação Popular e Ciência (2024) — o link do documento-guia é interno.
- [ ] Biblioteca: capa de divulgação do curso UAES (documento-guia 1.3.6.2.3.1 pede imagem da capa e, talvez, uma imagem por aula).
- [ ] Foto de iniciativa para o bloco Quem somos (pedir às seis iniciativas entrevistadas; horizontal, luz natural, com crédito e autorização). O `<figure class="foto-sobre">` está em `pages/o-projeto.html#quem-somos`, oculto por CSS.

## Aguardando a equipe (rodada de 15/10)

- [x] Ícones de redes sociais no rodapé: feitos em 10/12 com Instagram, Facebook, X e YouTube (a lista antiga previa LinkedIn no lugar do X).
- [ ] Rodapé: "Exclua sua iniciativa" e "Contato" aguardam decisão da equipe (destino e formulário).
- [ ] Links do artigo SciELO ("onda pró-ciência") e do "artigo de 2023" citados na Apresentação e na Metodologia.
- [ ] Ícones dos quatro tipos de iniciativa (incubadoras, núcleos, projetos contínuos, coletivos) no bloco O Mapa.
- [ ] Logos dos parceiros (UAES, Instituto Paul Singer) em Quem somos.
- [ ] Vídeo-animações dos três estudos: trocar o texto de cada `.video-slot` na home por um `<iframe>` do YouTube.
- [x] Título e botões da seção Estudos temáticos na home: aplicados em 10/12.
- [x] Textos de chamada das seções Mapa, Linha do tempo e Estudos: aplicados em 10/12.
- [ ] Destino de Glossário, Biblioteca e Agenda de futuros: o docx os coloca como botões da página "O projeto"; nesta rodada seguem como páginas próprias.
- [x] Feitas no site (15/10) — avisar a equipe para corrigir também no documento-guia/docx de ajustes: "a ”onda pró-ciência”" → "a “onda pró-ciência”" (aspa de abertura, bloco Apresentação) e "é um ferramenta interativa" → "é uma ferramenta interativa" (bloco O Mapa).

## Pendências da lista Quem somos (omitidas até completar)

- [ ] Equipe técnica e de dados: Marina Mendes da Costa foi publicada sem descrição (no documento-guia está "Marina Mendes da Costa -"); completar.
- [ ] Equipe de comunicação: Mariana (sobrenome e descrição pendentes, "XXX").
- [ ] Revisão textual: Emilene (nome incompleto, "Emilene…"); o bloco "Revisão textual" inteiro ficou fora da página.
- [ ] Parceiros: redes parceiras ("Redes…").

## Pendências do bloco Metodologia

- [ ] Omitidas as anotações internas do fim do item 2.11: "Referências", "Citar conteúdo do 'Delineamento da pesquisa' e 'Mapa Mental' — incluir quadros?" e "Danilo".
- [ ] Lista de referências citadas no texto (Holliday, 2006; Falkembach, 2007; CFES, 2012; Centro SoU_Ciência, 2021) ainda não existe.
- [ ] "Como apresentado em artigo de 2023": falta a referência/link do artigo (trecho marcado no documento-guia).

## Mapa e linha do tempo (repositórios próprios)

- [ ] Títulos oficiais dos produtos (atualizados em 10/12), a aplicar DENTRO dos sites do mapa e da linha do tempo (repositórios próprios), não na home: 'Economia Solidária Feminista Ecológica — Mapa de iniciativas nas Instituições de Ensino Superior' e 'Economia Solidária Feminista Ecológica — Linha do tempo nas Instituições de Ensino Superior (1993-2025)'.

## Manutenção

- [ ] Indicador "134" e título da seção Mapa ("134 iniciativas em universidades de todas as regiões do país"): tornar automáticos quando o mapa expuser a contagem de iniciativas. Até lá, fixos no HTML; atualizar à mão quando o mapa mudar.

## Design (decisões mantidas por ora)

- [ ] Nome do painel na navbar ocupa três linhas no celular (390px; barra de 64px, nome a 11,5px ao lado do logo de 32px): decisão de design mantida por ora; para duas linhas seria preciso reduzir o logo.
- [ ] Hero: ilustração de cena coletiva em produção; pode substituir a aquarela atual (`assets/img/aquarela-hero.webp`). Ao trocar, medir de novo o contraste do texto de apresentação (≥ 7:1).
- [ ] Hierarquia do hero: o subtítulo "Mapa, memória e movimentos" (Playfair itálico, até 40px) ficou maior que o nível 2 do título (até ~31px), porque a rodada de 10/12 pediu o subtítulo "como está". Avaliar com a equipe se o subtítulo deve diminuir.
- [ ] Hero em 1280×720: os links "Quem somos" e "Metodologia" ficam abaixo da dobra (terminam em 735 e 788px). Em 1366×768 e 1440×900 tudo cabe.

## Documento-guia

- [x] Decidido (30/09/2026): `content/documento-guia.*` fica só na cópia local, fora do git, por conter links internos (planilhas, formulário de edição, gravações e transcrições de entrevistas).
- [ ] Se algum trecho novo do documento-guia virar conteúdo público, extrair só esse trecho, sem os links internos.
