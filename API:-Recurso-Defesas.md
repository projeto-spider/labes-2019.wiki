## Salvar de defesas de TCC

**Método:** `POST`

**URL:** `/api/defenses`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

Objecto no formato [Defense](https://github.com/projeto-spider/labes-2019/wiki/API:-Defense)

### Retorno

**Status:** 201

**Corpo:** [Defense](https://github.com/projeto-spider/labes-2019/wiki/API:-Defense)

### Exceções
Código | Descrição
-|-
INVALID_REQUEST | Quando um dos campos obrigatórios não é informado

## Salvar mudanças de defesas de TCC

**Método:** `PUT`

**URL:** `/api/defenses`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

Objecto no formato [Defense](https://github.com/projeto-spider/labes-2019/wiki/API:-Defense)

### Retorno

**Status:** 200

**Corpo:** [Defense](https://github.com/projeto-spider/labes-2019/wiki/API:-Defense)

### Exceções
Código | Descrição
-|-
MISSING_GRADE | Quando o status é alterado para 'done' mas a defesa não tem nota

## Listar defesas de TCC

**Método:** `GET`

**URL:** `/api/defenses`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Parâmetros do URL

**`status`**: Status da defesa

**`course`**: Curso do aluno

**`query`**: Nomes dos estudantes separados por vírgula

### Retorno

**Status:** 200

**Corpo:** Array de [Defense](https://github.com/projeto-spider/labes-2019/wiki/API:-Defense)

## Deleta defesa

**Método:** `DEL`

**URL:** `/api/defenses/:id`

Não funciona com defesas com `status === 'done'`.

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Retorno

**Status:** 204

**Corpo:** {}