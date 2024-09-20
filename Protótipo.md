# Imagens do Protótipo do aplicativo

## Tela de Navegação do aplicativo





## Descrição da Tela Inicial

Essa vai ser a tela inicial do aplicativo onde terá dois botões que vão servir como um guia para novas telas. Uma imagem feita por nós foi adicionada para "simular" o jogo e logo abaixo dela colocamos dois botões para a navegação dentro do app.

## Tela Tutorial/Gameplay
![Essa é a tela sobre a gameplay de breakout](https://github.com/Gabriele-sousa/prototipos.elementos/blob/main/gameplay.png)
![image](https://github.com/user-attachments/assets/3e53a8f2-f510-4e20-b4f5-d89c3199d4fc)


## Descrição da Tela Tutorial/Gameplay

Na tela da Gameplay/Tutorial terá uma explicação sobre como funciona as mecanicas do Breakout, para ajudar aqueles que querem saber mais como se joga antes de se divertir. Essa tela foi produzida com uma imagem (a bolinha com os tijolos) feita por nós no paint e adicionamos um texto explicativo. 

![image](https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/a1a0fe07-7dba-4690-95e3-c2ac0e374163)

### Detalhes da tela Tutorial

Título da Página: "Tutorial", exibido na AppBar com estilo definido.

Imagem: Carregada de uma URL específica e exibida no centro da página.

Texto: Contém informações de como funciona as mecânicas do jogo "Breakout".

### Widgets do código

StatelessWidget: Base para a classe Sobre_Page, indicando que a página não mantém estado interno.

Scaffold: Fornece a estrutura básica para a página, incluindo a AppBar e o body.

AppBar: A barra superior que contém o título do aplicativo "Breakout". O título tem um estilo personalizado com texto branco em negrito.

Body: O corpo da tela é centralizado verticalmente e contém uma coluna de elementos, incluindo uma imagem, dois botões e um espaçamento adicional.

Image: Uma imagem é exibida usando o widget Image.network() com uma URL. Esta imagem é carregada da internet.

Column: Organiza os widgets verticalmente.

Padding: Adiciona espaçamento.

Espaçamento: Um widget SizedBox é usado para adicionar um espaço vertical entre os elementos.

## Tela sobre a historia do jogo

![Essa é a tela sobre a historia do jogo](https://github.com/Gabriele-sousa/prototipos.elementos/blob/main/historia.png)
![image](https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/88be44a5-a435-402a-adae-e2420095d1ed)

## Descrição da Tela "Sobre o Jogo" 

Essa tela possui as mesmas propriedades da anterior mudando o conteúdo do "Tutorial" para a história sobre o jogo. Dizendo um pouco de como foi sua criação, seus desenvolvedores, ano de publicação e também o jogo que serviu de inspiração.

![image](https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/af8572b0-78cb-457d-ae77-f6696a067e2f)

### Detalhes da tela Sobre o jogo 

Título da Página: "Sobre o jogo", exibido na AppBar com estilo definido.

Imagem: Carregada de uma URL específica e exibida no centro da página.

Texto: Contém informações históricas sobre o jogo "Breakout".

### Widgets do código

StatelessWidget: Base para a classe Sobre_Page, indicando que a página não mantém estado interno.

Scaffold: Fornece a estrutura básica para a página, incluindo a AppBar e o body.

AppBar: A barra superior que contém o título do aplicativo "Breakout". O título tem um estilo personalizado com texto branco em negrito.

Body: O corpo da tela é centralizado verticalmente e contém uma coluna de elementos, incluindo uma imagem, dois botões e um espaçamento adicional.

Image: Uma imagem é exibida usando o widget Image.network() com uma URL. Esta imagem é carregada da internet.

Column: Organiza os widgets verticalmente.

Padding: Adiciona espaçamento.

Espaçamento: Um widget SizedBox é usado para adicionar um espaço vertical entre os elementos.


## Vídeo de funcionamento do app

https://github.com/GabrielFaria-cyber/prototipos.elementos/assets/127872183/484738d9-cc58-4622-9f42-53a8427fdf25


## Widgets 

Esse são alguns dos widgets que irão ser usados para a criação do projeto.

### App bar

Esse widget é usado como uma aba de consulta para transitar pelo app e nele é possível adicionar outras widget o deixando mais dinâmico.

 No nosso protótipo vamos usar a app bar para colocar o título.

```ruby

Exemplo

  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const [Text](https://api.flutter.dev/flutter/widgets/Text-class.html)('AppBar Demo'),

```
  

### Text
O widget Text permite digitar qualquer caractere para fazer seu app. O texto pode quebrar em várias linhas ou ser exibida na mesma linha, dependendo das restrições de layout.

Exemplo 
```ruby
Container(
	width: 100,
	decoration: BoxDecoration(border: Border,all()),
	child: Text(overflow: TextOverflow.ellipsis, ‘Hello $_name, how are you?’))
```
### Image

Esse é o widget para colocar uma imagem.
 Ela suporta os seguintes formatos: JPG, PNG, GIF, GIF animado, WebP, WebP animado, BMP e WBMP.
Exemplo: 
```ruby
const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
```

![ft breakout guia](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/32b0ff98-6f7a-4a41-a8f2-83d5c4d002c7)
