## Serviços
- students
- documents
- subjects
- pendencies
- defenses
- solicitations
- users

## Acessando componentes de serviços
Há um canal comum para os usos do serviços: `this.$services`
Esse comando cria todos os serviços mencionados. Para selecionar um deles basta digitar
`this.$services.students`, por exemplo. Para buscar um aluno use `this.$services.students.fetch(studentId)`, por exemplo.

## Descrição de funções de serviço comuns
Há funções comuns nos serviços providos pela interface. Todas as funções retornam `Promises`.

|Função|Descricão|
|------|---------|
|`fetch(objectId :number)`|Pesquisa por um objeto de entidade|
|`fetchPage(page :number)` ou `fetchParams(params :object)`|Pesquisa por um conjunto de objetos de entidade, tal que: `page` é o número de uma página e `params` é um objeto que pode incluir várias chaves de pesquisa, incluindo a página (padrão: page = 1 e order = 'asc')|
|`fetchAll()`|Pesquisa por todos os objetos de uma entidade sem paginação|
|`create(params :object)`|Cria um objeto de uma entidade. Neste caso `params` é o objeto com parâmetros a ser enviado no corpo da requisição|
|`update(objectId :number, params :object)`|Atualiza um objeto de entidade. Note que o `id` do objeto não deve vir em `params`|
|`destroy(objectId :number)`|Deleta um objeto de entidade|

## Funções disponíveis para cada entidade
### students
- `fetch(id)`
- `fetchPage(params)`
- `fetchEmailChanges(mailingList)`
- `update(studentId, params)`
- `updateEmailChanges(mailingList)`
- `importFromCsv(payload)`

### documents
- `fetch(studentId, documentId)`
- `fetchAll(studentId)`
- `update(studentId, documentId, params)`
- `destroy(studentId, documentId)`

### subjects
- `fetch(subjectId)`
- `fetchPage(page)`
- `fetchAll()`
- `create(params)`
- `update(subjectId, params)`
- `destroy(subjectId)`

### pendencies
- `export default function makePendenciesServices(axios)`
- `fetch(studentId, subjectId)`
- `fetchAll(studentId)`
- `update(studentId, subjectId, params)`

### defenses
- `fetchPage(params)`
- `fetchAll()`
- `create(params)`
- `update(subjectId, params)`
- `destroy(subjectId)`

### solicitations
- `create(params)`

### users
- `fetch(userId)`
- `fetchPage(page)`
- `create(params)`