---
titulo: "Vocabulário de interface para pedir melhor à IA"
tipo: estudo
frente: tecnica
tags:
  - tecnica
  - prompt
  - interface
  - ia
  - estudo
criado: 2026-12-24
atualizado: 2026-12-24
origem: "arquivo HTML convertido em 2026-12-24 (Estudo_de_P_ginas_informativas_-_Id_ias_Gerais.html)"
arquivo_original: "Estudo_de_P_ginas_informativas_-_Id_ias_Gerais.html"
---

# Vocabulário de interface para pedir melhor à IA

Cada ficha traz o nome certo do elemento, um exemplo que você pode mexer e um prompt pronto para copiar.

## Um bom pedido junta quatro coisas

**Onde** — em qual tela, lista ou card

**Termo** — o nome do elemento, como badge ou tabela de revisão

**Reação** — o que muda quando você age

**Motivo** — o que você quer conferir ou evitar

Na lista de pedidos, mostre uma coluna de status com badges; quando eu marcar descartar, o badge muda na hora, para eu conferir antes de processar.

## Estado e feedback

A visibilidade do estado do sistema é um princípio clássico de design de interface: a tela mostra o que está acontecendo com cada coisa, para você conferir antes de confirmar a ação. Na prática, aparece de três formas.

**Colunas de status ou informativas** — quando são as colunas da tabela.

**Indicador ou badge** — quando é um marcador pequeno, como “🖼 2” ou “Sim”.

**Tabela, grade ou lista de revisão** — para o conjunto todo, que você confere antes de clicar em Processar.

### Tabela de revisão

Também chamada de grade de revisão, lista de conferência ou tela de conferência

Mostra o conjunto inteiro antes da ação. Cada linha é um item, e as colunas dizem o que vai acontecer com ele. Só depois de conferir você clica em Processar.

Experimente: marque Descartar em algum item, adicione uma imagem ao que está sem e veja a barra de estado mudar a cada ação.

> **Prompt:** Antes de executar algo que cria ou apaga arquivos, deixe eu revisar tudo numa tela de conferência: uma tabela com uma linha por item, colunas de status e um botão que mostra quantos itens serão processados.

### Colunas de status

Também chamadas de colunas informativas

Cada linha responde às perguntas que você faria antes de agir. Uma coluna, uma pergunta: está pago? tem imagem? vai ser descartado?

- **Números à direita:** valores em dinheiro alinhados pela direita ficam fáceis de comparar.
- **Texto curto:** use palavras que caibam num badge, como Pago ou Aguardando.

> **Prompt:** Na lista de itens, mostre colunas de status para cada item (por exemplo: descartar? e quantas imagens), para eu conferir antes de processar.

### Badge ou indicador

Também chamado de selo, pill ou marcador

Um marcador pequeno que resume um estado numa palavra ou número. Use sempre texto ou ícone junto com a cor, porque só a cor não funciona para todo mundo.

```
.badge{padding:1px 9px;border-radius:999px; background:var(--ok-bg);color:var(--ok)}
```

> **Prompt:** Use badges pequenos para mostrar o estado de cada item, com texto curto e cor (por exemplo: Sim, Pronto, Atenção, 🖼 2). Nunca use só a cor; sempre inclua texto ou ícone.

### Feedback visual imediato

Também chamado de resposta à ação ou confirmação visual

Quando você faz algo, a tela responde na hora com uma mudança que dá para ver. Sem isso, dá a impressão de que o clique não funcionou.

- **Contador:** o número sobe ou desce.
- **Miniatura:** aparece uma prévia do que foi adicionado.
- **Barra de status:** uma frase curta diz o que aconteceu.

> **Prompt:** Dê feedback visual imediato: quando eu fizer uma ação, algo na tela precisa mostrar que funcionou (contador, ícone, miniatura ou mensagem na barra de status).

### Confirmação com resumo

Também chamada de tela de confirmação

Antes de criar ou apagar algo, um resumo diz exatamente o que vai acontecer. O botão repete o número (Processar 4 itens) e sempre existe um Voltar.

Isso é diferente de um “Tem certeza?” genérico: você confere fatos, não só responde sim ou não.

> **Prompt:** Antes de apagar ou criar arquivos, mostre um resumo do que vai acontecer (quantos itens, o que será apagado) e um botão que repete o número, como Processar 4 itens. Deixe sempre um botão Voltar.

### Barra de progresso

Também chamada de progress bar

Mostra quanto já foi feito e quanto falta. Junte a barra a um texto (Processando 3 de 4), porque o número diz mais do que o tamanho da barra.

> **Prompt:** Mostre o progresso do processamento com uma barra e um texto (Processando 3 de 4), e troque para uma mensagem de conclusão quando terminar.

## Visual e estilo

Escolhas que definem a aparência geral: fundo, transparência e resposta ao mouse.

### Glassmorphism

Efeito visual de vidro fosco

- Transparência elegante
- Blur no fundo
- Profundidade visual

Precisa de um fundo colorido atrás para o efeito aparecer, e de texto com bom contraste.

