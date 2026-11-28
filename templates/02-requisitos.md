# 02 | Requisitos e regras de negócio

RF descreve o que o sistema faz. RNF indica uma qualidade ou restrição. RN é uma regra que o domínio exige. Use IDs estáveis em toda a documentação.

## Requisitos funcionais

| ID | O sistema deve... | Ator | Critério de aceitação |
|---|---|---|---|
| RF01 | Mostrar os quartos disponíveis para um período de check-in e check-out | Hóspede | Ao informar as datas, a lista mostra só os quartos sem reserva aprovada naquele período |

| RF02 | Permitir o envio de uma solicitação de reserva com nome, contato, quarto, datas e número de pessoas | Hóspede | Com os campos preenchidos, a solicitação é criada com status "pendente" e o hóspede vê uma confirmação de envio |

| RF03 | Mostrar o status da solicitação (pendente, aprovada ou recusada) | Hóspede | O hóspede abre o pedido e vê o status atual, que muda assim que o atendente decide |

| RF04 | Listar as solicitações e permitir aprovar ou recusar cada uma | Atendente | O atendente vê os pedidos pendentes, aprova ou recusa, e o novo status aparece na hora para o hóspede |

## Requisitos não funcionais

| ID | Qualidade / restrição | Como verificar (protótipo ou produção) |
|---|---|---|
| RNF01 | Adaptar a tela a celulares a partir de 360 px de largura | Abrir o protótipo com 360 px e conferir que nada fica cortado e que não há rolagem horizontal |

| RNF02 | Exigir HTTPS em produção | Em produção, o endereço abre com cadeado e o acesso por HTTP é redirecionado |

| RNF03 | Ser simples de usar para quem tem pouca familiaridade com tecnologia | Uma pessoa que nunca usou o sistema consegue enviar uma solicitação sem ajuda, em poucos minutos | 


## Regras de negócio

| ID | Regra | Exemplo de violação / resultado esperado |
|---|---|---|
| RN01 | Um quarto não pode ter duas reservas aprovadas em datas que se sobreponham | Se o quarto 3 já está aprovado de 10 a 15, o sistema bloqueia a aprovação de outro pedido para 12 a 14 |

| RN02 | A data de check-out deve ser posterior à de check-in e nenhuma das duas pode estar no passado | Um pedido com check-out antes do check-in, ou com data que já passou, é recusado na hora com uma mensagem de erro |

| RN03 | O número de pessoas não pode passar da capacidade do quarto | Um pedido de 5 pessoas para um quarto de 3 é bloqueado antes de ser enviado |

| RN04 | Só o atendente pode aprovar ou recusar solicitações, e só as que estão pendentes | O hóspede não vê os botões de aprovar ou recusar, e um pedido já decidido não pode ser decidido de novo |

Próximo: [03 - Casos de uso](03-casos-de-uso.md).
