---
titulo: "Métricas — como registrar"
tipo: guia-metricas
frente: metricas
atualizado: 2026-12-25
tags:
  - metricas
  - privado
---

# Métricas — como registrar

Uma nota por venda, nesta pasta `08 - Métricas`, copiando o modelo [[Modelo — registro de venda]]. O Painel soma tudo sozinho: vendas, margem e tempo de máquina.

## O que preencher em cada venda

| Campo | O que é |
|---|---|
| `data` | Dia da venda (AAAA-MM-DD) |
| `produto` | Nome do produto/modelo |
| `canal` | WhatsApp, Instagram, Shopee, Mercado Livre, Cults, presencial |
| `preco` | Valor cobrado do cliente, em R$ |
| `custo_material` | Filamento e insumos da peça, em R$ |
| `embalagem` | Caixa, plástico, etiqueta, em R$ |
| `frete` | Frete pago por você, em R$ (0 se o cliente pagou) |
| `taxa` | Taxa de marketplace/pagamento, em R$ |
| `tempo_impressao_h` | Horas de impressão, ex.: 2.5 |
| `maquina` | Ender 1, Ender 2, Ender 3 |
| `cliente` | Nome da cliente (opcional) |

## Contas que o Painel faz

- **Margem** = preço − material − embalagem − frete − taxa
- **Margem por hora de máquina** = margem ÷ tempo de impressão — é o número que diz se vale ocupar a Ender com aquele produto
- **Tempo por máquina** = soma das horas de cada Ender no período

## Regra prática

Produto com margem boa mas margem/hora baixa ocupa máquina demais. Na dúvida entre dois produtos, priorize o de maior margem por hora — é o que destrava a decisão da 4ª máquina e da Bambu com número, não com achismo.
