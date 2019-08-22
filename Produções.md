## Configurações iniciais

### Página
1. Primeiramente, é preciso ir em Painel -> Páginas -> Adicionar nova e criar uma **nova página** chamada "PRODUÇÕES".

## Personalização
### Texto de descrição da página
1. Para adicionar o texto, vá na barra de administrador na página de produções em Personalizar -> Texto descritivo de produções

2. Insira o texto referente à seção.

### Galeria

1. Para adicionar cada vídeo, vá em Painel -> Aparência -> Widgets

2. Arrastar widget, que se encontra a esquerda da página, *"Galeria Produções"* para a caixa a direita com o nome de *"Produções"*
3. Para inserir os dados:

    1. **URL do vídeo:** O vídeo precisa ser do youtube, para copiar a url do mesmo, basta acessar o vídeo no Youtube e na opção *Compartilhar*, selecionar a opção *Incorporar* e copiar a url correspondente.
    2. **Título do vídeo:** Insira o título do vídeo.
    3. **Descrição do vídeo:** Escreva um breve resumo do vídeo (não maior que um parágrafo).
    4. **Concluído:** Salve as alterações.

### Publicações

1. Para adicionar cada publicação, vá em Painel -> Publicações -> Adicionar novo
2. Insira o título na barra de título
3. Escreva o corpo do texto na caixa de texto
4. Para salvar, vá na caixa lateral e pressione o botão *Publicar*
5. Caso queira excluir ou editar, clique novamente em publicações e clique em *Lixeira* para excluir a publicação desejada ou em *Editar* para editar a publicação

## Desenvolvimento

O arquivo referente a estrutura da página está em `LabGrim\page-producoes.php`.

Os customizers utilizados estão em `Labgrim\customizers\customizer-producoes.php`

O arquivo referente a folhas de estilo(CSS) estão em `LabGrim\scss\page-producoes.scss`.

Os arquivos referentes ao JavaScript estão em `LabGrim\js\galeriaCarousel.js` e `LabGrim\js\publicacoesCarousel.js`. A importação dos arquivos para a página e criação do Custom Post Type fica em `LabGrim\functions.php`.

###### *Responsável:* Gabriely Rodrigues