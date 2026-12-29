# Chamada: clareza + atenção (vídeo, reel, guia, portal, Telegram)

> **Antes de tudo, leia `voz-nei.md` (D53, Nei, 29/12/2026): é o modelo de como o Nei fala.** Escreva a fala por ele primeiro e só
> depois preencha o bloco CHAMADA. Em conflito de jeito de falar, `voz-nei.md` vence. Em notícia e opinião, `metodo` é `null` e o kit
> não entra na fala.

Decisão do Nei, 12/11/2026 (D20): "não adianta ele estar claro e correto se não chama atenção, não mexe na dor ou desejo".
Caso que gerou a regra: vídeo "escrita-e-engenharia" (lives3, 12/11). Mostrou o inventário do kit ("8 frases", "um dono para
cada coisa", "número sensível com nome") e a pessoa só entendia a importância no fim. O nome do método ("prompt com prova")
não foi dito nenhuma vez, e o vídeo abriu com "Imagina…" e "Neste vídeo…", que `texto.md` já proibia.

A chamada é tudo que a pessoa vê primeiro: 1ª frase da fala, manchete do quadro 0, texto da capa/thumb, título do YouTube,
título do tópico no Telegram, card do portal, legenda do IG/TikTok, H1 + lead do guia. **Todas saem da mesma mensagem-núcleo.**

## 1. O bloco CHAMADA (vem antes do roteiro, em todo brief/ficha)

| Campo | O que é | Exemplo (escrita-e-engenharia) |
|---|---|---|
| `publico_ja_sabe` | `sim` ou `nao`: quem assiste já vive o assunto? (§2f, D20 revista 27/11) | sim |
| `dor_ou_desejo` | `dor` ou `desejo`: o que mexe com a pessoa. Com `publico_ja_sabe: sim` o padrão é `desejo` | desejo |
| `por_que_dor` | só quando `publico_ja_sabe: sim` e mesmo assim a abertura descreve a dor: por que aqui ela move | — |
| `quem` | a pessoa, em "você" | você, que pede coisa para a IA ou monta agente |
| `nucleo` | uma frase: o que a pessoa ganha ou deixa de perder, em língua de gente | "O seu agente nunca mais vai dizer pronto se não tiver provado. É isso que este método e este kit fazem. Vou explicar como." |
| `por_que_importa` | o que custa hoje, concreto, sem número inventado | "Ele diz 'agendado', o cliente chega e não tem horário." |
| `metodo` | nome do método/kit **quando o vídeo entrega um**; `null` em notícia, tese, opinião | "prompt com prova" |
| `formato` | o gatilho da abertura (tabela da seção 2) | acusacao |

Sem esse bloco, o motor não escreve o roteiro. Se o pedido não traz a dor nem o desejo, quem monta o brief propõe um e segue
(o Nei corrige depois); nunca troca a dor pelo inventário do que foi feito.

## 2. Formatos de gatilho (escolha um por peça; peças diferentes podem usar formatos diferentes)

| Formato | Como abre | Exemplo |
|---|---|---|
| `acusacao` | revela o que está acontecendo com a pessoa | "Seu agente mente pra você. Diz que fez e não fez." |
| `promessa` | o ganho, com a garantia verdadeira | "O seu agente nunca mais vai dizer pronto se não tiver provado. É isso que este método faz." |
| `perda` | o que se perde (real ou hipotético) | "Ele disse 'agendado'. O cliente chegou e não tinha horário." |
| `contrario` | manda parar o que todo mundo faz, ou "você ainda faz do jeito antigo" | "Pare de pedir 'capriche e me avise'." · "Você ainda usa o Claude do jeito antigo." |
| `fim_da_perda` | **(§2f)** a perda pelo outro lado: o que a pessoa para de perder, de pagar, de esperar | "Pare de perder tokens." · "Você nunca mais vai sentir falta dos seus tokens." |
| `autoridade` | **(§2f)** alguém de peso que resolveu + o feito, depois a promessa em "você" | "Os engenheiros da Anthropic mostraram como reduzir a perda de tokens." |
| `numero` / `estatistica` | número com fonte, que dá medo ou espanto | "O mesmo pedido: nota zero de oito. Com uma mudança, oito de oito." |
| `pergunta` | pergunta sobre a vida da pessoa | "Quantas vezes a IA te disse 'feito' sem ter feito?" |
| `nome` | o nome do método como novidade | "Prompt com prova: o método que obriga a IA a mostrar o recibo." |
| `terceiro` / `noticia` / `provocacao` | (r7ex/rtex) história de alguém, fato da semana, afirmação que cutuca | — |
| `escada` | pergunta-tese → autoridade → ação com número → promessa em "você" (ver "Abertura em escada", D23) | "O fim da universidade chegou? Agora o MIT também questiona o modelo de educação. E a China já cancelou ou suspendeu mais de doze mil programas de graduação…" |
| `produto` | **vídeo de ferramenta/produto (D30)**: nome do produto + o que é + o maior ganho na 1ª frase, depois a lista do que dá para fazer | "OpenBot: uma ferramenta gratuita que automatiza e organiza o seu dia." |

Promessa só com o que é verdade medida.

**Fala de gente, não manchete (Nei, 12/11/2026):** "'nunca mais diz pronto sem prova' não consegue ser claro para as
pessoas se você não disser 'o agente nunca mais vai dizer pronto se não tiver provado', é isso que este método e kit
fazem, vou explicar como". O `nucleo` e a 1ª fala são frase completa, como se fala com alguém:
1. **sujeito + ação + condição concreta** ("o seu agente / nunca mais vai dizer pronto / se não tiver provado"), sem
   frase comprimida de cartaz ("nunca mais diz pronto sem prova") nem substantivo abstrato no lugar do verbo ("sem prova");
2. **ponte** para o que a pessoa leva ("é isso que este método e este kit fazem");
3. **convite** que segura ("vou explicar como").
A manchete do quadro 0 e o título saem dessa frase e não a substituem na fala.

**Manchete clara e completa (Nei, 12/11/2026):** "manchete tem que ser objetiva mas clara… uma informação clara e
entendida, e aí vamos atrás de detalhes". Quem lê SÓ a manchete, sem som, entende o que acontece (quem + o quê).
- ❌ "IA COM PROVA" (enigmática) · ❌ "NUNCA MAIS DIZ PRONTO SEM PROVA" (sem sujeito)
- ✅ "SUA IA DIZ 'PRONTO' SEM TER FEITO" (o problema) · ✅ "SEU AGENTE SÓ VAI DIZER PRONTO DEPOIS DE PROVAR" (a promessa)
- Até 9 palavras (r7ex/rtex avisam acima de 6 para conferir a capa). Clareza vale mais que ser curta ou "agressiva".

**Abertura em escada, nunca sumário (D23, Nei, 17/11/2026).** Caso: explicavideo "O fim da universidade chegou?"
(lives11, 16/11). A abertura empilhou 6 assuntos em ~20 s ("seu filho", "a IA entrega relatórios", "o diploma precisa
provar", "o MIT quer mudar", "a China cancelou milhares", "no fim você vai ver…"), cada um ~1 s, e diluiu os números
(12.200 virou "milhares"). Nei: "a introdução de fala ficou ruim, o resto ficou bom… a chamada não é impactante"; e
propôs: "eu deixaria assim: o fim da universidade chegou? agora o MIT também questiona o modelo de educação, a China…
e assim eu veria muito mais possibilidade viral. E pode até no final do resumo: veja o que deve mudar. E aí fala do
assunto do vídeo." (erros de digitação corrigidos)
1. **Uma linha de raciocínio só.** Cada frase aumenta o peso da anterior e não troca de assunto. A ordem que funciona:
   **pergunta ou tese** → **autoridade** ("agora o MIT também…") → **ação com número** ("e a China já…") → **promessa em
   "você"** ("se você estuda, ensina ou paga uma faculdade, fica até o final: eu mostro o que vai valer no lugar da nota").
   Primeiro quem fala, depois quem já fez.
2. **Prévia ≠ sumário.** A "prévia" de `correcoes.md` (08/10) é essa escada. Listar os blocos do vídeo não é prévia.
   Frase-tese abstrata ("o diploma precisa provar o que a pessoa consegue fazer") fica no corpo, não na escada.
3. **Número exato, nunca diluído.** Se o fato tem número com fonte, ele vai inteiro ("mais de doze mil programas"),
   nunca "milhares". Para ter cautela, diga o fato exato e certo, sem enfraquecê-lo; a ressalva vai no corpo.
4. **Título em pergunta exige resposta no fecho.** Quem pergunta "o fim de X chegou?" responde com todas as letras antes
   do CTA ("A universidade não acabou. O que está acabando é a nota que só mede entrega."). Sem resposta, o título vira
   caça-clique e o público cobra nos comentários.
   **Responder não basta: o corpo entrega o novo (Nei, 17/11/2026).** Se a isca fala de mudança, tecnologia ou futuro, a
   resposta mostra o que passa a ser possível com a novidade, nunca o óbvio nem a volta ao método antigo ("o que falou
   no vídeo é o óbvio, mas não tem a ver com a tecnologia e sim voltando atrás, como era feito antes, prova oral").
   Teste: cada passo da resposta seria possível sem a novidade? Se sim, reescreva. O crítico cobra isso na pergunta
   `entrega` (explicavideos 2.30.11).
5. **A isca faz parte do jogo (Nei, 17/11/2026).** "Tem que entender que isca faz parte do jogo, como no caso é o fim da
   universidade, porque faz a pessoa parar para ver, e aí continuamos provocando a escada… se não, nada vai vingar nas
   redes." Provocação forte no título, na capa e na 1ª frase ("O fim da universidade chegou?") é desejada, não defeito.
   O crítico não pune a isca; ele cobra três coisas: (a) a escada logo depois sustenta a provocação com fato verdadeiro,
   (b) nenhum fato do CORPO é falso ou exagerado (a isca da manchete pode ser pergunta forte, tese provocativa ou o boato que circula, D34; o corpo cita o boato como boato e vira com o "mas…" com o que é real), (c) o fecho
   paga a isca (item 4).
6. **Pergunta na manchete só com informação logo atrás.** Quadro 0 com a pergunta pode; em até ~3 s entra a manchete
   informativa (quem + o quê, ex.: "MIT E CHINA JÁ MEXERAM NA FACULDADE"), para quem vê sem som.

## 2b. Nunca calmo: gancho de imagem e de narração (D25, Nei, 17/11/2026)

Nei: "nenhum vídeo tem que sair calmo; r7ex ou rtex não são vídeos calmos, são vídeos provocativos, são virais e têm que
ter gancho, fonte de imagem e de narração". Caso: r7ex "Enxame de agentes pode quebrar sua empresa" (lives4, 17/11). A
tese era opinião do Nei ("a ideia é genial, a conta não"), mas a fala virou notícia neutra ("Você pensou em montar um
enxame? A Anthropic mediu…"), a capa era metáfora (prédio devorado por robôs) em meia tela e o público era "quem vê vídeo
de enxame" (nicho). O crítico deu 8 ao gancho. O que o Nei queria: ESQUEÇA OS ENXAMES em letra gigante, imagem em tela
cheia que um gestor entende, ele no canto, e "faz um ano que eu falo disso: a ideia é boa, mas o custo é proibitivo".

1. **Gancho de imagem:** o quadro 0 se entende em 1 s por quem não sabe de IA (gestor, dono de empresa, a mãe): uma cena
   concreta do mundo da pessoa (taxímetro girando em R$, fatura, sala de reunião, celular travado), não metáfora que pede
   para pensar. Manchete curta que manda, acusa ou contradiz ("ESQUEÇA OS ENXAMES"), não aviso morno.
2. **Gancho de narração:** a 1ª frase **afirma com pressão** (ordem, acusação, contradição, número que dói). Pergunta
   morna de abertura ("Você pensou em…?", "Já imaginou…?", "Você já ouviu falar…?") e tom de notícia neutra são
   reprovados. Pergunta só se cutuca ("O fim da universidade chegou?", D23).
3. **A posição do Nei vai na boca dele:** quando a tese é opinião do Nei, o brief/ficha tem `posicao` com as palavras dele
   em 1ª pessoa, e a fala abre com ela (`contrario`, `provocacao` ou `acusacao`). "Eu" de opinião pode ("faz um ano que
   eu falo disso", "eu não sei por que ainda vendem isso"); "eu fiz/criei" continua proibido. Estatística vira prova logo
   depois, não abertura.
4. **Público com nível:** `pessoa` diz quem é e quanto sabe de IA ("gestor que nunca rodou um agente"); a imagem e a fala
   passam no teste do leigo.
5. **Verificação:** o `checar` reprova posição sem gancho de opinião e abertura morna; o crítico dá nota de **pressão**
   (calmo = gancho ≤ 6, que não passa o portão de 8); o revisor final dá nota ao quadro 0 pelo leigo em 1 s.

## 2c. Fluência primeiro: a fala soa como o Nei, a explicação se vê (D26, Nei, 17/11/2026)

Caso: o enxame v2 começou bem, mas "parece não tem fluência, não parece natural eu falando", "a explicação não" e "o
final mal entra sobre pergunta e CTA misturando". Regras para todo reel com avatar (r7ex, rtex):
1. **Velocidade natural.** Nunca esticar nem acelerar o avatar; nunca deixar o rosto congelado na tela (pausa ou cauda).
2. **Fala de gente.** Frases ligadas, como o Nei fala; nada de lista telegráfica ("lê tudo, fala, refaz"). O tamanho
   é flexível (r7ex: objetivo 620, teto 900 caracteres): fluência vale mais que caber.
3. **Explicação que se vê.** A parte que explica traz uma comparação do dia a dia que um gestor sem IA entende e uma tela
   que a mostra: imagem concreta ou diagrama com poucas peças grandes. Abstração sem exemplo não explica.
4. **Imagem também.** O teste do leigo (§2b) vale para toda imagem, não só a capa; print não se repete nem contradiz o gancho.
5. **Cada coisa na sua hora.** Quadro entra na palavra que mostra; no fecho, um elemento por vez: inema.club na fala →
   pergunta depois da última palavra → comentário.

## 2d. Banco de chamadas (D28, Nei, 18/11/2026)

Antes de escrever a chamada, leia `regras/banco-chamadas.md`: objetivo do produto em uma frase, 3 candidatas de moldes
diferentes e, em kit, agente ou ferramenta, uma de **desejo de ter** ("O agente Zelador que te ajuda a melhorar teu sistema
todo dia. Quero ele."). O crítico julga a candidata escolhida; ele não substitui esse passo.

## 2e. Vídeo de ferramenta = produto primeiro, curto e direto (D30, Nei, 24/11/2026)

Caso: 3 vídeos do OpenBot (lives3/lives4, 24/11). Abriram com cena ("você começa o dia caçando tarefas", "você esquece
de anotar o almoço", "você dorme…") e só mostravam o produto depois. Nei: "as pessoas querem um produto, e aí a solução;
você conta história no vídeo, eu não acho que isso engaja, retém"; "quando fala openbot, mesmo não sabendo, chama
atenção"; "produtos sempre curto direto sem estórias"; "é informação e não venda de um produto".

Quando o vídeo é sobre uma ferramenta, app, modelo, kit ou produto (`formato: produto`):
1. **1ª frase = NOME do produto + o que é + o maior ganho** ("OpenBot: uma ferramenta gratuita que automatiza e organiza
   o seu dia."). O nome vem nos 2 primeiros segundos e na manchete do quadro 0.
2. **Depois, a lista do que dá para fazer**, um benefício por frase, cada um com a prova na tela (a UI, o resultado).
   Curto e direto: sem cena de abertura, sem personagem, sem "imagina", sem loop aberto ("já vamos voltar…").
3. **Sem ressalva de venda na fala.** É informação, não oferta: não encher de licença, custo de servidor ou "ainda não
   testado". Continua proibido afirmar o que é falso.
4. O "você" (D20) entra no benefício ("organiza o SEU dia"), não numa cena.
5. Fecho igual ao §4 (pergunta + inema.club grátis).
6. A regra "gancho = cena de perda, nunca conceito" (refazvideo, 13/11) vale para vídeo de ASSUNTO, não de produto.

**Capa ≥ 3 s (Nei, 24/11/2026: "a capa tem que esperar no mínimo 3 segundos como manchete").** Em todo vídeo, a capa do
quadro 0 fica parada pelo menos 3 s com a manchete. No explicavideos v2 o motor segura a capa até 3 s mesmo que a 2ª deixa
venha antes (2.x, `CAPA_MIN_S`).

## 2f. Quem já sabe do assunto: a perda pelo outro lado, não a dor descrita (D20 revista, Nei, 27/11/2026)

Nei: "a chamada tem que ser o desejo das pessoas… como as pessoas já sabem do assunto, não é a dor que move, e sim o
desejo, a provocação, a perda. Por exemplo: 'para de perder tokens', ou 'engenheiros da Anthropic falando como reduzir a
perda de tokens'. Isso não é falar da dor, mas é a dor pelo outro lado. 'Passo a passo para não perder seus tokens', ou
'nunca mais vai sentir falta dos teus tokens'." (erros de digitação corrigidos)

**O que os dados mostram (youtube-bombando, 27/11/2026).** São 2.109 vídeos de IA acompanhados desde agosto, com as views
divididas pela mediana do próprio canal. Nos ~60 que mais furaram a bolha, **nenhum título abre descrevendo o sofrimento**.
Os maiores:
- fim da perda / ganho sem custo: "Claude Code Just Became 100% FREE (7.4 Billion Tokens)" 190×, "Goodbye Subscription!" 131×,
  "Forget Claude Pro!" 77×, "STOP PAYING FOR GROKBOT! Meet OpenBot" 44×;
- contrário: "(Acabe com a cara de IA)" 332×, "Você ainda usa o Claude do jeito antigo" 62×, "Nunca te ensinaram Claude Code
  assim" 40×;
- autoridade + feito: a fala que abre com "Um dos engenheiros de IA mais respeitados do mundo criou o seu próprio YouTube em
  duas horas com um prompt de três linhas…" (Karpathy, 62×) e "Rethinking Claude Code Best Practices — Lydia Hallie,
  Anthropic" (38×);
- promessa com prazo: "Give Me 13 Minutes and I'll Make You Disgustingly Good With Claude" 57×.

Onde a dor aparece (OpenBot 44×: "o Grokbot é ótimo, mas é caro… o plano de 30 dólares acaba rápido"), ela dura duas
frases e já vira a saída ("por isso vou te dar uma opção gratuita"). Amostra: títulos + fala dos primeiros 20 s de 9
vídeos; sem thumb e sem retenção medida.

**Regra.** Antes da chamada, responda `publico_ja_sabe`:
1. **`sim`** (quem assiste já vive o problema: usa Claude/Codex, gasta token, roda agente, automatiza). A abertura e o título
   pegam a dor **pelo outro lado**, nesta ordem de preferência:
   1. `fim_da_perda`: o que a pessoa para de perder, pagar ou esperar ("Pare de perder tokens", "Você nunca mais vai
      sentir falta dos seus tokens", "Passo a passo para não perder mais seus tokens");
   2. `contrario`: "você ainda faz do jeito antigo", "acabe com…", "pare de…";
   3. `autoridade`: alguém de peso resolveu ("Os engenheiros da Anthropic mostraram como reduzir a perda de tokens"), e
      na frase seguinte a promessa em "você";
   4. `promessa` com prazo ou condição, e `produto` (§2e) para ferramenta.
   **Dor descrita** (`acusacao`/`perda` em cena: "você gasta tokens demais e isso frustra") **só com `por_que_dor`
   preenchido**. Mesmo assim ela dura no máximo 2 frases e a 3ª já é a saída.
2. **`nao`** (a pessoa ainda não sabe que tem o problema: gestor leigo, profissional liberal, quem não programa). Aí a cena
   de perda dos §2–3 continua valendo: primeiro ela descobre que é com ela, depois vem o desejo.

Padrão por canal, quando o pedido não diz: `sim` em lives1, lives4, lives7 e nos grupos CCODE/AGENTES/LLMS; `nao` em
lives2, lives8, lives12 e lives24; lives3 e lives11 decidem pelo assunto (ferramenta que o público já usa = `sim`).
O crítico (explicavideos `checar_chamada.py` e `critico_chamada.py` 2.37.15 (pergunta 9 `virada`; refazvideo 1.9.1 usa os dois), r7ex 1.12.9 e rtex 1.13.2 barram `publico_ja_sabe: sim` + dor descrita sem `por_que_dor`.

## 2g. Guia de kit que instala produto: o título diz o produto e o que vem pronto (D35, Nei, 02/12/2026)

"Em vez desta mensagem [Fábrica numa caixa: Você desliga o PC. A fábrica segue no ar. Tudo pelo Codex.]… instale o
INEMACCBOT com outros sistemas completo, ou inemaccbot pronto com sistemas em um Docker, aí explica o que é o Docker."

- Vale para guia, card do portal e tópico de kit que **instala** algo (bot, motor, servidor, Docker, app).
- **H1** = ação + nome do produto + o que vem dentro ("Instale o inemaccbot com 6 sistemas de vídeo. Tudo pronto num Docker.").
- **"Em uma frase"** = o que você cria/instala, onde e com o quê ("Você cria um Docker numa VPS com o inemaccbot e os 6 sistemas
  já instalados… e tudo roda pelo Codex, mesmo com o seu computador desligado"). Não abre por "Você quer que…".
- Tecnologia que o leigo não conhece (Docker, VPS) ganha **"O que é X"** logo depois: 2–3 frases + comparação do dia a dia.
- Metáfora ("fábrica numa caixa") e benefício ("desliga o PC") descem para as seções; nunca no lugar do nome.
- O vídeo segue a D30 (produto primeiro), que já pede o mesmo.

## 2h. Refaz de reel: o apelo emocional do original não se perde (D49, Nei, 28/12/2026)

Caso: vigia-beprecht, "A IA te passou números errados?" (lives2, 27/12). O original abria com o rosto na câmera e "surto
coletivo no Vale do Silício". O nosso tirou a vivência do autor (certo) e pôs pesquisa no lugar: 270 líderes, cinco percentuais,
um caso. Nei: "o vídeo original tem um apelo que você não coloca no vídeo… todo apelo emocional personalizado" e "até o título,
veja que não tem gatilho mental de atenção". Vale a §2b inteira, que até aqui só era cobrada no r7ex e no rtex, mais isto:

0. **O fato central do original é o do nosso (D51, Nei, 29/12/2026).** Mesmo fato na manchete e na 1ª frase, mesma ordem, palavras
   novas. Não trocar por pesquisa, caso ou dica que o original não tem. É contado: "Eu soube que…", "O que corre no Vale do
   Silício é que…". O que tem fonte se afirma; o que é relato fica, dito como relato, sem o nome do autor e sem acusar alguém
   pelo nome. Reel que só existe por causa da vida do autor não se refaz.
1. **Onde sai a vivência do autor entra o "eu soube"**, e a posição do Nei, com as palavras dele, quando houver. Sem posição
   dele, pergunte ou provoque em "você"; nunca invente opinião nem vivência ("eu vi", "eu fui").
2. **Conta uma história, não uma pesquisa.** Uma cena que a pessoa já viveu, com fala e consequência ("o diretor pergunta: de
   onde veio esse número? E você não sabe"). Um número forte sustenta; cinco esfriam.
3. **Manchete que diz quem fez e acusa ou choca**, em 3 a 7 palavras ("A IA INVENTOU O NÚMERO. VOCÊ ASSINOU."). Pergunta que se responde com "não" e segue rolando é reprovada.
4. **Entrada com pancada:** a manchete ou um carimbo bate sobre uma cena concreta (ideia do Nei: um documento e o carimbo
   vermelho REPROVADO caindo em cima). O quadro 0 já nasce completo; o golpe vem perto de 1 s, sem som de
   efeito (D7). No explicavideos: `selo` + `"selo_grande": true` + `selo_at: 0.9` no item da capa.
5. **O Nei aparece desde o quadro 0**, em meia tela (D8), e volta grande na virada e no fecho. No explicavideos:
   `"capa_com_avatar": true`.

## 2i. Vídeo de rede: choque e informação direta, sem ressalva na fala (D52, Nei, 29/12/2026)

Caso: short "Bill Gates: 2 anos e 20 anos" (lives1, 29/12). Depois do gancho, a fala gastou uns 6 segundos com "Foi no Decoder, do The
Verge, conversando com Nilay Patel", "São estimativas, não datas" e "A minha leitura, não a dele". Nei: "não se dá muita bola, só
os cricri, e nas redes o que importa é o choque e a informação direta".

1. **Depois do gancho vem o choque, não a ressalva.** Nome do programa, do entrevistador, "são estimativas" e "é a minha leitura"
   ficam no crédito pequeno da tela e na descrição, nunca na fala do reel ou short.
2. **Número redondo, do jeito que se conta para alguém.** "2 a 3 anos de sofrimento, depois 20 anos de mudança até tudo virar
   normal." Não descontar, não explicar se um prazo está dentro do outro.
3. **Diga o que cada número significa para a pessoa.** "Dois prazos" sozinho não choca; "dois a três anos de turbulência" choca.
4. Continua valendo: não inventar número nem fala de ninguém. Simplificar pode, criar não.

## 3. Regras que valem em todo motor

1. **Primeiros 15 s (~45 palavras):** a dor ou o desejo, falado em "você". Quem assiste sabe qual é o problema e que é com ele.
   Para quem já sabe do assunto, a dor vem pelo outro lado (fim da perda, contrário, autoridade), nunca descrita em cena (§2f).
2. **Método nomeado (quando houver `metodo`):** o nome é dito até ~20 s e volta pelo menos mais 1 vez (de preferência no fecho).
3. **Inventário não é chamada:** "8 frases", "9 soluções", "N técnicas" não vão no título, na manchete nem no H1. Número de FATO
   (nota 0/8 → 8/8, 47 testes) pode; contagem do que tem no kit, não.
4. **Língua de gente:** rótulo de engenharia ("um dono para cada coisa", `PRONTO:`, preflight) não entra na fala sem a frase
   comum ao lado ("só uma porta grava na agenda"). Lista falada: no máximo 3 itens; o resto "está no kit".
5. **Aberturas proibidas** (já em `texto.md`): "Imagine…", "Pense num…", "Neste vídeo…", "Hoje vamos falar…", "Você sabia…", "Eu fiz…".
0. **O que barra e o que é sugestão (D36, Nei, 12/12/2026).** No portão da chamada do explicavideo/refazvideo só barra
   ENGANO: a chamada afirma o que a fala desmente, promete o que a fala não entrega, ou foge do pedido. As regras desta página
   continuam valendo para quem ESCREVE; no crítico elas dão nota e sugestão, sem travar o vídeo.
6. **Teste dos 15 s (crítico/revisor):** "lendo só a chamada ou ouvindo os primeiros 15 s, um desconhecido sabe qual é o problema,
   que é com ele, por que importa, e o nome da solução (se houver)?" Não → nota baixa e `melhorar` com a chamada reescrita.
   Desde a D23, o crítico também reprova a abertura que troca de assunto a cada frase (sumário em vez de escada) e o
   título em pergunta sem resposta no fecho.
7. **O crítico não se ajusta dentro da sessão (D23).** Quem escreveu a peça não troca a persona, não reescreve o pedido,
   não acrescenta "preserve a abertura/pergunta" e não troca o motor do crítico (ex.: Codex no lugar do `critico_chamada.py`).
   Caso: em "O fim da universidade chegou?" (16/11), a sessão trocou a persona padrão e acrescentou "A pergunta de capa foi
   pedida pelo responsável editorial e deve ser preservada"; o crítico deu 9/10 e uma abertura fraca passou. Se o
   público for outro, a persona muda **no arquivo do motor, com commit** e com o motivo, nunca num script da sessão.
   Desde a D29, o público dos canais de público único fica em `PUBLICO_CANAL` no `critico_chamada.py`, tirado do mapa
   aprovado em `promoavatar/docs/publicos.md`.
   Pedido do Nei para manter uma frase vale para a frase, não para a nota: o crítico avalia a abertura inteira mesmo assim.

## 4. CTA (fecho): engajamento natural, sem pedir palavra nem link

Nei, 12/11/2026: "no CTA não deve pedir para a pessoa colocar palavra ou link; deve sempre criar engajamento natural e
[dizer] que o kit está disponível free no inema.club, direto na internet."

- **Proibido:** "comenta PALAVRA", "comenta X que eu te mando", "me pede o link", "link na bio", "te mando no direct",
  "está no fixado" como recompensa.
- **Obrigatório:** uma pergunta de verdade ligada à dor/desejo, que a pessoa responde com a própria opinião ou experiência
  ("E você, já foi enganado por uma IA que disse 'feito'?"), e o lugar: "o kit está grátis no inema.club, direto na internet"
  (ou "tá tudo no inema ponto club" quando não há kit). "Grátis" só se for verdade.
- **"Grátis" sempre diz O QUE é grátis, e nunca encosta num produto de terceiro (Nei, 07/12/2026, v3 msg 2581):** "não pode
  falar grátis no inema.club assim pq parece q o chip é gratuito". Em notícia sobre produto (chip, robô, carro, app pago),
  "Grátis no inema ponto club" logo depois do produto soa como se o produto fosse grátis. Escrever o sujeito: "a explicação
  completa está no inema ponto club" / "o kit é grátis no inema ponto club"; sem kit, de preferência sem a palavra "grátis".
  Quando há entregável nosso (relatório, kit, página), dizer o nome dele: "o relatório está de graça no inema.club" (Nei, 07/12).
- **A pergunta é direta, de opinião ou de escolha pessoal, fácil de responder em uma linha (Nei, 07/12/2026):** "a pergunta
  tem ser direta: você compraria um robô para…, e que preço você pagaria pelo robô, e você acha que eles vão dominar o
  mercado, até que ano acha que ele vai chegar na sua empresa ou sua casa… é assim as perguntas engajando as pessoas".
  Modelos: "Você compraria X para Y?" · "Quanto você pagaria por X?" · "Você acha que X vai dominar o mercado?" ·
  "Em que ano você acha que X chega na sua empresa ou na sua casa?". Evitar pergunta vaga ou de especialista
  ("A IA vai travar por falta de chip?", "Qual tarefa ele faria primeiro?").
- **Short de notícia vende o que NÓS entregamos (Nei, 07/12/2026):** "o que tem ser 30 segundos é falar do produto… temos o
  relatório do Elon Musk falando que os robôs vão… inverte o papel, é o que nós vamos entregar". A notícia é o gancho
  (1ª frase); o corpo diz o que o nosso relatório/kit traz; o fecho diz onde está e faz a pergunta direta. Pode passar de
  30 s se o conteúdo pedir.
- Substitui o CTA fixo antigo do r7ex ("Ou me pede o link aqui nos comentários") e o "comenta PALAVRA" do explicavideo e do
  makeshorts. Peças já publicadas não mudam.

## 5. Onde cada motor aplica

| Motor | Onde | Trava |
|---|---|---|
| explicavideo | `prompts/bot-ficha.md` (bloco `chamada.json`) | `engine/v2/checar_chamada.py` (forma: fala, tela do fecho, título, yt.txt) antes do avatar (`bot/avatar.sh` e `roda.sh` da sessão) + `engine/v2/critico_chamada.py` (desde a 2.42.19 só ENGANO barra, D36; a nota é sugestão; também no `bot/avatar.sh`; escape `CRITICO_SEGUE=1`; D23 desde a 2.29.11: abertura até o fim da frase, 3 leituras com maioria, persona do `publico` do pedido.json, perguntas `escada` e `paga`, isca não pune; 2.30.11: pergunta `entrega`, o corpo cumpre a isca com algo novo) |
| r7ex | `PADRAO.md` §2.3 e §2.5 (D25), `producao/critico-plano.md`, `prompts/bot-ficha.md`, `modelo/ficha.yaml`, `COMO-PEDIR.md` | `r7ex.py checar` (tipos promessa/acusacao, fala 7 e `cta.a/b/comentario`) + crítico do plano (teste dos 15 s) |
| rtex | `prompts/bot-ficha.md`, `prompts/critico.md` | `rtex.py checar` (tipos promessa/acusacao; posição e abertura morna, D25) + crítico (teste dos 15 s) |
| refazvideo | `AGENTS.md` passo 4 (re-tese da abertura, `$OUT/chamada.json`) | `checar_chamada.py --roteiro … --sem-titulo` + `critico_chamada.py` antes do avatar |
| guia (`projetos-landing-guia`) | hero + `#resumo` | revisor |
| portal / Telegram / Metricool | `atualiza-portal`, `postar-telegram`: título e legenda saem do `nucleo` | — |
| ainda sem a regra | rtexjp, reel7etapas, cardshorts, makeshorts (o "funil comente PALAVRA" contraria o §4), eventosextremos/clima, radar viral | pendente (`wifi/pendencias.md`, 12/11) |
| revisor independente | `~/.claude/runbooks/revisor-independente.md` | pergunta dos 15 s |
