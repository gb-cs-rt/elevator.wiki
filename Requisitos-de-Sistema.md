## Módulo de Cadastro e Gerenciamento de Usuários
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF01 | O sistema deve contemplar 4 tipos de usuários, cada um com diferentes níveis de permissão em sistema hierárquico: usuário Master, usuáro Admin, usuário "dono de andar" e o usuário comum. |
| RF02 | O sistema deve permitir o cadastro de usuários comuns (dados e face). |
| RF03 | O sistema deve permitir que um usuário com maior nível de privilégio promova outro usuário com menor nível de privilégio, somente até o nível correspondente. |
| RF04 | O sistema deve possibilitar que o acesso ao controle seja individualizado, com permissões gerenciadas pelo Usuário master. |

> _obs: definiu-se a necessidade de cadastro de todos os usuários (usuário comum), devido à lógica de promoção de usuários e criação de listas de acesso aos andares._

## Módulo de Controle
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF05 | O sistema deve permitir que todo o controle dos elevadores seja realizado a partir de uma sala de comando centralizada. |
| RF06 | O sistema deve registrar todas as ações de comando de controle em logs auditáveis. |
| RF07 | O sistema deve permitir o login de usuários "dono de andar", administradores e usuários Master no sistema de controle. |
| RF08 | O usuário "dono de andar" deve poder modificar a lista de usuários que terão acesso ao seu andar. |
| RF09 | O sistema deve exibir a data e hora do último login dos usuários controladores. |
| RF10 | O sistema deve permitir a configuração da quantidade de elevadores em cada unidade da rede. |
| RF11 | O sistema deve possibilitar a configuração da distribuição dos andares para para dividir o serviço entre diferentes elevadores.<br><br>_obs: removeu-se a limitação desta funcionalidade, que nos requisitos originais se aplicava somente à hotéis com mais de 20 andares. Decidiu-se em tornar a distribuição flexível e personalizável de acordo com o desejo do cliente, já que a complexidade de implementação é a mesma._ |
| RF12 | O sistema deve responder à emergências de categoria geral direcionando o elevador ao andar mais próximo, abrindo as portas para que os passageiros saiam, fechando as portas ao identificar que o elevador está vazio e permanecer parado.|
| RF13 | O sistema deve responder à emergência de incêndio, especificamente, direcionando o elevador ao andar térreo, abrindo as portas para que os passageiros saiam, e permanecer parado com as portas abertas. |
| RF14 | O sistema deve interromper a operação em caso de excesso de carga e emitir um aviso. |

## Módulo de Chamadas 
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF15 | O sistema deve permitir que os usuários chamem os elevadores através de uma botoeira externa. |
| RF16 | O sistema deve exibir no lado externo de cada elevador um indicador de sentido (subindo ou descendo) e do andar em que ele está. |
| RF17 | O sistema deve permitir acesso a andares VIP exclusivamente por reconhecimento facial através de câmeras integradas nos elevadores. |
| RF18 | O sistema deve apresentar um display interno em cada elevador que indique o andar em que está e os andares em que vai parar. |