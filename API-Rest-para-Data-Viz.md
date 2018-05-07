### Objetivo 

Ao final deste guia teremos uma API Rest de uma aplicação Python/Flask dentro de um servidor remoto (Heroku) para servir dados para outra aplicação (Data Viz). Exemplo de integração sugerido pelo grupo de [Youtube data monitor](https://github.com/unb-cic-esw/youtube-data-monitor/issues/24).

### API Rest

Os próximos passos exige-se que tenha completado o tutorial anterior [Iniciar Ferramentas](https://github.com/unb-cic-esw/Desenvolvendo-Software/wiki/Iniciar-Ferramentas).

- Adicionar os seguintes testes no arquivo ```test_flask.py```:
```python
    import json

    def test_get_actor_name_example(self):
        # Envia uma requisição HTTP GET para a aplicação
        result = self.app.get('/actor/example')

        self.assertEqual(result.data.decode("utf-8") , "actor name : example")

    def test_get_actor_name_json_example(self):
        # Envia uma requisição HTTP GET para a aplicação
        result = self.app.get('/actorjson/example')
        r = json.loads(result.data.decode('utf8'))
        
        self.assertEqual(r , {'actor_name' : 'example'})
```

- Adicionar os seguintes itens no arquivo ```main.py```:

```python
from flask import jsonify

@app.route('/actor/<actor_name>', methods=['GET'])
def actor_name(actor_name):
    return 'actor name : %s' % actor_name

@app.route('/actorjson/<actor_name>', methods=['GET'])
def actor_name_json(actor_name):
    return jsonify({'actor_name' : actor_name})
```
- Se testes passarem enviar deploy para Heroku
```bash
$  git push heroku branchlocal:master
```
- Se build no Heroku passar, adicionar os seguintes testes no arquivo ```test_heroku.py```:
```python
    import json

    def test_get_actor_name_example(self):
        # Envia uma requisição HTTP GET para a aplicação
        result = requests.get(
                    'https://appname.herokuapp.com/actor/example')

        self.assertEqual(result.content.decode("utf-8") , "actor name : example")

    def test_get_actor_name_json_example(self):
        # Envia uma requisição HTTP GET para a aplicação
        result = requests.get(
              'https://appname.herokuapp.com/actorjson/example')
        r = json.loads(result.content.decode('utf8'))

        self.assertEqual(r , {'actor_name' : 'example'})

```
- Se os testes passarem então parabéns você criou sua primeira API Rest com deploy no Heroku.

Para melhorar a experiência de desenvolver um software ágil, tente escrever um pipeline no Travis para fazer integração contínua e deploy contínuo na aplicação criada no Heroku, e.g. no arquivo ```.travis.yml``` : 

```
language: python
python:
  - "3.6"
# command to install dependencies
install:
  - pip install -r requirements.txt
# command to run tests
script:
  - python -m unittest discover tests
deploy:
  provider: heroku
  api_key: $HEROKU_KEY
  app: appname
  on:
    branch: master
```