---
name: RODRIGUEZVDR
colors:
  fundo: "#071120"
  superficie: "#0B1B31"
  superficie-2: "#0E2340"
  superficie-3: "#122A4D"
  rebaixo: "#081426"
  tinta: "#EDF3FB"
  tinta-2: "#A9BCD4"
  tinta-3: "#8CA2BD"
  linha: "#1E3A5C"
  linha-forte: "#2C4F7A"
  rua: "#24466E"
  acao: "#3B82FF"
  acao-texto: "#8AB4FF"
  acao-no-papel: "#2F7CF6"
  papel: "#FFFFFF"
  ok: "#34D399"
  pin: "#EA4335"
  whats: "#15803D"
  whats-hover: "#166534"
---

# Design System: RODRIGUEZVDR

Site de uma página (`index.html`) de Matheus Rodrigues: criação de sites e
cadastro no Google Meu Negócio. Publicado no Cloudflare Pages (push na `main`
faz o deploy). Este arquivo é a lei do visual: onde o código diverge, a regra
daqui ganha e a tela é ajustada.

## 1. Atmosfera (o mundo)

- **Material:** mapa à noite. Superfícies azul-noite em degraus, quarteirões e
  ruas de mapa como forma do mundo (hero, costura entre seções).
- **Luz e profundidade:** só borda de 1px. Sem sombra, sem gradiente, sem glow,
  sem blur, sem vidro (`backdrop-filter`).
- **Cor de ação:** um azul (`--acao`). O VDR do nome é a única massa grande
  nessa cor. O verde do botão WhatsApp é a única outra cor cheia da página.
- **Voz da letra:** só Montserrat. Black (900) nos títulos e no nome, 700 em
  subtítulo, 400–600 no texto.

Travas: mundo único azul-noite (não existe tema claro), nenhum gradiente,
nenhum glow, nenhum blur, nenhuma segunda família de fonte.

Temas: um só (`color-scheme: dark`). Claro e escuro renderizam idêntico, de
propósito: o mundo não é "claro invertido".

## 2. Cores e papéis

Use sempre o token. Hex solto só no "G" do Google (marca) e no preenchimento
branco do ícone de site.

| Token | Valor | Papel |
|---|---|---|
| `--fundo` | `#071120` | fundo da página |
| `--superficie` / `-2` / `-3` | `#0B1B31` / `#0E2340` / `#122A4D` | degraus de superfície |
| `--rebaixo` | `#081426` | miolo rebaixado (demonstração do site) |
| `--tinta` / `-2` / `-3` | `#EDF3FB` / `#A9BCD4` / `#8CA2BD` | texto principal, apoio, metadado |
| `--linha` / `--linha-forte` | `#1E3A5C` / `#2C4F7A` | borda de 1px (é a "luz" do mundo) |
| `--rua` | `#24466E` | ruas do mapa |
| `--acao` | `#3B82FF` | VDR, botão azul da demonstração |
| `--acao-texto` | `#8AB4FF` | texto e ícone na cor de ação sobre escuro |
| `--acao-no-papel` | `#2F7CF6` | ícone azul dentro das caixas brancas dos serviços |
| `--papel` | `#FFFFFF` | caixas brancas de 56px dos serviços, furo do pin |
| `--ok` | `#34D399` | só o parque do mapa |
| `--pin` | `#EA4335` | só o pin do mapa |
| `--whats` / `-hover` | `#15803D` / `#166534` | só o botão "Chamar no WhatsApp" (branco sobre ele passa de 4,5:1) |

## 3. Tipografia

- **Montserrat Black (900)**, tracking −0,02em: nome, títulos de seção, h1.
- **Montserrat 700:** h3, rótulos de lista. **400–600:** texto corrido.
- Escala 1,25 a partir de 16px: 13 · 16 · 20 · 25 · 31 · 39 · 49 · 61 · 76.
  Hoje usados: rótulo 13, corpo 16, h3 20 (bio 20), h1 25, h2 31, h2 final 39,
  nome 76 (máx.).
- Rótulo 13px maiúsculo com tracking +0,06em. Números com `tabular-nums`.
- Celular compacto (≤820px): rótulo 12, corpo 13, h3 15, h1 20, h2 25, bio 16.
  Esses 12–13px nas listas de duas colunas são exceção consciente: a regra do
  projeto é manter o layout do celular igual ao do desktop, sem empilhar.

