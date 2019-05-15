- Todas as rotas para API partem da origem `/api`
- Qualquer rota desconhecida deve retornar o status 404 junto ao JSON `{ code : NOT_FOUND_ROUTES }`
- A lista de rotas para **Users**:
  - `GET /api/users`: retorna uma lista com todos os usuários.
    ```json
    [
      {
        "id": 1,
        "username": "admin",
        "email": "admin@domain.com"
      },
      {
        "id": 2,
        "username": "user",
        "email": "user@domain.com"
      }
    ]
    ```
  - `GET /api/users/[id]`: retorna um único objeto, este referente ao ID do do registro usuário.
    ```json
    {
      "id": 2,
      "username": "user",
      "email": "user@domain.com"
    }

- A lista de rotas para **Students**:
  - `GET /api/students`: retorna uma lista com todos os estudantes.
    ```json
      [
        {
          "id": 1,
          "name": "FELIPE SOUZA FERREIRA",
          "registrationNumber": "201704940001",
          "crg": "null",
          "course": "cbcc",
          "email": "null",
          "isFit": 0,
          "isConcluding": 0,
          "isActive": 1,
          "isForming": 1,
          "isGraduating": 0,
          "academicHighlight": 0,
          "cancelled": 0,
          "prescribed": 0,
          "mailingList": "none"
        },
        {
          ...
        }
      ]
    ```
  - `GET /api/students/[id]`: retorna um único objeto, este referente ao ID do do registro estudante.
    ```json
      {
        "id": 2,
        "name": "LAURA CARDOSO CASTRO",
        "registrationNumber": "201304940002",
        "crg": "null",
        "course": "cbsi",
        "email": "null",
        "isFit": 0,
        "isConcluding": 1,
        "isActive": 0,
        "isForming": 0,
        "isGraduating": 0,
        "academicHighlight": 0,
        "cancelled": 0,
        "prescribed": 0,
        "mailingList": "none"
      }
    ```
  - Os filtros para busca de estudantes na API podem ser combinados, desde que utilizem os seguintes argumentos:
    ```json
    {
      name:"Nome",
      registrationNumber:"Matrícula",
      minCrg:"Acima do crg informado",
      maxCrg:"Abaixo do crg informado",
      eqCrg: "Igual ao crg informado",
      course: "Curso",
      email: "E-mail"
      isFit
      isConcluding
      isActive
      isForming
      isGraduating
      academicHighlight
      cancelled
      prescribed
      mailingList
    }
    ```
    Dessa forma, uma variação de combinações podem ser feitas, como exemplo:
    - `GET /api/students/?course=cbcc`
    - `GET /api/students/?course=cbsi`
    - `GET /api/students/?name=JOAO ALMEIDA`
    - `GET /api/students/?name=JOAO%`
    - `GET /api/students/?name=%ALMEIDA`
    - `GET /api/students/?isActive=1`
    - `GET /api/students/?isGraduating=0`
    - `GET /api/students/?course=cbcc&name=FE%&minCrg=6`
  - `GET /api/students/[studentID]/documents`: retorna lista de documentos associados ao estudante
    ```json
    [
        {
            "id": 1,
            "studentID": 1,
            "type": 1,
            "URL": "url/file1"
        },
        {
            "id": 2,
            "studentID": 1,
            "type": 2,
            "URL": "url/file2"
        }
    ]
    ```
  - `GET /api/students/[invalid]/documents`: retorna erro 400 e o json no seguinte formato
    ```json
    {
        "code": "INVALID_PARAMS",
        "param": "studentID"
    }
    ```