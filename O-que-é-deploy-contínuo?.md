Deploy Contínuo
---------------

### Deploy

Deploy é o ato implantar o produto produzido no servidor de aplicação, ou seja, entregar o produto ao cliente, seja ele em ambiente de desenvolvimento, stagging ou produção.
 
<p align="center">
  <img src="https://i.imgur.com/6eyj5lx.png" height="100">
</p>

### Ambientes de Deploy

Algumas equipes de desenvolvimento usam o seguinte fluxo abaixo com múltiplos ambientes para deploy:

<p align="center">
  <img src="https://confluence.atlassian.com/adminjiraserver072/files/895916394/895916395/1/1493365786805/JIRA-DP-architecture-strategy.png" height="300" /> 
</p>

### Deploy Contínuo

O deploy contínuo é o ato de implantar o produto no servidor em algum ambiente sem intervenção humana, somente uma falha de testes (um build que falhou) irá impedir que a implantação seja realizada.

Uma recomendação de ferramentas para fazer um bom CI/CD seria utilizar o GitHub, Travis e o Heroku. 

Exemplo com ambiente de produção com GitHub workflow:

- GitHub
  - Branch master no github;
  - Proteger a branch master para aceitar push somente com [estado aceito no Pull Request](https://help.github.com/articles/about-required-status-checks/);
  - Branch feature-x com código da funcionalidade x sendo desenvolvida na sprint atual;
  - Ao terminar feature-x, envia PR para branch master.

- Travis
  - Configurar build e testes a cada push na master;
  - Configurar deploy no Heroku para cada push bem sucedido na branch master.

- Heroku
  - Criar dino com buildpack do ambiente que está desenvolvendo (e.g. [buildpack de python](https://github.com/heroku/heroku-buildpack-python))

<p align="center">
  <img src="http://www.smlcodes.com/wp-content/uploads/2017/05/GitHub_SmlCodes_Tutorial-1.jpeg" height="300" /> 
</p>
