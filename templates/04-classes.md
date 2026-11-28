# 04 | Modelagem estrutural - Classes

Substitua as classes, tipos, atributos e multiplicidades pelo modelo do seu domínio. Não mantenha entidades que não possuem função no sistema.

```mermaid
classDiagram
    class Hospede {
        +int id
        +String nome
        +String contato
    }
    class Quarto {
        +int id
        +String nome
        +int capacidade
    }
    class Solicitacao {
        +int id
        +Date dataCheckIn
        +Date dataCheckOut
        +int numeroPessoas
        +String status
    }
    Hospede "1" -- "0..*" Solicitacao : envia
    Quarto "1" -- "0..*" Solicitacao : é pedido em
```

| Classe | Responsabilidade | RF atendidos |
|---|---|---|
| Hospede | Guardar os dados de quem faz o pedido (nome e contato) e ligar o hóspede às suas solicitações | RF02, RF03 |
| Quarto | Representar cada quarto da pousada com sua capacidade, para consultar a disponibilidade e bloquear datas já aprovadas | RF01, RF02, RF04 |
| Solicitacao | Registrar o pedido de reserva (quarto, datas, número de pessoas) e o status (pendente, aprovada ou recusada) | RF02, RF03, RF04 |

**Explique as multiplicidades:** Um hóspede pode enviar várias solicitações, mas cada solicitação pertence a um único hóspede. Um quarto pode ser pedido em várias solicitações ao longo do tempo, mas cada solicitação é para um único quarto. O atendente não virou classe porque ele só decide o status da solicitação, sem dados próprios que o sistema precise guardar.

Próximo: [05 - Arquitetura](05-arquitetura.md).
