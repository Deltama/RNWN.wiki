Diagrama de Classes de Domínio
---

(Foi conversado com a professora durante aula sobre a classe avaliação, onde discutimos que um usuário faz a avaliação somente daquilo que o mesmo abriu de solicitação, por isso uma avaliação para um usuário! acabamos decidindo fazer uma especificação para maior clareza, a classe avaliação agora virará avaliação da solicitação)

Identificando as Classes a partir dos Casos de Uso
---

A partir dos Casos de Uso, identificamos os seguintes substantivos que representarão as nossas classes:

- Pesquisador
- Solicitação
- Conteúdo
- Apurador
- Usuário
- Avaliação

---

Dicionário
---
**Pesquisador**

A classe 'Pesquisador' representa o ator 'pesquisador' do caso de uso.
| Atributo | Descrição |
| - | - |
| nome | O nome do pesquisador |

**Solicitação**

A classe 'Solicitação' representa a solicitação de análise de conteúdo que é enviada pelo pesquisador para o apurador.
| Atributo | Descrição |
| - | - |
| status | O status de uma solicitação representa as fases do processo de apuração de um conteúdo. O status pode ser 'aprovado', 'recusado', ou 'em análise'. |

**Conteúdo**

A classe 'Conteúdo'
| Atributo | Descrição |
| - | - |
| titulo | O titulo de um conteúdo |
| descricao | A descrição de um conteúdo |
| arquivos | Os arquivos que estão anexados ao conteúdo |

**Apurador**

A classe 'Apurador' representa o ator 'apurador' do caso de uso.
| Atributo | Descrição |
| - | - |
| nome | O nome do apurador |


**Usuário**

A classe 'Usuário' representa o ator 'usuário' do caso de uso.
| Atributo | Descrição |
| - | - |
| nome | O nome do usuário |


**Avaliação**

A classe 'Avaliação' representa as avaliações que os multiplos usuários podem fazer em relação aos conteúdos disponíveis na plataforma.
| Atributo | Descrição |
| - | - |
| nota | A nota dada por um usuário |
| comentario | Os comentários feitos por um usuário em relação a uma avaliação |

---

Multiplicidades
---
- Pesquisador
  -  Os pesquisadores podem enviar zero ou muitas solicitações
  -  Os pesquisadores podem criar zero ou muitos conteúdos
- Solicitação
  -  As solicitações são enviadas por apenas um pesquisador.
  -  As solicitações são apuradas por apenas um apurador.
  -  As solicitações são compostas por apenas um conteúdo.
- Conteúdo
  -  Os conteúdos são criados por apenas um pesquisador.
  -  Os conteúdos possuem zero ou muitas avaliações
- Apurado
  -  Os apuradores podem apurar zero ou muitas solicitações
- Usuário
  -  Os usuários podem fazer zero ou muitas avaliações
- Avaliação da solicitação
  -  As avaliações correspondem a apenas um conteúdo
  -  As avaliações são realizada apenas pelos respectivos usuários que abriram as solicitações

---
Diagrama de Classes
---
![238376823-01eed486-e677-420e-9932-4dbb68175421](https://github.com/Deltama/RNWN/assets/78767338/07d76531-dd26-4793-bd3a-dcd03179a109)

