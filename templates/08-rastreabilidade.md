# 08 | Matriz de rastreabilidade

Preencha o mapeamento planejado antes de gerar o app. Depois da geração, revise o resultado observado. Use **Não testado**, **Aprovado**, **Falhou**, **Parcial** ou **Futuro**. RNF de produção não pode ser aprovado apenas pela aparência do protótipo.

| ID | Caso de uso ou componente | Classe(s) / camada | Tela | Teste | Resultado |
|---|---|---|---|---|---|
| RF01 | UC01 | Quarto, Solicitacao / Front-end e Back-end | T02 | CT01 | Aprovado |
| RF02 | UC02 | Hospede, Quarto, Solicitacao / Front-end e Back-end | T03 | CT02 | Aprovado |
| RF03 | UC03 | Solicitacao / Front-end | T02, T04 | CT03 | Aprovado |
| RF04 | UC04 | Solicitacao / Front-end e Back-end | T05 | CT04 | Aprovado |
| RNF01 | Layout responsivo | Front-end | T01, T02, T03, T04, T05 | CT05 | Parcial |
| RNF02 | Servidor com HTTPS | Back-end e servidor | N/A | Futuro (verificar em produção) | Futuro |
| RNF03 | Interface simples | Front-end | T01, T02, T03 | CT10 | Não testado |
| RN01 | UC01 e UC04 | Quarto, Solicitacao / Back-end | T02, T05 | CT06 | Aprovado |
| RN02 | UC01 e UC02 | Solicitacao / Back-end | T02, T03 | CT07 | Parcial |
| RN03 | UC02 | Quarto, Solicitacao / Back-end | T03 | CT08 | Aprovado |
| RN04 | UC04 | Solicitacao / Back-end | T02, T04, T05 | CT09 | Aprovado |

## Cenários de teste realizados

| ID | Cenário | Resultado observado |
|---|---|---|
| CT01 | Como hóspede, buscar quartos de 12/12/2026 a 14/12/2026 | A lista mostrou "9 de 10 quartos", sem o Quarto 3, que tem reserva aprovada de 10 a 15/12 |
| CT02 | Enviar solicitação válida para o Quarto 4 (2 pessoas) | O pedido foi criado como #5, com status "Pendente" e mensagem de envio |
| CT03 | Abrir "Minhas solicitações" e os detalhes de um pedido | O status aparece na lista e em T04; após o atendente aprovar, o hóspede viu "Aprovada" |
| CT04 | Como atendente, aprovar e recusar pedidos pendentes | O status mudou na hora; pedidos já decididos ficaram sem botões |
| CT05 | Abrir T01, T02, T03 e T05 com 360 px de largura | Sem rolagem horizontal; T04 não foi medida e o visual não foi conferido a olho |
| CT06 | Como atendente, aprovar o pedido #3 (Juliana, Quarto 3, 12 a 14/12) | O sistema avisou o conflito de datas e o pedido continuou pendente |
| CT07 | Buscar com check-out antes do check-in e com data no passado | Mensagens "O check-out deve ser depois do check-in." e "O check-out não pode estar no passado." |
| CT08 | Enviar solicitação com 5 pessoas para o Quarto 4 (capacidade 3) | Bloqueado com a mensagem "Este quarto acomoda no máximo 3 pessoas." |
| CT09 | Teste de permissão: entrar como hóspede e procurar ações de aprovar ou recusar | Nenhum botão de aprovar ou recusar em T02 e T04; só o atendente tem esses botões em T05 |
| CT10 | Uma pessoa que nunca usou o sistema envia uma solicitação sem ajuda | Não testado, precisa de uma pessoa de fora |

## Revisão de consistência

- [x] Nenhum RF sem caso de uso.
- [x] Nenhuma função sem requisito correspondente.
- [x] Classes têm finalidade e relações coerentes.
- [x] RNF possuem uma camada responsável e forma de verificação.
- [x] Regras aparecem nos casos de uso e na interface, quando aplicáveis.
- [x] Todos os resultados refletem testes realmente realizados.

Próximo: [09 - Validação e entrega](09-validacao-entrega.md).
