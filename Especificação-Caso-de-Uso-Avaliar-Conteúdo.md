**Avaliar Conteúdo**
---

Nome: Victor Junqueira Colombaro

TIA: 42123712

**Caso de Uso Avaliar Conteúdo - Visão Usuário**
| Identificador | UC003 |
| ------------- | ------------- |
| Nome | Avaliar Conteúdo |
| Atores | Usuário (principal) |
| Sumário | Permite que o usuário vote sobre a qualidade do conteúdo e comente sobre ele. |
| Complexidade | Baixa |
| Pré condições | O usuário deve estar logado na plataforma e é necessário existir conteúdo dispovível |
| Pós condições | Avaliação gerada |
| Pontos de inclusão | Não há |
| Pontos de extensão | Não há |

**Fluxo Principal**
| Ações do ator | Ações do sistema |
| --- | --- |
|  | 1. O Sistema disponibiliza o conteúdo. |
| 2. O Usuário lê o conteúdo. |  |
| 3. O Usuário vota, na seção de votação da página, sobre a qualidade do conteúdo, dando uma nota de 0 a 5 estrelas, e descreve um comentário sobre a nota dada. |  |
| 4. O Usuário submete a avaliação no Sistema. |  |
|  | 5. O sistema verifica se todos os campos, na seção de votação da página, foram preenchidos. |
|  | 6. O Sistema salva a avaliação do Usuário. |
|  | 7. O Sistema encaminha a avaliação para o Pesquisador. |

**Fluxo alternativo - Passo 5: Usuário não preencheu a votação e/ou o comentário.**
| Ações do ator | Ações do sistema |
| --- | --- |
|  | 6. O Sistema destaca em vermelho o(s) campo(s) não preenchido(s) pelo Usuário e informa que é obrigatório o preenchimento para que a avaliação seja enviada. |
| 7. O Usuário submete a avaliação no Sistema. |  |
|  | 8. O fluxo retorna para o passo 5 do fluxo principal. |