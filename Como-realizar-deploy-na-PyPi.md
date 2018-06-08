| Autor | Data |   
| ----- | ----- |
| Álax Alves| 07/06 |

## Fazendo upload para o PyPi em 7 passos

### Passos:

1. Crie uma conta na [PyPI](https://pypi.org/) e [PyPi Test](https://test.pypi.org/).

2. Ative a sua conta através do link fornecido no email registrado.

3. Certifique-se que seu projeto possui as dependencias [Twine](https://pypi.org/project/twine/) e [Wheel](https://wheel.readthedocs.io/en/stable/) instaladas.

4. Configure o seu arquivo `setup.py` para que respeite as diretrizes no PyPi, como no [exemplo](https://github.com/Desenho2018-1/simian/blob/devel/setup.py)(https://github.com/Desenho2018-1/simian/blob/devel/setup.py)

5. Configure o arquivo `setup.cfg` para explicitar a Licença do seu projeto e utilizar o Wheel para construir pacote genéricos, como no [exemplo](https://github.com/Desenho2018-1/simian/blob/devel/setup.cfg)

6. Construa o seu pacote usando o Wheel
`python setup.py sdist bdist_wheel`

Isso irá criar uma pasta chamada `dist` em seu repositório.

7. Faça o upload do seu pacote recém criado usando o Twine:
`twine upload -u nome-do-usuario -p senha-do-usuario dist/*`