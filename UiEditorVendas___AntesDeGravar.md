# UiEditorVendas — Antes de Gravar

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorVendas.cs

### Objetivo
Validar a presença de dados de imputação de custos e garantir a integridade dos planos funcionais antes da gravação do documento de venda.

### Funcionalidades e Regras
1. **Obrigatoriedade de Obra/Centro de Custo:**
   - Verifica o atributo `CDU_ObrigaObra` na tabela `DocumentosVenda`.
   - Se ativo, valida todas as linhas (exceto tipo 60). Bloqueia a gravação se `IDObra` e `CCustoCBL` estiverem ambos vazios.
2. **Sincronização Contabilística (CBL):**
   - Garante que, se um Centro de Custo estiver preenchido, o campo `FuncionalCBL` (Plano Funcional) herda automaticamente esse valor caso esteja vazio.

### Mensagens ao Utilizador
* "Deve preencher o Projecto/Obra ou Centro de Custo em todas as linhas!" (Interrompe o processo se a validação falhar).

---
[[Voltar ao Índice|Home]]