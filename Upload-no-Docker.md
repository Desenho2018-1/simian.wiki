| Autor | Data |   
| ----- | ----- |
| Álax Alves| 09/06 |
| Álax Alves| 13/06 |

## Como foi configurado no Simian

```
deploy:
  - provider: script
    script: bash scripts/sh/docker-deploy.sh
    on:
      branch: master
```

O _stage_ de deploy do travis reconhece o Docker por default, porém foi escolhido realizá-lo atráves de um script específico, no caso o `docker-deploy.sh` já que são feitas configurações adicionais.

O script pode ser visto abaixo:

```
#!/bin/bash

# Represents the latest version of the project according to setup.py file
VERSION=$(python setup.py --version)

echo "Latest Simian version is $VERSION";

# double validation in script and in .travis.yml
if [[ "${TRAVIS_BRANCH}" == "master" ]]; then
	echo "Deploying to Docker registry latest Simian...";
	docker login -u "$DOCKER_USERNAME" -p "$DOCKER_PASSWORD";
	docker build -f /home/travis/build/Desenho2018-1/simian/scripts/docker/Dockerfile -t simian:"$VERSION" .;
	docker tag simian:$VERSION $DOCKER_USERNAME/simian:$VERSION;
	docker push alaxalves/simian:"$VERSION";
else
	echo "Skipping Docker registry deploy";
fi;
```

Aqui temos que obtém-se a última versão do Simian a partir do arquivo `setup.py`, de maneira que é feita uma nova validação da branch em shell, se estivermos na branch master então é realizado um upload da última versão do Simian no registry.

## Fazendo upload para o Docker em 5 passos

### Passos:

1. Crie uma conta no [DockerHub](https://hub.docker.com/)

2. Ative a sua conta através do link fornecido no email registrado.

3. Crie um script Dockerfile com comandos necessários a construção do seu ambiente.

4. Gere uma imagem da sua aplicação
```
docker build -t nome-de-usuario/nome-da-imagem:versao-da-imagem -f caminho/do/dockerfile .
```

4. Faça login no docker através do terminal
```
docker login
```

5. Suba sua imagem para o seu registry
```
docker push nome-de-usuario/nome-da-imagem:versao-da-imagem
```

Confira sua mais nova imagem em https://hub.docker.com/r/nome-de-usuario/nome-da-imagem/

## Configurando deploy contínuo no Travis CI para o Docker em 3 passos

### Passos:

1. Escreva um script que execute os passos para deploy.

2. Tendo configurado uma primeira vez o [Upload no Docker](#fazendo-upload-para-o-docker-em-5-passos), coloque em seu `.travis.yml` a seguinte _task_, por exemplo.

```
deploy:
  - provider: script
    script: caminho/para/o/seu/script.sh
    on:
      branch: master
```

E Pronto! Está configurado o deploy no DockerHub.