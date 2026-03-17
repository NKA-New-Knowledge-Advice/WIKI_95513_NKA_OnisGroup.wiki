 public override void DocumentoCopiado(string ModuloDestino, dynamic ObjectoDestino, ExtensibilityEventArgs e)
 {

     try
     {
         double PrecoLiquido = 0;
         double Quantidade = 0;
         string strSQL;
         StdBE100.StdBELista objLista = new StdBE100.StdBELista();
         string IDLinhaDocOrigem;
         VndBE100.VndBEDocumentoVenda objVendaDestino;
         CmpBE100.CmpBEDocumentoCompra objCompraDestino;
         IntBE100.IntBEDocumentoInterno objStocksDestino;

         double puorig = 0;

         if (ModuloDestino == "N")
         {
             objStocksDestino = ObjectoDestino;

             for (int i = 1; i <= ObjectoDestino.Linhas.NumItens; i++)
             {
                 if (objStocksDestino.Linhas.GetEdita(i).TipoLinha != "60")
                 {
                     IDLinhaDocOrigem = objStocksDestino.Linhas.GetEdita(i).IdLinhaOrigemCopia;
                     string strModuloOrigem = _95513_NKA_PemelIE_ValidacoesGerais.Cls.ClsNkaUtils.RetornaModuloDocOrig(BSO, IDLinhaDocOrigem);

                     string TIPODOC = objStocksDestino.Tipodoc;
                     IDLinhaDocOrigem = objStocksDestino.Linhas.GetEdita(i).IdLinhaOrigemCopia;

                     strSQL = "Select precoliquido,quantidade from Linhascompras where id = '" + IDLinhaDocOrigem + "'";
                     StdBE100.StdBELista lista = new StdBE100.StdBELista();
                     lista = this.BSO.Consulta(strSQL);
                     if (!lista.Vazia())
                     {
                         PrecoLiquido = PSO.Utils.FDbl(Math.Abs(lista.Valor("precoliquido")));
                         Quantidade = PSO.Utils.FDbl(Math.Abs(lista.Valor("quantidade")));
                     }

                     objStocksDestino.Linhas.GetEdita(i).PrecUnit = PrecoLiquido / Quantidade;
                 }
             }
         }

     }
     catch (Exception ex)
     {
         throw new Exception("Ocorreu um erro no tratamento da copia de linhas!. \n" + ex.Message);
     }

 }
