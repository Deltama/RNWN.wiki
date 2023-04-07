Diagrama de Classes de Domínio
---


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
|  |  |
|  |  |

**Solicitação**
A classe 'Solicitação' representa a solicitação de análise de conteúdo que é enviada pelo pesquisador para o apurador.
| Atributo | Descrição |
| - | - |
|  |  |
|  |  |

**Conteúdo**
A classe 'Conteúdo'
| Atributo | Descrição |
| - | - |
|  |  |
|  |  |

**Apurador**
A classe 'Apurador' representa o ator 'apurador' do caso de uso.
| Atributo | Descrição |
| - | - |
|  |  |
|  |  |

**Usuário**
A classe 'Usuário' representa o ator 'usuário' do caso de uso.
| Atributo | Descrição |
| - | - |
|  |  |
|  |  |

**Avaliação**
A classe 'Avaliação' representa as avaliações dos usuários em relação aos conteúdos disponíveis na plataforma.
| Atributo | Descrição |
| - | - |
|  |  |
|  |  |

---

Multiplicidades
---
- Pesquisador
  -  Um pesquisador pode enviar zero ou muitas solicitações
  -  Um pesquisador pode criar zero ou muitos conteúdos
- Solicitação
  -  Uma solicitação é enviada por apenas um pesquisador.
  -  Uma solicitação é apurada por apenas um apurador.
  -  Uma solicitação é composta por apenas um conteúdo.
- Conteúdo
  -  Um conteúdo é criado por apenas um pesquisador.
  -  Um conteúdo possui zero ou muitas avaliações
- Apurador
  -  Um apurador pode apurar zero ou muitas solicitações
- Usuário
  -  Um usuário pode fazer zero ou muitas avaliações
- Avaliação
  -  Uma avaliação corresponde a apenas um conteúdo
  -  Uma avaliação é realizada por apenas um usuário

---

Diagrama de Classes
---
![diagramaDeClasse](https://user-images.githubusercontent.com/78767338/230689770-e7f32aee-1645-4563-adc0-25e6dad0e3df.jpg)
