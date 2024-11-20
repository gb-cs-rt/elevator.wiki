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

# Atribuição das Métricas

### Módulo de Cadastro e Gerenciamento de Usuários
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-01: Cadastrar Usuário            | Realiza o cadastro de novos usuários no sistema, incluindo coleta de dados e validação.         | 3           | 2           | 8            | 48              | 48              |
| UC-02: Promover Usuário             | Permite a promoção de usuários cadastrados para níveis superiores de privilégio.                | 3           | 2           | 7            | 42              | 42              |

---

### Módulo de Controle
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-03: Logar-se                     | Valida as credenciais de usuários e inicia sua sessão no sistema.                               | 3           | 1           | 6            | 18              | 18              |
| UC-04: Configurar Quantidade de Elevadores | Define o número de elevadores disponíveis no sistema.                                           | 3           | 1           | 5            | 15              | 15              |
| UC-05: Configurar Distribuição dos Elevadores | Permite distribuir os elevadores por andares.                                                   | 3           | 1           | 6            | 18              | 18              |
| UC-06: Configurar Lista de Acesso a Andar VIP | Permite ao "dono de andar" gerenciar a lista de usuários autorizados a acessar seu andar.      | 3           | 1           | 6            | 18              | 18              |
| UC-07: Ativar Procedimento de Emergência Geral | Direciona os elevadores ao andar mais próximo e abre as portas em caso de emergência.          | 2           | 2           | 7            | 28              | 28              |
| UC-08: Ativar Procedimento em Caso de Incêndio | Move os elevadores para o térreo com as portas abertas quando o alarme de incêndio é acionado. | 2           | 2           | 6            | 24              | 24              |
| UC-09: Ativar Procedimento de Excesso de Carga Máxima | Para o elevador e exibe aviso quando detectado excesso de carga.                               | 2           | 2           | 5            | 20              | 20              |

---

### Módulo de Chamadas
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-10: Chamar Elevador              | Permite que os usuários chamem os elevadores via botoeira externa.                              | 2           | 1           | 5            | 10              | 10              |
| UC-11: Visualizar Sentido do Elevador | Exibe o sentido do movimento (subindo/descendo) e o andar atual no indicador externo.           | 1           | 1           | 3            | 3               | 3               |
| UC-12: Visualizar Próximas Paradas  | Mostra os andares em que o elevador irá parar.                                                  | 1           | 1           | 3            | 3               | 3               |
| UC-13: Visualizar Andar Atual       | Exibe o andar atual do elevador no display interno ou externo.                                  | 1           | 1           | 2            | 2               | 2               |
