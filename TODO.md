# TODO — Painel da Linha 7

## Fonte

- [ ] Licença da Aquawax Pro pendente. Quando liberada, decidir como servir a fonte (hoje é proibido versionar; `.gitignore` bloqueia `.woff/.woff2/.otf/.ttf`). O comentário com o `@font-face` previsto está no `<head>` do `index.html`. Até lá: Plus Jakarta Sans + DM Sans via Google Fonts.

## Licença

- [ ] Confirmar com a equipe a licença exibida no rodapé (hoje "CC BY 4.0", em todas as páginas).

## Conteúdo pendente

- [ ] Estudos temáticos: textos completos e vídeo-animações dos três estudos (`pages/estudos-tematicos.html`, seções `#cuidado`, `#soberania-alimentar`, `#moradia`). Os textos existem no documento-guia como links internos do Google Docs, que não podem ir para o site público; publicar o texto na própria página ou em PDF público.
- [ ] Glossário: verbetes (`pages/glossario.html`; aviso de conteúdo em preparação mantido em 10/12).
- [ ] Agenda de futuros: proposições (versão revisada) em `pages/agenda-de-futuros.html`; aviso de conteúdo em preparação mantido em 10/12.
- [ ] Biblioteca: lista de referências bibliográficas e audiovisuais (hoje só um aviso).
- [ ] Biblioteca: botão "Baixe aqui" do e-book Comunicação Popular e Ciência — entra só quando houver link público (o do documento-guia é interno). Não criar botão sem destino.
- [ ] Biblioteca: capa de divulgação do curso UAES (documento-guia 1.3.6.2.3.1 pede imagem da capa e, talvez, uma imagem por aula).
- [ ] Foto de iniciativa para o bloco Quem somos (pedir às seis iniciativas entrevistadas; horizontal, luz natural, com crédito e autorização). O `<figure class="foto-sobre">` está em `pages/o-projeto.html#quem-somos`, oculto por CSS.

## Aguardando a equipe (rodada de 15/10)

- [x] Ícones de redes sociais no rodapé: feitos em 10/12 com Instagram, Facebook, X e YouTube (a lista antiga previa LinkedIn no lugar do X).
- [ ] Rodapé: "Exclua sua iniciativa" e "Contato" aguardam decisão da equipe (destino e formulário).
- [x] Links do "artigo de 2023" (Metodologia) e de "pesquisas" (Apresentação): aplicados em 10/12 (b). O trecho da "onda pró-ciência" saiu da Apresentação no texto novo.
- [ ] Ícones dos quatro tipos de iniciativa (incubadoras, núcleos, projetos contínuos, coletivos) no bloco O Mapa. Atenção: a lista desses tipos saiu do bloco em 10/12 (b), por não constar no arquivo de textos; confirmar com a equipe se o pedido ainda vale.
- [x] Logos dos parceiros em Quem somos: os 12 publicados em 10/12 (b), todos com resolução suficiente.
- [ ] Parceiros — MST Leste 1: exibido só pelo nome, em texto, desde 10/12 (c), até chegar arquivo de logo íntegro (o anterior tinha o texto da base cortado e saiu do repositório).
- [ ] Parceiros — PROCOAS/AUGM: usa o logo geral da AUGM, aguardando o logo próprio do comitê.
- [ ] Parceiros — UAES: logo pálido (traço claro, pouco contraste), a rever.
- [ ] Parceiros — MST: arquivo com fundo vermelho retangular; o emblema fica pequeno. Pedir arquivo vetorial ou em melhor recorte.
- [ ] Videoanimações dos três estudos: trocar o texto de cada `.video-slot` na home ("Videoanimação em breve") por um `<iframe>` do YouTube.
- [x] Título e botões da seção Estudos temáticos na home: aplicados em 10/12.
- [x] Textos de chamada das seções Mapa, Linha do tempo e Estudos: aplicados em 10/12.
- [ ] Destino de Glossário, Biblioteca e Agenda de futuros: o docx os coloca como botões da página "O projeto"; nesta rodada seguem como páginas próprias.
- [x] Feitas no site (15/10) — avisar a equipe para corrigir também no documento-guia/docx de ajustes: "a ”onda pró-ciência”" → "a “onda pró-ciência”" (aspa de abertura, bloco Apresentação) e "é um ferramenta interativa" → "é uma ferramenta interativa" (bloco O Mapa).