## 4. Componentes

- **Botão WhatsApp:** verde, 56px de altura (48px no celular), raio 8px,
  só visual (sem link e sem número de telefone). Hover sobe 1px em 120–160ms,
  `:active` encolhe para 0,98. Nada pulsando.
- **Caixa de ícone de serviço:** branca, 56px, raio 12px, borda `--linha-forte`.
  Padrão dos dois serviços. Ícones das listas ficam soltos, sem caixa.
- **Painel / spec:** borda de 1px, raio 12px, fundo `--superficie`. Nunca card
  dentro de card.
- **Selo:** pílula, borda 1px.
- **Chip numerado de seção:** 13px, borda `--linha-forte`, raio 8px; senta
  sobre a linha de cima da seção (a costura).
- **Foco:** anel de 2px em `--acao-texto`, offset 2px.

## 5. Layout

- Contêiner 1024px, margem lateral 24px (16px no celular).
- Espaço: base 8px (`--e1` a `--e12`). 4px só dentro de componente pequeno.
- Grade 12. Arranjos usados: 8/4 e 7/5 no desktop como referência para novas
  seções; as seções atuais usam 6/6 (serviços, valem o mesmo), linhas de
  tabela (benefícios), 3 colunas em escada (etapas) e 4/8 (sobre).
- Raios: controle 8px, card/painel 12px, pílula 999px.
- Movimento: ver 6.9.

## 6. Regras daqui pra frente

### 6.1 Moldura igual em toda seção
Chip numerado sobre a linha + título (Black, ponto final na cor de ação) + uma
linha de apoio à direita (some no celular).

### 6.2 Miolo diferente em cada seção
Nunca repetir a forma da seção anterior.

### 6.3 Ritmo
Padding vertical por seção (desktop): hero 40/64 · serviços 80 · benefícios
56 · como funciona 72 · sobre 64 · final 96. Celular: 24/48 · 56 · 40 · 48 ·
48 · 64. Nunca todas iguais.

### 6.4 Um bloco cheio por tela
O único bloco cheio na página é o botão verde. Superfícies só com borda.

### 6.5 Imagem e ícones
Foto real do Matheus (embutida, duas versões da mesma foto: avatar 288px e
retrato 640px). Ícones de traço uniforme (1,8–1,9). Proibido emoji como ícone.
Mapa com pin no hero fica.

### 6.6 Pouco texto e sem promessa
Nada de promessa de resultado, nada de número inventado (anos de experiência,
porcentagem de buscas, nota de avaliação, quantidade de clientes). A bio é
fixa e não muda:
"Trabalho com criação de sites e cadastro no Google Meu Negócio. Crio o site
da sua empresa e deixo seu perfil completo para ela aparecer no mapa e ser
mais vista quando alguém buscar pelo seu serviço."

### 6.7 Conteúdo que não muda
- Nome só **RODRIGUEZVDR**, sem símbolo, Montserrat Black, VDR em azul.
- Serviços são só dois: **Criação de Sites** e **Google Meu Negócio**
  (cadastro, otimização, correções).
- A sigla em inglês de "otimização para buscas" não aparece em nenhum lugar do
  site (nem no texto, nem no `title`, nem nas meta tags).
- Botão "Chamar no WhatsApp": só visual, sem número, sem link.

### 6.8 Estrutura dominante de cada seção

| Seção | Estrutura dominante | Por quê |
|---|---|---|
| Hero | Prontuário: nome gigante, linha com foto + título + status, bio, botão, e a demonstração site + mapa com pin | em 5 segundos a pessoa vê quem é, o que faz e como fica na prática; o único peso 1 da página |
| Serviços | Especificação em duas colunas (tabela de ficha técnica) | são exatamente dois serviços com a mesma anatomia; a tabela deixa comparar sem virar três cards iguais |
| Benefícios | Extrato em linhas (ícone, título, texto) | benefício é lista de itens que se leem em sequência; lista é lista, não grade de cards |
| Como funciona | Escada: nós numerados ligados por linha que desce a cada etapa | o processo tem ordem e avança; a escada mostra progresso e rima com as ruas do mapa |
| Sobre | Retrato + ficha | pessoa real com foto real; é o capítulo de confiança |
| Final | Chamada única centrada | fecha a página com uma frase, uma linha e um botão; é o único bloco centrado |

