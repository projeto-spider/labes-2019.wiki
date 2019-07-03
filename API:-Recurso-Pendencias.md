## Cria pendências

**Método:** `POST`

**URL:** `/api/students/:studentId/pendencies/batch`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`Array de Number`**: Lista com ids das disciplinas que serão associadas (e que devem ser mantidas também) ao estudante

### Retorno

**Status:** 201

**Corpo:** Array de [Pendency](https://github.com/projeto-spider/labes-2019/wiki/API:-Pendency)

## Listar pendencias do Estudante

**Método:** `GET`

**URL:** `/api/students/:studentId/pendencies/`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** Array de [Pendency](https://github.com/projeto-spider/labes-2019/wiki/API:-Pendency)

## Mostra uma pendência

**Método:** `GET`

**URL:** `/students/:studentId/pendencies/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 200

**Corpo:** [Pendency](https://github.com/projeto-spider/labes-2019/wiki/API:-Pendency)