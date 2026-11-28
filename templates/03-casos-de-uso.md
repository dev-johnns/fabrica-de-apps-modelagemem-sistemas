# 03 | Modelagem funcional - Casos de uso

Mermaid não possui uma notação UML nativa de casos de uso; o flowchart abaixo representa atores, associações e limite do sistema em formato didático. Edite os rótulos e associações conforme os RF. Não confunda associação ator/caso de uso com sequência de telas.

```mermaid
flowchart LR
    A[Hóspede]
    B[Atendente]
    subgraph S[EasyBooking]
        UC01([UC01 - Consultar quartos disponíveis])
        UC02([UC02 - Enviar solicitação de reserva])
        UC03([UC03 - Acompanhar status da solicitação])
        UC04([UC04 - Aprovar ou recusar solicitação])
    end
    A --- UC01
    B --- UC01
    A --- UC02
    A --- UC03
    B --- UC03
    B --- UC04
```

| Caso de uso | Ator(es) | RF | Resultado |
|---|---|---|---|
| UC01 | Hóspede e atendente | RF01 | Lista de quartos livres no período informado |
| UC02 | Hóspede | RF02 | Solicitação criada com status "pendente" |
| UC03 | Hóspede e atendente | RF03 | Status atual da solicitação exibido (pendente, aprovada ou recusada) |
| UC04 | Atendente | RF04 | Solicitação aprovada ou recusada, com o quarto bloqueado nas datas quando aprovada |

## Detalhamento do caso principal

- **Caso de uso:** UC02 - Enviar solicitação de reserva
- **Pré-condição:** O hóspede já consultou os quartos disponíveis para o período desejado (UC01) e escolheu um quarto livre.
- **Fluxo principal:** 1. O hóspede informa nome, contato, número de pessoas e confirma o quarto e as datas. 2. O sistema valida os dados (RN02 e RN03). 3. O sistema registra a solicitação com status "pendente" e mostra a confirmação de envio ao hóspede.
- **Fluxo alternativo:** Se as datas forem inválidas (check-out antes do check-in ou data passada) ou o número de pessoas passar da capacidade do quarto, o sistema não envia o pedido e mostra uma mensagem de erro indicando o campo a corrigir.
- **Pós-condição:** A solicitação fica salva como "pendente" e aparece na lista do atendente para análise.

Próximo: [04 - Classes](04-classes.md).