```
background: rgba(255,255,255,0.06); backdrop-filter: blur(20px); border: 1px solid rgba(255,255,255,0.08);
```

> **Prompt:** Use um painel com efeito de vidro fosco (glassmorphism) sobre um fundo colorido, com blur de 20px, borda translúcida e texto com bom contraste.

### Tema escuro

Dark theme

Muito usado em fintechs, dashboards, SaaS e apps modernos. Funciona melhor com azul-marinho do que com preto puro, e com superfícies um pouco mais claras que o fundo.

```
background: linear-gradient(135deg, #050505, #0f172a);
```

> **Prompt:** Crie um tema escuro em azul-marinho (não preto puro), com superfícies um pouco mais claras que o fundo e um botão para alternar entre claro e escuro.

### Fundo aurora

Luzes borradas futuristas

Círculos grandes de cor, muito borrados e com pouca opacidade, atrás do conteúdo. Serve de ambiente, não de destaque.

```
width:220px; height:220px; border-radius:50%; filter:blur(70px); opacity:.5;
```

> **Prompt:** Adicione um fundo aurora: dois círculos grandes e borrados (blur 70px, opacidade baixa) atrás do conteúdo, sem atrapalhar a leitura.

### Efeitos de hover

Animações quando o mouse passa

- Interatividade
- Modernidade
- Feedback visual

```
.card:hover{ transform: translateY(-6px); }
```

> **Prompt:** Ao passar o mouse, o card sobe 6px com transição suave; o mesmo efeito deve aparecer quando o card recebe o foco do teclado.

## Navegação

Como a pessoa se move entre as telas do sistema.

### Sidebar

Menu lateral

Lista fixa de destinos à esquerda, com a página atual destacada. No celular costuma virar uma barra no topo ou um menu que abre e fecha.

> **Prompt:** Faça um menu lateral fixo com ícone e texto, destacando a página atual, e que vire uma barra superior no celular.

### Sticky header

Cabeçalho fixo na rolagem · Cabeçalho grudado

Em uma lista longa dividida em grupos (por dia, por categoria, por letra), o título de cada grupo gruda no topo enquanto você rola. Quando o grupo seguinte chega, o título novo empurra o anterior para fora. Assim você sempre sabe em que grupo está.

- **Separador de data** — o cabeçalho de cada dia
- **Grupo** — o bloco que contém o cabeçalho e os itens dele
- **Área rolável** — a caixa com barra de rolagem que guarda tudo

Dois cuidados: o cabeçalho precisa de fundo sólido (senão o texto passa por baixo e fica ilegível) e cada cabeçalho deve ficar *dentro* do seu grupo, porque é isso que faz o próximo empurrá-lo para fora.

```
.grupo-cabecalho{ position: sticky; top: 0; background: #1f2645; /* fundo sólido */ z-index: 1; } .lista{ max-height: 650px; overflow-y: auto; }
```

> **Prompt:** Mostre a lista de vendas agrupada por data, com um sticky header em cada dia: um cabeçalho com fundo sólido, borda arredondada, a data, o dia da semana e o total do dia, que fica grudado no topo ao rolar e é substituído pelo do dia seguinte. A lista fica dentro de uma área rolável com altura máxima.

## Campos e busca

Onde a pessoa escreve ou escolhe algo, e como a tela ajuda enquanto ela digita.

### Busca com sugestões

Também chamado de autocomplete, typeahead ou lista filtrada

Um campo de texto que mostra, enquanto você digita, as opções que combinam. O que mais muda a experiência é **onde** ele procura: só no começo do nome ou em qualquer parte dele.

- **Começa com (prefixo):** “gra” só acha nomes que começam com “gra”. “Agnes Letícia Graziano” fica de fora.
- **Contém (qualquer parte):** “gra” acha o trecho em qualquer lugar do nome. Para listas de nomes, costuma ser o que se quer.
- **Sem acento e sem maiúscula:** “leticia” acha “Letícia”.
- **Trecho destacado:** a parte que combinou aparece marcada com cor.
- **Teclado:** ↑ ↓ escolhem, Enter confirma e Esc fecha. A primeira opção já vem selecionada.
- **Completar no campo (append):** além da lista, o resto do nome aparece preenchido e selecionado dentro do campo.

No Windows Forms (PowerShell), o AutoComplete nativo só procura pelo começo do nome. Para procurar em qualquer parte, use um TextBox com um ListBox abaixo, filtrado por Contains() sem acentos.

```
const norm = t => t.toLowerCase() .normalize('NFD').replace(/[\u0300-\u036f]/g, ''); nomes.filter(n => norm(n).includes(norm(busca)));
```

> **Prompt:** Na caixa de busca de clientes, mostre uma lista de sugestões enquanto eu digito. Procure o texto em qualquer parte do nome (não só no começo), ignorando acentos e maiúsculas, e destaque o trecho encontrado. Deixe a primeira opção selecionada, permita escolher com as setas e Enter e também com clique, e mostre uma linha vazia amigável quando nada combinar.

