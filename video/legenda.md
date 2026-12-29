# Legenda padrão dos vídeos 9:16 do Nei (D55, em ajuste)

Pedido do Nei em 29/12/2026: "coloque a legenda um pouco para cima e pode ser maior um pouco e em maiúsculo (anote este tipo de legenda no uso global, depois vamos ajustando ela)".

**Vale para todo vídeo 9:16 novo com o Nei na tela.** Motor que já tem legenda própria troca quando for mexido; peça publicada não muda. Cada ajuste do Nei entra na tabela do fim.

| Item | Valor de hoje (v1) |
|---|---|
| Letra | Montserrat Black, tudo em MAIÚSCULAS |
| Tamanho | 86 no ASS com tela 1080x1920 (altura de linha; a letra equivale a uns 70 px no Pillow) |
| Cor | branca, contorno preto 8 px, sem sombra; palavra falada em verde `#4ADE80` (D50; amarelo fica para a manchete) |
| Lugar | sobre o peito do Nei, centro 58 px acima da emenda entre ele e a imagem; nunca na boca nem na barba |
| Grupo | 1 a 3 palavras, uma linha, até 940 px de largura medida; quebra na pontuação |
| Pontuação | sai ponto, vírgula e aspas; ficam `?` e `!` |

Estilo pronto (ASS):

```
Style: L,Montserrat Black,86,&H00FFFFFF,&H00000000,&H00000000,0,1,8,0,5,40,40,0
```

Palavra falada: `{\c&H80DE4A&}PALAVRA{\c&HFFFFFF&}`. Posição no formato "Nei em cima" (título 0–330, Nei 330–1040, imagem 1040–1920): `{\pos(540,982)}`.

Modelo em uso: `~/projetos/output/reels-nei-em-cima/monta.py`.

## Ajustes

| Data | Era | Ficou | Pedido |
|---|---|---|---|
| 29/12/2026 | 68, centro na emenda (y 1034), já em maiúsculas | 86, centro 58 px acima da emenda (y 982) | "um pouco pra cima, pode ser maior um pouco e em maiúsculo" |
