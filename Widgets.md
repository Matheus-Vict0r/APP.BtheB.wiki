WIDGETS das Páginas:


1. BackgroundColor: define a cor de fundo das telas do aplicativo.
```
import 'package:flutter/material.dart';
void main() => runApp(new MyApp());
class MyApp extends StatelessWidget {
  @override
    Widget build(BuildContext context) {
 
      return new MaterialApp(
        title: 'Testing',
        home: new Scaffold(
        //Here you can set what ever background color you need.
          backgroundColor: Colors.white,
        ),
      );
    }
}
```

2. Child: utilizado para definir um único widget como "filho" de um widget "pai".
```
Widget meuLayoutWidget() {
      return Row(
        children: [
          Icon(Icons.home),
          Icon(Icons.access_time),
          Icon(Icons.account_balance),
          Icon(Icons.add_a_photo),
        ],
      );
    }
```

3. Children: utilizado para definir uma lista de widgets.
```
Widget meuLayoutWidget() {
      return Column(
        children: [
          Icon(Icons.home),
          Icon(Icons.access_time),
          Icon(Icons.account_balance),
          Icon(Icons.add_a_photo),
        ],
      );
    }
```

4. Image e Container juntos com a Fit -  A imagem dentro do Container é exibida em tela cheia, cobrindo toda a área disponível na tela do dispositivo. A propriedade "fit" da "DecorationImage" é configurada como "BoxFit.cover", o que significa que a imagem será redimensionada de forma proporcional para preencher completamente a área do Container, garantindo que não haja espaços em branco e mantendo a proporção original da image
```
dart

import 'package:flutter/material.dart';


class ImagemTelaCheia extends StatelessWidget {

  @override

  Widget build(BuildContext context) {

    return Scaffold(

      body: Container(

        decoration: BoxDecoration(

          image: DecorationImage(

            image: AssetImage('assets/imagem_tela_cheia.jpg'), // Caminho para a imagem no diretório de assets
            fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
          ),

        ),

      ),

    );

  }

}
```

Vai conter na Página: HOME.




5. ImageButton - O widget ImageButton no Flutter é uma maneira de criar um botão que exibe uma imagem em vez de texto. Ele permite que você associe uma ação a ser executada quando a imagem do botão é pressionada.
```
dart

import 'package:flutter/material.dart';


class ImageButtonExample extends StatelessWidget {

  @override

  Widget build(BuildContext context) {

    return Scaffold(

      appBar: AppBar(

        title: Text('Exemplo de ImageButton'),

      ),

      body: Center(

        child: ImageButton(

          onPressed: () {

            // Acao a ser executada quando o botão for pressionado
            print('Botão de imagem pressionado!');
          },

          child: Image.asset('assets/botao_imagem.png'),

        ),

      ),

    );

  }

} 


```
Vai conter na Página: EM TODAS ELAS.



6. Text – O widget Text no Flutter é utilizado para exibir um texto na interface do aplicativo. Ele permite que você personalize o estilo, tamanho, cor e alinhamento do texto de acordo com as necessidades do design
```
dart

import 'package:flutter/material.dart';


class TextExample extends StatelessWidget {

  @override

  Widget build(BuildContext context) {

    return Scaffold(

      appBar: AppBar(

        title: Text('Exemplo de Texto'),

      ),

      body: Center(

        child: Text(

          'Olá, mundo!',

          style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),

        ),

      ),

    );

  }

}
```
Vai conter na Página: EM TODAS ELAS.


7. ButtonStyle: define o estilo de um botão, determinando sua cor, borda etc.
```
ElevatedButton(
                  onPressed: () {
                    // Add your onPressed code here!
                  },
                  child: Text("Login"),
                  style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all<Color>(
                          AppColors.SecondaryColor),
                      foregroundColor: MaterialStateProperty.all<Color>(
                          AppColors.PrimaryColor))),
```

8. BottomNavigation: barra de navegação na parte inferior da tela, usada para ir de uma tela/ secao para outra.\
```      
const BottomNavigationBarItem({  
    @required this.icon,  
    this.title,  
    Widget activeIcon,  
    this.backgroundColor,  
  })   
```

9. MainAligment: utilizado para alinhar os widget "filhos" em relação ao eixo do widget "pai".
```
Align(
  alignment: Alignment.centerRight,
  child: Text("widget"),
)
```
10. IconButton: botão em formato de ícone, podendo adicionar funções para ele ao ser pressionado.
```
IconButton(
  icon: const Icon(Icons.favorite, size: 72),
  onPressed: () {
    // ...
  },
),
```
11. Icon: exibe um ícone na aplicação, comumente um ícone importado por quem está desenvolvendo a aplicação.
```
const Row(
  mainAxisAlignment: MainAxisAlignment.spaceAround,
  children: <Widget>[
    Icon(
      Icons.favorite,
      color: Colors.pink,
      size: 24.0,
      semanticLabel: 'Text to announce in accessibility modes',
    ),
  ],
)
```

12. Launch: botão utilizado juntamente com a função de levar para site externo, com o comando Launch.  
  
```
  SizedBox(height: 60, width: 10,), 
    ElevatedButton(
      child: Text('Instagram do Beco'),
      onPressed: () {
       
         launch('https://www.instagram.com/becodobatman.oficial/');
      },
    )
```