# DESIGN.md — INEMA

Fonte do esqueleto: Claude Design Blueprint, hack 4 e 15 (formato DESIGN.md do Google Labs / Power Design, MIT).
Todos os valores abaixo vêm de arquivos que já existem (fonte entre parênteses). Nada foi inventado.
Onde as fontes divergem, o item aponta para `DECISOES.md`.

Abreviações: SK = `~/.claude/skills`, MEM = memórias do projeto wifi, LESSONS = `~/projetos/wifi/CLAUDE.md` › Lessons.

---

## 1. Núcleo comum (vale para tudo)

### Uma linha
INEMA ensina IA na prática, de graça, para gente comum: conteúdo aberto (INEMA.CLUB), sem hype, com prova real e a voz do Nei.

### Público
- Cursos v5: 40+ leigo. Cursos v6: iniciante 30+. Guias: o leigo que quer saber como o projeto muda o dia dele. Guia = orientação e convencimento (texto + visual), sem nada técnico; a instalação técnica fica no README; "como começar" = colar um pedido para a IA (Claude Code ou Codex) analisar o projeto. (Nei, 17/11/2026; SK/projetos-landing-guia)
- Projetos de negócio em EN/ES: ES = América Latina, EN = global. (MEM/feedback_idioma_e_mercado)

### Voz
- "Você", voz ativa, verbo concreto ("Cole o texto"). (SK/formato-curso-v6 CONTEUDO-INICIANTE.md:16)
- Promessa verificável antes do conceito; analogia do mundo real. (v5 CONTEUDO-40MAIS.md:13)
- Sem hype ("revolucionar"), sem condescendência, sem "!!". (v5 :96; v6 :21)
- Regras de frase e palavras proibidas: `regras/texto.md`.
- **Fala de reel, short e vídeo: `regras/voz-nei.md` (D53), o modelo de como o Nei conta uma coisa. Lido antes da chamada.**
- Chamada (dor/desejo nos primeiros 15 s, método com nome, CTA sem pedir palavra nem link): `regras/chamada.md` (D20). Quem já sabe do assunto: a dor pelo outro lado ("pare de perder tokens"), nunca descrita (§2f, D32). Abertura em escada, nunca sumário; número exato; título em pergunta respondido no fecho; crítico não se ajusta na sessão (D23).

### Cor sem significado sozinha
- Nunca passar informação só por cor; sempre rótulo ou ícone junto. (V5-DESIGN.md:18; V6-DESIGN.md:15)
- Âmbar nunca significa "errado". Errado = cor `bad` da linha. (V5-DESIGN.md:16; V6-DESIGN.md:14-15)

### Tokens, não hex solto
- Cor só por variável CSS; claro/escuro trocando o valor da mesma variável. (SK/projetos-landing-guia/SKILL.md:121)

### Forma e medidas do guia (L2, medido no template em 12/10/2026)
- Largura: conteúdo até 1160px; texto corrido 62–74ch.
- Raio: 10px botão e controles · 12px bloco de código e número de passo · 14px cartão e figura de exemplo · 16px figura da hero · 999px pílula.
- Sombra: nenhuma em cartão (separação por borda 1px `--line`); única sombra é a figura da hero (`0 30px 80px -30px #000`).

### Tamanho mínimo de letra (L3, 12/10/2026)
- Corpo 16px (guia) / 18px (v6). Texto de leitura nunca < 14px em nenhuma linha.
- Rótulo em CAIXA ALTA com espaçamento (chip, idioma, pílula) pode descer até 12px (.75rem). Hoje o chip do guia está em .72rem (11,5px): sobe para .75rem na etapa 3.

### Emoji (V10, 11/10/2026)
- Guia e curso v2: emoji só como ícone pequeno (logo, título de cartão); nunca no meio do texto nem em fecho de aula.
- Cursos v5 e v6: sem emoji (decisão pedagógica: não infantilizar o adulto iniciante).

