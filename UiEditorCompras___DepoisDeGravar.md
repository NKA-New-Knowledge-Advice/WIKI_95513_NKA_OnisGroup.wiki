# UiEditorCompras — Depois de Gravar

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorCompras.cs

### Objetivo
Automatizar a criação de documentos internos de stock (SSO) com base na gravação de documentos de compra específicos.

### Funcionalidades e Regras
1. **Geração Automática de SSO:** Ativado se o atributo CDU_GeraDocumentoSaida estiver ativo no Tipo de Documento de compra.
2. **Condição de Disparo:** A geração ocorre apenas na criação do documento (Modo Edição == False).
3. **Mapeamento de Dados:**
   - Cria Documento Interno usando a série definida em CDU_SerieInternoAGerar.
   - Copia Artigo, Quantidade, Armazém, Projeto/Obra e Categoria.
   - Cálculo de Preço Unitário: Preço Líquido somado aos Custos Adicionais de Rateio.
4. **Rastreabilidade:** Grava o ID da linha de origem para manter a ligação entre documentos.

### Notas de Suporte
* Caso o utilizador edite um documento já existente, o sistema avisa que qualquer alteração deve ser replicada manualmente no documento de stock.

---
[[Voltar ao Índice|Home]]