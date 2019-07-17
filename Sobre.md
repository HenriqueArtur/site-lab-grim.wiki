## Configurações iniciais
### Página
1. Primeiramente é preciso ir em Painel -> Páginas -> Adicionar nova e criar uma **nova página** chamada "SOBRE".


## Personalização
### Texto seção "O que é"
1. Para adicionar o texto, vá na barra de administrador na página de sobre em Personalizar -> Texto descritivo do projeto

2. Insira o texto referente à seção.

### Texto seção "Como começou"
1. Para adicionar o texto, vá na barra de administrador na página de sobre em Personalizar -> Texto de como começou

2. Insira o texto referente à seção.

### Pesquisadores
1. Para adicionar os pesquisadores, vá em Painel -> Aparência -> Widgets

2. Arrastar widget, que se encontra a esquerda da página, *"Pesquisador Info"* para a caixa a direita com o nome de *"Sobre"*.

3. Para inserir os dados:
    1. **Tipo de pesquisador:** Selecione o tipo de pesquisador.
    2. **Nome do pesquisador:** Insira o nome do pesquisador.
    3. **Imagem de perfil:** Faça upload do ícone com a imagem do pesquisador correspondente. (É recomendado para uma melhor exibição que a imagem seja vertical)
    4. **Descrição do pesquisador:** Insira um breve resumo sobre o pesquisador.
    5. **Link lattes:** Insira o link para acessar o lattes do pesquisador (não esqueça do *http(s)://*).
    6. **Concluído:** Salve as alterações.

## Desenvolvimento:
O arquivo referente a estrutura da página está em `LabGrim\page-sobre.php`.

Os customizers utilizados estão em `Labgrim\customizers\customizer-sobre.php`

O arquivo referente a folhas de estilo(CSS) estão em `LabGrim\scss\page-sobre.scss`.

Os arquivos referentes ao JavaScript estão em `LabGrim\js\pesquisadoresMenu.js`. A importação dos arquivos para a página fica em `LabGrim\functions.php`.

###### *Responsável:* Gabriely Rodrigues