# Descrição das Métricas

| Peso | Descrição das métricas orientadas à função                                                                                                                                                                       |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | Lida apenas com elementos visuais e camada da interface do usuário (UI). Inclui personalizações básicas, como exibição de informações em displays ou indicadores, sem impacto crítico no funcionamento do sistema. |
| 2    | Faz requisições de leitura no sistema, como consultas sobre o estado dos elevadores, próximas paradas ou andares atuais. Inclui operações que processam dados sem alterar o estado do sistema. |
| 3    | Realiza operações de escrita no sistema, como cadastro, promoção de usuários, configuração de elevadores ou atualização de listas de acesso. Inclui validações e integrações com APIs (e.g., reconhecimento facial). |

#### Métricas Orientadas à Quantidade de Atores

| Peso | Descrição das métricas orientadas à quantidade de atores 
|----------|-----------------------------------------------------------------------------------------------------|
| **1**    | Somente um ator envolvido no caso de uso (ex.: um usuário realizando ações individuais diretamente no sistema). |
| **2**    | Dois ou mais atores envolvidos no caso de uso (ex.: interações entre usuários e o sistema, ou entre usuários e dispositivos como balanças ou alarmes de emergência). |

Obs: Complexidade é um fator de 1 a 10 que foi atribuído pelo líder de desenvolvimento.
