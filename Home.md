     
       
![image](https://github.com/Matheus-Vict0r/APP.BtheB/assets/127435388/0f52dfce-d574-4d97-b584-da0cd0ede50d)
                        
                                                            ESTATICA 

Tela inicial de recepção do usuário que contem um botão central que redireciona para a pagina que contará  historia do Beco do Batman e toda sua importância cultural, contendo tambem  três botões na parte inferior, sendo eles:

Localização: direciona para a pagina da localização do beco do Batman 
Home: volta para a pagina inicial 
Galeria de imagens: direciona para a pagina que contem as imagens dos grafites de diversos artistas
|
|
|



TELA DA HISTORIA:


![image](https://github.com/Matheus-Vict0r/APP.BtheB/assets/127435388/3c68ef3a-b22a-47d8-a337-8e02e34c7b5e)


                                                            ESTÁTICA                                                                                        
Tela com uma imagem central e abaixo a historia do beco do batman sua evolução e seu papel na cultura urbana, contendo na parte inferior um botão home que redireciona para a pagina inicial.
|
|
|

TELA DA GALERIA:


![image](https://github.com/Matheus-Vict0r/APP.BtheB/assets/127435388/9c43a7e4-8fc1-4b04-b154-aca0b11d16c1)


                                                            DINÂMICA                                                                                                                  
  Tela de galeria de imagens, com uma coleção diversas dos grafites onde o usuário pode navegar por elas, contendo na parte inferior um botão home que redireciona para a pagina inicial.   
|
|
|


TELA DE LOCALIZAÇÃO:


![image](https://github.com/Matheus-Vict0r/APP.BtheB/assets/127435388/d2ce1a52-32e1-4ebd-9d3a-9845fb40b973)

                                                            DINÂMICA
Tela com um ícone da localização que ao clicar redireciona para um mapa interativo com a localização exata do Beco do Batman, contendo na parte inferior um botão home que redireciona para a página inicial 




WIDGETS das Páginas:



1.	RaisedButton – Esse widget cria um botão com uma elevação quando precionado, ele basicamente é usado pra funções simples e comuns do APP.

dart
RaisedButton(
  onPressed: () {
    // Coloque aqui o código que será executado quando o botão for pressionado
  },
  child: Text('Meu Botão'),
),


Vai Conter ná Página: HOME.




2.	Google_maps_flutter e location – O pacote Google_maps_flutter é uma biblioteca oficial da plataforma google que permite integrar mapas do Google Maps em um aplicativo Flutter.

 O location  fornece acesso aos serviços de localização do dispositivo, com isso é possivel obter a localização atual do dispositivo (laditudi e longitude), monitorar mudanças na localização e solicitar permições de acesso á localização do úsuario


dart
import 'package:flutter/material.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';
import 'package:location/location.dart';

class MapaComLocalizacao extends StatefulWidget {
  @override
  _MapaComLocalizacaoState createState() => _MapaComLocalizacaoState();
}

class _MapaComLocalizacaoState extends State<MapaComLocalizacao> {
  GoogleMapController mapController;
  Location location = new Location();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Mapa com Localização'),
      ),
      body: GoogleMap(
        onMapCreated: (GoogleMapController controller) {
          mapController = controller;
        },
        initialCameraPosition: CameraPosition(
          target: LatLng(0.0, 0.0),
          zoom: 15.0,
        ),
        myLocationEnabled: true,
      ),
    );
  }
}


Vai conter ná Página: Localização.




3.	Image – O widget Image é usado para exibir imagens estáticas, como imagens armazenadas localmente no dispositivo ou carregadas da internet

dart
import 'package:flutter/material.dart';

class ExemploImagem extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Exemplo de Imagem'),
      ),
      body: Center(
        child: Image.asset(
          'assets/imagem_exemplo.png', // Caminho para a imagem no diretório de assets
          width: 200, // Largura da imagem
          height: 200, // Altura da imagem
        ),
      ),
    );
  }
}



Vai conter ná Página: GRAFITES








4.	Image e Container juntos com a Fit -  A imagem dentro do Container é exibida em tela cheia, cobrindo toda a área disponível na tela do dispositivo. A propriedade "fit" da "DecorationImage" é configurada como "BoxFit.cover", o que significa que a imagem será redimensionada de forma proporcional para preencher completamente a área do Container, garantindo que não haja espaços em branco e mantendo a proporção original da image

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


Vai conter ná Página: HOME.






5.	ImageButton - O widget ImageButton no Flutter é uma maneira de criar um botão que exibe uma imagem em vez de texto. Ele permite que você associe uma ação a ser executada quando a imagem do botão é pressionada.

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
            // Ação a ser executada quando o botão for pressionado
            print('Botão de imagem pressionado!');
          },
          child: Image.asset('assets/botao_imagem.png'),
        ),
      ),
    );
  }
} 



Vai conter ná Página: EM TODAS ELAS.





6.	Text – O widget Text no Flutter é utilizado para exibir um texto na interface do aplicativo. Ele permite que você personalize o estilo, tamanho, cor e alinhamento do texto de acordo com as necessidades do design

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


Vai conter ná Página: EM TODAS ELAS.

              



