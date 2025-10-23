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

## 1 - Trabalho Pratico #2

- `Data entrega` – 23/11/2025
- `Enunciado` – [link](https://github.com/isel-leic-ipw/2526i-IPW-LEIC31N/wiki/%23-Trabalho-02)

---


## 1 - Exercicio Pratico #2

### Student Management API

Using the **Express** library in Node.js, create a **Web API** to manage a collection of students stored in memory (using an array). Each student must have the following properties:

- `id` – automatically generated unique identifier
- `name` – string representing the student's name
- `number` – numeric student number

---

#### Requirements

The API must support the following operations:

| HTTP Method | Path Template              | Description                                                                 |
|--------------|------------------------|-----------------------------------------------------------------------------|
| GET          | `/students`            | Returns all students. Supports a query string parameter `limit` to restrict the number of students returned. |
| GET          | `/students/:id`        | Returns the student with the specified `id`.                               |
| POST         | `/students`            | Creates a new student. Requires a JSON body with `name` and `number`.      |

---

#### Additional Notes

- All responses must be in **JSON format**.
- The API should handle errors properly, returning meaningful error messages (e.g. "Student not found", "Invalid data").
- The server must run on **port 3000**.
- Students must be stored **in memory** (not in a database), using an array.

---

#### Example Request Body for Creating a Student
`POST /students`
```json
{
  "name": "Ana Silva",
  "number": 12345
}
```

#### Example Response Body
```json
{
  "id": 1,
  "name": "Ana Silva",
  "number": 12345
}
```

