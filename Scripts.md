# Código da Tela de Navegação

![image](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/2d8358ad-4a9c-4b86-95c4-8f28197b562e)
![image](https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/8bb609cd-ae4b-4bc6-b447-80ef270c152f)

## Detalhamento do código

Import: O código começa importando as bibliotecas necessárias para o Flutter, bem como duas páginas personalizadas (sobre_page.dart e tutorial_page.dart).

Função main(): A função main() é o ponto de entrada do aplicativo. Nela, runApp() é chamada com um objeto GameApp(), que é a classe principal do aplicativo.

Class GameApp: Esta classe é uma subclasse de StatelessWidget e é responsável por configurar o tema do aplicativo e definir a tela inicial. No método build(), um MaterialApp é retornado com um tema personalizado (themeData) e a tela inicial definida como GameHomeScreen().

Class GameHomeScreen: Esta classe também é uma subclasse de StatelessWidget e representa a tela inicial do aplicativo. No método build(), um Scaffold é retornado, que define a estrutura básica da tela, incluindo um AppBar e o corpo da tela.

### Widgets usados

AppBar: A barra superior que contém o título do aplicativo "Breakout". O título tem um estilo personalizado com texto branco em negrito.

Body: O corpo da tela é centralizado verticalmente e contém uma coluna de elementos, incluindo uma imagem, dois botões e um espaçamento adicional.

Image: Uma imagem é exibida usando o widget Image.network() com uma URL. Esta imagem é carregada da internet.

Botões: Dois botões são exibidos, "Tutorial" e "Sobre o Jogo", cada um dentro de um ElevatedButton e OutlinedButton, respectivamente. Ambos os botões têm estilo personalizado, incluindo cor, tamanho, peso da fonte e ação de navegação quando pressionados. Quando um botão é pressionado, uma nova página é aberta usando Navigator.push() com base na página correspondente importada no início do código.

Espaçamento: Um widget SizedBox é usado para adicionar um espaço vertical entre os elementos.


# Código da Tela "Tutorial", "Sobre o Jogo" e "Sinopse do Jogo"
![image](https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/a1a0fe07-7dba-4690-95e3-c2ac0e374163)

### Essas telas possem as mesmas propriedades apenas mudando o seu conteúdo 

## Detalhes da Tela "Tutorial", "Sobre o Jogo" e "Sinopse do Jogo"

Título da Página: "Tutorial", "Sobre o Jogo", "Sinopse do Jogo". Exibido na AppBar com estilo definido.

Imagem: Carregada de uma URL específica e exibida no centro da página.

Texto: Contém informações de como funciona as mecânicas, sobre a história e a sinopse do jogo "Breakout"

### Widgets usados

StatelessWidget: Base para a classe Sobre_Page, indicando que a página não mantém estado interno.

Scaffold: Fornece a estrutura básica para a página, incluindo a AppBar e o body.

AppBar: A barra superior que contém o título do aplicativo "Breakout". O título tem um estilo personalizado com texto branco em negrito.

Body: O corpo da tela é centralizado verticalmente e contém uma coluna de elementos, incluindo uma imagem, dois botões e um espaçamento adicional.

Image: Uma imagem é exibida usando o widget Image.network() com uma URL. Esta imagem é carregada da internet.

Column: Organiza os widgets verticalmente.

Padding: Adiciona espaçamento.

Espaçamento: Um widget SizedBox é usado para adicionar um espaço vertical entre os elementos.

# Widgets 

Esse são alguns dos widgets que foram usados para a criação do projeto.

## App bar

Esse widget é usado como uma aba de consulta para transitar pelo app e nele é possível adicionar outras widget o deixando mais dinâmico.

No nosso protótipo vamos usar a app bar para colocar o título.

```ruby

Exemplo

  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const [Text](https://api.flutter.dev/flutter/widgets/Text-class.html)('AppBar Demo'),

```
  

## Text
O widget Text permite digitar qualquer caractere para fazer seu app. O texto pode quebrar em várias linhas ou ser exibida na mesma linha, dependendo das restrições de layout.

Exemplo 
```ruby
Container(
	width: 100,
	decoration: BoxDecoration(border: Border,all()),
	child: Text(overflow: TextOverflow.ellipsis, ‘Hello $_name, how are you?’))
```
## Image

Esse é o widget para colocar uma imagem.
 Ela suporta os seguintes formatos: JPG, PNG, GIF, GIF animado, WebP, WebP animado, BMP e WBMP.
Exemplo: 
```ruby
const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
```

![ft breakout guia](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/32b0ff98-6f7a-4a41-a8f2-83d5c4d002c7)