Este projeto usa [AWS Elastic Beanstalk](https://docs.aws.amazon.com/elastic-beanstalk/index.html) para gerenciar as aplicações.

É recomendado usar o [EB CLI](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html) para realização de deploys.

## 1 Instalando o EB CLI

Siga os passos no tutotial oficial para a instalação do EB CLI: https://github.com/aws/aws-elastic-beanstalk-cli-setup

## 2 Configurando EB CLI

`eb init` Siga as instruções indicando:
* região
* suas credenciais AWS (access-id e access-key)
* aplicação: dadosjusbr-prod
* usando Docker
* e pares de chaves SSH

