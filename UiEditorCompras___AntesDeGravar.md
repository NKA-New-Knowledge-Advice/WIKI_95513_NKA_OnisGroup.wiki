# UiEditorCompras — Antes de Gravar

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorCompras.cs

### Objetivo
Validar regras de integridade de dados (Obras, Observações, Stocks e Armazéns) antes de permitir a gravação do documento de compra.

### Funcionalidades e Regras
1. **Obrigatoriedade de Obra ou Centro de Custo:** Se o tipo de documento tiver CDU_ObrigaObra ativo, valida se todas as linhas (exceto tipo 60) têm IDObra ou CCustoCBL preenchidos.
2. **Observações Obrigatórias:** Se CDU_ObrigaOBS estiver ativo e o documento estiver em Modo Edição, obriga o preenchimento das Observações (motivo da regravação).
3. **Controlo de Stock por Tipo de Documento:**
   - CNE: Bloqueia se existirem artigos que não movimentam stock.
   - CNES: Bloqueia se existirem artigos que movimentam stock.
4. **Validação de Armazém Sugestão:** Para documentos (exceto CNE), valida se o armazém da linha coincide com o ArmazemSugestao definido na série.

### Mensagens ao Utilizador
* "Deve preencher o Projecto/Obra ou Centro de Custo em todas as linhas!"
* "O documento encontra-se em edição, deverá indicar nas observações o motivo da sua regravação."
* "O armazem da linha é obrigatório que seja o armazém sugestão..."

---
[[Voltar ao Índice|Home]]