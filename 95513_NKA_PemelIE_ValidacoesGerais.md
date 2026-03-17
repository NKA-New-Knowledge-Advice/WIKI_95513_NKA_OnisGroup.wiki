# 🆕 UiFichaArtigos — AntesDeCriar

**Localização:** `Ui\UiFichaArtigos.cs`

### 🎯 Objetivo
Garantir que existe um texto de ajuda (placeholder) no código do artigo ao criar um novo registo, orientando o utilizador.

### ⚙️ Comportamento
* Se o código do Artigo estiver vazio, a DLL preenche automaticamente com: `"F3 PARA GERAR CÓD. AUTOMATICAMENTE"`.
* **Nota:** Esta ação não cancela a criação, serve apenas como guia visual para o uso da tecla F3 posteriormente.

### ✅ Testes Recomendados
1. Criar novo artigo -> Verificar se o texto de ajuda aparece no campo Código.
2. Criar artigo já com código preenchido -> Garantir que o valor não é alterado.

---
[[⬅️ Voltar ao Índice|Home]]