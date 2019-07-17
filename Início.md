## Configurações iniciais
Para as configurações iniciais da página "Inicio" deve ir em Painel -> Aparência -> Widgtes.
1. Arraste o widget *".Lab Grim Home"* para a seção *"Home"*.
2. Insira o nome da Logo (ex. Lab Grim Logo).
3. Escolha um vídeo que irá ficar em loop como Background. **ATENÇÃO:** tamanho do arquivo máx *2mb*.
4. Escolha a imagem da logo que irá aparecer no cento do Inicial.
5. **Salve**.

## Como personalizar:
Para personalizar, siga os mesmo passos das configurações iniciais.

## Desenvolvimento:
O arquivo referente a estrutura da página está em `LabGrim\index.php`.

O arquivo referente a folhas de estilo(CSS) está em `LabGrim\scss\home.scss`.

O arquivo referente a criação do Widget estão em `LabGrim\widgets\widget-home.php`. A importação dos arquivos para o widget fica em `LabGrim\functions.php`.

O arquivo referente ao JavaScript está em `LabGrim\js\responsiveHome.js` que é utilizado em `LabGrim\js\scripts.js`. A importação dos arquivos para a página fica em `LabGrim\functions.php`.

###### *Responsável:* Henrique Artur