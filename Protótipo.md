Widgets 

App bar

Esse widget é usado como uma aba de consulta para transitar pelo app e nele é possível adicionar outras widget o deixando mais dinâmico.

 No nosso protótipo vamos usar a app bar para colocar o título.

```ruby

Exemplo

  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const [Text](https://api.flutter.dev/flutter/widgets/Text-class.html)('AppBar Demo'),

```
  

Text
O widget Text permite digitar qualquer caractere para fazer seu app. O texto pode quebrar em várias linhas ou ser exibida na mesma linha, dependendo das restrições de layout.

Exemplo 

Container(
	width: 100,
	decoration: BoxDecoration(border: Border,all()),
	child: Text(overflow: TextOverflow.ellipsis, ‘Hello $_name, how are you?’))

Image