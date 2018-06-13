| Autor | Data |   
| ----- | ----- |
| Álax Alves | 05/06 |
| Fabíola Fleury | 13/06 |
| Matheus Joranhezon | 13/06 |

# Introdução

Podemos dizer que a engenharia de requisitos é uma forma apropriada para entender de fato o que o cliente deseja, ajuda a analisar suas necessidades, empencilhos e verificar a viabilidade das soluções possíveis. Através da engenharia de requisitos é possível negociar prazos, assim como definir um escopo claro por meio de uma especificação do sistema, reduzindo ao máximo as possíveis ambiguidades que o projeto poderia vir a ter.

# Requisitos de Qualidade

Os requisitos de qualidade representam alguns desafios no decorrer do projeto, pois estes muitas vezes são de difícel modelagem, geralmente apresentam ambiguidade e podem acabam sendo ignorados durante o desenvolvimento, tendo em vista que os desenvolvedores irão priorizar a entrega do produto no prazo estabelecido, mesmo que isto faça com que a qualidade deste seja prejudicada. Porém sua existência é crítica para o decorrer do projeto, tendo em vista que tais requisitos é que irão determinar se o produto foi feito com qualidade ou não.

Dentro do contexto do Simian, os requisitos de qualidade são mapeadas para as issues do Github, que são organizadas no KanBan da equipe fornecido pela ferramenta ZenHub. Para visualizar a escrita de uma issue basta acessar o KanBan do projeto.

# Tracking

A estratégia de rastreabilidade dos requisitos tem início na Pré Rastreabilidade, onde os requisitos começam a ser visualizados nos mais altos níveis de projeto. No Simian, a rastreabilidade de requisitos inicia-se em alto nível já que tem-se uma ideia bem consolidada da proposta. É claro que não se limita a isso, de maneira que esse _tracking_ poderá ser abstraído em níveis mais baixos.

# Fase de elicitação

Dentro do contexto do projeto, a elicitação de requisitos aconteceu em uma conversa entre os membros da equipe a respeito de quais abstrações seriam feitas de maneira a tornar a aplicação mais genérica, tendo em vista que não seria aproveitado o software anterior, implementado na primeira parte da disciplina.

Após a conversa entre os membros da equipe, as issues foram inicialmente identificadas e associadas a sua label correspondente, de modo que fosse capaz dividi-las entre a equipe e separá-las para que fossem devidamente implementadas.

Então, para assegurar-se da corretude dos requisitos inicialmente levantados, procurou-se apoio bibliográfico no que diz respeito a arquitetura de game engines, com apoio no livro "Game Engine Architecture" do autor Jason Gregory e também na bibliografia da disciplina de Arquitetura e Desenho de Software. Assim, foram verificados os requisitos e reformulados e inseridos novos quando necessários.

# Labels

Foi adotada a estrategia de que os requisitos do simian seriam mapeados na forma de _issues_ do Git, de forma que pudessem ser classificados através das [labels](https://github.com/Desenho2018-1/simian/labels), estas tem um significado que pode ser o tipo de requisito que aquela issue representa, o nível de criticidade e também que tipo de artefato as tasks dela afetarão.

### bug
Representa um bug encontrado na aplicação.
### cli
Representa aspectos relacionados ao contexto do _cli_ da aplicação.
### duplicate
Indica que essa issue já foi identificada e registrada.
### engine basics
Representa aspectos inerentes a estrutura básica de uma engine.
### enhancement
Indica uma proposição de melhoria.
### good first issue
Indica que é uma boa issue para se trabalhar a fim de iniciar contato com a aplicação.
### help wanted
Representa que o membro assinado a essa issue está enfrentando problemas com ela e necessita ajuda.
### invalid
Indica algum comportamento inesperado.
### manager
Representa histórias relacionadas a entidade Manager.
### question
Representa a necessidade de haver maiores informações a respeito.
### wontfix
Indica que não será empregado mais esforço na frente em questão.
### technical
São relacionadas a dividas técnicas do projeto e requisitos de qualidade.

# Referências

- SOMMERVILLE, I., Engenharia de Software, 9ª Edição. São Paulo: Pearson Prentice Hall, 2011.
- PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.