Costura: o chip numerado senta sobre a linha de cada seção (marcador de mapa).
Não usar linha cinza solta nem troca seca de fundo como única ligação.

### 6.9 Animação de rolagem (exceção pedida pelo dono do site)
A skill cara-propria desaconselha "tudo com fade-up". Aqui o dono pediu
expressamente um site "meio animado", então vale esta regra e só esta:

- Cada seção, título, texto, card, ícone, imagem e botão aparece com fade +
  subida de 14px (`opacity` + `translate`, 450ms, `cubic-bezier(.2,.8,.2,1)`).
- `IntersectionObserver` (threshold 0,12; margem inferior de 6%), uma vez por
  elemento, depois `unobserve`.
- Itens que entram juntos aparecem em sequência, 70ms entre eles, no máximo
  490ms de atraso.
- Só `opacity` e `translate`. Nada de `width`, `height`, `top`, `left`. Nada
  de animação infinita.
- Segurança: sem JavaScript, sem `IntersectionObserver` ou com
  `prefers-reduced-motion: reduce`, nada é escondido (o CSS só esconde sob
  `html.anim`, que o JS liga). Se o observador não disparar em 2,5s, ou se o
  script der erro, tudo é mostrado. Ao terminar, as classes de animação saem
  do elemento.
- Novo elemento que deva animar: incluir o seletor na lista do script.

### 6.10 Acessibilidade e responsivo
AA (4,5:1 texto, 3:1 elemento grande); alvo de toque ≥ 44px (CTA ≥ 48px);
funciona a 360px sem rolagem horizontal; foco visível; todo `img` com `alt`,
`width` e `height`; `prefers-reduced-motion` respeitado.

### 6.11 Arquivos e hospedagem
- O arquivo `_headers` aplica `Content-Type: text/html; charset=utf-8` em
  `/*`. Não mexer nele. Consequência: qualquer arquivo separado (imagem, CSS,
  JS) seria servido como HTML. Por isso CSS, JS, SVG e fotos ficam embutidos
  no `index.html`. Não criar arquivos de imagem ou script ao lado.
- Este `DESIGN.md` é publicado junto (fica acessível em `/DESIGN.md`). Não
  colocar segredo, senha, token ou caminho de máquina aqui.

## 7. Lista anti-IA aplicada

Auditoria do `index.html` contra `referencias/10-anti-ia.md`, em ordem de dano.
Já estava bom e foi mantido: fonte única Montserrat com Black nos títulos,
paleta azul-noite sem roxo, foto real, nenhum emoji como ícone, nenhum
carrossel, cabeçalho de 64px, nenhum `backdrop-filter`, nenhum `transition:
all`, `h1` único, `alt` e dimensões nas imagens.

Corrigido:

1. **Gradiente:** removido o fundo de pontos em `radial-gradient` da chamada
   final.
2. **Glow e pulsação:** o ponto de status pulsava com anel de `box-shadow`
   (agora é estático, com borda); o botão verde pulava sem parar; o pin
   flutuava sem parar; a "sombra" do pin foi removida. Zero animação infinita.
3. **Hover que cresce:** o botão crescia 103% no hover; agora sobe 1px.
4. **Card dentro de card:** a ficha do hero tinha borda e dentro dela os
   painéis da demonstração e o cartão do mapa; a ficha agora é só linhas de 1px.
5. **Ícone em quadradinho em cada item:** benefícios, etapas, lista de
   serviços e chamada final tinham ícones em caixas; ficaram soltos. Só as
   caixas brancas de 56px dos serviços permanecem (regra do projeto). O trio
   de ícones "+" da chamada final saiu.
6. **Passo 1-2-3 em fila de ícones:** "Como funciona" virou escada com nós
   numerados.
7. **Mesmo padding em todas as seções:** ritmo 3×/1×/2×/1,5×/3× (6.3).
8. **Linha cinza e fundo alternando como costura:** chip numerado sobre a
   linha (6.8).
9. **Hex solto no componente:** tudo em tokens; mapa SVG e ícones passaram a
   usar `var()` e `currentColor`. Bolinhas de janela vermelho/amarelo/verde
   da demonstração viraram neutras.
