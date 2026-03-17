# UiEditorInternos — Validação de Linha

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorInternos.cs

### Objetivo
Executar validações em tempo real e automatizar o preenchimento de campos auxiliares (Classe e Especialidade) no momento em que a linha é editada.

### Funcionalidades e Regras
1. **Verificação de Atributos de Imputação:**
   - Valida se a linha tem Projeto/Obra ou Centro de Custo sempre que o documento obriga a essa informação.
2. **Determinação Automática de Classe:**
   - Através do Artigo, identifica a Família e o respetivo atributo cdu_classe.
   - Consulta a tabela GERAL_CLASSE para converter esse atributo no ID interno (ClasseID) e preenche a linha.
3. **Determinação Automática de Especialidade (Sub-Empreitada):**
   - Através da Subfamília do artigo, consulta a tabela SubFamilias para obter a CDU_Especialidade.
   - Mapeia esse valor para o ID correspondente na tabela Geral_Subempreitada (Subempid).
4. **Auto-Preenchimento Funcional:**
   - Tal como no evento Antes de Gravar, replica o Centro de Custo para o campo FuncionalCBL caso este se encontre vazio, permitindo feedback imediato ao utilizador.

---
[[Voltar ao Índice|Home]]