### Ícones (L5, 12/10/2026)
- Ícone desenhado (não emoji) = estilo **traço fino de linha** tipo Lucide (MIT), SVG inline na página, cor por `currentColor`: amarelo ou branco no escuro, tinta no claro.
- Mesma linguagem dos ícones de traço dourado dos banners.
- Emoji só onde a V10 deixa (logo e cartão em guia/v2). v5 mantém a regra própria (ícones só CSS, até 10).

### Fonte (V4, 10/10/2026)
- Título de toda página nova (guia e cursos v2/v5/v6): **Sora**. Corpo: **Inter**. Código: JetBrains Mono. Serifada não entra mais em título.
- **Exceção (V14, 18/10/2026):** a linha Curso v7.2 usa **Fraunces** (serifa) nos títulos e o amarelo dourado `#E9B949`. Vale só para ela (seção 5b).

### Amarelo INEMA `#FACC15` (V1 + V3, 10/10/2026)
- **Cor de marca única** de guia e de todo curso novo (v2, v5, v6). Menta, verde e ocre saem como acento.
- **Fundo escuro:** o amarelo pode ser letra (destaque de título, link, rótulo) e fundo de botão (letra `#1a1206`).
- **Fundo claro (papel, modo claro):** o amarelo **nunca é letra**. Só preenchimento:
  - botão: fundo `#FACC15`, letra `#1a1206`;
  - palavra de destaque: letra na cor da tinta + marca-texto `linear-gradient(transparent 55%, #FACC15 55%)`;
  - caixa de dica: fundo `#FEF9C3`, filete `#EAB308`;
  - link: letra `#854d0e`, sublinhado `#FACC15` 3px — a única letra colorida.
- Verde fica só como **estado** "certo/feito" (par do vermelho `bad`), com rótulo junto; nunca como cor de marca.

