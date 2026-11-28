# 06 | Fluxo de telas

Defina quatro ou cinco telas lógicas e ajuste as setas conforme a navegação real pretendida. Não basta criar telas isoladas.

| ID | Tela | Ator | Campos / ações | RF |
|---|---|---|---|---|
| T01 | Entrada | Hóspede e atendente | Escolher o perfil (hóspede ou atendente) para entrar no sistema | - |
| T02 | Painel do hóspede | Hóspede | Informar check-in e check-out, ver os quartos disponíveis, escolher um quarto e ver a lista das próprias solicitações | RF01, RF03 |
| T03 | Formulário de solicitação | Hóspede | Preencher nome, contato e número de pessoas, conferir quarto e datas e enviar o pedido | RF02 |
| T04 | Detalhes da solicitação | Hóspede | Ver os dados do pedido e o status atual (pendente, aprovada ou recusada) | RF03 |
| T05 | Painel do atendente | Atendente | Ver a lista de solicitações, abrir os dados de cada uma e aprovar ou recusar as pendentes | RF04 |

```mermaid
flowchart TD
    T01[Entrada] -->|Hóspede| T02[Painel do hóspede]
    T01 -->|Atendente| T05[Painel do atendente]
    T02 --> T03[Formulário de solicitação]
    T03 -->|Envio válido| T04[Detalhes da solicitação]
    T03 -->|Dados inválidos| T03
    T02 --> T04
    T04 --> T02
    T05 --> T01
    T02 --> T01
```

- **Fluxo principal:** T01 (escolhe o perfil de hóspede) → T02 (informa as datas e escolhe um quarto livre) → T03 (preenche e envia o pedido) → T04 (vê o status "pendente"). Depois, T01 (entra como atendente) → T05 (aprova o pedido). Por fim, o hóspede volta em T02 e abre T04, onde o status aparece como "aprovada".
- **Fluxo alternativo:** Em T03, se as datas forem inválidas ou o número de pessoas passar da capacidade do quarto, o pedido não é enviado, o sistema mostra a mensagem de erro e o hóspede continua em T03 para corrigir. Se o quarto já estiver aprovado para o período, o atendente não consegue aprovar o novo pedido em T05 e recebe um aviso de conflito.
- **Controle de perfis:** O hóspede acessa T02, T03 e T04, vê apenas as próprias solicitações e não tem acesso à aprovação ou recusa. O atendente acessa T05, vê todas as solicitações e é o único que pode aprovar ou recusar pedidos pendentes (RN04).

Próximo: [07 - Prompt](07-prompt-canva.md).