10. **Cor de estado fora de estado:** estrelas amarelas de avaliação
    inventada no cartão do mapa removidas.
11. **Contraste:** texto branco no verde do botão era 2,57:1, agora acima de
    4,5:1; metadado `--tinta-3` clareado (era 4,37:1).
12. **Tamanhos fora da escala** (24, 28, 32px) e fontes de 10–11px: levados
    para a escala 1,25; mínimo 12px (celular denso).
13. **Alvo de toque de 40px** no menu do celular: agora 44px. "Como funciona"
    vira "Etapas" só no menu do celular, para caber os quatro links a 360px.
14. **Tracking:** títulos e nome com −0,02em.
15. **Sem foco visível:** anel de foco de 2px.
16. **Promessa e número inventado:** "aumentam as chances", "passam
    credibilidade", "a maioria das buscas acontece pelo celular", "ser mais
    vista nas buscas" no `meta description` (agora é a bio exata) e as 5
    estrelas do mapa foram reescritos ou removidos.
17. **Layout do celular empilhava** a demonstração em ≤400px; agora fica em
    duas colunas como no desktop.
18. **Hero sem ação na primeira dobra:** botão "Chamar no WhatsApp" adicionado
    ao hero (continua só visual).
19. **Peso:** a mesma foto estava embutida duas vezes em 828×800 (cerca de
    164 KB cada, em base64). Agora duas versões menores da mesma foto
    (288px e 640px). `index.html` caiu de ~365 KB para ~105 KB.
20. **Rede de segurança da animação:** o script antigo mostrava tudo após 1s,
    o que desfazia a animação; trocado pela regra de 6.9.

## 8. Rotina de verificação visual

Obrigatória em toda mudança de tela. Só commitar depois de passar.

1. `node <pasta-da-skill-cara-propria>/scripts/varredura.mjs .` sem ERRO.
2. Abrir `index.html` num navegador real (Playwright/Chromium serve) em 360,
   390 e 1440px, com `prefers-color-scheme` claro e escuro (o resultado tem de
   ser idêntico).
3. Rodar `scripts/medir-no-navegador.js`: sem rolagem horizontal, sem
   contraste ruim, sem alvo de toque pequeno, sem imagem sem dimensão, uma
   família de fonte, zero animação infinita.
4. Testar a animação: com movimento normal (itens abaixo da dobra começam
   ocultos, aparecem ao rolar, em sequência, e todos terminam visíveis);
   com `reduce`; sem JavaScript; sem `IntersectionObserver`; com observador
   que nunca dispara.
5. Passar `referencias/10-anti-ia.md` item por item no print.
6. Conferir as regras fixas de 6.7 (bio, serviços, sem a sigla em inglês,
   botão sem número, `_headers` intacto) com `git diff`.

## Atualização 06/12/2026 (noite)

Removidos a pedido do Matheus para limpar o visual: números das seções e dos itens de Benefícios, selo "Disponível para projetos", card de demonstração do site (ficou só o card do mapa no hero) e selo "Aparecer no mapa".

## Atualização 06/12/2026 (noite, correção)

Remover os números quebrou a grade de Benefícios (4 colunas para 3 filhos: ícone, título e texto caíram nas colunas erradas e o título ficou espremido). Grade corrigida para 3 colunas (ícone 24px, título 240px, texto) no desktop e 2 colunas no celular. Foto do hero removida a pedido do Matheus — a foto continua na seção Sobre.

## Atualização 06/12/2026 (noite, limpeza 2)

Card do mapa do hero removido (muito chamativo). Caixas brancas dos ícones dos dois serviços removidas — os ícones ficaram soltos, em branco (cor --tinta), seguindo a identidade dos demais ícones do site.

## Atualização 06/12/2026 (noite, limpeza 3)

Caixa "Nos dois serviços, o objetivo é o mesmo..." removida. Paleta clareada mantendo o azul escuro: fundo #071120 → #0E2237, superfícies e linhas um a dois tons acima, textos secundários mais claros (#A9BCD4 → #C3D4E8) para melhorar a leitura sem virar tema claro.

## Atualização 06/12/2026 (noite, limpeza 4)

Espaço vazio grande entre o botão do WhatsApp do hero e a seção Serviços: era o padding somado (hero 64px embaixo + Serviços 80px em cima = 144px). Apertado para 40px + 56px. Seção final também apertada de 96px para 64px (48px no celular).