### Arte gerada
- Capa, hero, cena de curso e thumb: Codex image_gen pela assinatura; flux2-klein é reserva. (MEM/feedback_capa_guia_codex; V6-DESIGN.md:93)
- **Imagem = publicidade de impacto, não retrô (V18, Nei 30/11/2026: "não sei por que você está criando imagens em um tom retrô, e não imagens impactantes como publicidade… vamos mexer nesta regra do kit que está ultrapassada").** Vale para toda cena gerada: hero, banner (a cena), miniatura de curso/trilha, perfis do guia, cena de curso.
  - Linguagem de campanha publicitária de tecnologia: foto comercial nítida, **um herói grande e claro** por imagem (pessoa com expressão, objeto, aparelho ou tela) em close ou plano médio, num momento de ação; fundo simples que não compete.
  - Luz de estúdio limpa e forte: luz principal definida + contraluz (rim light) recortando o herói; alto contraste, pretos profundos, brancos limpos, nitidez de produto.
  - Cor viva e **variada pelo tema** (azul, ciano, verde, magenta, laranja, branco); o amarelo `#FACC15` entra como **acento da marca** (um objeto, um feixe, um detalhe), nunca como banho de luz.
  - Proibido (o "retrô"): cena inteira lavada de âmbar/laranja/sépia, luz de abajur ou lâmpada incandescente, mesa de madeira à noite, bokeh quente genérico, imagem escura e apagada, granulado ou tom envelhecido, todas as imagens com a mesma cara.
  - Em grade (vários cartões lado a lado): imagem **sem texto**; o nome fica no HTML. Banner com texto só no topo da página (hero) ou como banner avulso.
  - **Emenda V19 (30/11/2026, Nei aprovou a solução do Fable):** o banho quente é proibido em **cena sem herói**; em **retrato de herói com recorte** (pessoa de frente, contraluz desenhando cabeça e ombros), a contraluz pode ser o dourado da marca. A raiz do "retrô" não é a cor: é objeto de época, ninguém de frente, sem recorte, imagem pequena e todas iguais (medido em 30/11).
  - **Uma imagem forte por dobra**; o resto é tipografia. Imagem só com papel: abrir a página, identificar um curso, marcar uma trilha. Nunca foto em todo cartão; abaixo de ~250 px de largura, ícone de um objeto só ou ícone de traço.
  - **Série:** no mesmo conjunto (prateleira, grade), ficam fixos lente e ângulo, fundo grafite, contraluz branca, posição do acento amarelo e margem; variam o herói e a cor do tema. Nenhum arquivo repetido na mesma página; nunca miniatura recortada de banner.
  - **Mapa de cor por tema** (grades; a capa da página fica na paleta da marca): conversa e agentes = ciano `#22D3EE`; ferramentas e assistente pessoal = branco frio + acento amarelo; dados e negócio = verde `#10B981`; imagem e vídeo = magenta `#EC4899`; Claude = rosa-coral `#FB7185`; Codex e código = verde-água `#2DD4BF`; publicar e automação = azul elétrico `#2563EB`; ao vivo e venda = vermelho `#EF4444`; futuro = branco frio. Roxo fora. A cor sempre acompanha o nome escrito.
  - **Teste no tamanho real:** toda imagem é aprovada no menor tamanho em que aparece (ex.: 72, 150, 173 px). Brilho/matiz por script é só aviso, não trava.
  - **Clichês de IA proibidos:** holograma azul de arame, cérebro de rede neural, circuito genérico, engrenagem; robô de carinha, exército de robôs, luva mecânica.
  - **Gente e produto de verdade:** elenco brasileiro de 35 a 55, de frente, com emoção de conquista; telas com o produto real simplificado, sem palavras legíveis inventadas. Herói nos 60% centrais (aguenta corte 16:9, 3:2, 1:1).
  - **Capa de página com retrato:** o professor real (Nei) de frente, **sem moldura**, fundido no fundo por máscara em degradê (exceção à figura com raio e sombra da §1), título em HTML ao lado. Foto real; o Codex só troca fundo e luz, nunca o rosto.
  - **Uma cor só para a ação:** amarelo cheio só em botão; número em contorno amarelo, rótulo em cinza (`--mut`). Azul-céu: destaque do H1, link INEMA.CLUB e marca do caminho "a fundo", nunca botão cheio.
  - **Protótipo antes do lote** (3 peças aprovadas pelo Nei no tamanho real) — já era regra (correções 28/09).
- Texto da arte (gancho, thumb): desenhado DENTRO da imagem pelo Codex, não sobreposto. (MEM/feedback_thumb_viral_codex; LESSONS 08/10)
- Capa do quadro 0 de reel (r7ex, rtex): cena CHOCANTE do Codex image_gen (o momento da perda/quebra ou o "depois"), manchete desenhada dentro; nunca anúncio calmo nem a solução pronta. Prova `capa/abertura.codex.json` obrigatória: o render recusa sem ela. (D24, 17/11/2026)
- Conferir o texto que a IA escreveu na imagem antes de publicar ("entomo", "specifiication", "inemafds" já passaram). (SKILL landing :302-303)
- Fenômeno natural (tornado, ciclone): imagem realista + sobreposições finas, nunca SVG desenhado. (LESSONS 09/10)
- Robô na arte (capa, thumb, banner, cena de vídeo): estilo Tesla Optimus ou similar (humanoide industrial, liso, acabamento fosco/metálico) ou robô realista fotográfico. Nunca robô fofo/cartoon, com rosto de tela e olhinhos/emoji, estilo mascote ou brinquedo. (V12, Nei 17/10/2026) A cabeça sempre tem uma área de visão escura (visor preto, faixa ou linha preta na frente); cabeça toda branca, sem visão, é reprovada (V13, Nei 18/10/2026).
- **Sem pessoas por padrão nos cards do guia (D48, 26/12/2026):** a imagem mostra o assunto; pessoa só quando o contexto pede. A regra abaixo vale quando há pessoa.
- Pessoa na arte (retrato em capa, thumb, guia, curso, carrossel): **foto realista de gente comum, natural**. Rosto grande no quadro, da cabeça ao peito, cabeça levemente inclinada; olhar na câmera e sorriso natural; pele com textura visível (poros, sardas, linhas de expressão), nunca lisa de plástico; luz suave no rosto, tom de pele natural; fundo neutro desfocado (parede cinza, planta, estante, janela); roupa lisa, sem estampa nem logo (preto, branco, bege, jeans). Numa série, variar tom de pele, cabelo e idade. (V20, Nei 13/12/2026) **Elenco = as pessoas de `~/projetos/wifi/figuras-humanas/` (Nei, 16/12/2026: "quero as que mandei… parece fotos amadoras")**: a foto da pessoa vai como referência (`codex exec "<prompt>" -i <foto>`) e a arte mantém o MESMO rosto, cabelo e idade, em nível de ensaio profissional (85mm, fundo desfocado), no ambiente de trabalho do perfil (dona de loja no balcão, contador no escritório, dev com código na tela). Escolher da grade quem combina com o perfil; não inventar rosto novo. **Primeira escolha desde 25/12/2026 = o banco `~/projetos/wifi/figuras-humanas/elenco-agnes/` (D47, Nei: "usa este banco sempre q precisar e usar o agnes")**: 15 pessoas inventadas e aprovadas; a foto pronta entra direto quando o cenário serve; para outra cena, vai como referência (Agnes: `--ref`; Codex: `-i`), mesmo rosto. As 3 jovens do banco (25 a 27 anos) também valem. **Limites:** a expressão segue a cena (quem perde não sorri); capa chocante de reel (D24) e banner sem pessoa continuam como estão; elenco de 35 a 55 anos e contraluz da V18/V19 continuam valendo.

