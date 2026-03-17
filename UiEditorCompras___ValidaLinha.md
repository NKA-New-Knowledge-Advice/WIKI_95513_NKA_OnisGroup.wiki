# UiEditorCompras — Validação de Linha

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorCompras.cs

### Objetivo
Enriquecer os dados da linha em tempo real, preenchendo campos contabilísticos e de projeto com base nos atributos do artigo.

### Funcionalidades e Regras
1. **Mapeamento de Classe de Atividade:** Obtém a ClasseID através da consulta à tabela GERAL_CLASSE, usando o atributo cdu_classe da Família do artigo.
2. **Mapeamento de Sub-Empreitada:** Obtém o ID da Sub-Empreitada através da tabela Geral_Subempreitada, usando a Especialidade definida na Subfamília do artigo.
3. **Replicação CBL:** Sempre que o Centro de Custo (CCustoCBL) é preenchido, o valor é automaticamente copiado para o Plano Funcional (FuncionalCBL).

---
[[Voltar ao Índice|Home]]