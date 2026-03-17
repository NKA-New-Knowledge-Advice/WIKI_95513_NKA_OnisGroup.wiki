# UiEditorCopiaLinhas — Documento Copiado

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorCopiaLinhas.cs

### Objetivo
Garantir a integridade dos valores financeiros ao copiar linhas de documentos de Compra para documentos de Stocks (Internos), recalculando o Preço Unitário real com base nos valores originais.

### Funcionalidades e Regras
1. **Identificação do Destino:** A lógica é ativada sempre que o destino da cópia é o módulo de Stocks (ModuloDestino == "N").
2. **Rastreabilidade da Origem:**
   - O sistema percorre as linhas do documento de destino.
   - Para cada linha (exceto tipo 60), identifica o ID da linha de origem (`IdLinhaOrigemCopia`).
3. **Recálculo do Preço Unitário:**
   - Realiza uma consulta direta à tabela `LinhasCompras` para obter o `PrecoLiquido` e a `Quantidade` originais.
   - Calcula o Preço Unitário real através da fórmula: `PrecoLiquido / Quantidade`.
   - Atribui o resultado ao campo `PrecUnit` da linha de stock de destino.

### Detalhes Técnicos
* **Tratamento de Valores:** Utiliza a função `Math.Abs` para garantir que valores negativos (como notas de crédito ou devoluções) não corrompam o cálculo do preço unitário.
* **Segurança:** Inclui um tratamento de erros (`try-catch`) que interrompe o processo e informa o utilizador caso ocorra alguma falha na leitura dos dados de origem.

---
[[Voltar ao Índice|Home]]