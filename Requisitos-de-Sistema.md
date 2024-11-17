## Módulo de Controle Centralizado
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF01 | O sistema deve permitir que todo o controle dos elevadores seja realizado a partir de uma sala de comando centralizada |
| RF02 | O sistema deve possibilitar que o acesso ao controle seja individualizado, com permissões gerenciadas pelo Usuário master |
| RF03 | O sistema deve registrar todas as ações de comando de controle em logs auditáveis |
| RF04 | O sistema deve exibir a data e hora do último login dos usuários controladores |

## Módulo de Chamadas de Elevador
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF05 | O sistema deve permitir que os usuários chamem os elevadores através de uma botoeira externa, selecionando o andar desejado |
| RF06 | O sistema deve exibir no lado externo de cada elevador um indicador de sentido (subindo ou descendo) e do andar em que ele está |

## Módulo de Configuração de Unidades
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF07 | O sistema deve permitir a configuração da quantidade de elevadores em cada unidade da rede |
| RF08 | O sistema deve possibilitar a configuração de unidades com mais de 20 andares para dividir o serviço entre diferentes elevadores |


## Módulo de Acesso VIP
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF09 | O sistema deve permitir acesso a andares VIP exclusivamente por reconhecimento facial através de câmeras integradas nos elevadores |


## Módulo de Exibição Interna
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF10 | O sistema deve apresentar um display interno em cada elevador que indique o andar em que está e os andares em que vai parar |

## Módulo de Segurança e Emergência
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF11 | O sistema deve responder a emergências direcionando o elevador ao andar mais próximo, abrindo as portas para que os passageiros saiam, fechando as portas em seguida e permanecendo parado <br><br> _obs: unificação dos requisitos 10 e 11 (lista original), pois o requisito 11 descreve os elementos que devem constar no requisito 10_|
| RF13 | O sistema deve controlar a carga máxima dos elevadores e emitir um aviso, parando a operação caso a capacidade seja excedida |
