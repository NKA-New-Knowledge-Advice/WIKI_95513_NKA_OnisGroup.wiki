# UiEditorInternos — Antes de Gravar

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorInternos.cs

### Objetivo
Assegurar que os documentos de stock contêm a informação necessária de imputação de custos (Obra ou Centro de Custo) e garantir a consistência dos planos funcionais antes da gravação.

### Funcionalidades e Regras
1. **Obrigatoriedade de Imputação:** - Se o atributo CDU_ObrigaObra estiver ativo no tipo de documento, o sistema valida todas as linhas (exceto tipo 60).
   - Bloqueia a gravação se existir alguma linha sem IDObra E sem CCustoCBL preenchidos.
2. **Sincronização de Plano Funcional:**
   - Para todas as linhas com Centro de Custo (CCustoCBL) preenchido, o sistema valida se o campo FuncionalCBL está vazio.
   - Caso esteja vazio, preenche automaticamente o FuncionalCBL com o valor do Centro de Custo.

### Mensagens ao Utilizador
* "Deve preencher o Projecto/Obra ou Centro de Custo em todas as linhas!" (Interrompe a gravação se Cancel = True).

---
[[Voltar ao Índice|Home]]