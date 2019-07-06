## Listar estudantes

**Método:** `GET`

**URL:** `/api/students`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)
* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)

### Query String

Nome | Tipo | Descrição | Exemplos
-|-|-|-
name | String | Busca por nome. | 'LUCAS SOUZA' (nome exato), 'LUCAS%' (começa com 'LUCAS'), '%SOUZA%' (contém 'SOUZA')
registrationNumber | String | Busca por matrícula | '201504940001'
minCrg | Number | Busca por CRG mínimo | 5
maxCrg | Number | Busca por CRG máximo | 8
eqCrg | Number | Busca por CRG exato | 7
course | [Student#course](https://github.com/projeto-spider/labes-2019/wiki/API:-Student) | Busca por curso | 'cbcc' ou 'cbsi'
email | String | Busca por email | 'foo@example.com'
isFit | Boolean | Busca por aptidão | 0, 1
isConcluding | Boolean | Busca por conclusão do curso | 0, 1
isActive | Boolean | Busca por atividade | 0, 1
isForming | Boolean | Busca por formandos | 0, 1
isGraduating | Boolean | Busca por graduação | 0, 1
academicHighlight | Boolean | Busca por destaques acadêmicos | 0, 1
cancelled | Boolean | Busca por alunos cancelados | 0, 1
prescribed | Boolean | Busca por alunos prescritos | 1
mailingList | [User#mailingList](https://github.com/projeto-spider/labes-2019/wiki/API:-User) | Busca por lista de email | 'active', 'graduating'...
noDefense | Boolean | Quando true, retorna apenas alunos sem defesa.

### Retorno

**Status:** 200

**Corpo:** Array de [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)

## Ver estudante

**Método:** `GET`

**URL:** `/api/students/:id`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Parâmetros do URL

**`id`**: Chave primária do estudante.

### Retorno

**Status:** 200

**Corpo:** [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)

## Ordenar estudante

**Método:** `GET`

**URL:** `/api/students/?sort=parameter&order=disposition`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Parâmetros do URL

**`parameter`**: name para ordenar pelo nome ou registrationNumber para ordenar pela matrícula.

**`disposition`**: asc para ordenar no sentido crescente ou desc para ordenar no sentido decrescente.

### Retorno

**Status:** 200

**Corpo:** Array de [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)

## Ver mudanças de listas de email

**Método:** `GET`

**URL:** `/api/students/email-changes?mailingList=?`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Parâmetros do URL

**`mailingList`**: `active`, `concluding`, `freshman`.

### Retorno

**Status:** 200

**Corpo:**

```json
{
  "additions": [
    {
      "id": "identificador",
      "name": "Nome",
      "email": "email@example.com",
      "type":"student|solicitation"
    }
  ],
  "deletions": [
    {
      "id": "identificador",
      "name": "Nome",
      "email": "email@example.com",
      "type":"student|solicitation"
    }
  ]
}
```

## Salvar mudanças de listas de email

**Método:** `POST`

**URL:** `/api/students/update-mailing-list`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Corpo

**`mailingList`**: 'active', 'concluding', 'freshman'.

**`type`**: 'add', 'remove'

**`studentIds`**: Array com identificadores dos estudantes

**`solicitationIds`**: Array com identificadores das solicitações

### Retorno

**Status:** 200

**Corpo:**

```json
{
	"additions": 10,
	"deletions": 5
}
```

**Método:** `GET`

**URL:** `/api/students/:id/concluding-certificate`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Parâmetros do URL

**`id`**: Chave primária do estudante.

### Retorno

**Status:** 200

**Corpo:** Stream (pdf)

**Método:** `GET`

**URL:** `/api/students/:course/attendance-register`

### Implementa

* [API: Requer Autenticação](https://github.com/projeto-spider/labes-2019/wiki/API:-Requer-Autentica%C3%A7%C3%A3o)

### Parâmetros do URL

**`course`**: [Student#course](https://github.com/projeto-spider/labes-2019/wiki/API:-Student): 'cbcc' ou 'cbsi'.

### Retorno

**Status:** 200

**Corpo:** Stream (pdf)