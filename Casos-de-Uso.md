**Atores**

Para a elaboração do Diagrama de Caso de Uso, temos os seguintes atores:

* Pesquisador
* Apurador
* Usuário

--------------------------

**Processos dos Atores**

* Pesquisador
  * Solicitar análise de conteúdo
  * Visualizar solicitações
  * Visualizar avaliações
  * Responder avaliação
* Apurador
  * Visualizar solicitações
  * Avaliar solicitação
* Usuário
  * Avaliar conteúdo

-------------------------------

**Dicionário de Dados**

No Dicionário de Dados abaixo, temos uma descrição resumida dos Atores e de seus Casos de Uso.

*Atores*

| Ator | Descrição |
| ------------- | ------------- |
| Pesquisador | Responsável por enviar conteúdos para análise, mantê-los atualizados e responder avaliações dos Usuários. |
| Apurador | Responsável por analisar o conteúdo recebido e aprová-lo ou recusá-lo. Além disso, atualiza o status das solicitações de análise. |
| Usuário | Consumirá todo o conteúdo aprovado na plataforma e é capaz de avaliar os conteúdos. |

*casos de uso*

| Caso de Uso | Ator | Descrição |
| ------------- | ------------- | ------------- |
| Solicitar análise de conteúdo | Pesquisador | O pesquisador irá enviar um conteúdo para análise. Ele irá preencher um formulário de solicitação, que será enviado para o Sistema e, posteriormente, encaminhado para um Apurador realizar a análise. |
| Visualizar solicitações | Pesquisador | O pesquisador poderá visualizar todas as solicitações que ele já realizou, bem como status de cada uma. O status pode ser 'aprovado', 'recusado', ou 'em análise'. |
| Visualizar avaliações | Pesquisador | O pesquisador poderá visualizar todas as avaliações que os usuários fizeram em relação ao conteúdo dele. |
| Responder avaliação | Pesquisador | O pesquisador poderá responder a qualquer avaliação feita por algum usuário. |
| Visualizar solicitações | Apurador | O Apurador visualiza todas as solicitações que recebeu do Sistema. |
| Avaliar solicitação | Apurador | Após analisar o conteúdo da solicitação, o Apurador aprova ou reprova a solicitação. |
| Avaliar conteúdo | Usuário | O usuário lê um conteúdo disponibilizado na plataforma e pode avaliá-lo, dando uma nota de 0 a 5 estrelas e adicionando um comentário. A avaliação será enviada ao Sistema e, posteriormente, encaminhada para o Pesquisador. |

-------------------------------

**Diagrama de Caso de Uso**

![NewDiagramaCasoDeUsoAjustado drawio](https://user-images.githubusercontent.com/78767338/225777061-92fb7d01-9609-4479-b14f-e05f61a83c22.png)
