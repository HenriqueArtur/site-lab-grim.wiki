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

5. Insira o nome da rede, faça upload do ícone, coloque o link para a rede, defina em que ordem o ícone vai aparecer (da esquerda para direita), salve as alterações.
**Atenção:** Máximo de 3 ícones.

6. Vá em Painel -> Easy Icons -> Settings & Instructions e defina: *Icon Width = 50px, Icon Height = 50px, Icon Margin = 10px, Icon Display = Horizontally, Icon Alignment = Left* e salve as alterações.

## Como personalizar:
### Páginas
Para personalizar o menu precisa ir em Painel -> Aparência -> Menus selecionar o menu "Main Menu" e editar usando as configurações disponíveis na esquerda.

### Ícones de redes sociais
Para personalizar, precisa ir em Painel -> Easy Icons -> Settings & Instructions para alterar o estilo dos ícones, já para inserir novos ou apagar vá em Painel -> Easy Social Icons -> All Icons.

## Desenvolvimento:
As modificações nas folhas de estilos devem ser feitas em `LabGrim\scss\header.scss`.
As redes sociais fica por conta do plugin *Easy Social Icons*, portanto, não há o que mexer.

###### *Responsável:* Henrique Artur