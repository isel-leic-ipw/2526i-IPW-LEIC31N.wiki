<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

## 0 - Sumário
- Anuncios
- Trabalho prático #2
- Open API Definition
- Exercícios

---

## Anuncios
- `2º trabalho - entrega`: 23/11/2025
- `3º e 4º trabalho - enunciado`: Est. 01/12/2025
- `3º trabalho - entrega`: 15/12/2025
- `4º trabalho - entrega`: 05/01/2025
---

## Trabalho Pratico #2

- `Data entrega` – 23/11/2025
- `Formato` – Grupos de 3 elementos
- `Enunciado` – [link](https://github.com/isel-leic-ipw/2526i-IPW-LEIC31N/wiki/%23-Trabalho-02)

---


## Open API Definition
- `Conceito`: Standard de mercado utilizado para documentar uma api, descrever a sua exposição e consumo.
- `Origem`: Herda do formato anterior antes de se tornar um standard - o Swagger
- `formato`: Ficheiro yaml
- `Referencias`:
[Open API Wikipedia](https://en.wikipedia.org/wiki/OpenAPI_Specification)

- Exemplo de Editor: 
[https://editor.swagger.io](https://editor.swagger.io/)


---
## Exercicio prático

1. Criar uma aplicação backend que exponha uma api no porto 3000 (server.mjs)
> Estrutura de users: userId, userName, userToken
> Estrutura de tasks: taskId, taskName, taskAssignedUserId

2. Criar uma web API para gerir utilizadores (saltar esta parte se não há tempo)
> web Api (users_webapi.mjs)
> serviço gerir utilizadores (users_service.mjs)
> persistir em memória (users_data_mem.mjs)

3. Criar uma web API para gerir tarefas
> web Api (tasks_webapi.mjs)
> serviço gerir tarefas (tasks_service.mjs)
> persistir em memória (tasks_data_mem.mjs)

4. Funcionalidades (sem user)
> Listar tarefas
> Criar Tarefa

5. Criar middleware para validação de Header de autorização (com user)
> Listar tarefas


