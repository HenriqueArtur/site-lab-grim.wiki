## Configurações iniciais
### Páginas
1. Primeiramente é preciso ir em Painel -> Aparência -> Menus e criar um **novo menu** ("Main Menu" por exemplo).

2. Agora marque as opções *"Adicionar novas páginas de nível superior automaticamente"* e *"Main Menu"*.

3. Na coluna ao lado esquerdo, selecione as opções **"PRODUÇÕES", "AÇÕES", "NOTÍCIAS", "AGENDA", "SOBRE"**.

### Ícones de redes sociais
1. Verifique se o plugin *Easy Social Icons* está instalado, Caso não esteja, siga o passo a passo das [Configuraçõe Iniciais](https://github.com/PassaroRoxo/site-lab-grim/wiki/Configura%C3%A7%C3%B5es-Iniciais) de instalação do plugin.

2. Para configurar os ícones das **redes sociais** deve ir em Painel -> Aparência -> Widgets

3. Arrastar widget, que se encontra a esquerda da página, *"Easy Social Icons"* para a caixa a direita com o nome de *"Social Menu"*.

4. Agora vá em Painel -> Easy Social Icons -> Add New.

5. Para inserir as redes:
    1. **Title:** Insira o nome da rede.
    2. **Icon:** Faça upload do ícone da rede.
    3. **URL:** Insira o link para a rede (não esqueça do *http(s)://*).
    4. **Sort Order:** Defina em que ordem o ícone vai aparecer (da esquerda para direita, 1 para mais a esquerda).
    5. **Target:** Marque a opção *"Open new window"*.
    6. **Salvar Alterações:** Salve as alterações.

* **Atenção:** Máximo de 2 redes.

6. Vá em Painel -> Easy Icons -> Settings & Instructions e defina:
    1. **Icon Width =** 50px.
    2. **Icon Height =** 50px.
    3. **Icon Margin =** 10px.
    4. **Icon Display =** Horizontally.
    5. **Icon Alignment =** Left.
    6. **Salve** as alterações.

## Como personalizar:
### Páginas
Para personalizar o menu precisa ir em Painel -> Aparência -> Menus selecionar o menu "Main Menu" e editar usando as configurações disponíveis na esquerda.

### Ícones de redes sociais
Para personalizar, precisa ir em Painel -> Easy Icons -> Settings & Instructions para alterar o estilo dos ícones, já para inserir novos ou apagar vá em Painel -> Easy Social Icons -> All Icons.

## Desenvolvimento:
O arquivo referente a estrutura da página está em `LabGrim\index.php`.

O arquivo referente a folhas de estilo(CSS) estão em `LabGrim\scss\header.scss`.

Os arquivos referentes as funções JavaScrip estão em `LabGrim\js\responsiveHeader.js` e `LabGrim\js\sandwichMenu.js` e são utilizados em `LabGrim\js\scripts.js`. A importação dos arquivos para a página fica em `LabGrim\functions.php`.

As redes sociais fica por conta do plugin *Easy Social Icons*, portanto, não há o que mexer.

###### *Responsável:* Henrique Artur