## Atualização 06/12/2026 (noite, Como funciona)

Escada removida: as 3 etapas estavam desalinhadas (cada uma mais baixa que a anterior) e difíceis de ler. Agora ficam alinhadas na mesma altura, com uma linha do tempo: quando a seção entra na tela, a linha azul se preenche da esquerda para a direita e os números 1, 2 e 3 acendem em azul, um depois do outro. No celular a linha acompanha os números menores. Sem JavaScript ou com movimento reduzido, a linha e os números aparecem no estado final.

## Atualização 06/12/2026 (noite, bio do hero)

Bio do hero encurtada para a frase escolhida pelo Matheus: "Seu negócio fácil de encontrar no Google." Para o hero não ficar vazio antes do botão do WhatsApp, 3 selos curtos abaixo da frase: Site profissional, Perfil no Google, Aparecer no mapa. A versão completa da bio continua na seção Sobre.

## Atualização 06/12/2026 (noite, Serviços)

Matheus achou a seção Serviços com texto demais, mas os textos são necessários — cortar deixaria vago. Solução sem cortar nada: hierarquia visual. Títulos continuam fortes, descrições ficaram menores (14px) e mais suaves (cor --tinta-3), itens com mais respiro (18px) e sem a linha divisória entre eles, para o olho ler os títulos primeiro e a descrição só quando quiser o detalhe.

## Atualização 06/12/2026 (noite, título de Benefícios)

Título da seção trocado a pedido do Matheus (escolha dele entre 3 opções): "Benefícios para a sua empresa." → "O que você ganha." Subtítulo e textos dos 4 itens mantidos — o enxugamento dos textos ainda está pendente de aprovação dele.

## Atualização 06/12/2026 (noite, Como funciona)

Textos das 3 etapas enxugados para uma frase cada, e o passo 2 corrigido: "Eu crio o site e cadastro sua empresa..." assumia que o cliente quer os dois serviços. Novo passo 2: "Eu crio o que você pediu: o site, o perfil no Google, ou os dois." A bio do Sobre tem o mesmo problema e será ajustada em seguida.

## Atualização 06/12/2026 (noite, selos do hero)

Selos do hero reduzidos de 3 para 2, a pedido do Matheus e com aprovação dele: "Site profissional" e "Google Meu Negócio". Saiu "Aparecer no mapa" (e "Perfil no Google" virou "Google Meu Negócio").

## Atualização 06/12/2026 (noite, Sobre)

Sobre reduzido para um parágrafo só, com aprovação do Matheus: saiu o primeiro parágrafo (repetia o hero). O segundo foi ajustado com a palavra dele: "site ou cadastro no Google Meu Negócio" em vez de "site ou perfil no Google". Texto final: "Meu trabalho é direto: site ou cadastro no Google Meu Negócio bem feitos, com as informações da sua empresa corretas em todos os lugares, para o cliente encontrar você com facilidade."

## Atualização 06/12/2026 (noite, Sobre, final)

Sobre reduzido para um parágrafo só, com o texto aprovado pelo Matheus (segunda sugestão, com "site novo" trocado por "construção do seu site", palavra dele): "O que você precisar — construção do seu site ou cadastro no Google Meu Negócio — eu entrego com qualidade, para sua empresa ser encontrada com facilidade e passar confiança para quem busca pelo seu serviço." O primeiro parágrafo foi removido (repetia o hero).

## Atualização 06/12/2026 (noite, selos do Sobre)

