## Descrição

Rotas com esta característica necessitam que um token do tipo `Bearer`
seja enviado no cabeçalho `Authorization`.

## Exceções

Código | Descrição
-|-
INVALID_TOKEN | Token expirado ou modificado indevidamente.
UNAUTHORIZED | Não está autenticado.