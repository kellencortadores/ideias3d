---
titulo: "Guia Definitivo: Como Exibir Miniaturas de G-code no Windows"
tipo: guia
frente: tecnica
tags:
  - tecnica
  - impressao-3d
  - gcode
  - windows
  - guia
criado: 2026-12-24
atualizado: 2026-12-24
origem: "arquivo HTML convertido em 2026-12-24 (Para_ativar_thumbnail_do_Gcode.html)"
arquivo_original: "Para_ativar_thumbnail_do_Gcode.html"
---

# 🖨️ Guia Definitivo: Como Exibir Miniaturas de G-code no Windows

**Pré-requisito:** Certifique-se de que o seu fatiador (PrusaSlicer, OrcaSlicer, etc.) está configurado para **embutir a miniatura** no arquivo G-code. *(No PrusaSlicer: Configurações da Impressora > Geral > Firmware > Miniaturas).*

## 1. Instalar o PowerToys (Via PowerShell)

O PowerToys ajuda o Windows a entender melhor os arquivos 3D e G-code. Abra o PowerShell (não precisa ser como administrador) e execute o comando abaixo:

```
winget install Microsoft.PowerToys -s winget
```

*Aguarde a instalação terminar. O WinGet já vem instalado nativamente em versões recentes do Windows 10 e 11.*

## 2. Reiniciar o Computador

Após a instalação terminar, **reinicie o PC**. Isso é essencial para que o Windows carregue os novos complementos do Explorador de Arquivos corretamente.

## 3. "Acordar" o Windows Explorer

Abra a pasta onde estão seus arquivos `.gcode`. Se as miniaturas não aparecerem de imediato:

- Pressione **F5** no teclado para atualizar a pasta.
- Se ainda estiverem como "folha em branco", mude o modo de exibição no canto superior direito do Explorer para **"Detalhes"** e depois volte para **"Ícones Grandes"**.

O Windows vai forçar a leitura das imagens que já estão embutidas nos arquivos.

## 4. Extra: Painel de Visualização (Opcional)

Se quiser ver a imagem em tamanho maior, clique em **"Exibir" > "Painel de Visualização"** no topo do Explorador de Arquivos e clique no arquivo `.gcode`. O PowerToys vai exibir a miniatura no lado direito da tela.

---

**Nota:** Não é necessário instalar o Chocolatey para este processo. O comando `winget` resolve tudo de forma nativa e mais limpa.

## Relacionadas

- [[Índice — Mercado, Venda STL e Técnica]] — índice das frentes — frente Técnica
