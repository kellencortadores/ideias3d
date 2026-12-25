---
titulo: "Pan automático e pulse: referência para prompts"
tipo: estudo
frente: tecnica
tags:
  - tecnica
  - prompt
  - interface
  - animacao
  - estudo
criado: 2026-12-24
atualizado: 2026-12-24
origem: "arquivo HTML convertido em 2026-12-24 (Estudo_sobre_pan_e_pulse.html)"
arquivo_original: "Estudo_sobre_pan_e_pulse.html"
---

# Pan automático e pulse: referência para prompts

Dois efeitos comuns em mapas, grafos e organogramas quando você busca um item. Use os termos abaixo nos prompts para a IA entender exatamente o que você quer.

## 1. Mover a tela até o item encontrado

Termo principal: auto-pan (pan to target)

Termos: auto-pan, pan to target, center on selection, viewport centering, smooth camera focus, bring into view, pan & zoom to node

Demonstração: a visão desliza e dá zoom até o item que pulsa (animação só em CSS).

**Está parado?** Este aparelho está com animações desligadas. Veja “Animação não aparece?” no fim desta página.

### Como pedir

> **Prompt:** Ao encontrar o item na busca, faça um **auto-pan com zoom suave** até ele, centralizando-o na viewport (transição de ~0,5 s com easing).

> **Prompt:** Crie uma função `panToNode(id)` que recalcula translate + scale do container e anima a transição.

### Código típico

```
.stage { transition: transform .55s cubic-bezier(.2,.8,.2,1); }

function panToNode(n) {
  // calcula scale + translate para centrar o nó
  // aplica no #stage com a transição acima
}
```

### Cuidados

- Defina o zoom máximo para o item não ficar gigante.
- Se o usuário arrastar a tela durante a animação, cancele o movimento.
- Cuidado com campos de busca no celular: o teclado cobre parte da tela, então centralize na área visível.

## 2. Efeito de piscar ou brilhar

Termo principal: pulse animation (pulsing highlight)

Termos: pulse animation, pulsing highlight, glow pulse, keyframe pulse, attention highlight

### Como pedir

> **Prompt:** Destaque o item encontrado com uma **pulse animation** (glow suave), repetindo 3 vezes e depois mantendo um destaque estático.

> **Prompt:** Use `addPulseHighlight(el)` e `clearPulseHighlight()` para ligar e desligar o efeito.

### Código típico

```
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(10,143,143,.6); }
  50%      { box-shadow: 0 0 0 10px rgba(10,143,143,0); }
}
.node.match {
  animation: pulse 1.6s ease-in-out 3;
}
```

### Cuidados

- `box-shadow` repinta a cada quadro. Com muitos itens pulsando, prefira animar `opacity` ou `transform: scale()` num pseudo-elemento `::after`.
- Respeite `prefers-reduced-motion`: desligue a animação e deixe só um destaque fixo.
- Prefira pulso finito (3 a 4 repetições) em vez de `infinite`.

```
@media (prefers-reduced-motion: reduce) {
  .node.match { animation: none; outline: 3px solid var(--accent); }
}
```

## Resumo rápido

| Recurso | Termo principal | Alternativas |
| --- | --- | --- |
| Centralizar automaticamente | Auto-pan / pan to target | Viewport centering, smooth camera focus, bring into view |
| Piscar ou brilhar | Pulse animation | Pulsing highlight, glow pulse, keyframe pulse |

### Prompt pronto para copiar

> **Prompt:** Quando a busca encontrar um item, faça **auto-pan com zoom suave** até ele (`panToNode`, ~0,5 s) e aplique um **pulse animation** (glow) de 3 repetições (`addPulseHighlight`). Respeite `prefers-reduced-motion` e evite animar `box-shadow` em muitos itens ao mesmo tempo.

## Animação não aparece?

Se a demonstração ou o seu projeto ficam parados, o sistema provavelmente está com animações desligadas. O navegador repassa essa opção à página como `prefers-reduced-motion`, e um CSS correto obedece. Não é erro do código.

### Windows

Configurações > Acessibilidade > Efeitos visuais > **Efeitos de animação** ligado. Atalho direto, no cmd ou em Win + R:

```
start ms-settings:easeofaccess-visualeffects
```

### iPhone

Ajustes > Acessibilidade > Movimento > **Reduzir Movimento** desligado.

### Mac

Ajustes > Acessibilidade > Monitor > **Reduzir movimento** desligado.

### Depois de mudar

- Recarregue a página (F5). Se continuar parada, feche e abra o navegador.
- A opção vale para o sistema todo, não só para HTML: ela também controla as animações de janelas e menus.
- Não deixa o PC mais lento. A animação roda na placa de vídeo, com custo desprezível. Só em máquinas bem antigas pode haver uma leve engasgada ao abrir janelas.

## Observação da conversão

O HTML tinha uma demonstração animada em CSS do auto-pan com pulse. O texto, os códigos, a tabela-resumo e o prompt pronto vieram completos; só a animação de exemplo não vem para o Markdown.

## Relacionadas

- [[Vocabulário de interface para pedir melhor à IA]] — guia geral de termos de interface para prompts
- [[Índice — Mercado, Venda STL e Técnica]] — índice das frentes
