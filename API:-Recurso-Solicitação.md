## Requisições de Entrada

**Método:** `POST`

**URL:** `/api/solicitations`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Requer Validação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Valida%C3%A7%C3%A3o)

### Corpo

**`name`**: Nome de usuário.

**`email`**: Endereço de correio eletrônico.

**`registrationNumber`**: Número de Matrícula. (Opcional)

**`type`**: Lista de e-mail.

**`course`**: Curso.

**`admissionType`**: Forma de Ingresso.

### Retorno

**Status:** 201

**Corpo:** 

* `name`: String
* `email`: String
* `registrationNumber`: String
* `type`: String
* `course`: enum:['cbcc', 'cbsi', 'other']
* `admissionType`: enum:['psufpa', 'sisu', 'other']

### Exceções

Código | Descrição
-|-
INVALID_REQUEST | `name`, `email`, `type`, `course` ou `admissionType` não fornecidos.
UNPROCESSABLE_ENTITY | `email` e-mail duplicado ou `registrationNumber` inválido.