## Pendências da lista Quem somos (omitidas até completar)

- [ ] Confirmar com a equipe a saída de André de Oliveira Sena Melo e de Karinne Marieta Carvalho (não constam no arquivo de textos da rodada 2 e saíram da lista em 10/12, b).
- [x] Lista refeita em 10/12 (b) a partir de `content/textos-rodada-2.md`: Marina com descrição; Emilene e Juliana na Equipe técnica e de dados; Tamires na Equipe de comunicação; "Mariana" não consta no arquivo; os 12 parceiros com logo.

## Pendências do bloco Metodologia

- [x] Texto da Metodologia substituído em 10/12 (b); as anotações internas antigas não existem mais.
- [x] Referências citadas no texto: viraram notas que abrem ao clicar (cinco referências), em 10/12 (b).
- [x] "artigo de 2023": link e referência completa aplicados em 10/12 (b).
- [ ] Caixa "O que chamamos de Universidade": não tem texto equivalente no arquivo da rodada 2; mantida como estava. Confirmar com a equipe se fica.
- [ ] Título "Estratégias de pesquisa" (H3 antes do acordeão) não está no arquivo da rodada 2; mantido como estrutura da página. Confirmar.

## Mapa e linha do tempo (repositórios próprios)

- [ ] Títulos oficiais dos produtos (atualizados em 10/12), a aplicar DENTRO dos sites do mapa e da linha do tempo (repositórios próprios), não na home: 'Economia Solidária Feminista Ecológica — Mapa de iniciativas nas Instituições de Ensino Superior' e 'Economia Solidária Feminista Ecológica — Linha do tempo nas Instituições de Ensino Superior (1993-2025)'.

## Manutenção

- [ ] Indicador "134" e título da seção Mapa ("134 iniciativas em universidades de todas as regiões do país"): tornar automáticos quando o mapa expuser a contagem de iniciativas. Até lá, fixos no HTML; atualizar à mão quando o mapa mudar.

## Design (decisões mantidas por ora)

- [x] Nome do painel na navbar (10/12, b): duas linhas com a divisão do título do hero ("Universidades em rede" / "pela Economia Solidária Feminista Ecológica"); no celular, três linhas com quebra fixa. Hambúrguer passou de 1100 para 1176px.
- [ ] Hero: ilustração de cena coletiva em produção; pode substituir a aquarela atual (`assets/img/aquarela-hero.webp`). Ao trocar, medir de novo o contraste do texto de apresentação (≥ 7:1).
- [x] Hierarquia do hero: o subtítulo "Mapa, memória e movimentos" (até 40px) maior que o nível 2 do título (até ~31px). Decidido e encerrado em 10/12: mantida como está.
- [x] Hero em 1280×720: os links "Quem somos" e "Metodologia" abaixo da dobra. Decidido e encerrado em 10/12: aceito.
- [ ] Hero entre 1177 e 1399px: a legenda do primeiro e a do terceiro indicador e o complemento do segundo ocupam três linhas (em 1440px ficam em duas). Tentado em 10/12 (c) e mantido: para tudo caber em duas linhas, as colunas precisam de 155 + 202 + 232 = 589px mais os espaços, e a coluna do hero tem 539px em 1177, 598px em 1280 e 647px em 1366. Só cabe a partir de ~1340px (com espaços de ~24px). Abaixo disso, exige mudança de desenho (indicadores ocupando a largura toda do hero, ou outra divisão das colunas) — decisão da equipe.

## Documento-guia

- [x] Decidido (30/09/2026): `content/documento-guia.*` fica só na cópia local, fora do git, por conter links internos (planilhas, formulário de edição, gravações e transcrições de entrevistas).
- [ ] Se algum trecho novo do documento-guia virar conteúdo público, extrair só esse trecho, sem os links internos.
