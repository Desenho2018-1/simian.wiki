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
| Group  | A estrutura básica do framework. Ao extender essa classe, o usuário pode criar a estrutura de grupo que seja compatível com o domínio do problema. |
| User | O framework oferece uma estrutura básica de usuário, que pode ser extendida pelo desenvolvedor para personalização. A extensão é necessária porque o framework oferece uma estrutura básica de notificação para seus usuários.|
| ManageableObject | Esta é classe utilizada para criar a estrutura dos possíveis objetos gerenciáveis que sejam compatíveis com o domínio. |
| ManageableObjectComposite | Esta classe pode ser utilizada para criar composições dos objetos gerenciáveis, de modo que um único objeto seja composto de vários, porém tratados da mesma maneira. |

### 2.2 _Frozen Spots_ 

Frozen Spots definem a arquitetura básica do framework, são aspectos dos quais não poderão ser mudados em cada instância do do framework. Esses pontos também são chamamos de core do framework.

Os frozen spots podem ser identificados no diagrama pelas classes vermelhas.

| Frozen-Spot | Descrição|   
|---|---|
| VerificationToken | Este é o token de verificação para a conta de usuário. É fixo, o usuário não utiliza. |
| Notification | Esta é a classe de notificação utilizada para avisar usuários das atividades no grupo. |
| Event | Esta é a classe utilizada para criar e marcar eventos do grupo. Classe fixa |

### 2.3 Diagrama

[[FrameworkClassDiagram.png]]