| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury| 10/06 |


# Estilos arquiteturais evidenciados no projeto Simian

## Orientado a eventos

Na biblioteca utilizada no projeto como base na construção do nosso projeto, [pygame](https://www.pygame.org/news), existe preocupação com a gerência de eventos, pois durante a execução de jogos, são as ações do jogador que vão ditar o que ocorrerá. Existem os seguintes tipos de eventos:

```
QUIT             none
ACTIVEEVENT      gain, state
KEYDOWN          unicode, key, mod
KEYUP            key, mod
MOUSEMOTION      pos, rel, buttons
MOUSEBUTTONUP    pos, button
MOUSEBUTTONDOWN  pos, button
JOYAXISMOTION    joy, axis, value
JOYBALLMOTION    joy, ball, rel
JOYHATMOTION     joy, hat, value
JOYBUTTONUP      joy, button
JOYBUTTONDOWN    joy, button
VIDEORESIZE      size, w, h
VIDEOEXPOSE      none
USEREVENT        code
```

Para lidar com esses eventos, existe o módulo [pygame.event](https://www.pygame.org/docs/ref/event.html). Subsistemas devem avisar ao módulo pygame.event que desejam se subscrever para eventos específicos. É implementado usando o padrão de projeto _Observer_.

## Orientado a Serviços
 
# Outros Estilos Arquiteturais estudados

## Stand-Alone

## Cliente-servidor

## P2P

## Objetos distribuídos

## N-camadas

## Filtros e dutos

## Repositório

# Referências

SERRANO, Milene, Arquitetura e Desenho de Software, Aulas 22-24. Slides.