### Logo INEMA.club (L1, Nei 07/11/2026)
Dois arquivos em `marca/`: `logo-inema-club-quadrado.png` (emblema das 3 barras douradas + INEMA.CLUB + "APRENDA. PRATIQUE. EVOLUA.") para lugar quadrado/pequeno, e `logo-inema-club-horizontal.png` (letreiro INEMA.CLUB 3D + frase) para lugar largo. **Sempre estes dois; nunca os dois juntos na mesma peça.** Não redesenhar nem trocar cor; só reduzir. Regras completas: `marca/README.md`.

### Lacunas conhecidas
Sem raio/sombra e largura máxima definidos para o guia. Ver `DECISOES.md`.

---

## 2. Linha padrão — Guia / landing de projeto ("dark âmbar")

**É o padrão quando a peça não diz a linha.** Dono: SK/projetos-landing-guia (assets/template.html).

| Token | Escuro | Claro (`body.light`) | Uso |
|---|---|---|---|
| `--bg` | `#0c0c10` | `#f6f7f9` | fundo |
| `--bg2` | `#14141b` | `#eceef2` | faixa alternada |
| `--card` | `#16161e` | `#ffffff` | cartão |
| `--line` | `#272730` | `#e1e3ea` | borda |
| `--txt` | `#e9e9ee` | `#1a1a22` | texto |
| `--mut` | `#9a9aa6` | `#5b5b68` | texto secundário |
| `--amb` | `#FACC15` | `#a16207` | acento único: botão, destaque (V1, 10/10/2026; antes `#E2A23B`/`#b9791d`, que continua nos guias já publicados) |
| `--amb2` | `#f0c070` | `#a16207` | acento claro |
| `--sky` | `#38bdf8` | `#0369a1` | **só** o link INEMA.CLUB |
| `--pro` | `#cbd5e1` | `#b45309` | selo PRO |

