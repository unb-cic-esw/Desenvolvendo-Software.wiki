Deploy Contínuo
---------------

### Deploy

Deploy é o ato implantar o produto produzido no servidor de aplicação, ou seja, entregar o produto ao cliente, seja ele em ambiente de desenvolvimento, stagging ou produção.
 
![Deploy](https://i.imgur.com/6eyj5lx.png)

### Ambientes de Deploy

Algumas equipes de desenvolvimento usam o seguinte fluxo abaixo com múltiplos ambientes para deploy:

![dev-stagging-prod](https://confluence.atlassian.com/adminjiraserver072/files/895916394/895916395/1/1493365786805/JIRA-DP-architecture-strategy.png)

### TDD e CD

Normalmente em um ambiente ágil utilizando TDD (Test-Driven-Development) a produção de código com deploy contínuo segue os seguintes passos: 

- Linha de planejamento do produto (estórias de usuário);
- aprovação das estórias com os clientes;
- teste;
- desenvolvimento;
- análise de código (se build com os testes passam);
- deploy no servidor de desenvolvimento;
- checar critérios de aceitação com os clientes;
- deploy no servidor de produção.