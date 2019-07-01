## Realizar Login

**Método:** `POST`

**URL:** `/api/auth`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Corpo

**`username`**: Nome de usuário.

**`password`**: Senha.

### Retorno

**Status:** 200

**Corpo:** 

* `user`: [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)
* `token`: String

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

**Corpo:** [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)