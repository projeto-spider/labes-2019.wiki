## Listar estudantes

**Método:** `GET`

**URL:** `/api/students`

## Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** Array de [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)

## Ver estudante

**Método:** `GET`

**URL:** `/api/students/:id`

### Parâmetros do URL

**`id`**: Chave primária do estudante.

### Retorno

**Status:** 200

**Corpo:** [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)