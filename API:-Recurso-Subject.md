## Salvar disciplinas

**Método:** `POST`

**URL:** `/api/subjects`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`name`**: Nome da disciplina

### Retorno

**Status:** 201

**Corpo:** [Subject](https://github.com/projeto-spider/labes-2019/wiki/API:-Subject)

### Exceções

Código | Descrição
-|-
INVALID_REQUEST | Quando o nome da disciplina não é informado
UNPROCESSABLE_ENTITY | Quando a disciplina já existe

## Salvar mudanças de Disciplinas

**Método:** `PUT`

**URL:** `/api/subjects/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`name`**: Nome da disciplina

### Retorno

**Status:** 200

**Corpo:** [Subject](https://github.com/projeto-spider/labes-2019/wiki/API:-Subject)

### Exceções

Código | Descrição
-|-
INVALID_REQUEST | Quando o nome da disciplina não é informado
UNPROCESSABLE_ENTITY | Quando a disciplina já existe

## Listar disciplinas

**Método:** `GET`

**URL:** `/api/subjects`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)
* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Parâmetros do URL

**`paginate`**: Se igual a 'false' retorna todas as disciplinas, ignorando paginação (padrão quando não informado é 'true')

### Retorno

**Status:** 200

**Corpo:** Array de [Subject](https://github.com/projeto-spider/labes-2019/wiki/API:-Subject)

## Mostrar disciplina

**Método:** `GET`

**URL:** `/api/subjects/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** [Subject](https://github.com/projeto-spider/labes-2019/wiki/API:-Subject)

## Deleta disciplina

**Método:** `DEL`

**URL:** `/api/subjects/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** {}