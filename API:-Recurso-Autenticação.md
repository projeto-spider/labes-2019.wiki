## Realizar Login

**Método:** `POST`

**URL:** `/api/auth`

### Implementa

* [API: Requer Autenticação](#)

### Corpo

**`username`**: Nome de usuário.
**`password`**: Senha.

### Retorno

**Status:** 200

**Corpo:** [User](#)

### Exceções

Código | Descrição
-|-
MISSING_PARAM | `username` ou `password` não fornecidos.
INVALID_CREDENTIALS | `username` ou `password` inválidos.

## Ver usuário autenticado

**Método:** `GET`

**URL:** `/api/auth`

### Parâmetros do URL

**`id`**: Chave primária do estudante.

### Retorno

**Status:** 200

**Corpo:** [User](#)