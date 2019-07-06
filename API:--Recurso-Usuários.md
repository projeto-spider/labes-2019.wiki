## Listar usuários

**Método:** `GET`

**URL:** `/api/users`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)
* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** Array de [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Filtrar usuários

**Método:** `GET`

**URL:** `/api/users?username=name&paginate=false`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)
* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Query string
Nome | Tipo | Descrição | Exemplo
-|-|-|-
useranme | String | Busca por nome | '%meio%','inicio%','fim%'
paginate | Booleano | Ignora paginação | 'false'

### Retorno

**Status:** 200

**Corpo:** Array de [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Ver usuário

**Método:** `GET`

**URL:** `/api/users/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Parâmetros do URL

**`id`**: Chave primária do usuário.

### Retorno

**Status:** 200

**Corpo:** [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Cria usuário

**Método:** `POST`

**URL:** `/api/users`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`username`**: Nome de usuário.

**`password`**: Senha.

**`email`**: E-mail do usuário.

**`role`**: Papel do usuário `'admin'|'teacher'`.

### Retorno

**Status:** 201

**Corpo:** [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Atualiza usuário

**Método:** `PUT`

**URL:** `/api/users/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`password`**: Senha.

### Retorno

**Status:** 200

**Corpo:** [User](https://github.com/projeto-spider/labes-2019/wiki/API:-User)

## Exceções
Código | Descrição
-|-
FORBIDDEN | Pode ocorrer se um professor tentar atualizar uma senha que não seja a sua