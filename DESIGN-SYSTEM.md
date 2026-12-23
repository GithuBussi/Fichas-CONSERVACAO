# Roda dos Ventos: o design system da Conservação da Caça

Mesma construção da ficha de D&D (duas colunas de blocos móveis, abas fixas, medalhão retrátil).
Muda a matéria: mata fechada, osso e tinta verde. O visual fica no fim do `<style>` do `index.html`, na seção "RODA DOS VENTOS".

## Ideia
A Roda dos Ventos do Livro do Jogador é o centro da ficha: seis lâminas de vento em volta, um atributo em cada, e a vida como anel de tinta. No meio, a foto do personagem; sem foto, o olho.

## Regras
1. **Traço de pincel.** Toda forma tem largura variável, curva suave e ponta que afina. Sem corte diagonal, serrilhado ou quina de faca.
2. **Ornamento só em dois lugares:** a Roda (Atributos) e os quatro cantos da folha. Títulos levam uma raiz fina embaixo.
3. **Tinta cheia é estado ou ação:** vida, stamina, aba aberta, marca de morte e botões principais. Só as barras de vida e stamina escorrem.
4. **Contorno fino em cada grupo de informação** (`--contorno`): vida, stamina, cada defesa, passivas, perícias, cartões. Sem preenchimento, desenhado à mão, e nunca um contorno dentro de outro. Preenchido é só o que se edita ou se aperta.
5. **Cantos irregulares:** `--pedra` para botões e janelas, `--seixo` para campos. Nunca o mesmo raio nos quatro cantos.
6. **Ícones em linha, na cor do texto.** Sem emoji colorido.
7. **Movimento curto e suave**, desligado para quem pede menos animação.

## Cores
| Token | Escuro | Claro | Uso |
|---|---|---|---|
| `--bg` | #0a100c | #c9d2c4 | fundo |
| `--frame` | #121b15 | #eef2e8 | folha |
| `--surface-2` | #1f2c23 | #d8e1d2 | campos e botões neutros |
| `--text` / `--muted` | #edf1e6 / #93a392 | #17211a / #56665a | texto / rótulo |
| `--linha` | #4d7558 | #55805f | moldura, cantos e raízes |
| `--vento` | #3c6b49 | #7fa588 | lâminas da Roda |
| `--tinta` / `--tinta-viva` | #246b3c / #41a35c | #22643a / #348a4c | ação / vida |
| `--ferida` | #b3294d | #b3294d | dano e morte |
| `--stamina` | #7a5cc4 | #7a5cc4 | stamina |

Vida e stamina ficam amarelas até 50% e vermelhas até 25%. Cada atributo mantém a cor que já tinha (`--c-for` a `--c-car`).

## Letras
- **Skranji** (`--font-bruta`): nome, títulos e números grandes. Só peso 400.
- **Alegreya Sans** (`--font-texto`): todo o resto, 14,5 px no mínimo para rótulos da ficha e 16 px nos campos.

## Estrutura
- Duas colunas quando a folha tem 720 px ou mais; abaixo disso, uma.
- Ordem dos blocos em `rpgLayout` e lugar do medalhão em `rpgDockPos`. São preferências do navegador e nunca entram nos dados da ficha.
- Mudança visual não altera `getData()` nem `loadFromData()`.

## Caderno
- O Diário não é aba: abre pelo medalhão, com duas partes (Diário da Campanha e Diário de Registro).
- Casca escura por fora, papel esverdeado por dentro, letra **Alegreya** no texto e Skranji nos títulos. É o único lugar com papel claro no tema escuro.
- O registro anota sozinho o que mudou na ficha. Abrir a ficha nunca anota nem grava nada.
- Campos novos nos dados: `campaign` e `log`. O formato de `diary` é o mesmo de sempre, e versões antigas continuam abrindo.
- Rolagem da mesa de dados entra no registro com o tipo `dado` e um quarto item com os campos separados (`total`, `formula`, `dados`, `dificuldade`, `aproveitamento`...). O texto pode ser editado; os campos ficam como caíram.
- Tudo que vai para PDF passa por `pdfText()`: as fontes do PDF não têm setas nem emojis.

## Relevo
- Uma luz só, do alto e da esquerda. Peça nova que não siga essa luz fica de fora.
- Peças escolhidas: aba em respingo de tinta, cantos de raiz com musgo em duas camadas, roda com três planos de mata, barras em vala com tinta que escorre, grupos com rebaixo leve.
- As peças são imagens WebP geradas fora da ficha e guardadas em variáveis `--p-*` no index.html, uma versão para o tema escuro e outra para o claro. O aparelho só mostra; não calcula relevo.
- Os quatro cantos são imagens separadas. Espelhar um canto inverteria a luz.
- Anéis, barras e gotas são cor lisa com uma camada só de luz e sombra por cima. Assim continuam mudando de cor com a vida.
- Profundidade é das peças de cena: raiz, roda e tinta. Caixa, campo, botão e medalhão são planos; a caixa tem só um rebaixo leve na borda. Nada de degradê de brilho nem sombra preta por dentro.
- Atrás dos números dos atributos a roda perde força, para o número mandar.
- Movimento: a tinta se espalha ao trocar de aba (0,4 s) e a barra de vida escorre ao levar dano (0,9 s). Desligados com "reduzir movimento".

## Mesa de dados
- Abre pelo medalhão, pelos botões de dado e pelo total das perícias. Quem rola é o RollDDie; a ficha manda a fórmula e o motivo e recebe o registro (contrato em rollddie.com.br/embed-codigo).
- A dificuldade só acompanha testes de d20. Dano, vida e stamina não têm dificuldade.
- Rolagem que termina depois de trocar de personagem é descartada, para não cair no registro errado.
