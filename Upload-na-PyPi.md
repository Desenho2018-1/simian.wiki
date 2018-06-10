| Autor | Data |   
| ----- | ----- |
| Álax Alves| 07/06 |
| Álax Alves| 08/06 |
| Álax Alves| 09/06 |

## Como foi configurado no Simian

```
deploy:
  - provider: pypi
    user: alaxalves
    password:
      secure: A9BgjsRjxt.....
    on:
      branch: master
      python: 3.5
```

O _stage_ de deploy do travis reconhece o PyPi como provedor default, o que facilita bastante a vida do desenvolvedor, daí é só adicionar as suas credenciais - encriptadas - e configurar algo a mais que deseja configurar, como a branch de deploy por exemplo.

## Fazendo upload para o PyPi em 7 passos

### Passos:

1. Crie uma conta na [PyPI](https://pypi.org/) e [PyPi Test](https://test.pypi.org/).

2. Ative a sua conta através do link fornecido no email registrado.

3. Certifique-se que seu projeto possui as dependências [Twine](https://pypi.org/project/twine/) e [Wheel](https://wheel.readthedocs.io/en/stable/) instaladas.

4. Configure o seu arquivo `setup.py` para que respeite as diretrizes no PyPi, como no [exemplo](https://github.com/Desenho2018-1/simian/blob/devel/setup.py).

5. Configure o arquivo `setup.cfg` para explicitar a Licença do seu projeto e utilizar o Wheel para construir pacote genéricos, como no [exemplo](https://github.com/Desenho2018-1/simian/blob/devel/setup.cfg).

6. Construa o seu pacote usando o Wheel.
`python setup.py sdist bdist_wheel`

Isso irá criar uma pasta chamada `dist` em seu repositório.

7. Faça o upload do seu pacote recém criado usando o Twine.
`twine upload -u nome-do-usuario -p senha-do-usuario dist/*`

## Configurando deploy contínuo no Travis CI para o PyPi em 3 passos

### Passos:

1. Tendo configurado uma primeira vez o [Upload na PyPi](#fazendo-upload-para-o-pypi-em-7-passos), coloque em seu `.travis.yml` a seguinte _task_, por exemplo.

```
deploy:
  provider: pypi
  user: username-no-pypi
  password: senha-no-pypi
  on:
    branch: uma-branch-estável
```
O travis dá suporte ao PyPi por padrão, de modo que apenas colocando os _steps_ acima você terá configurado o deploy automatizado.

2. Claro que você não quer sua senha no PyPi acessível ao mundo, por isso encripte a sua senha usando a _gem_, ou pacote do travis.
    a. Baixe a gem do travis:
    ```
    gem install travis
    ```
    
    b. Encripte a sua senha do PyPi:
    ```
    travis encrypt --add deploy.password
    ```

3. Após isso a gem irá automaticamente encriptar sua senha no `.travis.yml` e seu yml irá ficar algo como:
```
deploy:
  provider: pypi
  user: username-no-pypi
  password:
    secure: aqui-irá-aparecer-uma-hash-enorme-que-representa-a-sua-senha-encriptada
  on:
    branch: uma-branch-estável
```

E pronto! Temos configurado o deploy contínuo!

## Referências
 - [Publishing a Package to PyPI using Travis](https://openedx.atlassian.net/wiki/spaces/OpenOPS/pages/41911049/Publishing+a+Package+to+PyPI+using+Travis)
- [PyPI deployment](https://docs.travis-ci.com/user/deployment/pypi/)