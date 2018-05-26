|  Autor | Data  |   
|---|---|
| Josué Nascimento | 20/05 |
| Álax Alves | 20/05 |
| Roger Lenke | 20/05 |
| Fabíola Fleury | 25/05 |
| Roger Lenke | 25/05 |

## 1. SimianFramework

O _Simian_ é um framework pensado para fornecer uma game engine utilizando a biblioteca  [pygame](https://www.pygame.org/news), criada para aplicações multimídia.

## 2. Características do Framework

### 2.1 Tipo do Framework

Frameworks podem ser agrupados em relação a como sua reutilização é feita. Existem três categorias principais: <b>caixa branca</b>, <b>caixa preta</b> e <b>caixa cinza</b>.

* <b>Caixa Branca:</b> Sua reutilização é proveniente dos pontos pontos flexíveis, fazendo proveito do uso de herança e implementação de interfaces. Esse tipo de framework também pode ser entendido como um framework orientado a hot spots. Esse frameworks são instanciados através do uso de herança, usando o padrão de projeto <i>Template Method</i> (Gamma, 1995), métodos abstratos que são implementados na subclasse, ou métodos com um comportamento pré-definido, mas que que pode ser alterado na subclasse. Uma particularidade desse tipo de framework é que eles normalmente são distribuídos com o código fonte, já que o desenvolvedor que o utiliza precisa saber como funcionam as superclasses para extendê-las.

* <b>Caixa Preta:</b> Tem a reutilização proveniente através de composições ao invés de heranças, de maneira que uma funcionalidade é implementada decompondo cada pedaço em diversos objetos e interfaces. Pelo fato de uma funcionalidade ser decomposta em várias classes, a produção de um framework caixa preta é mais complexa, e sua extensibilidade é limitada. Apesar disso, os frameworks caixa preta permitem uma facilidade maior ao desenvolvedor que os utiliza, pois é necessário pouco conhecimento de como o framework foi construído para utilizá-lo. A implementação de frameworks caixa preta são feitos geralmente em cima do padrão <i>strategy</i>.

* <b>Caixa cinza:</b> Os frameworks caixa cinza são frameworks que combinam a decomposição e a facilidade de uso dos frameworks caixa preta com a extensibilidade dos frameworks caixa branca.

O _Simian_ será desenvolvido como um **framework caixa cinza**. Essa decisão foi tomada pela equipe pelo fato de que a produção de um framework caixa branca é mais fácil, o que o torna mais adequado para o desenvolvimento em um curto período de tempo. Ale´m disso, os componentes de um jogo, sejam texto, cenas, tabuleiro, as ações dos jogadores, sprites são abstrações fundamentais, porém devem ser bastante flexíveis para a adequação ao contexto de cada desenvolvedor, o que também apoia a utilização de frameworks caixa branca, bem como frisa a necessidade de uma boa documentação para utilização da game engine. 

Ainda neste contexto, componentes como músicas, efeitos sonoros e animações, são parte de um jogo porém o desenvolvedor não precisa redefinir a lógica por trás do funcionamento destes, apenas utilizam por meio de composições. Sendo assim, assemelha-se a utilização de caixa preta. 


### 2.2 Tecnologia de apoio utilizada para a implementação do framework

Para a implementação do tatics framework será utilizada a seguinte tecnologia:

* [**pygame**][pygame] : Uma biblioteca para python escrita sando como base a biblioteca, em linguagem C, Simple DirectMedia Layer (SDL) para construção de aplicações multimídia como arte digital, música e jogos.

### 2.3 Funcionalidades

#### Configuração da engine

O _simian_ deve permitir que o desenvolvedor configura alguns aspectos de seu jogo por meio de objetos ou um arquivo de configuração. Essas configurações podem ser relacionadas ao _framerate_ do jogo, tamanho da tela, entre outros aspectos.

#### Game Objects

Um _game object_ é a estrutura fundamental utilizada no desenvolvimento de um jogo. Qualquer coisa que deve ser atualizada e/ou desenhada em um jogo é um gameobject.

O _simian_ deve permitir ao desenvolvedor criar seus próprios game objects, sobrescrevendo métodos básicos que serão executados a cada frame pela engine. Além disso, deve ser possível adicionar múltiplos game objects em cenas.

#### 2.3.1 Animações

A _engine_ deve permitir o **gerenciamento** das animações do jogo por meio de _sprites_. Uma _sprite_ é um conjunto de imagens que é integrada para criar movimento. Esse gerenciamento deve acontecer possibilitando ao desenvolvedor definir a posição da animação, velocidade, se a animação se repete ou não, entre outros aspectos.

#### 2.3.2 Cenas

A estrutura de cenas em uma engine é a estrutura responsável por gerenciar as telas do jogo, mudanças entre fases, carregamento de objetos específicos a cada tela, entre outros. O _simian_ deve permitir ao desenvolvedor a **criar novas cenas**, **adicionar game objects em cada cena**, **mudar entre uma cena e outra**, etc.

#### 2.3.3 Músicas

O _simian_ deve permitir com que o desenvolvedor insira músicas, tanto em suas cenas quanto em seus game objects. Deve ser possível pausar, resumir e iniciar uma música, definir até onde esta irá ser tocada, se irá se repetir, etc.

#### 2.3.4 Efeitos sonoros

Deve ser possível ao desenvolvedor efeitos sonoros em seus game objects, podendo iniciá-los a qualquer momento.

#### Física

O _simian_ deve oferecer uma estrutura que facilite o cálculo da física dos jogos, realizando este calculo separadamente a 
atualização dos game objects a cada frame.

[pygame]:https://www.pygame.org/news
