**Solicitar Análise de Conteúdo**
---

Nome: Matheus Oliveira Bitencourt Dos Santos

TIA: 32170157

**Caso de Uso Solicitar Análise de Conteúdo - Visão Pesquisador**

| Identificador | UC001 |
| ------------- | ------------- |
| Nome | Solicitar análise de conteúdo |
| Atores | Pesquisador (principal) |
| Sumário | Permite que o pesquisador solicite uma análise de conteúdos através da plataforma RNWN |
| Complexidade | Alto |
| Pré condições | O pesquisador deve estar logado e credenciado na plataforma |
| Pós condições | Solicitação de análise criada e encaminhada a um apurador |
| Pontos de inclusão | Não há |
| Pontos de extensão | Não há |

**Fluxo Principal**

| Ações do ator | Ações do sistema |
| ------------ | ------------- |
| 1. O pesquisador preenche o formulário de solicitação (título, descrição e arquivos) |  |
| 2. O pesquisador envia o formulário de solicitação |  |
|  | 3. O sistema recebe as informações do formulário de solicitação |
|  | 4. O sistema valida as informações do formulário de solicitação. |
|  | 5. O sistema gera, a partir das informações, um conteúdo a ser anexado a uma solicitação. |
|  | 6. O sistema procura por apuradores disponíveis |
|  | 7. O sistema seleciona um apurador disponível |
|  | 8. O sistema cria, a partir do pesquisador, do conteúdo gerado e do apurador selecionado, uma nova solicitação. |
|  | 9. O sistema encaminha a solicitação criada para o apurador selecionado |
|  | 10. O sistema define o status da solicitação encaminhada como 'em análise' |
|  | 12. O sistema retorna uma mensagem de sucesso ao pesquisador |
| 13. Pesquisador visualiza mensagem de sucesso. | |

**Fluxo Alternativo - Passo 4: informações do formulário inválidas.**

| Ações do ator | Ações do sistema |
| ------------- | ------------- |
|  | 5. O sistema informa quais campos do formulário são inválidas. |
|  | 5. O sistema pede para que o pesquisador corrija as inconsistências.|
|  | 6. O fluxo retorna para o passo 1 do fluxo principal. |