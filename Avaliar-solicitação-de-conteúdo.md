**Avaliar solicitação de conteúdo**
---

Nome: Ricardo Zampolo Bertolucci Cruz 

TIA: 32133405

**Caso de Uso Avaliar solicitação de conteúdo - Visão Apurador:**
| Identificador | UC002 |
| ------------- | ------------- |
| Nome | Avaliar solicitação |
| Atores | Apurador (Principal) |
| Sumário | Validação da solicitação feita pelo pesquisador no RNWN |
| Complexidade | Alta |
| Pré condições | Ter uma solicitação pendente |
| Pós condições | Enviar veredito da solicitação para o sistema |
| Pontos de inclusão | Não há |
| Pontos de extensão | Não há |

**Fluxo principal**
| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Apurador busca no RNWN as solicitações pendentes |  |
|  | 2. Sistema mostra que existem solicitações pendentes |
| 3. Apurador escolhe e acessa uma solicitação |  |
| 4. Apurador faz a análise da solicitação |  |
| 5. Apurador aprova a solicitação |  |
| 6. Apurador envia aprovação para o sistema |  |
|  | 7. Sistema registra que o veredito da avaliação foi aprovação |
|  | 8. Sistema disponibiliza o conteúdo para o usuário visualizar no RNWN |
|  | 9. Sistema notifica que o conteúdo foi disponibilizado com sucesso |
|  | 10. Sistema encerra fluxo |

**Fluxo alternativo - Passo 1: Apurador busca no RNWN solicitações concluídas.**
| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Apurador busca no RNWN solicitações concluídas |  |
| 2. Apurador escolhe e acessa uma solicitação |  |
|  | 4. Sistema encerra fluxo |

**Fluxo alternativo - Passo 1: Apurador busca no RNWN solicitações pendentes, não há solicitações.**
| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Apurador busca no RNWN solicitações pendentes |  |
|  | 2. Sistema informa que não existem solicitações pendentes |
|  | 4. Sistema encerra fluxo |

**Fluxo alternativo - Passo 6: Conteúdo não é aprovado.**
| Ações do ator | Ações do sistema |
| --- | --- |
| 5. Apurador reprova a solicitação |  |
| 6. Apurador envia reprovação para o sistema |  |
|  | 7. Sistema registra que o veredito da avaliação foi reprovação |
|  | 8. Sistema não disponibiliza o conteúdo para o usuário visualizar no RNWN |
|  | 9. Sistema notifica que o conteúdo não foi disponibilizado com sucesso |
|  | 10. Sistema encerra fluxo |
