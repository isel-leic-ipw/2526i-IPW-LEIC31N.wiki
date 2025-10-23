<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

## Sumário
- 1.Recap aplicação ultima aula
- 2.Conceito de middleware
- 3.Divisão aplicacional

## Mensagens
- Enunciado do trabalho #2

---

## 1. Recap aplicação ultima aula
### https://github.com/isel-leic-ipw/2526i-IPW-LEIC31N/wiki/aula-11#requirements

---

## 2. Conceito de Middleware
- Capa de interceção de pedidos
- Permite execução de lógica complementar
- Execução de "politicas" transversais
- Modificar os objetos de req e res antes de passar á aplicação (e.g. token por user)
- Passar o controlo ao proximo middleware atraves do metodo next()
- Ou terminal o ciclo de execução enviando resposta.

---

## 3. Divisão de aplicação
- Front (web, App, ...)
- server
- webapi (<dominio>_webapi.mjs)
- serviços (<dominio>_service.mjs
- dados (<dominio_data_<tipo>.mjs)
- BD