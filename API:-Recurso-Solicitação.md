## Requisições de Entrada

**Método:** `POST`

**URL:** `/api/solicitations`

### Corpo

**`name`**: Nome de usuário.

**`email`**: Endereço de correio eletrônico.

**`registrationNumber`**: Número de Matrícula. (Opcional)

**`type`**: Lista de e-mail.

### Retorno

**Status:** 201

**Corpo:** 

* `name`: String
* `email`: String
* `registrationNumber`: String
* `type`: String

### Exceções

Código | Descrição
-|-
INVALID_REQUEST | `name`, `email` ou `type` não fornecidos.
UNPROCESSABLE_ENTITY | `email` e-mail duplicado ou `registrationNumber` inválido.
