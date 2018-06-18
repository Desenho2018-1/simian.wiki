| Autor | Data |   
| ----- | ----- |
| Álax Alves| 07/06 |
| Fabíola Fleury | 08/06 |
| Matheus Joranhezon | 13/06 |
| Roger Lenke| 17/06 |
| Josué Nascimento | 17/06 |
| Pablo Diego | 17/06 |
| Matheus Joranhezon | 17/06 |
| Hugo Carvalho | 17/06 |
| Roger Lenke | 18/06 |
| Pablo Diego | 18/06 |

## Simian

Esta Game Engine busca encapsular a utilização da biblioteca Pygame e abstrair sua utilização, acelerando o desenvolvimento de jogos com python sem exigir grandes conhecimentos e entendimento do funcionamento interno de uma Game Engine, mantendo o foco do desenvolvedor no jogo e nas suas regras.

## Primeiros Passos

1. Instale a aplicação:
`pip install simian-engine`  
Ou através do download do repositório e a execuçãção de:
`python3.6 setup.py develop`  

2. Crie um projeto  
`simian startproject`  
Forneça o nome do jogo e tamanho da tela para o comando, valores padrão já estão definidos pelo framework também.  
Serão criados todos os arquivos básicos para um jogo, sua estrutura e um jogo exemplo para iniciar o desenvolvimento.
 
## Como utilizar

Neste framework, a maioria das classes são frozen spots e devem ser usadas por meio de composições e associações. Porém, outras classes, que são hot spots, devem ser usadas por meio de herança.

### Classe Scene

A classe **BaseScene** é a abstração oferecida pelo simian para a criação de cenas no jogo essa classe deve ser herdada em todas as classes que forem responsáveis por serem cenas em sua aplicação. Ela dispõe de um template com 4 métodos <b>todos</b> esses devem ser sobrescritos nas classes filhas de BaseScene para definir os comportamentos da cena, caso tente utilizar algum método sem sobrescrever eles irão lançar uma exception **NotOverriddenMethod**.

Os 4 metodos que devem ser sobrescritos são apresentados a seguir

