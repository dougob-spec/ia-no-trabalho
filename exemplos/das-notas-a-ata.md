# Das notas à ata

Exemplo fictício, escrito para mostrar o que conferir. Não é a resposta de uma ferramenta específica.

## Notas originais

> reunião troca do sistema de ponto. carla disse q fornecedor entrega a carga até 10/12 se mandarmos o arquivo essa semana. paulo achou apertado, sugeriu virar só em janeiro. ficou de ver com a folha. treinamento: 2 turmas, falta definir quem dá. custo ok, dentro do aprovado. próxima terça

## Pedido vago

> Faça a ata dessa reunião.

Uma resposta típica:

> **Decisões:** a virada do sistema foi adiada para janeiro. O treinamento terá duas turmas, conduzidas pelo RH.  
> **Ações:** Carla enviará o arquivo ao fornecedor até 10/12.

Parece pronta, mas tem três erros:

| Trecho | Problema |
|---|---|
| "foi adiada para janeiro" | Paulo sugeriu. Ninguém decidiu |
| "conduzidas pelo RH" | Quem dá o treinamento não foi definido |
| "Carla enviará o arquivo até 10/12" | 10/12 é a entrega do fornecedor. O arquivo sai nesta semana e está sem responsável |

## Pedido completo

Com o pedido de [Transformar notas em ata](../prompts/reuniao.md), o resultado esperado é:

> **Decisões**
> - Treinamento em duas turmas.
>
> **Ações**
>
> | O que | Quem | Até quando |
> |---|---|---|
> | Enviar o arquivo ao fornecedor | não definido | esta semana |
> | Verificar com a folha a virada em janeiro | Paulo | não definido |
> | Definir quem dá o treinamento | não definido | não definido |
>
> **Em aberto**
> - Data da virada. A entrega da carga em 10/12 depende do envio do arquivo nesta semana.
>
> **Para confirmar**
> - "ficou de ver com a folha": entendi que é Paulo.
> - "próxima terça": é a data da próxima reunião?

A segunda versão é menos "acabada" e mais útil, porque mostra o que falta resolver antes de enviar.
