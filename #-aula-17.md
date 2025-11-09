<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

# Sumário
- Introdução ao elasticsearch

---
# Referencias
[Rest API](https://www.elastic.co/docs/api/doc/elasticsearch-serverless/)

[Instalação/Quick-start](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/local-development-installation-quickstart)

---
# História
* Base de dados NoSQL baseada em Lucene (Apache Foundation)
* Insere-se no dominio das base de dados documentais
* Utilizada largamente em:
  * para motores de busca em pesquisas textuais
  * Bases de dados de Logs
* Muitas vezes agrupado na arquitetura ELK (Elasticsearch/Logstash/Kibana)

# Conceitos
* Index - Equiparado a uma BD/Tabela
* Document - Registo em formato JSON 
* Field - Atributos dos documentos

# Capacidades
* Full Text Search
* Agregações
* Escalabilidade horizontal
* API Rest - Toda a comunicação com a BD é feita através da API REST

---
# API Rest
#### Formato do URL
`http(s)://[server]:[port]/[index name]`
Exemplo:
```json
GET http://localhost:9200/tarefas
```
#### HTTP Method - Importante recordar
* GET - Obter, Listar
* PUT - Criar
* POST - Atualizar
* DELETE - Eliminar


---
# Exemplos de Administração
```shell
@host = localhost
@port = 9200
```
#### Detalhe sobre a BD
```json
http://{{host}}:{{port}}
```
```
GET http://{{host}}:{{port}}
```

#### Obter todos os indices
```json
http://{{host}}:{{port}}/_all
```
```
GET http://{{host}}:{{port}}/_all
```

# Exemplos de Utilização
```shell
@host = localhost
@port = 9200
```
#### Create index
> ```json
> PUT http://{{host}}:{{port}}/{{index}}
> ```
> ```
> ###
> # Criar um Indice
> PUT http://{{host}}:{{port}}/tasks
> ```

#### Eliminar um indice
> ```json
> DELETE http://{{host}}:{{port}}/{{index}}
> ```
> ```
> ###
> # Eliminar um Indice
> DELETE http://{{host}}:{{port}}/tasks
> ```

#### Criar documento com POST
> ```json
> POST http://{{host}}:{{port}}/{{index}}/_doc
> ```
> ```
> ###
> # Criar documento com POST
> POST http://{{host}}:{{port}}/tasks/_doc
> Content-Type: application/json
> 
> { "taskId": 1, "taskName": "Limpar o pó", "taskAssignedUser": "1"}
> ```

#### Criar documento com PUT
> ```json
> POST http://{{host}}:{{port}}/{{index}}/_doc/{{id}}
> ```
> ```
> ###
> # Criar documento com POST
> PUT http://{{host}}:{{port}}/tasks/_doc/23
> Content-Type: application/json
> 
> { "taskId": 23, "taskName": "Limpar o pó", "taskAssignedUser": "1"}
> ```

#### Lista um indice
> ```json
> POST http://{{host}}:{{port}}/{{index}}/_search
> ```
> ```
> ###
> # Lista um indice
> GET http://{{host}}:{{port}}/tasks/_search
> Content-Type: application/json
> ```

#### Obter um documento {{id}}
> ```json
> GET http://{{host}}:{{port}}/{{index}}/_doc/{{id}}
> ```
> ```
> ###
> # Obter um documento
> GET http://{{host}}:{{port}}/tasks/_doc/23
> Content-Type: application/json
> ```

#### Eliminar um documento {{id}}
> ```json
> DELETE http://{{host}}:{{port}}/{{index}}/_doc/{{id}}
> ```
> ```
> ###
> # Eliminar um documento
> DELETE http://{{host}}:{{port}}/tasks/_doc/23
> Content-Type: application/json
> ```

#### Pesquisa de documentos
> ```json
> GET http://{{host}}:{{port}}/{{index}}/_search
> ```

> ```
> ###
> # Pesquisa de documentos
> GET http://{{host}}:{{port}}/tasks/_search
> Content-Type: application/json
> 
> {
>     "query": {
>         "match": {
>             "taskAssignedUser": "1"
>         }
>     }
> }
> ```

> ```
> ###
> # Melhorando a pesquisa - Paginação
> GET http://{{host}}:{{port}}/tasks/_search?from=0&size=1
> Content-Type: application/json
> 
> {
>     "query": {
>         "match": {
>             "taskAssignedUser": "1"
>         }
>     }
> }


