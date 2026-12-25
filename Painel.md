---
titulo: "Painel"
tipo: painel
frente: controle
criado: 2026-12-24
atualizado: 2026-12-25
tags:
  - painel
  - privado
---

# Painel

> Visão geral do cofre, montada automaticamente a partir das propriedades das notas.
> Requer o plugin **Dataview** ativo. Nada aqui é digitado na mão: mudou a ficha, o painel acompanha.

## Dois mundos — não misturar

Este cofre guarda dois mundos que não se misturam:

- **Cortadores** (`mundo: cortadores`) — o negócio desde 2020, bem
  engajado: catálogo, mural temas-para-biscoitos e perfis para
  garimpar de cortadores. É a referência quando a cliente pergunta
  "você tem tal coisa?".
- **Ideias novas de impressão 3D** (`mundo: ideias-3d-novas`) — o que
  está começando do zero, gatinhando: pastas 01–03 de modelos.

Ficha nova nasce dizendo a qual mundo pertence.

### Mundo cortadores

```dataview
TABLE tipo, frente, atualizado
WHERE mundo = "cortadores"
SORT file.name ASC
```

## ⭐ Destaque — foco agora

```dataview
TABLE tipo, status, preco
WHERE destaque = true
SORT file.name ASC
```

## Ideias por estágio

### 🛒 Vendendo

```dataview
TABLE tema, preco, retomar
FROM #ideia
WHERE estagio = "vendendo"
SORT file.name ASC
```

### 🛠️ Produto

```dataview
TABLE tema, retomar
FROM #ideia
WHERE estagio = "produto"
SORT file.name ASC
```

### 🔍 Validando

```dataview
TABLE tema, origem, retomar
FROM #ideia
WHERE estagio = "validando"
SORT file.name ASC
```

### 💡 Ideia

```dataview
TABLE tema, origem, retomar
FROM #ideia
WHERE estagio = "ideia"
SORT file.name ASC
```

## Ideias convertidas — prioridade e máquinas

> Critério: 3 Ender, uma cor por vez, sem AMS. Prioridade alta e viável hoje aparece primeiro; precisa-AMS fica aguardando a Bambu.

### ⭐ Prioridade alta e viável hoje

```dataview
TABLE tema, producao, estagio
FROM "01 - Modelos para Vender" OR "02 - Modelos em desenvolvimento" OR "03 - Modelos Validados"
WHERE prioridade = "alta" AND viavel_hoje = "sim"
SORT file.name ASC
```

### 🖨️ Uma cor — sai numa Ender só

```dataview
TABLE tema, prioridade, estagio
FROM "01 - Modelos para Vender" OR "02 - Modelos em desenvolvimento" OR "03 - Modelos Validados"
WHERE producao = "uma-cor"
SORT file.name ASC
```

### 🧩 Cores separadas — máquinas diferentes e monta

```dataview
TABLE tema, prioridade, cores
FROM "01 - Modelos para Vender" OR "02 - Modelos em desenvolvimento" OR "03 - Modelos Validados"
WHERE producao = "cores-separadas"
SORT file.name ASC
```

### ⏳ Precisa AMS — aguardando a Bambu

```dataview
TABLE tema, prioridade, cores
FROM "01 - Modelos para Vender" OR "02 - Modelos em desenvolvimento" OR "03 - Modelos Validados"
WHERE producao = "precisa-ams"
SORT file.name ASC
```

### 🛠️ Em desenvolvimento

```dataview
TABLE tema, prioridade, producao
FROM "02 - Modelos em desenvolvimento"
SORT file.name ASC
```

### ✅ Validados

```dataview
TABLE tema, prioridade, producao
FROM "03 - Modelos Validados"
SORT file.name ASC
```

## Divulgação pronta

```dataview
TABLE produto, canal, status, preco
FROM "04 - Materiais de Divulgação"
WHERE tipo = "divulgacao"
SORT file.name ASC
```

## Interessados em STL

```dataview
TABLE total, atualizado
WHERE tipo = "lista-privada"
```

## Métricas — vendas e margem

```dataview
TABLE data, produto, canal, preco, (preco - custo_material - embalagem - frete - taxa) AS margem, tempo_impressao_h AS horas, maquina
FROM "08 - Métricas"
WHERE tipo = "venda"
SORT data DESC
```

## Métricas — margem por hora de máquina

```dataview
TABLE produto, round((preco - custo_material - embalagem - frete - taxa) / tempo_impressao_h, 2) AS "R$/hora", tempo_impressao_h AS horas
FROM "08 - Métricas"
WHERE tipo = "venda" AND tempo_impressao_h > 0
SORT "R$/hora" DESC
```

## Métricas — tempo por máquina

```dataview
TABLE sum(rows.tempo_impressao_h) AS "horas totais", length(rows) AS vendas
FROM "08 - Métricas"
WHERE tipo = "venda"
GROUP BY maquina
```

## Modelos com arquivo de produção pronto

```dataview
TABLE pasta_producao, formatos, versao_arquivo
WHERE arquivo_pronto = true
SORT file.name ASC
```

## Sazonalidade — próximos prazos

```dataview
TABLE data, comecar_divulgacao AS divulgar, prazo_encomenda AS prazo, tema_catalogo AS tema, status
FROM "04 - Materiais de Divulgação"
WHERE tipo = "data-sazonal"
SORT prazo_encomenda ASC
```

## Compras pendentes

```dataview
TASK
FROM #compras
WHERE !completed
SORT file.name ASC
```

## Para retomar

```dataview
TABLE estagio, retomar
FROM #ideia
WHERE retomar
SORT retomar ASC
```

## Mercado

```dataview
TABLE tipo, frente, atualizado
FROM #mercado OR #prospeccao OR #concorrente
SORT file.name ASC
```

## Notas recentes

```dataview
TABLE tipo, frente, atualizado
WHERE atualizado
SORT atualizado DESC
LIMIT 10
```

## Relacionadas

- [[Tarefas]]
- [[Índice — Mercado, Venda STL e Técnica]]
- [[Índice — Ideias convertidas do ideias3d]]
