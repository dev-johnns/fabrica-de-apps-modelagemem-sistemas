# 09 | Validação e entrega

## Cenários de teste

Adapte as linhas ao seu projeto. Execute e preencha o observado; não confunda resultado esperado com resultado real.

| ID | Requisito / regra | Ação e dados | Esperado | Observado / situação |
|---|---|---|---|---|
| CT01 | RF01 | Como hóspede, buscar quartos de 12/12/2026 a 14/12/2026 | Lista só com quartos sem reserva aprovada no período (Quarto 3 fora) | Aprovado: apareceram 9 de 10 quartos, sem o Quarto 3 |
| CT02 | RF02 | Escolher o Quarto 4 e enviar solicitação com nome, contato e 2 pessoas | Solicitação criada como "pendente", com confirmação de envio | Aprovado: pedido #5 criado com status "Pendente" e mensagem de envio |
| CT03 | RF03 | Abrir "Minhas solicitações" e os detalhes do pedido, antes e depois da decisão do atendente | Status visível e atualizado após a decisão | Aprovado: status "Pendente" mudou para "Aprovada" na lista e nos detalhes |
| CT04 | RF04 | Como atendente, aprovar o pedido #2 (Rafael) e recusar o #3 (Juliana) | Status muda na hora e pedidos decididos não podem ser decididos de novo | Aprovado: #2 ficou "Aprovada" e #3 "Recusada", ambos sem botões depois |
| CT05 | RNF01 | Abrir T01, T02, T03 e T05 com 360 px de largura | Sem rolagem horizontal e sem conteúdo cortado | Parcial: sem rolagem horizontal nas telas medidas; T04 não foi medida e o visual não foi conferido a olho |
| CT06 | RN01 | Como atendente, aprovar o pedido #3 (Quarto 3, 12 a 14/12) com o pedido #1 já aprovado (10 a 15/12) | Bloquear a aprovação e avisar o conflito | Aprovado: aviso de conflito de datas e o pedido continuou pendente |
| CT07 | RN02 | Buscar com check-out antes do check-in e com datas no passado | Mensagem de erro e nenhuma busca feita | Parcial: mensagens corretas na busca; edição das datas dentro do formulário (T03) não foi testada |
| CT08 | RN03 | No formulário do Quarto 4 (capacidade 3), enviar com 5 pessoas | Bloquear o envio com mensagem de erro | Aprovado: "Este quarto acomoda no máximo 3 pessoas." |
| CT09 | RN04 | Como hóspede, procurar ações de aprovar ou recusar em T02 e T04 | Nenhum botão de decisão para o hóspede | Aprovado: nenhum botão de aprovar ou recusar, que só existem para o atendente em T05 |
| CT10 | RNF03 | Pessoa que nunca usou o sistema envia uma solicitação sem ajuda | Consegue em poucos minutos | Não testado: precisa de uma pessoa de fora |

RNF02 (HTTPS em produção) fica como verificação futura, porque o protótipo não tem servidor próprio.

## PDCA

- **Plan:** Modelar o sistema antes de gerar o protótipo: contexto, requisitos, casos de uso, classes, arquitetura e fluxo de telas (arquivos 01 a 06), e depois consolidar tudo em um único prompt (arquivo 07).
- **Do:** O prompt foi usado no Canva Code e gerou o protótipo EasyBooking, com cinco telas, dois perfis (hóspede e atendente) e dados fictícios em memória.
- **Check:** Os quatro RF e as regras RN01, RN03 e RN04 funcionaram. Encontrei três pontos: a tela de entrada mostra um botão "Sair" que não faz sentido sem sessão; depois de "Sair", o primeiro clique em "Entrar como..." não respondeu em dois testes; e RNF01 e RN02 ficaram só parcialmente verificados.
- **Act:** Pendente: remover o botão "Sair" da tela de entrada, conferir o clique em "Entrar como..." manualmente, medir a T04 em 360 px, testar as datas dentro do formulário (T03) e aplicar CT10 com outra pessoa. Depois disso, atualizar a matriz do arquivo 08.

## Entrega final

- **Nome do projeto:** EasyBooking
- **Identificador da equipe:** [preencher]
- **Link do fork:** [preencher]
- **Link do protótipo:** https://senaiba.my.canva.site/prototipo-web-easybooking
- **Evidências (prints ou links):** [adicionar prints da entrada (T01), da busca com quartos (T02), do erro de capacidade (T03), dos detalhes (T04) e do aviso de conflito no painel do atendente (T05)]
- **Limitações identificadas:** Os dados ficam só em memória durante a prévia, sem banco de dados nem salvamento real. O hóspede é sempre a Camila Souza, porque não há login real, e a escolha de perfil só simula uma sessão. Não há pagamento, cancelamento ou alteração de reservas, nem integração com sistemas externos. As validações de data, capacidade e conflito rodam só na interface. O RNF02 (HTTPS) e o RNF03 (facilidade de uso) não puderam ser comprovados no protótipo.
- **O que ainda seria necessário para produção:** Back-end em Node.js com Express e banco PostgreSQL para guardar hóspedes, quartos e solicitações; login real com perfis, para que só o atendente decida os pedidos; validação das regras também no servidor; publicação com HTTPS; testes de segurança e de uso com a equipe da pousada.

- [ ] Documentos 01 a 08 preenchidos e coerentes.
- [ ] Prompt efetivamente usado registrado.
- [x] Matriz atualizada após testes.
- [x] Link conferido, ou limitação documentada.
- [x] Somente dados fictícios, sem credenciais ou dados pessoais.
