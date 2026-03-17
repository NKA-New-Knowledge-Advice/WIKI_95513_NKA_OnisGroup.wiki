# UiEditorVendas — Artigo Identificado

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiEditorVendas.cs

### Objetivo
Executar cálculos automáticos de peso e sugestão de preços com base no Preço de Custo Médio (PCM) no momento da seleção do artigo.

### Funcionalidades e Regras
1. **Gestão de Pesos (Exclusivo Empresa PEMEL):**
   - Ao identificar o artigo, o sistema lê o atributo `CDU_Peso` da ficha do artigo e preenche o campo de utilizador correspondente na linha.
2. **Sugestão de Preço por Custo Médio (PCM):**
   - Verifica se o tipo de documento tem o atributo `cdu_pcm = 1` ativo.
   - Caso positivo, consulta a vista `V_INV_ResumoArtigo` para obter o `PCMMBase` (Preço de Custo Médio) e substitui o preço unitário da linha por este valor.

---
[[Voltar ao Índice|Home]]