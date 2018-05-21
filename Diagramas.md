# **Histórico de edição**

|  Autor | Data  |   
|---|---|
| Josué Nascimento | 20/05 |
| Álax Alves | 20/05 |
| Roger Lenke | 21/05 |

## 1. Introdução

O diagrama de classes é o diagrama principal utilizado para representar e documentar a estrutura do Pan-Pan Framework. Ele identifica os _Hot Spots_ e também os _Frozen Spots_, mostrando os pontos de reutilização que podem ser utilizados pelo desenvolvedor.

## 2. Diagrama de Classes
### 2.1 _Hot Spots_

Em relação à estrutura de um framework, as suas partes variáveis são chamadas de hot spots, já as fixas, são chamadas de frozen spots. Os frameworks em que os hot spots são implementados através da especialização de classes abstratas são chamados de frameworks de caixa branca. Já os frameworks em que os hot spots são implementados através da composição de componentes são chamados de frameworks de caixa preta.

O hot_spots podem ser identificados no diagrama pelas classes verdes.

| Hot Spot | Descrição|   
|---|---|
|   |   |

### 2.2 _Frozen Spots_ 

Frozen Spots definem a arquitetura básica do framework, são aspectos dos quais não poderão ser mudados em cada instância do do framework. Esses pontos também são chamamos de core do framework.

Os frozen spots podem ser identificados no diagrama pelas classes vermelhas.

| Frozen-Spot | Descrição|   
|---|---|
| Groups | Repositório com um conjunto de Groups-things|
|Groups-things|Objetos customizáveis para a criação de acordo com o desejo do usuário |

### 2.3 Diagrama