- Botão primário: fundo `--amb`, texto `#1a1206`, raio 10px. (template.html:57)
- Fontes: **Sora** (títulos, nav, botões, chips), **Inter** (corpo), **JetBrains Mono** (código). (template.html:17,35,37)
- Chip: caixa alta, letter-spacing .14em. (template.html:40)
- Hero: banner 16:9 (1400px JPG) estilo live; segundo banner "grade" logo abaixo do `#resumo`, no topo, explicando o projeto (V17, 12/11/2026; antes no início de "O que é"). (SKILL :252-262; MEM/feedback_banner_estilo_live)
- Vídeo explicativo obrigatório: seção `#video` logo depois do `#resumo`, com o explicavideo do projeto (explicavideos v2 + avatar do Nei) em embed 16:9, nos 3 idiomas; até sair, marca `<!-- VIDEO: … -->` e a fase 2 do vídeo coloca o embed. O guia sai quando o projeto está pronto e o vídeo entra depois, quando publicado: um não tranca o outro (D21, Nei 13/11/2026). (SK/projetos-landing-guia) **Desde 15/12/2026 (D37) a área tem 5 grupos (explicativo, demo, exemplo, short, relacionado) gerados pelo `~/projetos/guia-videos` entre `<!-- VIDEOS:INICIO/FIM -->`; não escrever vídeo à mão.**
- `#resumo`: 3–5 frases, 50–100 palavras, logo abaixo da hero. (SKILL :16-22)
- Sempre PT + `guia/en/` + `guia/es/`.
- **Mapa "O que gasta IA" (`#custos`, D40, 22/12/2026):** em guia de projeto que usa IA ou API; cartões + tabela por etapa com a variável que escolhe o modelo, nunca o nome do modelo. No celular a tabela vira blocos empilhados. (SK/projetos-landing-guia)
- **Lista "O que vem no kit" (`#kit`, D41, 23/12/2026):** em todo guia de projeto com kit, entre `#precisa` e `#comecar`, e nos 3 READMEs; dois blocos (o que o programa faz, o que vem junto), nome + para que serve.
- **Propósito com nome (D42, 23/12/2026):** rótulo do `#resumo` = "Para que serve este kit" (ou "este guia"); a lista do `#kit` abre com "Este kit serve para…".
- **"Quanto custa" (D43, 24/12/2026):** nome da seção `#custos` (sem IA: `#quanto-custa`, sem tabela), que abre com o que é grátis e o que a pessoa paga; mesma resposta nos 3 READMEs.
- **Dois formatos de guia (D45, 25/12/2026):** v2.1 = todo guia novo, com o número de partes do assunto; v2.0 = só a pedido do Nei. O v2.1 tem uma parte aberta por vez, desenho para mexer, Como fazer, pergunta e Mais fundo; até 430 palavras à vista por parte. Nos dois, **Como fazer e Quanto custa são seção própria com título forte**. (SK/projetos-landing-guia, `references/padrao-guia-v2.1.md`)
- **Cor no guia vem das imagens (D46, 25/12/2026):** a página fica preta e amarela, sem cor por parte, fundo colorido de seção ou barra colorida. A cena segue a V18: estúdio escuro, herói grande e bem iluminado, contraluz viva que muda com o tema (azul, verde, ciano, vermelho) e dourado só no detalhe. Nem objeto cinza sem luz de cor, nem fundo liso colorido.
- **Ordem (V16, 12/11/2026):** entendimento em cima (resumo do assunto, vídeo, fontes, gráficos explicados, plano de ação), depois o divisor `#tecnico` e a zona técnica com fundo `--bg2` (o kit, como funciona, pré-requisitos, guia de uso, números, roadmap). Nav: seções de entendimento + "Kit (técnico)". Nada de comando na parte de cima. (SK/projetos-landing-guia SKILL "Entendimento em cima")