```python

def draw(self, graphics):

def update(self, time_elapsed):

def load(self):

def unload(self):
```
Estes devem ser sobrescritos pois definem as ações da cena que serão chamadas pela engine na ordem: Load, Update, Draw, Update, Draw ... Update, Draw, Unload.
Este fluxo pode ser visto melhor no [diagrama](https://raw.githubusercontent.com/wiki/Desenho2018-1/simian/img/SequenceDiagram1.png)

#### Draw
 O método draw da scene será o responsável por desenhar os objetos na cena e recebe como parâmetro um objeto de gráficos para se desenhar na tela. Neste método então é sugerida a utilização desta forma:
```python
def draw(self, graphics):
    for game_object in self.game_objects:
        game_object.draw(graphics)
```
Este código realiza a chamada do desenho de todos os objetos pertencentes a cena.
Além deste tipo de chamada aos objetos, é recomendado também utilizar este método para desenhar na tela informações referentes a própria cena como por exemplo, mensagens de vitória ou derrota na fase.

```python
def draw(self, graphics):
    for game_object in self.game_objects:
        game_object.draw(graphics)
    if self.player1_won:
        self.win_text.draw((400,250))
```

#### Update
O método update da scene é o responsável por atualizar os objetos na cena e recebe como parâmetro o tempo que se passou entre um frame do jogo e o anterior, valor que deve ser utilizado pelo objeto para movimentações. Neste método então é sugerida a utilização desta forma:
```python
def update(self, time_elapsed):
    for game_object in self.game_objects:
        game_object.update(time_elapsed)
```
Este código realiza a chamada do update de todos os objetos pertencentes a cena.
Além deste tipo de chamada aos objetos, é recomendado também utilizar este método para atualizar informações referentes a própria cena como por exemplo, definir estados de vitória ou derrota na fase.

```python
def update(self, time_elapsed):
    for game_object in self.game_objects:
        game_object.update(time_elapsed)
    if self.player2.is_dead:
       self.player1_won = True
```
Este método será executado em loop após o load até que uma próxima cena seja definida e o state da fase receba o valor finished, desta forma:

```python
def update(self, time_elapsed):
    for game_object in self.game_objects:
        game_object.update(time_elapsed)
    ...
    if self.player2.is_dead:
       self.player1_won = True
       if Keyboard().is_key_pressed(Keyboard.SPACEBAR):
          GameEngine.set_next_scene("Stage 1")
          self.state = State.FINISHED
```

#### Load e Unload
O método load será o primeiro método a ser chamado de uma cena, deve ser utilizado para inicializar e definir os atributos que serão utilizados em uma fase. A criação de personagens, posicionamento de inimigos, obstáculos, jogadores, objetivos, etc.  
```python
def load(self):
   self.player = Player(400,200)
   self.objective = Flag(220,550)
   self.game_objects = [self.player, self.objective]
```

O método unload tem a função contrária ao load e irá desfazer a cena, sendo chamado após o state ser definido como FINISHED. Deverá ser utilizado para desalocar algum recurso que tenha sido utilizado na cena e não deva continuar alocado.

```python
def unload(self):
   self.player.is_active = False
   ObjectPool().release(self.ball)
```

### Classe Sprite

A classe **Sprite** é a abstração oferecida pelo simian para o controle de imagens dentro do jogo. Ela **não deve ser herdada*, de maneira que a simples criação de um objeto Sprite é suficiente para representar uma imagem (ou frame) na engine.

O construtor da classe recebe como parâmetro o nome do arquivo que contém a imagem a ser representada. Como a classe foi montada a partir da biblioteca [pygame], ela oferece suporte aos mesmos formatos. O arquivo **deve estar localizado na pasta para imagens indicada pelo arquivo de configuração, caso contrário, a execução do jogo não será possível**. A configuração deste arquivo é explicada mais adiante.

```python

from simian.sprite.sprite import Sprite

s = Sprite('image.png')
```

A API da classe Sprite oferece as seguintes operações:

##### Acessores

A classe Sprite oferece acessores padrão para as dimensões da imagem, ```width``` e ```height```. Além disso, também é possível obter a posição atual da imagem no canvas acessando ```.x``` e ```.y```.

##### Redimensionamento

É possível redimensionar uma imagem utilizando o método ```rezise```. Este método recebe como parâmetro um novo comprimento e uma nova altura. Caso o redimensionamento não seja proporcional ao anterior, é possível que ocorra uma distorção na imagem.

```python
from simian.sprite.sprite import Sprite

s = Sprite('image.png')

s.width
171

s.height
119

s.resize(342,238)

s.width
342

s.height
238
```

##### Atualizar a posição da imagem

Por fim, a classe também fornece um método que facilita a atualização da posição da imagem no canvas. O método ```draw(graphics, x, y)``` recebe um objeto _Graphics_, e a nova posição.


### Classe SceneManager

A classe SceneManager do Simian é a classe responsável por gerenciar as cenas de um jogo, controlando sua ordem de execução, remoção e carregamento. Esta classe **não deve ser extendida**. A instanciação de um objeto SceneManager, é suficiente para realizar o gerenciamento.

A API da classe SceneManager oferece as seguintes funcionalidades:

##### Adição e remoção de cenas na lista de execução

O SceneManager possibilita a adição de objetos do tipo BaseScene na lista de execução corrente, na última posição. **A cena só será adicionada caso seja uma subclasse de BaseScene. Caso contrário, haverá um erro na interpretação do código.**

```python
from simian.scene.scene_manager import SceneManager

from my_game import MyScene

sm = SceneManager()
s = MyScene('scene')

```

Também é possível remover uma cena da lista, passando para o método o nome da cena adicionada. Esse método retorna uma exceção caso a cena passada não exista.

```python
sm.add(s)

sm.remove('scene')
```

##### Carregamento da próxima cena

A classe SceneManager também controla o carregamento das cenas na lista de cenas. Ao executar o método ```load_next_scene()``` **a cena que está sendo executada no momento será desalocada utilizando o método ```unload``` implementado pela classe que herda de BaseScene, enquanto a próxima cena definida pelo método ```set_next_scene``` será iniciada e terá seu conteúdo carregado utilizando o método ```load()```, também implementado pela classe filha.**

```python
from simian.engine import GameEngine

game_engine = GameEngine()
game_engine.scene_manager.set_next_scene("Fase 2")
game_engine.scene_manager.load_next_scene()

```


##### Carregamento de uma cena qualquer

A SceneManager também pode realizar o carregamento de uma cena qualquer **já adicionada**, "pulando" a lista de cenas. Para tal feito, basta chamar o método ```load_scene()```, passando como parâmetro o nome da cena a ser carregada. Caso a cena não exista na lista, ela não será carregada.

O método de carregamento e de desalocação da cena corrente é idêntico ao do método ```load_next_scene()```. Efetivamente, o método ```load_next_scene()``` utiliza o método ```load_scene()``` para carregar a cena próxima cena.

```python

from simian.scene.scene_manager import SceneManager

from my_game import MyScene

sm = SceneManager()

s = MyScene('scene')
s1 = MyScene('scene1')
s2 = MyScene('scene2')

sm.add_scene(s)
sm.add_scene(s1)
sm.add_scene(s2)

sm.load_scene('scene2')

```

##### Verificar se uma cena existe

É possível verificar se uma cena existe com o método ```is_scene_on_list()```, passando o nome da cena a ser encontrada como parâmetro. O método retorna **falso** caso não exista a cena passada.

```python

from simian.scene.scene_manager import SceneManager

from my_game import MyScene

sm = SceneManager()

s = MyScene('scene')

sm.is_scene_on_list('scene')

```
### Game Object  
A Classe **GameObject** é qualquer tipo de objeto, som ou imagem que irá aparecer no jogo. Tem dois métodos principais: Update e Draw, que devem ser implementados para que o objeto seja utilizável em uma Cena.  

#### Update
O método update é responsável pela atualização do estado do objeto. Nele devem ser tratados todo tipo de ação do objeto, movimentação, ataque ou algum cálculo especifíco para o objeto. Este tipo de separação permite isolar a lógica de atualização, da lógica de exibição na tela.

```python
def update(self, time_elapsed):
    self.position.x += 1

```
##### Time Elapsed
O valor recebido no parâmetro do método update é chamado time_elapsed. Este valor é a quantidade de tempo entre o frame anterior e o atual. A utilização do mesmo permite que movimentações do personagem não sejam calculadas em velocidade/frames mas sim em velocidade/segundo.  
No exemplo anterior a posição era definida como: self.position.x += 1;  
Esta instrução será executada uma vez a cada frame, fazendo com que variações no framerate do jogo alterem a velocidade do personagem. Ou em um caso pior, diferentes computadores irão executar o jogo em velocidades diferentes.  
Com a utilização do time_elapsed é possível igualar a velocidade do personagem em todos os casos, independente do framerate do computador, de forma simples, multiplicando pelo incremento.

```python
def update(self, time_elapsed):
    self.position.x += 1 * time_elapsed
```

#### Draw
O método draw deve ser utilizado para isolar a lógica de exibição do personagem após a execução do método update. Aqui devem ser exibidas as imagens do objeto.
```python
def draw(self, graphics):
    self.sprite.draw(graphics, self.position.x, self.position.y)
```
##### Graphics
O parâmetro graphics é um objeto de grupo de sprites para serem desenhadas pela engine posteriormente, adicionar sprites a este grupo, fará com que as imagens sejam exibidas na tela.  
A classe Sprite já implementa um método draw que também utiliza o graphics, porém, pode ser necessária a utilização direta do graphics.
Seu uso é da forma:

```python
def draw(self, graphics):
    graphics.add(self.sprite)
``` 

A imagem será desenhada na posição do rect da sprite, assim, caso queira mover a imagem é necessário definir as posições x e y da sprite.

```python
def draw(self, graphics):
    self.sprite.x = self.position.x
    self.sprite.y = self.position.y
    graphics.add(self.sprite)
``` 

Isso garante que a imagem seja desenhada na posição do objeto. Lembrando que a classe sprite já tem um método draw que executa estes passos apenas passando o objeto graphics, x e y do objeto.

### Object Pool
O acesso ao HD de um computador pode ser muito custoso para um jogo, de forma que o aproveitamento de GameObjects já criados e não mais ativos pode vir a ser um ganho de performance interessante.
O ObjectPool é uma classe única que realiza a criação e entrega de GameObjects desejados.  
Sua utilização é da forma:
```python
from simian.pool import ObjectPool
from objects.ball import Ball

ball_x = 100
ball_y = 50

self.ball = ObjectPool().get(Ball, ball_x, ball_y) 
```

O método **get** irá realizar a busca por um objeto ball que não esteja ativo. Caso encontre, irá atribuir os valores de x e y para este objeto e reativa-lo. Caso contrário, irá instanciar um objeto Ball passando os parâmetros informados e irá retorna-lo.  

A liberação de objetos quando não mais utilizados se dá através do método release ou da atribuição do valor _False_ para o is_active do GameObject.
```python
from simian.pool import ObjectPool

self.ball = ObjectPool().get(Ball, ball_x, ball_y) 
ObjectPool().release(self.ball)
# Or
self.ball.is_active = False

```
Dessa forma o objeto se torna livre para reutilização, e na próxima chamada de "ObjectPool().get(Ball, x, y )" não será criada uma nova instância de Ball, apenas reaproveitada a anterior.  
O método release deve sempre ser chamado no unload de uma cena para todos seus objetos, permitindo a reutilização dos mesmos em caso de recarregamento da fase ou na mudança para uma nova fase.
### Text

A Classe **Text** é responsável por escrever textos em suas cenas. Em seu construtor deve se passar obrigatoriamente o conteúdo e o tamanho da fonte. Se desejar utilizar alguma fonte específica pode-se especificar passando o nome, é importante que a fonte esteja disponível na máquina que estiver usando, sendo que este argumento é opcional. Os métodos desta classe devem ser chamados dentro do método draw de sua cena.

```python
Text(content,size,font_name)
Text(content,size)
```

Para que o texto seja visível na tela é necessário invocar o método draw do text. Esse método necessita da tupla para posicionar na tela, os atributos opcionais são: soft_edges(boolean) para bordas suaves e color(tupla RGB).Vejamos em um exemplo:
```python

def draw(self, graphics):
    text = Text('teste',18)
    text.draw((500,500))
```

O simian também oferece um métodos para edição do texto para sublinhar, negrito e itálico.

```python

def draw():
    text = Text('teste',18)
    text.bold(True)
    text.italic(True)
    text.underline(True)
    text.draw((500,500))

```

### Classe Audio

A classe **Audio** é uma classe abstrata oferecida pelo simian para que se obtenha a abstração de como são usados os arquivos de aúdio pela pygame. Ela dispõe de um template com 4 métodos.Todos esses métodos são sobrescritos nas classes filhas, sendo elas Sound e Music. O simian oferece essas classes para se adequar ao contexto da pygame, que diferencia sons e músicas. A seguir, encontra-se os métodos que são similares nas classes som e música, e por isso justifica sua herança da classe audio.

```python
    def __init__(self, filename):
        file_absolute_path = os.path.join(AUDIO_PATH, filename)

        self.audio_path = file_absolute_path

    @abstractmethod
    def play(self):
        pass

    @abstractmethod
    def stop(self):
        pass

    @abstractmethod
    def fade_out(self, time):
        pass
```

### Classe Sound

Herdando da classe Audio, a classe **Sound** possui uma sobrescrita dos 4 principais métodos que sua classe pai oferece. A grande diferenciação dessa classe para sua irmã, a classe Music, é que está lida com sons curtos, que serão usados repetidamente por um objeto do jogo. A seguir segue sua implementação:

```python
    def __init__(self, filename):
        Audio.__init__(self, filename)
        self.sound = pygame.mixer.Sound(self.audio_path)

    def play(self):
        try:
            self.sound.play()
            return True
        except:
            logging.info("Sound file couldn't be found")

    def stop(self):
        self.sound.stop()

    def fade_out(self, time):
        self.sound.fade_out(time)
```

### Classe Music

Irmã da classe Sound e herdeira da classe Audio, a classe Music se destaca pelo fato de tocar arquivos muito maiores que a classe Sound. Além disso, tal arquivo de aúdio costuma tocar em loops infinitos, para dar ambientação ao jogo, por funcionar como música de fundo. A seguir, segue a implementação dos métodos herdados:

```python
    def __init__(self, filename):
        Audio.__init__(self, filename)
        print(pygame.mixer.music.load(self.audio_path))

    def play(self):
        logging.info("Play music" + self.audio_path)
        print(pygame.mixer.music.play(PLAY_LOOPING))
        logging.info("Looping music")
        while pygame.mixer.music.get_busy():
            pygame.time.Clock().tick(10)
        return True

    def stop(self):
        pygame.mixer.music.stop()

    def fade_out(self, time):
        pygame.mixer.music.fadeout(time)
```

### Classe AudioManager

Como o conceito de sons e músicas nos jogos são, geralmente, abstraídos da mesma forma, o simian optou por tornar este um de seus frozen spots. Dessa maneira, afim de facilitar a utilização dos conceitos de som e música pela pygame, oferece-se ao usuário um manipulador de arquivos dessa espécie, que já está adequado às limitações da pygame. Por exemplo, a pygame permite apenas 8 sons por objeto, dessa maneira, a classe AudioManager oferece um array de tamanho 8, que armazenará tais arquivos.

Para utilizar tal classe, basta instancia-la dentro de um gameobject, podendo assim usar os métodos de som e música desejados. A seguir, encontra-se a implementação da classe AudioManager:

```python
def __init__(self):
        pygame.mixer.init()
        self.sounds = []
        self.sounds = self.sounds[:8]
        self.music = None

    def pause_all(self):
        pygame.mixer.pause()

    def unpause_all(self):
        pygame.mixer.unpause()

    """
    Used to call music class functions and
    play a single music in an infinite loop
    """
    def play_music(self, music_path):
        self.music = Music(music_path)
        self.music.play()
        return True

    """
    Used to stop an already playing music
    """
    def stop_music(self):
        if self.music is not None:
            self.music.stop()
        else:
            raise Exception('There is no music playing right now')

    """
    Used to fade out an already playing music
    """
    def fade_out_music(self, fade_out_time):
        if self.music is not None:
            self.music.fade_out(fade_out_time)
        else:
            raise Exception('There is no music playing right now')

    """
    Used to add a sound to a list of available sounds that can be
    used by pygame
    """
    def add_sound(self, sound_path):
        if len(self.sounds) < 8:
            self.sounds.append(sound_path)
            return True
        else:
            raise Exception('Maximum number of sounds per object exceeded')

    """
    Used to play a sound previously added to the list
    """
    def play_sound(self, sound_object):
        if sound_object in self.sounds:
            self.sound = Sound(sound_object)
            self.sound.play()
        else:
            raise Exception('This sound is not a part of the list')

    """
    Used to stop an already playing sound
    """
    def stop_sound(self, sound_path):
        if sound_path in self.sounds:
            self.sound.stop()
        else:
            raise Exception('This sound is not a part of the list')

    """
    Used to fade out an already playing sound
    """
    def fade_out_sound(self, sound_path, fade_out_time):
        if sound_path in self.sounds:
            self.sound.fade_out(fade_out_time)
        else:
            raise Exception('This sound is not a part of the list')

```
### Mouse
O simian oferece módulo para utilizar os controles do mouse na construção do seu jogo. Basta realizar o import do pacote e, por se tratar de um singleton, basta instanciar apenas em um local e o mouse estará disponível. Dentro das funcionalidades existentes vale ressaltar o uso do mouse para coletar se ocorreu um evento de clique sobre um colisor. Essa funcionalidade requer um colisor e retorna um valor booleano.

```python
import simian.input.mouse_manager import Mouse

collider = BoxCollider()
mouse = Mouse()
clicked = mouse.is_clicked_over(collider)
```

### Keyboard
O simian oferece módulo para utilizar os controles do teclado na construção do seu jogo. Para isso basta realizar o import do pacote e, por se tratar de um singleton, basta instanciar apenas em um local e o teclado estará disponível. Para maior facilidade a classe Keyboard tem por padrão constantes com os valores para todas as teclas de um teclado(padrão americano). Também possui método para detectar quando uma tecla é pressionada. Veja no exemplo:

```python
from simian.input.keyboard_manager import Keyboard

keyboard = Keyboard()
is_pressed = keyboard.is_key_pressed(Keyboard.LEFT)
```

## PyPi

O Simian encontra-se disponível em: https://pypi.org/project/simian-engine/