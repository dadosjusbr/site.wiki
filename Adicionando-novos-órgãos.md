# MongoDB ~ PostgreSQL
Este é o passo a passo adotado para inserção de novos órgãos no site durante o processo de migração de banco de dados.
### MongoDB
Para o órgão ser colocado em produção, ele deve estar devidamente cadastrado na coleção agProto, presente no banco de dados heroku_798622w0 no MongoDB.

Para isso, basta adicionar um card com os seguintes dados: aid (sigla do órgão), name (nome completo do órgão), type (tipo - se Estadual ou Federal), entity (entidade - se Ministério ou Tribunal) e uf (unidade federativa).

Assim:
```sh
{
  "aid": "tjrs",
  "name": "Tribunal de Justiça do Rio Grande do Sul",
  "type": "Estadual",
  "entity": "Tribunal",
  "uf": "RS"
}
```
Estes órgãos são consultados por uma API. 

Uma vez realizada a coleta completa do órgão, isto é, de janeiro de 2018 até o presente momento, esses dados estarão visíveis no site juntamente aos demais órgãos de sua UF.

### PostgreSQL
Para que os dados estejam disponíveis para a pesquisa avançada, estas remunerações que foram coletadas, já presentes no MongoDB, também precisarão estar inseridas no banco de dados do PostgreSQL. Para isso, faremos uso do repositório [database-migration](https://github.com/dadosjusbr/database-migration) para migrarmos esses dados (passo a passo detalhado no README.md do repositório). Feito isso, o novo órgão também estará disponível para a pesquisa avançada. 