![DiagramaCasoUsoP2](https://user-images.githubusercontent.com/91508134/199116308-6982eb43-4641-4a0b-96d4-ad5e3fc58f65.jpg)

| Atores do Sistema                                                                                              |
| -------------------------------------------------------------------------------------------------------------- |
| 1. ADM Master: Funcionário com permissão de admistrador geral.        |  
| 2. Segurança: Funcionário com permissão de gerenciar os elevadores e ativar modos de emergência.               | 
| 3. Manutenção: Funcionario com permissão de apenas gerenciar elevadores. | 
| 4. Usuário: Cliente, sem necessidade de permissão. |
  



|  | Processo 1         |
| ----------- | ---------------------- |
| Ator:       | ADM Master             |
| Caso de Uso:| Gerenciar Usuários     | 
| Descrição:  | O funcionário com permissão de ADM Master irá criar, atualizar ou deletar usuários e suas respectivas permissões.  |

|  | Processo 2         |
| ----------- | ------------------ |
| Ator:       | ADM Master / Segurança           |
| Caso de Uso:| Ativar modo de incêndio  | 
| Descrição:  | Os funcionários com permissão irão ativar o modo de incêndio. |

|  | Processo 3         |
| ----------- | --------------------------------------------- |
| Ator:       | ADM Master / Segurança                    |
| Caso de Uso:| Ativar modo emergência  | 
| Descrição:  |  Os funcionários com permissão irão ativar o modo de emergência. |

|  | Processo 4               |
| ----------- | ------------------------ |
| Ator:       | ADM Master / Segurança / Manutenção         |
| Caso de Uso:| Gerenciar Elevadores    | 
| Descrição:  | Os funcionários irão gerenciar elevadores. |

|  | Processo 5               |
| ----------- | ------------------------ |
| Ator:       | Usuário            |
| Caso de Uso:| Seleção de Andar   | 
| Descrição:  | O usuário irá selecionar o andar desejado e o elevador irá responder o chamado. |

|  | Processo 6               |
| ----------- | ------------------------ |
| Ator:       | Usuário            |
| Caso de Uso:| Acesso a Andares VIP          | 
| Descrição:  | O usuário com dados cadastrados terá acesso, a partir do reconhecimento facial, à andares VIP. |

|  | Processo 7               |
| ----------- | ------------------------ |
| Ator:       | Usuário             |
| Caso de Uso:| Pedir Assistência    | 
| Descrição:  | O usuário irá apertar um botão e pedi assistência mediante à algum erro no elevador. |