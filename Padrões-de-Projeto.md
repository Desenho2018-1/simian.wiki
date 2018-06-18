# **Histórico de edição**
| Autor | Data |   
|:--:|:--:|
|Roger Lenke|17/06/2018|

## Introdução

Dentro de um projeto, é necessária a criação de uma solução específica para o problema, mas também genérica o suficiente para abarcar problemas e requisitos futuros. Os padrões de projeto GoF (Gang of Four) nomeiam, explicam e avaliam aspectos de projetos importantes e recorrentes em sistemas orientados à objeto.

Este documento trata os padrões do grupo GoF que são implementados no framework _Simian_. Cada um está listado e possui sua especificação a seguir.

## Template Method

O Template Method é um padrão comportamental que define um padrão de comunicação entre classes. O template é usado de maneira a definir os passos básicos de um algoritmo, e permitir com que a implementação de cada passo seja modificada.

### Estrutura genérica do padrão
![](http://www.blackwasp.co.uk/images/TemplateMethod.png)

### Implementação no Simian

No Simian, a classe GameObject e a classe BaseScene utilizam o padrão TemplateMethod. Como a engine irá executar o código definido pelo desenvolvedor, é necessário definir os passos padrão de execução, de maneira a permitir que o desenvolvedor defina o comportamento particular de cada passo. Esses passo padrão são definidos pelos métodos ```draw()```, ```update()```, ```load()```, ```unload()```. Cada um desses métodos será executado numa ordem específica pela engine.

```python
class BaseScene:
    """
    The base representation of a simian
    scene. A scene manage the load, update,
    draw and unload of all game objects.
    """
    def __init__(self, name='Default Scene', id=0):
        self.name = name
        self.id = id
        self.state = State['CREATED']

    def draw(self, graphics):
        raise NotOverriddenMethod('draw')

    def update(self, time_elapsed):
        raise NotOverriddenMethod('update')

    def load(self):
        raise NotOverriddenMethod('load')

    def unload(self):
        raise NotOverriddenMethod('unload')
```
```python
class GameObject:
    """
    The base GameObject of Simian Engine. A game object has
    a position that defines his cordinates (x, y) in a 2D space
    and also has a draw and a update method.
    """
    __slots__ = ['_position']

    def __init__(self, x=None, y=None):
        self._position = Vec2(x, y)

    @property
    def position(self):
        return self._position

    @position.setter
    def position(self, new_pos):
        self._position = new_pos

    def update(self):
        """
        This method is called every frame of the game loop.
        All the logic that changes something in a game object goes here.
        E.g. a square that change his color every 5 seconds, your code
        could be something like
            >>> def update(self):
                    if its_time:
                        self.color = next_color(self.color)
        """
        pass

    def draw(self, renderable_object):
        """
        This method is called every frame of the game loop.
        Draw the renderable object in the position of this game object.
        """
        pass
```

## Prototype

É um padrão criacional que permite a criação de novos objetos a partir de um modelo original ou chamado protótipo, que é clonado. Utilizado quando a tarefa de criação de uma instância é muito árdua ou é necessário muitos objetos com poucas diferenças entre eles na aplicação.

### Estrutura genérica do padrão
[[https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/prototype.png]]

### Implementação no Simian

No simian, o prototype é implementado na classe GameObject. Em um jogo, muitas vezes é necessário se ter um objeto extremamente similar e criar um novo é muito custoso, já que podem ser necessários acesso a novas testuras Ao se utilizar o método ```clone()```, é retornada uma cópia do objeto corrente, sem a necessidade de se passar parâmetro por parâmetro.

## Singleton

O Singleton é um padrão criacional utilizado pra controlar a instanciação de classes. Esse padrão é usado pra garantir que apenas um objeto de uma classe específica seja criado, e impede que existam novas criações. Caso uma nova referência seja criada, a instância única será retornada.

### Estrutura genérica do Singleton
![](https://www.tutorialspoint.com/design_pattern/images/singleton_pattern_uml_diagram.jpg)

### Implementação do Singleton no Simian

No _Simian_, a classe _Singleton_ é definida como uma metaclass. Na linguagem python, uma classe é uma instância de uma metaclass. A classe _Engine_, utilizada como uma Facade para utilizar as demais funções da engine, é uma classe instância de Singleton.

A classe singleton é implementada seguindo o padrão básico da implementação do padrão sigleton. Caso não exista instância corrente, ela é criada. Caso exista, a instância corrente é retornada, criando uma instância única.

```python
class Singleton(type):
    """
    Define an Instance operation that lets clients access its unique
    instance.
    """

    def __init__(cls, name, bases, attrs, **kwargs):
        super().__init__(name, bases, attrs)
        cls._instance = None

    def __call__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__call__(*args, **kwargs)
        return cls._instance
```

## Facade

É um padrão que fornece uma interface unificada para um conjunto de classes de um subsistema tornando o sistema mais fácil de ser utilizado

### Estrutura genérica do padrão

[[https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/padraoFacade.png]]

### Implementação no Simian 

No simian, a classe engine funciona como uma típica fachada. Ela é o ponto de entrada para o uso das demais estruturas da engine, delegando as operações como o carregamento de cenas para outras classes. A classe SceneManager também é uma típica fachada, já que delega o carregamento e operações sobre as cenas para suas classes associadas, ao invés de realizar a operação de fato.


## Object Pool