Os selos "Sites" e "Google Meu Negócio" do Sobre viraram links: tocam e rolam até a coluna do serviço correspondente em Serviços (âncoras #servico-sites e #servico-google). Sem botão novo e sem repetir o WhatsApp. Ao passar o mouse, a borda do selo fica azul.

## Atualização 06/12/2026 (noite, botão do hero)

O botão "Chamar no WhatsApp" do hero estava sozinho e estranho. Ao lado dele entrou um link discreto "Ver como funciona" (rola até a seção das etapas), para quem não quer chamar no WhatsApp de cara. O botão da seção final continua sozinho.

## Atualização 06/12/2026 (noite, botão Ver como funciona)

O link "Ver como funciona" estava discreto demais e não parecia botão. Virou botão secundário: mesmo tamanho do botão do WhatsApp, fundo transparente, borda e texto azuis.

## Atualização 06/12/2026 (noite, O que você ganha)

O item "Feito para o celular" foi removido de "O que você ganha": era característica técnica, não resultado, e repetia a ideia do "Fácil de encontrar". A seção ficou com 3 itens.

## Atualização 06/12/2026 (noite, animação Como funciona)

A animação da linha do tempo estava rápida demais (pouco mais de 1s no total). Deixada mais lenta: a linha azul enche em 2,4s e as bolinhas acendem com 0,8s de diferença entre elas, total de ~3s, para o cliente ver a animação acontecendo.

## Atualização 06/12/2026 (noite, animação Como funciona 2)

Ainda estava rápida para quem rola a página: a animação tocava uma vez só e podia passar despercebida. Ficou mais lenta ainda (linha em 4s, bolinhas com 1,3s de diferença, ~5s no total) e agora repete toda vez que a seção entra na tela.

## Atualização 06/12/2026 (noite, peso dos títulos)

Os títulos das seções ("Como funciona.", "O que você ganha.", "Serviços.") estavam em Montserrat Black (900) e pareciam pesados demais. Baixados para Bold (700) e sem o aperto entre letras. O título do hero e o nome RODRIGUEZVDR continuam em 900.

## Atualização 06/12/2026 (noite, peso dos títulos 2)

O título do hero ("Criação de sites e Google Meu Negócio") e os títulos dos serviços ainda estavam em 900 e pareciam fortes. Baixados para 700 também. Agora só o nome RODRIGUEZVDR continua em 900.

## Atualização 06/12/2026 (noite, selos do hero)

Os selos "Site profissional" e "Google Meu Negócio" do hero pareciam botões por causa da borda em formato de pílula. Perderam borda e fundo e ficaram só como texto, separados por um ponto azul. Os selos do Sobre continuam com a pílula, porque são links de verdade.

## Atualização 06/12/2026 (noite, menu removido)

O menu do topo (Serviços, Benefícios, Como funciona, Sobre) foi removido: o site é uma página só e curta, o menu só repetia o que a rolagem mostra e pesava no minimalismo. No topo ficou só o nome RODRIGUEZVDR.

## Atualização 06/12/2026 (noite, respiro entre seções)

Os espaços entre as seções estavam grandes demais, principalmente no celular (mais de 100px de vazio entre o fim de uma seção e o começo da outra), e as linhas divisórias flutuavam no meio do vazio. Respiro apertado para 40px no computador e 32px no celular, e as linhas entre as seções foram removidas — as seções já se diferenciam pela cor de fundo.

## Atualização 06/12/2026 (noite, hero no celular)

No celular o hero ocupava a tela inteira e os Serviços só apareciam depois de rolar. No celular os dois botões agora ficam lado a lado (o secundário mostra só "Como funciona" para caber), o nome RODRIGUEZVDR ficou menor e o espaço embaixo do hero foi apertado, para o título "Serviços." e o começo dos cartões já aparecerem na primeira tela. A animação não mudou.

## Atualização 06/12/2026 (noite, hero centralizado)

O bloco de início foi centralizado (nome, título, bio, selos e botões no centro) e o espaço embaixo do hero foi apertado de 40px para 24px. O resto do site continua alinhado à esquerda.

## Atualização 06/12/2026 (noite, reverte hero centralizado)

O hero centralizado ficou estranho e foi revertido: volta o alinhamento à esquerda e o espaço de 40px embaixo do hero.

## Atualização 06/12/2026 (noite, espaço hero-Serviços)

O espaço entre os botões do hero e o título "Serviços." ainda estava grande (40px + 40px = 80px). Apertado para 56px no total (24px embaixo do hero + 32px em cima do Serviços), sem ficar colado.

## Atualização 06/12/2026 (noite, micro-interações)

Micro-interações para o site responder ao visitante, sem mudar texto ou layout: nos Serviços, a coluna clareia o fundo e o ícone fica azul; nas linhas de "O que você ganha", destaque suave no fundo. Como a maioria usa o celular e celular não tem hover, o toque (:active) dá o mesmo destaque ao tocar; o hover só vale onde existe mouse.

## Atualização 06/12/2026 (noite, Serviços mais leves no celular)

No celular os dois serviços ficavam lado a lado em colunas estreitas, com todo o texto à mostra. Agora, no celular, os serviços ficam um embaixo do outro e os itens de cada um ficam recolhidos atrás de um botão "Ver o que está incluído" (abre e fecha ao tocar). Nenhum texto foi cortado. No computador não mudou nada.

## Atualização 06/12/2026 (noite, abertura suave dos Serviços)

No celular, a lista de itens do serviço agora desce deslizando em 0,35s ao tocar em "Ver o que está incluído" e sobe suave ao fechar (a seta do botão já girava junto). Sem animação para quem prefere movimento reduzido.

## Atualização 06/12/2026 (noite, abertura ainda mais suave)

A abertura estava brusca (0,35s com curva que arranca forte). Agora desliza em 0,6s com curva suave que desacelera no final, altura ajustada ao tamanho real da lista e os itens aparecem um depois do outro com fade leve. Sem animação para quem prefere movimento reduzido.

## Atualização 07/12/2026 (madrugada, Claude refaz a abertura dos Serviços)

O Claude refez a animação de abrir/fechar dos Serviços no celular: trocou o max-height fixo por grid-template-rows de 0fr para 1fr (altura real do conteúdo), com 0,4s e a mesma curva nos dois sentidos, e tirou o fade escalonado dos itens. Cada lista ganhou um <div class="spec-recolhe"> em volta, a animação de rolagem não briga mais com a do botão no celular, a lista fechada fica invisível para teclado e leitor de tela, e com movimento reduzido abre e fecha na hora. Textos, cores e layout iguais; no computador o div novo é display:contents.

## Atualização 07/12/2026 (madrugada, cartão inteiro abre os itens)

No celular, tocar em qualquer lugar do cartão do serviço abre e fecha os itens, igual ao botão "Ver o que está incluído" (o clique no botão continua valendo uma vez só). No computador não muda nada.

## 07/12/2026 — Auditoria completa (Claude) + FAQ e preços
Auditoria feita pelo Claude sobre a main (commit bb9fbed). Aplicado por Muse com aprovação do Matheus ("aplique tudo que o claude falou").
- Título e descrição: agora dizem "em todo o Brasil" (atendimento é Brasil todo, não só Goiânia). Descrição curta, sem promessa de resultado.
- Meta: canonical, og:type/url/title/description/locale e dados estruturados LocalBusiness (areaServed BR, ofertas com preços) dentro do index.html.
- robots.txt e sitemap NÃO criados: o _headers do repo força Content-Type text/html para tudo, então esses arquivos seriam servidos com o tipo errado.
- Nova seção "Perguntas frequentes" (details/summary, abre e fecha no toque) com 6 perguntas: preço (site R$ 997,47 e cadastro R$ 500,00, ambos 50% no início e 50% na entrega), contratar só um serviço, o que precisa para começar, ajustes depois de pronto, prazo de até 48 horas, e segurança (contrato de prestação de serviços + 50% só na entrega).
- Celular: texto de leitura dos itens e do rodapé de 13px para 15px; "Como funciona" empilhado na vertical (linha do tempo vertical, círculo 32px, linha à esquerda); alvos de toque com mínimo de 44px (botão "Ver o que está incluído" e selos do Sobre).
- Serviços: os itens só ficam escondidos quando o JS está ativo (classe `js` no <html>); sem JS, a lista aparece aberta. Toque no cartão inteiro só vale no celular e não fecha mais ao tocar no conteúdo aberto.
- Limpeza: foto do Sobre de 640×618 para 320×309; removidos ~39 linhas de CSS morto (mapa, mock, avatar, status, spec-nota) e o peso 500 do Google Fonts. Arquivo de ~89 KB para ~56 KB.
- Acessibilidade: header e footer com aria-label; VDR pequeno (rodapé e topo no celular) agora usa o azul claro --acao-texto (contraste 4,47:1 → acima de 4,5:1).
- WhatsApp continua só visual (Matheus ainda não estruturou no celular) — botões não fazem nada por decisão dele.
- NÃO aplicado (decisão do Matheus / texto já aprovado por ele): cortar a seção "O que você ganha", reescrever a bio do Sobre, tirar o segundo botão do hero, unificar o fundo das seções. O corte dos textos de "O que você ganha" segue pendente de aprovação desde 06/12.
