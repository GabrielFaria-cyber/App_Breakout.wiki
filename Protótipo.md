# Imagens do Protótipo do aplicativo

## Tela de Navegação do aplicativo

![image](https://github.com/user-attachments/assets/b17cdd9e-272f-4708-8296-bf724f9459b4)

### Descrição da Tela Navegação

Essa vai ser a tela inicial do aplicativo onde terá dois botões que vão servir como um guia para novas telas. Uma imagem feita por nós foi adicionada para "simular" o jogo e logo abaixo dela colocamos dois botões para a navegação dentro do app.



## Tela Tutorial
![image](https://github.com/user-attachments/assets/3e53a8f2-f510-4e20-b4f5-d89c3199d4fc)

### Descrição da Tela Tutorial
Na tela da Tutorial terá uma explicação sobre como funciona as mecânicas do Breakout, para ajudar aqueles que querem saber mais como se joga antes de se divertir.



## Tela Sobre o Jogo

![image](https://github.com/user-attachments/assets/ad80035c-5ebf-4a73-88e5-ef09cdec11b7)

## Descrição da Tela "Sobre o Jogo" 

Dizendo um pouco da história do Breakout com informações de como foi sua criação, seus desenvolvedores, ano de publicação e também o jogo que foi usado  de inspiração.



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
