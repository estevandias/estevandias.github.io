---
material: papel creme e blocos azul-marinho
profundidade: contorno e sombra dura, sem desfoque
cor_de_acao: laranja queimado
tipografia: Barlow Condensed 800 em títulos, DM Sans na leitura, IBM Plex Mono em etiquetas
---

# Design do portfólio de Estevan Dias

Portfólio profissional de Governança de TI, lido por recrutadores e gestores, muitas vezes pelo celular. A referência visual é o site da [Kliky](https://kliky.com.br/), sem a decoração de Natal. Dela vêm os títulos condensados em caixa alta, os blocos de cor alternados e os cartões inclinados. A marca, o mascote e as ilustrações da Kliky não são usados.

## Abertura

A frase “A governança começa na operação.” fica ao lado de um quadro com a trajetória real: recepção, supervisão de processos e Governança de TI. A terminação alterna entre “na operação.”, “nos processos.” e “nos controles.”, sempre na mesma célula. O cartão central aparece uma vez, como uma comanda impressa. Com movimento reduzido, a frase fica em “na operação.” e o cartão já aparece pronto.

A abertura não tem botões, e no celular o cabeçalho não tem menu.

## Cores

| Papel | Tema claro | Tema escuro |
| --- | --- | --- |
| Fundo | #FFF9ED | #0B1224 |
| Projetos | #DDE7F6 | #142142 |
| Formação e competências | #F0E5D1 | #101A34 |
| Blocos escuros | #111B33 | #1A2850 |
| Texto | #111B33 | #FBF3E2 |
| Destaque em texto | #C93315 | #FF9478 |
| Botões e faixa | #C93315 | #C93315 |
| Apoio | #FFD98A | #FFD98A |

As cores ficam no início do CSS, por função. As classes `.dark`, `.pale` e `.sand` trocam o conjunto em cada bloco. Evite combinar verde e vermelho, que remete ao Natal.

## Regras

- As fontes ficam em `fonts/`, com as licenças.
- Etiquetas usam no mínimo 13 px. Áreas de toque têm pelo menos 44 px.
- Use somente fatos e números reais, confirmados no currículo ou por Estevan. Não use dados fictícios.
- Os estudos explicam o método, sem atribuir métricas a uma empresa.
- `compartilhar.png` é a imagem exibida quando o link é compartilhado.

## Verificação

Abra a página em 360, 390, 1000 e 1440 px nos dois temas. Confira contraste, foco, links do cabeçalho e detalhes dos estudos. Depois do deploy, confira a página publicada.
