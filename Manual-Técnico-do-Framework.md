| Autor | Data |   
| ----- | ----- |
| Álax Alves| 07/06 |
| Fabíola Fleury | 08/06 |
| Matheus Joranhezon | 13/06 |
| Roger Lenke| 17/06 |
|Josué Nascimento|17/06|
## Simian

Esta Game Engine busca encapsular a utilização da biblioteca Pygame e abstrair sua utilização, acelerando o desenvolvimento de jogos com python sem exigir grandes conhecimentos e entendimento do funcionamento interno de uma Game Engine, mantendo o foco do desenvolvedor no jogo e nas suas regras.

## Primeiros Passos

1. Instale a aplicação:
`pip install simian-engine`

2. EXISTE ALGUM PASSO A MAIS NECESSARIO?

## Como utilizar

Neste framework, a maioria das classes são frozen spots e devem ser usadas por meio de composições e associações. Porém, outras classes, que são hot spots, devem ser usadas por meio de herança.
### Classe Scene

A classe **BaseScene** é a abstração oferecida pelo simian para a criação de cenas no jogo essa classe deve ser herdada em todas as classes que forem responsáveis por serem cenas em sua aplicação. Ela dispõe de um templete com 4 métodos <b>todos</b> esses devem ser sobrescritos nas classes filhas de BaseScene, caso tente utilizar algum método sem sobrescrever eles irão lançar uma exception **NotOverriddenMethod**.

Os 4 metodos que devem ser sobrescritos são apresentados a seguir

```python

def draw(self, graphics):
 
def update(self, time_elapsed):

def load(self):

def unload(self):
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

A classe Sprite oferece acessores padrão para as dimensões da imagem, ```get_width()``` e ```get_height()```. Além disso, também é possível obter a posição atual da imagem no canvas com os métodos ```get_x()``` e ```get_y()```.

##### Redimensionamento

É possível redimensionar uma imagem utilizando o método ```rezise```. Este método recebe como parâmetro um novo comprimento e uma nova altura. Caso o redimensionamento não seja proporcional ao anterior, é possível que ocorra uma distorção na imagem.

```python
from simian.sprite.sprite import Sprite

s = Sprite('image.png')

s.get_width()
171

s.get_height()
119

s.resize(342,238)

s.get_width()
342

s.get_height()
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

A classe SceneManager também controla o carregamento das cenas na lista de cenas. Ao executar o método ```load_next_scene()``` **a cena que está sendo executada no momento será desalocada utilizando o método ```unload``` implementado pela classe que herda de BaseScene, enquanto a próxima cena será iniciada e terá seu conteúdo carregado utilizando o método ```load()```, também implementado pela classe filha.**

```python
from simian.scene.scene_manager import SceneManager

from my_game import MyScene

sm = SceneManager()
s = MyScene('scene')
s1 = MyScene('scene1')

sm.add_scene(s)
sm.add_scene(s1)

sm.load_next_scene()

```


##### Carregamento de uma cena qualquer

A SceneManager também pode realizar o carregamento de uma cena qualquer **já adicionada**, "pulando" a lista de cenas. Para tal feito, basta chamar o método ```load_scene()```, passando como parâmetro o nome da cena a ser carregada. Caso a cena não exista na lista, ela não será carregada.

O método de carregamento e de desalocação da cena corrente é idêntico ao do método ```load_next_scene()```. Efetivamente, o método ```load_next_scene()``` utiliza o método ```load_scene()``` para carregar a cena próxima cena.

```python

```from simian.scene.scene_manager import SceneManager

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

##### Buscar uma cena específica


### TextObject

A Classe **TextObject** é responsável por escrever textos em suas cenas, em seu construtor deve se passar o texto, o tamanho e a font que deseja utilizar, a fonte deve estar disponível na maquina que estiver usando, os métodos desta classe devem ser chamados dentro do método draw de sua cena.

```python

def draw():
    textObject = TextObject('teste',18,'Arial')
    textObject.draw_text(soft_edges=True,color=BLACK)

```

No método draw_text ```soft_edges=True```, as bordas de seu textos serão apresentadas suavemente, se for false será mais ríspido e a cor será **preta.**
O simian também oferece um métodos para edição do texto para sublinhar, deixar em negrito ou itálico.


O codigo a seguir cria um texto com o conteúdo de teste, em negrito, itálico e sublinhado em sua tela.
```python

def draw():
    text_object = TextObject('teste',18,'Arial')
    text_object.draw_text(soft_edges=True,color=BLACK)
    text_object.is_bold(True)
    text_object.italic(True)
    text_object_underline(True)
```



## PyPi

O Simian encontra-se disponível em: https://pypi.org/project/simian-engine/