# Ordenar Estudante
**Método:** `GET`

**URL:** `/api/students/?sort=parameter&order=disposition`

**Parâmetros do URL:**

`parameter`: name para ordem pelo nome do estudante ou registrationNumber para ordem pela matrícula do estudante.

`disposition`: asc para ordem ascendente ou desc para ordem descendente.

### Retorno

**Status:** 200

**Corpo:** Array de [Student](https://github.com/projeto-spider/labes-2019/wiki/API:-Student)