## 3. Linha Curso v2 ("inema-dark", Tailwind)
Dono: SK/formato-curso-v2 (SKILL.md, DESIGN-SYSTEM.md).
- Fundo `#0c0c10`, superfície `#16161e`, borda `#272730` (V2, 10/10/2026: mesmo preto do guia; antes `#111827`/`#1f2937`/`#374151`, que continua nos cursos já publicados). Texto `#e6e6e6`, secundário `#a8a8b3`. (DS:319-324) Nunca `#000`/`#fff` puros. (DS:377)
- Primária **amarela `#FACC15`** (logo, CTA, dica); no claro, texto `#a16207`. (SKILL:201) É a mesma cor do guia desde a V1 (10/10/2026).
- Sky `#38bdf8` = link INEMA.CLUB e cor secundária dos SVG. (SKILL:202,205)
- Cor por trilha: T1 emerald, T2 blue, T3 purple, T4 amber, T5 teal, T6 rose. (SKILL:188-195)
- Temas: sépia `#FBF0D9`/`#5F4B32`; alto contraste `#0A0E14`/`#F5F7FA`; claro sem gradiente. (DS:306,378-381)
- Fonte: títulos **Sora** (V4, 10/10/2026; antes Inter), corpo Inter. Botões à esquerda; numeração em círculo; SVG futurista 1 por módulo. (SKILL:140-155,255)

## 4. Linha Curso v5 ("dark editorial", 40+)
Dono: SK/formato-curso-v5 (assets/aula.css, V5-DESIGN.md).
- Escuro: bg `#0c0c10` (V2, 10/10/2026; antes `#0E0D14`), bg2 `#15131d`, painel `#1a1824`, tinta `#ECE6D9`, secundário `#948DA6`, fraco `#6C6580`, linha `#2A2637`.
- Acento amarelo `#FACC15` (V3, 10/10/2026; antes menta `#7CE0C6`, dim `#4FB79E`); atenção `--warm #F2B45C`; erro `#E0736F`. Papel e sépia seguem a regra "amarelo em fundo claro" do núcleo.
- Papel: `#F6F1E7` / tinta `#2A2620` / acento `#0F7A61` / warm `#9A6310`. Sépia: `#ECE0C9` / `#43331F` / `#0F6E58` / `#8A5A12`.
- Fontes: **Sora** em títulos e números (V4, 10/10/2026; antes Newsreader), Inter (texto), Space Mono (rótulos). Leitura 60ch.
- Ícones: até 10, só CSS, nunca decorativos (troféu, medalha, confete, mascote proibidos). (V5-DESIGN.md:22,68)

## 5. Linha Curso v6 ("papel", iniciante 30+)
Dono: SK/formato-curso-v6 (assets/aula.css, V6-DESIGN.md).
| Token | Papel (padrão) | Escuro | Sépia |
|---|---|---|---|
| bg | `#F7F3EA` | `#0c0c10` (V2; antes `#15141B`) | `#EFE3CB` |
| bg2 | `#EFE8DA` | — | — |
| painel | `#FFFFFF` | `#1F1D28` | — |
| tinta | `#221E18` | `#EFEAE0` | — |
| secundário | `#5E5546` | — | — |
| linha | `#E2D9C8` | — | — |
| accent (ação/marca) | `#FACC15` como preenchimento; link `#854d0e` (V3; antes `#0E6B55`) | `#FACC15` (antes `#7CE0C6`) | igual ao papel (antes `#0D5F4C`) |
| ok (estado "certo") | `#0E6B55` | `#7CE0C6` | `#0D5F4C` |
| warm (atenção) | `#8F520A` | `#F2B45C` | `#7E4A0C` |
| bad (exemplo ruim) | `#A83426` | `#F0918A` | `#9A3122` |
- Fontes: **Sora** no título (h1 clamp 36–60px, peso 800, -.01em; V4, 10/10/2026; antes Newsreader peso 500 -.02em), Inter 18px/1.7, JetBrains Mono só em código. Texto nunca < 14px.
- Coluna `.aula` 40rem; visual `.largo` até 54rem; gutter 16px; raio 14px; botão pílula ≥ 40px de altura.
- Cena ilustrada **sem texto dentro da imagem** (tradução é só HTML). Sem emoji.

