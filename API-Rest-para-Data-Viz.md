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