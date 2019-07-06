## Ver configuração

**Método:** `GET`

**URL:** `/api/settings/:key`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Parâmetros do URL

**`key`**: Valor do campo `key`.

### Retorno

**Status:** 200

**Corpo:** [Setting](https://github.com/projeto-spider/labes-2019/wiki/API:-Setting)

Ou

**Status:** 204.

**Corpo:** vazio.


## Criar ou Atualizar uma Configuração

**Método:** `PUT`

**URL:** `/api/settings/:key`

### Parâmetros do URL

**`key`**: Valor do campo `key`.

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`value`**: JSON válido.

### Retorno

**Status:** 200

**Corpo:** [Setting](https://github.com/projeto-spider/labes-2019/wiki/API:-Setting)

## Exceções
Código | Descrição
-|-
INVALID_REQUST | Caso JSON do `value` seja inválido.

## Listar configurações

**Método:** `GET`

**URL:** `/api/settings`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)
* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** Array de [Setting](https://github.com/projeto-spider/labes-2019/wiki/API:-Setting)