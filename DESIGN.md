---
material: fundo branco e grafite azulado
profundidade: bordas finas
cor_de_acao: azul cobalto
tipografia: Georgia para títulos, Arial para leitura
corpo_px: 16
espacamento_base_px: 8
grade_colunas: 12
---

# Design do portfólio de Estevan Dias

Portfólio profissional de Governança de TI. O público é formado por recrutadores e gestores, muitas vezes lendo pelo celular. A abertura deve explicar a ligação entre a experiência em operações e a atuação em serviços de TI. Os estudos mostram o raciocínio aplicado a caixa e SLA. Para conversar com Estevan, o visitante pode usar e-mail ou WhatsApp.

## Aparência

O tema claro usa fundo branco e superfícies em cinza levemente azulado. No escuro, o fundo é grafite azulado. Bordas finas separam as superfícies. Links, foco e botões usam azul cobalto no tema claro e azul claro no escuro. Os links de e-mail e WhatsApp usam o mesmo tratamento visual, com ícones do mesmo tamanho. Georgia diferencia títulos de leitura e Arial mantém navegação, metadados e parágrafos legíveis, com fontes do próprio dispositivo.

O CSS define cores por função no início do arquivo. Os tamanhos seguem a escala de 16, 20, 25, 31, 39, 49, 61 e 76 px. Metadados usam 13 px. O espaçamento segue uma base de 8 px e a grade usa 12 colunas no desktop. A referência de ritmo é o portfólio de [Gabriel Greco](https://gabrielgreco.com/pt). O conteúdo tem até 1200 px incluindo as margens internas de largura. As margens laterais variam de 16 a 40 px, e a distância entre seções vai de 48 a 88 px. Os números e as Áreas de atuação ficam próximos porque fazem parte da apresentação do perfil. Títulos e divisórias internas usam espaços menores, e os controles preservam as áreas de toque.

## Composição por seção

| Seção | Estrutura | Motivo |
|---|---|---|
| Abertura | Frase principal e apresentação breve | Dá o tema do portfólio. |
| Sobre mim | Título lateral em 4 colunas e dois parágrafos em 8 | Logo após a abertura, a leitura acompanha a ida da hotelaria à Governança de TI. |
| Destaques de experiência | Faixa entre Sobre mim e Áreas de atuação | Os dois tempos de experiência ficam lado a lado no celular e no desktop. |
| Áreas de atuação | Painel com quatro áreas | Em telas estreitas, cada área ocupa a largura inteira. |
| Projetos | Dois estudos com expansões independentes e uma lista de trabalhos | O visitante pode ler os exemplos sem abrir os detalhes da execução. |
| Experiência | Datas em 3 colunas, funções e descrições em 9 | As datas mostram a sequência dos cargos de imediato. |
| Formação | Um registro acadêmico | Há uma graduação para consultar. |
| Competências | Índice por assunto, com ferramentas e um exemplo de IA | As ferramentas aparecem como etiquetas retangulares, agrupadas por aplicação. Divisórias marcam a passagem de um grupo para outro. |
| Contato | Faixa de encerramento com dois canais | O visitante escolhe entre e-mail e WhatsApp, com o mesmo destaque para os dois canais. |

Use títulos diretos e espaço de leitura variável para marcar mudanças de assunto. No celular, mantenha a ordem de leitura e o menu sempre acessível. Preserve a frase da abertura, os vínculos profissionais, o nome do curso e os exemplos aprovados ao editar o restante. Mantenha os estudos como exemplos, sem atribuir métricas ou resultados a uma empresa.

## Verificação

Abra a página em 360, 390 e 1440 px nos dois temas. Confira contraste, foco, toque de pelo menos 44 px, links do menu, filtros e detalhes dos estudos. Confira a página publicada após o deploy no GitHub Pages.

## Marca, cores e movimento

O cabeçalho da [referência de Juliana Barcelos](https://julianabarcelos.com.br/#sobre) apresenta uma marca tipográfica em duas linhas: nome e especialidade. Seu CSS usa Familjen Grotesk, Inter e JetBrains Mono, fundo branco, texto #2E2A33 e acentos #EC9466, #8FA8E8, #4F9A76, #EBA7C4 e #F0CD72.

No portfólio de Estevan, a assinatura é “Estevan Dias” sobre “Governança de TI”. A manchete combina Georgia regular e itálica. As terminações animadas devem ocupar a mesma célula em todas as larguras de tela. Em movimento reduzido, fica visível “na operação.”.

| Papel | Tema claro | Tema escuro |
| --- | --- | --- |
| Fundo | #FFFFFF | #171E2A |
| Texto | #142540 | #EEF3FA |
| Destaque e foco | #254F92 | #A9C5FF |
| Superfície | #F3F6FB | #222D3E |
| Texto secundário | #4B596C | #BDC9D9 |
| Divisória | #C6D1DF | #54627A |

[Variáveis do tema em formato shadcn](tema.json)