## 5b. Linha Curso v7.2 ("editorial cinematográfico", INEMA Learning v7)
Dono: o gerador do próprio curso (`gerar.py` + `assets/v72.css`). Referência aprovada: `inematds/do-chat-ao-agente-v72` (https://inematds.github.io/do-chat-ao-agente-v72/). Aprovada pelo Nei em 18/10/2026 (V14).
| Token | Escuro (padrão) | Papel (`html[data-tema="papel"]`) |
|---|---|---|
| `--bg` | `#1c1c1f` | `#F6F1E7` |
| `--bg2` | `#222226` | `#EFE8DA` |
| `--card` / `--card2` | `#26262b` / `#2a2a30` | `#FFFDF8` / `#FBF7EE` |
| `--line` / `--line2` / `--line3` | `#33333a` / `#3f3f47` / `#55555f` | `#E3DACA` / `#D2C6B1` / `#B7A98F` |
| `--txt` / `--txt2` | `#f3efe7` / `#d9d4ca` | `#1d1a16` / `#38322a` |
| `--mut` / `--mut2` | `#a7a196` / `#7f7a72` | `#62594b` / `#7d7362` |
| `--amb` (preenchimento: botão, número, ponto) | `#E9B949` | `#E2B13C` |
| `--amb2` | `#F2CF79` | `#7a5a12` |
| `--amb-t` (amarelo como letra) | `#E9B949` | `#7a5a12` (no claro, letra escura, nunca o amarelo) |
| `--amb-ink` (letra sobre o amarelo) | `#1b1408` | `#1b1408` |
- Fontes: **Fraunces** peso 600 (serifa, `opsz` alto) em h1 da aula, h2 das seções, h3 das etapas, números da página inicial e título fixo do diagrama; **Sora** no topo, botões e rótulos; **Inter** no corpo; JetBrains Mono no código.
- h1 da aula `clamp(40px,5.4vw,70px)/1.02`, -.025em; h2 de seção `clamp(30px,3.6vw,48px)/1.08`, -.02em.
- Abertura com foto (Codex image_gen, sem texto) que funde no fundo; seções `01 · Título`; "Nesta aula" numerada sem caixas; diagrama sem cartões; rolagem guiada com o título da seção preso junto do diagrama (só desktop).
- Página inicial: foto de abertura, números em serifa, aulas como lista editorial com foto e ✓ das feitas.
- Topo padrão v2 (curso | INEMA.CLUB - PRO; aulas + Aa; sol/lua ao lado do Aa). Barra lateral vira gaveta ☰. Largura até 1160px.
- og:image continua a capa com texto (`assets/img/capa.jpg`).
- **Capa do curso v7.2 (V15, 19/10/2026):** padrão = capa do Terminal (`do-chat-ao-agente-terminal-v72/assets/img/capa.jpg`): foto calma e escura, luz neutra, poucos objetos à direita, espaço vazio à esquerda; linha pequena em caixa alta cinza (`CURSO · DEGRAU N DE 4`), título em **serifa branca** em duas linhas, uma linha de apoio em sem serifa, `INEMA.CLUB` com o ponto amarelo. **Sem letra grande amarela/dourada, sem brilho, sem neon, sem ícones de redes.** Texto legível na tela do notebook só se for correto; na dúvida, tela desfocada. Codex image_gen com a capa do Terminal anexada como referência de estilo.

## 6. Linha Banner (portal, eventos, guias)
Dono: `gerar-banner.sh` + MEM/feedback_banner_estilo_live, feedback_banner_portal_limpo.
- **live** (padrão): letras brancas + uma palavra em dourado; ícones em traço dourado; a **cena** segue a regra de imagem de publicidade (V18, abaixo e em §1 "Arte gerada"), não mais o palco âmbar.
- **grade**: 6 cartões com objetos 3D dourados; faixa inferior escura com borda dourada. Grade liso só no Atendimento.
- Dosagem (V8, 10/10/2026; cena revista pela V18 em 30/11/2026): **letras contidas** (branco + UMA palavra grande em dourado) e **cena de publicidade de impacto** (V18). Nunca tudo dourado, nunca cinza/monocromático, nunca banho âmbar/laranja na cena inteira.
- Tipo: sans geométrica (Montserrat/Gotham), extra-bold × fina. **Nunca fonte de jogo** (condensada, inflada, cartunesca). (gerar-banner.sh:55,74) A thumb é a única exceção à condensada (V5).
- Sem neon azul no título; INEMA.PRO não é referência. Azul (fundo e molduras) só no estilo **opus**, opcional, que só sai quando pedido (tema de IA/chip/modelo). live e grade nunca levam azul. (V6, 10/10/2026) **V19:** a restrição vale para o **título e as molduras**; a **cena** pode ter azul/ciano pela cor do tema (V18).
- **Selo do nome em azul (V11, 13/10/2026):** quando o banner cita o projeto ou produto, o nome vai em azul `#3B9EFF` (Sora ExtraBold, brilho leve) acima do título, à esquerda (`gerar-banner.sh --selo "Nome"` ou `selo-banner.py`). Se o nome já está no título da imagem, não leva selo. É a única exceção ao "sem azul" do live/grade. Primeiro uso: área inemaSEO (eventos b5d7201, portal 4badec3).
- Banner novo da home = estilo MODS (cena cinematográfica, título dourado enorme à esquerda).

## 7. Linha Thumb (YouTube longo; short NÃO leva thumb)
Dono: `~/projetos/output/thumbviral/` + MEM/feedback_thumb_viral_codex.
- Gancho de 2–4 palavras PT, caixa alta, palavra-chave em amarelo, sujeito grande com emoção, alto contraste, etiqueta "INEMA.CLUB".
- Estilo sorteado entre os 10 de `estilos.py`; não repetir o padrão "texto branco+amarelo empilhado à esquerda".
- Fonte condensada **pode** na thumb (estilo "manchete" e outros que pedirem): ela é exceção, porque disputa atenção no feed em tamanho de selo. (V5, 10/10/2026)

## 8. Linha Vídeo
Regras completas em `video/style.md` (padrão INEMA preenchido) e `video/camera.md`.
- **Legenda padrão do 9:16 com o Nei (D55, 29/12/2026, em ajuste): `video/legenda.md`** — maiúsculas, 86 no ASS, palavra falada em verde, sobre o peito dele. Vence a linha abaixo nos vídeos novos.
- Legenda de reel: Montserrat Black, contorno preto 8px, palavra-chave amarelo `#FACC15` (V7, 10/10/2026; antes âmbar `#F5A623`), ≥ 64px (86px no empilhado). (MS spec-reel.md:60-64) **Perfil viral do explicavideos (D50, 28/12/2026): branca com contorno preto 8px e palavra falada em azul `#38BDF8` ou verde `#4ADE80`, uma cor por frase, sem amarelo.**
- Paletas dos motores próprios (hoje no código, sem arquivo):
  - eventosextremospub `motor/mapa.html`: fundo `#05080c`, vermelho `#ff2a1f`, âmbar `#ffd23f`, azul `#5ec8ff`, Inter.
  - finviral `motor/palco.html`: `--ink #0b0f14`, `--red #ff2a1f`, `--amb #ffd23f`, `--grn #2bff88`, `--blu #5ec8ff`; Archivo Black + Inter.
  - docflow `motores/reais.py`: fundo de gráfico `#0d1117`, destaque `#f0e805`/`#E2A23B`, Montserrat ExtraBold.
  - cardshorts `estilos/comum.css`: vermelho `#ff3b2f`, amarelo `#ffd23f`; zona da legenda y 1450–1720.
  - **V7 (10/10/2026):** todo vídeo novo usa um amarelo só, `#FACC15`, com contorno preto na legenda. Os tons acima (`#F5A623`, `#ffd23f`, `#E2A23B`, `#f0e805`) são o estado do código até a etapa 2; vermelho/verde/azul de dado (alta, queda, mapa) continuam.
  - reelcomenta `reelcomenta.py`: constantes AMB/VERM/BRANCO; Anton + Montserrat.
  - ⚠ quatro "âmbares" diferentes nos vídeos — `DECISOES.md` V7.