## Números e painéis

Formas de mostrar dados importantes de relance.

### KPI

Card informativo de indicador-chave

Um rótulo pequeno, um valor grande e, se possível, a variação em relação ao período anterior.

- Lucro, meta, conversão
- Vendas, ticket médio

> **Prompt:** Mostre os números principais em cards KPI: rótulo pequeno, valor grande e uma variação comparada ao período anterior.

### Contador animado

Números crescendo automaticamente

O número sobe de zero até o valor final quando o painel abre. Vale para valores de destaque, não para todos os números da tela.

> **Prompt:** Ao abrir o painel, os números principais sobem de 0 até o valor final em cerca de 1 segundo, e respeitam a preferência de movimento reduzido.

### Mini gráfico no card

Também chamado de sparkline

Um gráfico pequeno dentro do KPI mostra a tendência sem precisar de eixos ou legendas.

> **Prompt:** Dentro de cada card KPI, coloque um mini gráfico de barras dos últimos períodos, com a última barra destacada e sem eixos.

### Gauge

Medidor circular de performance

Bom para um único percentual que tem faixas boas e ruins. A cor pode mudar conforme a faixa.

> **Prompt:** Mostre a performance como um medidor circular (gauge) com o percentual no centro e a cor mudando conforme a faixa: vermelho abaixo de 40%, amarelo até 70% e verde acima.

### Heatmap de calendário

Mapa de calor

Uma grade de dias em que a cor mais forte indica valor maior. Passe o mouse sobre um dia para ver o valor.

> **Prompt:** Mostre a intensidade de vendas por dia num calendário de calor: grade de 7 colunas, cor mais forte para valores maiores, com o valor em um tooltip e uma legenda de menos a mais.

### Ícones SVG

Ícones vetoriais leves

Diferente de emojis, que mudam de aparência em cada sistema, um SVG fica igual em qualquer lugar e herda a cor do texto.

> **Prompt:** Use ícones SVG de traço (stroke) que herdam a cor do texto, em vez de emojis, para ficarem iguais em qualquer sistema.

## Gráficos

Termos técnicos da biblioteca Chart.js, com uma versão simples de cada efeito desenhada aqui.

### Gráfico de linha

Chart.js Line

- **Tension:** controla as curvas de Bézier da linha (ex.: 0.12 para suavidade equilibrada).
- **Dynamic point color:** passar um array ou callback em `pointBackgroundColor` para pintar os pontos conforme o valor.
- **Point hover radius:** o ponto aumenta ao passar o mouse.
- **Horizontal baseline plugin:** plugin de canvas via `afterDraw` que desenha uma linha guia, como a pontilhada no saldo zero.

```
tension: 0.12, pointHoverRadius: 8, pointBackgroundColor: (ctx) => ...
```

> **Prompt:** Faça um gráfico de linha suave (tension 0.12), com pontos verdes acima de zero e vermelhos abaixo, uma linha pontilhada no zero e o ponto crescendo ao passar o mouse.

### Gráfico de barras limpo

Chart.js Bar

- **Border radius:** a propriedade `borderRadius` arredonda as quinas das colunas.
- **RGBA translucency:** opacidade no `backgroundColor` (ex.: 0.45) com borda sólida cria um efeito de luminescência.
- **Grid display false:** tira as linhas verticais do eixo X para não poluir as barras.
- **Ticks font size:** reduz a fonte dos rótulos do eixo X para caber datas consecutivas.

```
borderRadius: 4, scales: { x: { grid: { display: false } } }
```

> **Prompt:** Faça um gráfico de barras com cantos arredondados (borderRadius 4), preenchimento translúcido com borda sólida e sem linhas verticais de grade.

### Interatividade do gráfico

Chart.js Core

- **onHover, cursor de mão:** callback que troca o cursor do canvas para `pointer` quando há um elemento sob o mouse.
- **onClick:** captura o índice exato do dado clicado, para atualizar uma tabela externa ou abrir um modal de detalhes.
- **Grid line alpha:** linhas de fundo quase invisíveis, com RGBA de opacidade mínima (ex.: 0.03).

```
onHover: (evt, el) => { evt.native.target.style.cursor = el.length ? 'pointer' : 'default'; }
```

> **Prompt:** No gráfico, o cursor vira mão ao passar sobre uma barra e, ao clicar, mostre os detalhes daquele dia abaixo do gráfico.

## Observação da conversão

O HTML original é interativo: tinha busca de termos, alternância claro/escuro e uma demonstração mexível em cada ficha (tabela de revisão com itens gerados por script, badges, barra de progresso, gauge, heatmap, gráficos e efeitos de hover/aurora/vidro). Na conversão ficaram o texto, os termos, os códigos e os prompts de cada ficha; as demonstrações visuais e os botões “Copiar prompt” não vieram — para ver o efeito, é o HTML original que mostra.

## Relacionadas

- [[Pan automático e pulse — referência para prompts]] — efeito específico de interface, com prompts prontos
- [[Índice — Mercado, Venda STL e Técnica]] — índice das frentes
