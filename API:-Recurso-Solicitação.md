## Requisições de Entrada

**Método:** `POST`

**URL:** `/api/solicitations`

### Corpo

**`name`**: Nome de usuário.

**`email`**: Endereço de correio eletrônico.

**`registrationNumber`**: Número de Matrícula. (Opcional)

### Retorno

**Status:** 201

**Corpo:** 

* `name`: String
* `email`: String
* `registrationNumber`: String

### Exceções

Código | Descrição
-|-
INVALID_REQUEST | `name` ou `email` não fornecidos.
UNPROCESSABLE_ENTITY | `email` e-mail duplicado ou `registrationNumber` inválido.
