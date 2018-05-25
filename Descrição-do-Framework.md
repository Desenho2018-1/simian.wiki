|  Autor | Data  |   
|---|---|
| Josué Nascimento | 20/05 |
| Álax Alves | 20/05 |
| Roger Lenke | 20/05 |
| Fabíola Fleury | 25/05 |
| Roger Lenke | 25/05 |

## 1. Tatics Framework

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

#### 2.3.1 Sprites


#### 2.3.2 Cenas


#### 2.3.3 Músicas


#### 2.3.4 Efeitos sonoros

#### 2.3.5 Animações


[pygame]:https://www.pygame.org/news
