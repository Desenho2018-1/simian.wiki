# **Histórico de edição**
| Autor | Data |   
|:--:|:--:|
|Roger Lenke|17/06|
|Pablo Diego|17/06|
|Roger Lenke|17/06|
|Roger Lenke|18/06|
|Pablo Diego|18/06|

## Introdução

Dentro de um projeto, é necessária a criação de uma solução específica para o problema, mas também genérica o suficiente para abarcar problemas e requisitos futuros. Os padrões de projeto GoF (Gang of Four) nomeiam, explicam e avaliam aspectos de projetos importantes e recorrentes em sistemas orientados à objeto.

Este documento trata os padrões do grupo GoF que são implementados no framework _Simian_. Cada um está listado e possui sua especificação a seguir.

## Template Method

O Template Method é um padrão comportamental que define um padrão de comunicação entre classes. O template é usado de maneira a definir os passos básicos de um algoritmo, e permitir com que a implementação de cada passo seja modificada.

### Estrutura genérica do padrão
![](http://www.blackwasp.co.uk/images/TemplateMethod.png)

### Implementação no Simian

No Simian, a classe GameObject e a classe BaseScene utilizam o padrão TemplateMethod. Como a engine irá executar o código definido pelo desenvolvedor, é necessário definir os passos padrão de execução, de maneira a permitir que o desenvolvedor defina o comportamento particular de cada passo. Esses passo padrão são definidos pelos métodos ```draw()```, ```update()```, ```load()```, ```unload()```. Cada um desses métodos será executado numa ordem específica pela engine.

[[/img/TemplateMethodDiagram.png]]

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

[[/img/Singleton.png]]

No _Simian_, a classe _Singleton_ é definida como uma metaclass. Na linguagem python, uma classe é uma instância de uma metaclass. A classe _Engine_, utilizada como uma Facade para utilizar as demais funções da engine, é uma classe instância de Singleton.

A classe singleton é implementada seguindo o padrão básico da implementação do padrão sigleton. Caso não exista instância corrente, ela é criada. Caso exista, a instância corrente é retornada, criando uma instância única.



## Facade

É um padrão que fornece uma interface unificada para um conjunto de classes de um subsistema tornando o sistema mais fácil de ser utilizado

### Estrutura genérica do padrão

[[https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/padraoFacade.png]]

### Implementação no Simian 

[[/img/Facade.png]]

No simian, a classe SceneManager é uma típica fachada, já que delega o carregamento e operações sobre as cenas para suas classes associadas, ao invés de realizar a operação de fato.

## Observer

É um padrão comportamental que permite definir uma comunicação entre classes, criando uma maneira de que um objeto único publique mudanças a outros objetos que o estão observando, de maneira que eles são notificados automaticamente de qualquer mudança.

### Estrutura genérica do padrão

![](http://www.blackwasp.co.uk/images/Observer.png)

### Implementação no Simian

No Simian, o observer é implementado nas classes de detecção de colisão. Os GameObjects que podem colidir são adicionados na lista, e o método de detecção de colisão é chamado para esta lista a cada frame do jogo. Quando um objeto colide, sua colisão é resolvida e a lista recebe a notificação que seus objetos foram atualizados, para atualizar seus objetos antigos.
[[https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/Observer.png]]

## Object Pool
O object pool é um padrão criacional que melhora a performance quando trabalhando com classes que podem ser um problema na instanciação. Ao invés de construir novos objetos, os objetos se tornam reutilizáveis quando não mais ativos e são recuperados e atualizados com as novas informações desejadas.
### Estrutura genérica do padrão
![](http://www.blackwasp.co.uk/images/ObjectPool.png)
### Implementação no Simian
A classe ObjectPool permite que sejam criados GameObjects através dela, onde, se existe uma instância inativa da classe desejada ela é reaproveitada com seus novos parâmetros. Se nenhum objeto da classe desejada estiver liberado para o uso, só assim então é criado um novo objeto da classe e armazenado no pool para futuro reaproveitamento.
Este tipo de abordagem agiliza o carregamento das imagens(Sprites) dos GameObjects do disco do computador. Desta forma o jogo faz menos acessos ao HD e diminui o tempo de carregamento das fases.
