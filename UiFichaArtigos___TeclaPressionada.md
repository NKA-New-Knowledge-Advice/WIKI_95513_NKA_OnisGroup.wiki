# UiFichaArtigos — Tecla Pressionada (F3)

**Localização:** 95513_NKA_PemelIE_ValidacoesGerais / Ui / UiFichaArtigos.cs

### Objetivo
Acionar o motor de geração de códigos automáticos da NKA através de um atalho de teclado.

### Funcionalidades e Regras
1. **Atalho F3:**
   - Ao pressionar a tecla F3, o sistema invoca a classe utilitária `ClsNkaUtils.geraCodArtigo`.
   - O código é gerado com base na Família e Subfamília selecionadas.

### Notas de Utilização
* **Importante:** O utilizador deve preencher primeiro a Família e Subfamília. 
* **Comportamento do Foco:** Recomenda-se que, após gerar o código, o utilizador coloque o cursor no campo Descrição. Se o cursor permanecer ou reentrar no campo Código, o ERP pode limpar o valor gerado ao validar a saída do campo.

---
[[Voltar ao Índice|Home]]