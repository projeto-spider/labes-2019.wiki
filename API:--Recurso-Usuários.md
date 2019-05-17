## Listar usuários

**Método:** `GET`

**URL:** `/api/users`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** Array de [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Ver usuário

**Método:** `GET`

**URL:** `/api/users/:id`

### Parâmetros do URL

**`id`**: Chave primária do usuário.

### Retorno

**Status:** 200

**Corpo:** [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)