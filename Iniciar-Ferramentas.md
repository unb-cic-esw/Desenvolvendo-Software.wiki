### Objetivo

Ao final deste guia teremos um servidor simples em Python/Flask sendo executado um servidor remoto (Heroku).

### Ferramentas 

- Python 3.x 
- Unittest
- Flask
- GitHub
- Travis
- Heroku

### Iniciar ambiente Python/Flask

- [Montar ambiente Python](https://github.com/unb-cic-esw/Desenvolvendo-Software/wiki/wiki-do-curso)
- Monstar ambiente Flask
  - Instalar Flask
```bash
$ pip install Flask
```
  - Criar arquivo teste de um servidor simples de Flask usando unittest : [test_flask.py](https://pastebin.com/5paSsA80)
  - Criar servidor simples em Flask : [main.py](https://pastebin.com/kMe6PECf)

### GitHub/Travis/Heroku

- GitHub
  - Criar repositório no GitHub para colocar sua aplicação
- Travis
  - Criar conta no [Travis](https://travis-ci.org/)
  - Linkar repositório criado no GitHub
  - Adicionar arquivo [.travis.yml](https://pastebin.com/2k3Mh5GT)
  - Adicionar os arquivos criados e dar push no repositório

<p align="center">
  <img src="https://i.imgur.com/VRgxeAR.png" heigh="100px" />
</p>

- Heroku
  - Criar conta no [Heroku](https://www.heroku.com/) 
  - Instalar [heroku cli](https://devcenter.heroku.com/articles/heroku-cli)
  - Criar arquivo [Procfile](https://pastebin.com/S90WCu2h)
  - Adicionar todos alterações no repositório no git (git add)
  - Criar arquivo teste de aplicação no heroku [test_heroku.py](https://pastebin.com/15KVGdv3) para verificar sucesso do objetivo após o próximo passo
  - Configurar heroku pelo terminal
```bash
$ heroku login
$ heroku apps:create appname
$ git push heroku localbranch:master
```

Sua aplicação estará servida na url https://appname.herokuapp.com/ com o conteúdo ```Hello World.``` na primeira página. Well done! :+1: 
