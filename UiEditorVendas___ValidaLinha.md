# UiEditorVendas — Validação de Linha

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorVendas.cs

### Objetivo
Automatizar a classificação técnica das linhas (Classe e Especialidade) e sincronizar dados funcionais em tempo real durante a edição.

### Funcionalidades e Regras
1. **Classificação Automática (Lookups):**
   - Com base no artigo da linha, o sistema busca a **Família** e o atributo `cdu_classe`.
   - Mapeia o `ClasseID` através da tabela `GERAL_CLASSE`.
   - Com base na **Subfamília**, busca a `CDU_Especialidade` e mapeia para o `Subempid` na tabela `Geral_Subempreitada`.
2. **Preenchimento de Função:**
   - Replica automaticamente o valor do Centro de Custo para o campo `FuncionalCBL`.

### Alertas de Erro
* Avisa o utilizador caso os códigos de Classe ou Especialidade configurados nas Famílias/Subfamílias não existam nas tabelas de mapeamento geral.

---
[[Voltar ao Índice|Home]]