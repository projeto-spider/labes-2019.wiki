## Listar estudantes

**Método:** `GET`

**URL:** `/api/students`

### Implementa

* [API: Cabeçalhos de Paginação](https://github.com/projeto-spider/labes-2019/wiki/API:-Cabe%C3%A7alhos-de-Pagina%C3%A7%C3%A3o)

### Query String

Nome | Tipo | Descrição | Exemplos
-|-|-|-
name | String | Busca por nome. | 'LUCAS SOUZA' (nome exato), 'LUCAS%' (começa com 'LUCAS'), '%SOUZA%' (contém 'SOUZA')
registrationNumber | String | Busca por matrícula | '201504940001'
minCrg | Number | Busca por CRG mínimo | 5
maxCrg | Number | Busca por CRG máximo | 8
eqCrg | Number | Busca por CRG exato | 7
course | [User#course](https://github.com/projeto-spider/labes-2019/wiki/API:-User) | Busca por curso | 'cbcc'
email | String | Busca por email | 'foo@example.com'
isFit | Boolean | Busca por aptidão | 0, 1
isConcluding | Boolean | Busca por conclusão do curso | 0, 1
isActive | Boolean | Busca por atividade | 0, 1
isForming | Boolean | Busca por formandos | 0, 1
isGraduating | Boolean | Busca por graduação | 0, 1
academicHighlight | Boolean | Busca por destaques acadêmicos | 0, 1
cancelled | Boolean | Busca por alunos cancelados | 0, 1
prescribed | Boolean | Busca por alunos prescritos | 0, 1
mailingList | [User#mailingList](https://github.com/projeto-spider/labes-2019/wiki/API:-User) | Busca por lista de email | 'active', 'graduating'...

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

## Ordenar estudante

**Método:** `GET`

**URL:** `/api/students/?sort=parameter&order=disposition`

### Parâmetros do URL

**`parameter`**: name para ordenar pelo nome ou registrationNumber para ordenar pela matrícula.

**`disposition`**: asc para ordenar no sentido crescente ou desc para ordenar no sentido decrescente.

### Retorno

**Status:** 200

**Corpo:** Array de [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)