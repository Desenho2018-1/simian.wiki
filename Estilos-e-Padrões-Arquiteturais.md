| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury| 10/06 |
| Álax Alves | 11/06 |
| Matheus Joranhezon | 13/06 |
| Josué Nascimento| 17/06 |
| Pablo Diego | 17/06 |

# Introdução

No início da sua produção, jogos digitais possuíam códigos muitos específicos, tanto em relação ao jogo em si, quanto ao _hardware_ que ele era especificamente fabricado para rodar. Atualmente, o mercado de jogos possui rendimentos anuais que giram em torno de bilhões de dólares. Graças ao avanço do mercado, os jogos atuais muitas vezes são desenvolvidos para diversas plataformas diferentes, sejam elas: computadores, vídeo games ou até mesmo celulares. Dessa forma, é fundamental a reutilização em diferentes níveis durante o projeto como um todo, e assim, cria-se a necessidade para o estudo de arquitetura de software voltada para jogos.

A maioria dos jogos, sejam eles de duas ou três dimensões, são caracterizados dentro da ciência da computação como "soft real-time interactive agent-based computer simulations". Ou seja, são aproximações e simplificações da realidade, baseadas em interações entre agentes, que são os diferentes componentes do jogo, como: personagens, veículos, objetos, etc. Por ter essa proximidade com a realidade, isso faz com que jogos sejam em sua maioria implementados por meio de linguagens orientadas à objetos.


# Qual é o significado de game engine?

A partir dos meados de 1990, os jogos desenvolvedores começaram a separar o core do sistema, a parte de colisões, renderização de gráficos, sistemas de áudio, da outra parte específica que contém as artes, os mundos de jogos, e regras que definem a experiência do jogador. Assim, percebeu-se a possibilidade de reutilizar algumas partes para o desenvolvimento de novos jogos.

Dessa forma, uma _game engine_ pode ser definida como um software que pode ser utilizado como alicerce para vários jogos diferentes sem nenhuma maior modificação. Como seria impossível criar uma _game engine_ capaz de ser reutilizada para todos os tipos de jogos existentes, elas costumam ser específicas, sejam para tipos de hardware, com por exemplo para jogos mobile, ou seja para tipos de jogos, como para RPG, ou jogos 3D.

No caso particular do nosso projeto **simian**, estamos implementando uma _game engine_ para jogos de duas dimensões (2D) em computadores (Windows, Linux e Mac OS).

# Estilos arquiteturais evidenciados no projeto Simian

## Orientado a eventos

Na biblioteca utilizada no projeto como base na construção do nosso projeto, [pygame](https://www.pygame.org/news), existe preocupação com a gerência de eventos, pois durante a execução de jogos, são as ações do jogador que vão ditar o que ocorrerá. Existem os seguintes tipos de eventos:

```
QUIT             none
ACTIVEEVENT      gain, state
KEYDOWN          unicode, key, mod
KEYUP            key, mod
MOUSEMOTION      pos, rel, buttons
MOUSEBUTTONUP    pos, button
MOUSEBUTTONDOWN  pos, button
JOYAXISMOTION    joy, axis, value
JOYBALLMOTION    joy, ball, rel
JOYHATMOTION     joy, hat, value
JOYBUTTONUP      joy, button
JOYBUTTONDOWN    joy, button
VIDEORESIZE      size, w, h
VIDEOEXPOSE      none
USEREVENT        code
```

Para lidar com esses eventos, existe o módulo [pygame.event](https://www.pygame.org/docs/ref/event.html). Subsistemas devem avisar ao módulo pygame.event que desejam se subscrever para eventos específicos. Basicamente, podemos dizer que a Pygame Event seria uma classe que conterá informações sobre algum evento que aconteceu no passado, de modo que esses eventos serão guardados em uma fila, assim você pode facilmente remover e adicionar eventos. Fica fácil ver que essa classe é implementada usando o padrão de projeto _Observer_. 

## N-camadas

A organização da _game engine_ desenvolvida pode ser abstraída para camadas, cada uma provendo serviços necessários para o funcionamento da camada superior.  

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/Desenho2018-1/simian/img/LayerDiagram.png" width="300">
</p>

Dentro do Simian temos algumas camadas que fornecem e abstraem o funcionamento da camada inferior.  
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/Desenho2018-1/simian/img/LayerDiagram2.png">
</p>

Cada camada será explicada abaixo da imagem seguindo a ordem bottom-up.

### SDL - Biblioteca Simple DirectMedia Layer

O SDL é uma biblioteca escrita em C voltada para aplicações em C++ e Objective C provendo uma abstração de camada de hardware para componentes de multimídia. Ela provê suporte para operações com pixels 2D, som, acesso a arquivos, eventos de dispositivos de entrada, threading e tempo. Dessa forma ela facilita a criação de aplicações que usam sistemas multimídias em diferentes plataformas.

### Biblioteca pygame

A pygame é uma biblioteca escrita para utilização em python das funcionalidades da SDL, provendo estes serviços em uma linguagem de mais alto nível e facilitando a utilização para desenvolvedores de jogos em python.

### Game engine simian

A _game engine_ simian é um _framework_ em python que utiliza a biblioteca pygame como base para estruturação de jogos 2D. Ela gerencia a parte da física do jogo, renderização de gráficos, sistemas de áudio e também define a estrutura para desenvolvimento de um jogo.
#### Game Engine

A Game Engine é a classe que coordena a sequência dos passos do jogo, e a inicialização dos componentes maior do jogo, como a janela do jogo, inicialização do teclado, mouse, atualizações da tela e calculo dos frames por segundo na tela.

#### Scene Manager

O scene manager é a classe responsável por gerenciar as cenas do jogo, definir qual a cena atual, realizar a troca de cenas e descarregar cenas antigas.

#### Scenes
Cada scene pode ser visualizada como uma fase de um jogo, é a responsável por armazenar a lista de objetos, suas posições iniciais, condições de vitória e derrota, colisões e demais ações que são do grupo e não de um objeto específico.

#### Game Objects
Os game objects são os atores de um jogo, todo tipo de objeto visível e invisível em um jogo será um game object. As classes que herdam de GameObject podem ter diversos componentes adicionados que o permitem ter uma imagem, sons e colisões. 

#### Componentes
Algumas classes de componente estão disponíveis para serem utilizados pelos GameObjects, como Teclado, Mouse, Som e Sprite. Ao definir uma classe filha de GameObject pode-se adicionar atributos componentes para serem utilizados e fornecer acesso a alguma funcionalidade específica do sistema.

### Aplicações de jogos
Desenvolvedores de jogos podem utilizar a estruturação e as classes providas pela _game engine_ simian para criação de seus jogos, definido aspectos particulares como seus game assets, arte do jogo e regras.

* Gregory, Jason. Game engine architecture. AK Peters/CRC Press, 2014.
* Serrano, Milene, Arquitetura e Desenho de Software, Aulas 22-24. Slides.