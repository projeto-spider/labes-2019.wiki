## Descrição

Rotas com esta característica podem validar os parâmetros e/ou o body passados na requisição, assim verificando se tais valores são conhecidos.

## Exceções

Código | Conteúdo | Descrição
-|-|-
code | INVALID_QUERY \| INVALID_BODY | Informa se o erro de parâmetro é na query ou no body
invalidParams | ['param1','param1',...] | Lista com parâmetros desconhecidos