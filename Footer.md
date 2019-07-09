## Configurações iniciais
Para as configurações iniciais do "Footer" deve ir em Painel -> Aparência -> Personalizar. Depois que a a página de personalização carregar procure por *"Rodapé"* do lado esquerdo da tela. Na ordem, de cima para baixo, devem ser adicionado:
1. Primeira linha do Endereço. *(ex. Campus do Pici, ICA - Av. Mister Hall, s/n - Pici,)*
2. Segunda linha do Endereço. *(ex. Fortaleza - CE, 60455-760 | grim.ufc@gmail.com)*
3. Imagem com a *logo* da UFC.
4. URL para o *site* da UFC.
5. Imagem com o *logo* do ICA.
6. URL para o *site* do ICA.
7. Imagem com o *logo* do Instituto UFC Virtual.
8. URL para o *site* do Instituto UFC Virtual.

Após feito esse passo clique em **Publicar**.

## Como personalizar:
Para personalizar, siga os mesmo passos das configurações iniciais.

## Desenvolvimento:
O arquivo referente a estrutura da página está em `LabGrim\footer.php`.

O arquivo referente a folhas de estilo(CSS) estão em `LabGrim\scss\footer.scss`.

O arquivo referente ao JavaScript está em `LabGrim\js\responsiveFooter.js` que é utilizado em `LabGrim\js\scripts.js`. A importação dos arquivos para a página fica em `LabGrim\functions.php`.

A customização do "footer" foi feita com customizer do WordPress e os arquivos se encontram em `LabGrim\customizers\customizer-footer.php`, esse arquivo foi inicializado em `LabGrim\functions.php`.

###### *Responsável:* Henrique Artur