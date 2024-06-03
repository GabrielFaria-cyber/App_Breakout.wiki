## Imagens do Protótipo do aplicativo

### Tela inicial do aplicativo

![Essa é a tela de inicio do aplicativo](https://github.com/Gabriele-sousa/prototipos.elementos/blob/main/inicio.png) 
![image](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/9cfc3894-7ead-49d4-bcc6-7331e8e7ac27)

<br>
Essa vai ser a tela inicial do aplicativo onde terá dois botão que guia para novas telas. Adicionamos uma imagem feita por nós para "simular" o jogo e logo abaixo dela colocamos dois botões para a navegação dentro do app.
<br>
<br>
![image](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/2d8358ad-4a9c-4b86-95c4-8f28197b562e)
![image](https://github.com/Gabriele-sousa/prototipos.elementos/assets/127872183/4153911e-2c0e-4a6d-b8f4-c88c9e2b9152)
<br>

### Tela sobre a Gameplay
![Essa é a tela sobre a gameplay de breakout](https://github.com/Gabriele-sousa/prototipos.elementos/blob/main/gameplay.png)

### Tela sobre a historia do jogo
![Essa é a tela sobre a historia do jogo](https://github.com/Gabriele-sousa/prototipos.elementos/blob/main/historia.png)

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
