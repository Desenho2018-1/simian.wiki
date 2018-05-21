|  Autor | Data  |   
|---|---|
| Josué Nascimento | 20/05 |
| Álax Alves | 20/05 |
| Roger Lenke | 20/05 |

## 1. Pan-Pan Framework

Pan-pan-framework é um framework pensado para facilitar a implementação de sites que visem facilitar o controle e o gerenciamento de organizações no geral.

## 2. Características do Framework

### 2.1 Tipo do Framework

Frameworks podem ser agrupados em relação a como sua reutilização é feita. Existem três categorias principais: <b>caixa branca</b>, <b>caixa preta</b> e <b>caixa cinza</b>.

* <b>Caixa Branca:</b> Sua reutilização é proveniente dos pontos pontos flexíveis, fazendo proveito do uso de herança e implementação de interfaces. Esse tipo de framework também pode ser entendido como um framework orientado a hot spots. Esse frameworks são instanciados através do uso de herança, usando o padrão de projeto <i>Template Method</i> (Gamma, 1995), métodos abstratos que são implementados na subclasse, ou métodos com um comportamento pré-definido, mas que que pode ser alterado na subclasse. Uma particularidade desse tipo de framework é que eles normalmente são distribuídos com o código fonte, já que o desenvolvedor que o utiliza precisa saber como funcionam as superclasses para extendê-las.

* <b>Caixa Preta:</b> Tem a reutilização proveniente através de composições ao invés de heranças, de maneira que uma funcionalidade é implementada decompondo cada pedaço em diversos objetos e interfaces. Pelo fato de uma funcionalidade ser decomposta em várias classes, a produção de um framework caixa preta é mais complexa, e sua extensibilidade é limitada. Apesar disso, os frameworks caixa preta permitem uma facilidade maior ao desenvolvedor que os utiliza, pois é necessário pouco conhecimento de como o framework foi construído para utilizá-lo. A implmentação de frameworks caixa preta são feitos geralmente em cima do padrão <i>strategy</i>.

* <b>Caixa cinza:</b> Os frameworks caixa cinza são frameworks que combinam a decomposição e a facilidade de uso dos frameworks caixa preta com a extensibilidade dos frameworks caixa branca.

O **Pan-Pan Framework** será desenvolvido como um **framework caixa branca**. Essa decisão foi tomada pela equipe pelo fato de que a produção de um framework caixa branca é mais fácil, o que o torna mais adequado para o desenvolvimento em um curto período de tempo. Além disso, como o framework procura ser extremamente genérico, podendo ser utilizado em qualquer contexto que envolva o gerenciamento de grupos, a extensibilidade é um fator que não pode ser ignorado.

## 3. Tecnologias de apoio utilizadas para a implementação do framework

Para a implementação do pan-pan framework serão utilizadas as seguintes tecnologias:

* <b>Reactjs</b> : Uma biblioteca escrita em javascript, baseada em componentes, cujo o objetivo é permitir a construção de interfaces de usuário.

* <b>Python-Django</b> : Framework feito em python para desenvolvimento web, construído em cima da arquitetura model-view-template

## 4. Funcionalidades

O pan-pan-framework, desponibilizará para seus usuário as seguintes Funcionalidades ...

## 4.1. Groups

Groups são organizações onde o usuário do framework pode agrupar diferentes tipos de objetos de acordo com sua necessidade.

Dentro destes groups é possível fazer manter estes objetos instancias que compõe o group. Os objetos que pertencem ao group recebem o nome de group-things.

(eu entendo o que o pablo escreveu no telegram, mas não sei muito bem como transcrever aqui )

## 4.2. Groups-things

Os groups-things são objetos individuais que compõe os groups. Eles podem ser criados segundo as necessidades de quem utiliza o pan-pan-framework, disponibilizando de todas as funcionalidade necessárias para mante-los.

Cada groups-things podem ser criados independentes entre si, cada um com sua sua própria característica,
podendo conter atributos e campos de formulario diferentes para cada uma de suas instancias 

(eu entendo o que o pablo escreveu no telegram, mas não sei muito bem como transcrever aqui )

## 5. Referências
