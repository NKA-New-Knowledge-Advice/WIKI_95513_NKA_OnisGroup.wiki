# UiFichaArtigos — Antes de Gravar

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiFichaArtigos.cs

### Objetivo
Validar se o código do artigo segue as regras de geração automática e se os campos estruturais (Família/Subfamília) estão preenchidos antes de permitir a criação no ERP.

### Funcionalidades e Regras
1. **Validação de Novos Artigos:** Esta lógica apenas é aplicada se o artigo ainda não existir na base de dados.
2. **Obrigatoriedade de Estrutura:**
   - Bloqueia a gravação se a Família ou Subfamília não estiverem preenchidas.
3. **Controlo de Codificação:**
   - Impede que o artigo seja gravado com o texto de instrução ("F3 PARA GERAR...").
   - Valida se o código introduzido manualmente corresponde ao código que seria gerado pela função `geraCodArtigo`. Se houver discrepância, obriga o utilizador a usar a tecla F3 para garantir a integridade da numeração.

### Mensagens ao Utilizador
* "Deve preencher a Familia e Subfamília do Artigo."
* "Deve gerar o código de artigo com a tecla F3."

---
[[Voltar ao Índice|Home]]