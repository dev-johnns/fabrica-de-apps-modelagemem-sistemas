# 05 | Arquitetura proposta

Modele a arquitetura do sistema futuro. Não confunda com a implementação temporária do Canva Code, que será uma simulação de interface.

```mermaid
flowchart TD
    U[Usuário] --> F[Front-end / React]
    F <-->|HTTPS / JSON| A[Back-end / API / Node.js com Express]
    A <-->|Consultas| B[(Banco de dados / PostgreSQL)]
```

| Camada | Tecnologia proposta | Justificativa | RNF ou RF relacionados |
|---|---|---|---|
| Front-end | React com CSS responsivo | Permite montar as telas do hóspede e do atendente com componentes reutilizáveis e se adapta bem a celular, que é onde a maioria dos hóspedes vai acessar | RNF01, RNF03, RF01, RF02, RF03 |
| Back-end e servidor | Node.js com Express, publicado com HTTPS | Concentra as regras de negócio (datas, capacidade, conflito de reservas e permissão do atendente) em um lugar só e entrega os dados em JSON para o front-end | RNF02, RF04, RN01, RN02, RN03, RN04 |
| Banco de dados | PostgreSQL | Banco relacional combina com o modelo de classes (hóspede, quarto e solicitação ligados entre si) e consegue consultar períodos de datas para evitar reservas sobrepostas | RF01, RF02, RN01 |

- **Segurança futura:** Login com senha criptografada para o atendente, com permissão por perfil para que só ele aprove ou recuse solicitações (RN04). Todo o tráfego por HTTPS (RNF02). Validação dos dados também no back-end, e não só na tela, para que as regras RN01, RN02 e RN03 não possam ser burladas.
- **Limites do protótipo:** Dados fictícios fixos, sem banco de dados real, sem login (o perfil de hóspede ou atendente é escolhido por um botão, simulando a sessão), sem integração com sistemas externos e sem pagamento. O protótipo só simula a interface e o fluxo de telas.

Próximo: [06 - Fluxo de telas](06-fluxo-de-telas.md).
