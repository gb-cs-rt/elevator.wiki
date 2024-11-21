### Descrição das Métricas

#### Métricas Orientadas à Função

| **Peso** | **Descrição**                                                                                                                                                                      |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | Lida com informações visuais em display e lista de acesso dos andares VIP (funcionalidades importantes, mas não essenciais para o funcionamento dos elevadores).                    |
| **2**    | Configurações que interferem diretamente na funcionalidade essencial do sistema de elevadores (distribuição por andares, quantidade de elevadores, login, cadastro de usuários, promoção, nível de permissão, etc). |
| **3**    | Lida com funcionalidades de segurança, procedimentos de emergência e leitura de sensores em tempo real.                                                                           |

#### Métricas Orientadas à Prioridade do Ator

| **Peso** | **Descrição**                                                                                       |
|----------|-----------------------------------------------------------------------------------------------------|
| **1**    | Ator do Use Case é SOMENTE o Usuário Comum ou Usuário Dono de Andar.                                |
| **2**    | Ator do Use Case é (ou pode ser) o Usuário Master ou Usuário Admin.                                 |
| **3**    | Ator do Use Case é algum Alarme de Emergência (Emergência Geral ou Incêndio).                       |


Obs: Complexidade é um fator de 1 a 10 que foi atribuído pelo líder de desenvolvimento.

### Atribuição das Métricas

#### Módulo de Cadastro e Gerenciamento de Usuários
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-01: Cadastrar Usuário            | Realiza o cadastro de novos usuários no sistema, incluindo coleta de dados e validação.         | 2           | 2           | 8            | 32              | 32              |
| UC-02: Promover Usuário             | Permite a promoção de usuários cadastrados para níveis superiores de privilégio.                | 2           | 2           | 7            | 28              | 28              |
| **Total Horas**                     |                                                                                                 |             |             |              |                 | **60**          |

---

#### Módulo de Controle
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-03: Logar-se                     | Valida as credenciais de usuários e inicia sua sessão no sistema.                               | 2           | 2           | 7            | 28              | 28              |
| UC-04: Configurar Quantidade de Elevadores | Define o número de elevadores disponíveis no sistema.                                           | 2           | 2           | 6            | 24              | 24              |
| UC-05: Configurar Distribuição dos Elevadores | Permite distribuir os elevadores por andares.                                                   | 2           | 2           | 9            | 36              | 36              |
| UC-06: Configurar Lista de Acesso a Andar VIP | Permite ao "dono de andar" gerenciar a lista de usuários autorizados a acessar seu andar.      | 1           | 1           | 6            | 6               | 6               |
| UC-07: Ativar Procedimento de Emergência Geral | Direciona os elevadores ao andar mais próximo e abre as portas em caso de emergência.          | 3           | 3           | 10           | 90              | 90              |
| UC-08: Ativar Procedimento em Caso de Incêndio | Move os elevadores para o térreo com as portas abertas quando o alarme de incêndio é acionado. | 3           | 3           | 9            | 81              | 81              |
| UC-09: Ativar Procedimento de Excesso de Carga Máxima | Para o elevador e exibe aviso quando detectado excesso de carga.                               | 3           | 3           | 7            | 63              | 63              |
| **Total Horas**                     |                                                                                                 |             |             |              |                 | **328**         |

---

#### Módulo de Chamadas
| Identificação                       | Descrição                                                                                       | Peso Função | Peso Atores | Complexidade | Fator Calculado | Horas Estimadas |
|-------------------------------------|-------------------------------------------------------------------------------------------------|-------------|-------------|--------------|-----------------|-----------------|
| UC-10: Chamar Elevador              | Permite que os usuários chamem os elevadores via botoeira externa.                              | 2           | 1           | 8            | 16              | 16              |
| UC-11: Visualizar Sentido do Elevador | Exibe o sentido do movimento (subindo/descendo) e o andar atual no indicador externo.           | 1           | 1           | 5            | 5               | 5               |
| UC-12: Visualizar Próximas Paradas  | Mostra os andares em que o elevador irá parar.                                                  | 1           | 1           | 5            | 5               | 5               |
| UC-13: Visualizar Andar Atual       | Exibe o andar atual do elevador no display interno ou externo.                                  | 1           | 1           | 3            | 3               | 3               |
| **Total Horas**                     |                                                                                                 |             |             |              |                 | **29**          |

---

### Total Geral de Horas: **417**
