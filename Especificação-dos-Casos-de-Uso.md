### UC-01 Cadastrar Usuário
| Identificação    | UC-01 Cadastrar Usuário |
| ---------------- | -------------------- |
| Função           | Permitir o cadastro de novos usuários no sistema com coleta de dados básicos, incluindo foto para reconhecimento facial. |
| Atores           | Usuário Admin, Usuário Master |
| Pré-condição     | Usuário Admin ou Usuário Master deve estar autenticado no sistema. |
| Pós-condição     | O usuário cadastrado terá um perfil ativo e registrado no sistema com suas permissões definidas. |
| Fluxo Principal  | 1. O ator inicia o processo de cadastro.<br>2. O sistema solicita os dados básicos: nome, email e foto.<br>3. O ator preenche os campos necessários e confirma.<br>4. O sistema valida os dados.<br>5. O sistema registra o novo usuário.<br>6. O sistema confirma o cadastro ao ator. |
| Fluxo Alternativo | 3a. Se os dados estão incompletos:<br>3b. O sistema exibe mensagem de erro e solicita correção dos campos obrigatórios.<br>3c. Retorna ao passo 3. |
| Fluxo de Exceção | 4a. Se a validação dos dados falhar (e.g., email já registrado):<br>4b. O sistema informa o erro ao ator.<br>4c. O processo de cadastro é interrompido e retorna ao passo 3. |
***
### UC-02 Promover Usuário
| Identificação    | UC-02 Promover Usuário |
| ---------------- | -------------------- |
| Função           | Permitir a promoção de usuários para um nível de privilégio superior conforme permissões definidas. |
| Atores           | Usuário Admin, Usuário Master |
| Pré-condição     | Usuário Admin ou Usuário Master deve estar autenticado no sistema e possuir permissões de promoção. |
| Pós-condição     | O usuário promovido terá seu nível de privilégio atualizado no sistema. |
| Fluxo Principal  | 1. O ator seleciona o usuário a ser promovido.<br>2. O sistema exibe as opções de promoção disponíveis conforme o nível do ator.<br>3. O ator seleciona o novo nível de privilégio e, se aplicável, atribui um andar para usuários "dono de andar".<br>4. O sistema valida a solicitação.<br>5. O sistema atualiza os privilégios do usuário.<br>6. O sistema confirma a promoção ao ator. |
| Fluxo Alternativo | 3a. Se o ator não tem permissão para a promoção desejada:<br>3b. O sistema exibe mensagem de erro.<br>3c. O processo é interrompido. |
| Fluxo de Exceção | 4a. Se a validação falhar (e.g., usuário não encontrado ou nível inválido):<br>4b. O sistema informa o erro.<br>4c. O processo de promoção é interrompido. |
***
### UC-03 Logar-se
| Identificação    | UC-03 Logar-se |
| ---------------- | -------------------- |
| Função           | Permitir o login de usuários com diferentes níveis de privilégio para acesso ao sistema de controle dos elevadores. |
| Atores           | Usuário "dono de andar", Usuário Admin, Usuário Master |
| Pré-condição     | O usuário deve possuir um cadastro válido no sistema. |
| Pós-condição     | O usuário estará autenticado e terá acesso às funcionalidades permitidas de acordo com seu nível de privilégio. |
| Fluxo Principal  | 1. O ator acessa a interface de login.<br>2. O sistema solicita as credenciais (e.g., usuário e senha).<br>3. O ator insere as credenciais e confirma.<br>4. O sistema valida as credenciais.<br>5. O sistema permite o acesso ao usuário, registrando data e hora do último login. |
| Fluxo Alternativo | 3a. Se as credenciais estão ausentes ou incompletas:<br>3b. O sistema exibe mensagem de erro e solicita correção.<br>3c. Retorna ao passo 2. |
| Fluxo de Exceção | 4a. Se as credenciais são inválidas:<br>4b. O sistema informa o erro ao usuário.<br>4c. O acesso é negado e retorna ao passo 2. |
***
### UC-04 Configurar Quantidade de Andares
| Identificação    | UC-04 Configurar Quantidade de Andares |
| ---------------- | -------------------- |
| Função           | Permitir a configuração da quantidade de andares que serão atendidos pelos elevadores no sistema. |
| Atores           | Usuário Admin, Usuário Master |
| Pré-condição     | O ator deve estar autenticado como Usuário Admin ou Usuário Master. |
| Pós-condição     | A configuração do número de andares será salva e aplicada no sistema. |
| Fluxo Principal  | 1. O ator acessa a interface de configuração de andares.<br>2. O sistema exibe as opções para definir o número de andares.<br>3. O ator insere o valor desejado para a quantidade de andares.<br>4. O sistema valida a entrada.<br>5. O sistema salva a configuração e aplica a mudança. |
| Fluxo Alternativo | 3a. Se o valor inserido for inválido (e.g., número negativo ou acima da capacidade):<br>3a.1. O sistema informa o erro e solicita correção.<br>3a.2. Retorna ao passo 2. |
| Fluxo de Exceção | 4a. Se a validação falhar por inconsistência de dados:<br>4a.1. O sistema exibe mensagem de erro.<br>4a.2. O processo é interrompido. |
***
### UC-05 Configurar Distribuição dos Elevadores
| Identificação    | UC-05 Configurar Distribuição dos Elevadores |
| ---------------- | -------------------- |
| Função           | Permitir a configuração da quantidade de elevadores e distribuição dos mesmos para os andares. |
| Atores           | Usuário Admin, Usuário Master |
| Pré-condição     | O ator deve estar autenticado como Usuário Admin ou Usuário Master. |
| Pós-condição     | A configuração de distribuição dos elevadores será salva e aplicada no sistema. |
| Fluxo Principal  | 1. O ator acessa a interface de configuração.<br>2. O sistema exibe as opções para definir quantidade de elevadores e distribuição por andares.<br>3. O ator faz as configurações desejadas.<br>4. O sistema valida as configurações.<br>5. O sistema salva as configurações e aplica as mudanças. |
| Fluxo Alternativo | 3a. Se as configurações inseridas são inconsistentes:<br>3b. O sistema informa o erro e solicita ajuste.<br>3c. Retorna ao passo 2. |
| Fluxo de Exceção | 4a. Se a validação das configurações falhar:<br>4b. O sistema exibe mensagem de erro.<br>4c. O processo é interrompido. |
***
### UC-06 Configurar Lista de Acesso a Andar VIP
| Identificação    | UC-06 Configurar Lista de Acesso a Andar VIP |
| ---------------- | -------------------- |
| Função           | Permitir que o usuário "dono de andar" configure a lista de usuários com acesso ao seu andar. |
| Atores           | Usuário "dono de andar" |
| Pré-condição     | O usuário deve estar autenticado como "dono de andar". |
| Pós-condição     | A lista de acesso ao andar será atualizada e salva no sistema. |
| Fluxo Principal  | 1. O ator acessa a interface de configuração da lista de acesso.<br>2. O sistema exibe a lista de usuários atuais com acesso.<br>3. O ator adiciona ou remove usuários conforme necessário.<br>4. O sistema valida as mudanças.<br>5. O sistema salva as alterações na lista. |
| Fluxo Alternativo | 3a. Se o usuário não é encontrado:<br>3b. O sistema informa o erro.<br>3c. Retorna ao passo 2. |
| Fluxo de Exceção | 4a. Se a validação falhar (e.g., usuário já com permissão):<br>4b. O sistema informa o erro.<br>4c. O processo é interrompido. |
***
### UC-07 Ativar Procedimento de Emergência Geral
| Identificação    | UC-07 Ativar Procedimento de Emergência Geral |
| ---------------- | -------------------- |
| Função           | Responder a uma emergência geral direcionando o elevador ao andar mais próximo e abrindo as portas. |
| Atores           | Sistema/Alarme de Emergência |
| Pré-condição     | Uma situação de emergência deve ser detectada. |
| Pós-condição     | Os elevadores estarão parados com as portas abertas em andares seguros. |
| Fluxo Principal  | 1. O sistema detecta a emergência.<br>2. O sistema direciona os elevadores ao andar mais próximo.<br>3. O sistema abre as portas.<br>4. O sistema identifica quando os elevadores estão vazios.<br>5. O sistema fecha as portas e desativa os elevadores. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-08 Ativar Procedimento em Caso de Incêndio
| Identificação    | UC-08 Ativar Procedimento em Caso de Incêndio |
| ---------------- | -------------------- |
| Função           | Responder a um incêndio direcionando os elevadores ao andar térreo com as portas abertas. |
| Atores           | Sistema/Alarme de Incêndio |
| Pré-condição     | Um alarme de incêndio deve ser acionado. |
| Pós-condição     | Os elevadores estarão no andar térreo com as portas abertas. |
| Fluxo Principal  | 1. O sistema detecta o alarme de incêndio.<br>2. O sistema direciona os elevadores ao andar térreo.<br>3. O sistema abre as portas.<br>4. Os elevadores permanecem parados com as portas abertas. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-09 Ativar Procedimento de Excesso de Carga Máxima
| Identificação    | UC-09 Ativar Procedimento de Excesso de Carga Máxima |
| ---------------- | -------------------- |
| Função           | Interromper a operação do elevador em caso de excesso de carga. |
| Atores           | Balança |
| Pré-condição     | Excesso de carga deve ser detectado. |
| Pós-condição     | O elevador estará parado e o aviso de carga máxima será exibido. |
| Fluxo Principal  | 1. O sistema detecta excesso de carga.<br>2. O sistema interrompe a operação do elevador.<br>3. O sistema exibe um aviso ao usuário. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-10 Chamar Elevador
| Identificação    | UC-10 Chamar Elevador |
| ---------------- | -------------------- |
| Função           | Permitir que usuários chamem os elevadores através de botoeira externa. |
| Atores           | Todos os usuários |
| Pré-condição     | O sistema deve estar operacional. |
| Pós-condição     | O elevador será chamado para o andar solicitado. |
| Fluxo Principal  | 1. O ator pressiona a botoeira de chamada.<br>2. O sistema processa a solicitação.<br>3. O sistema direciona o elevador ao andar solicitado. |
| Fluxo Alternativo | 3a. Se o andar solicitado for VIP:<br>3b. O sistema solicita reconhecimento facial.<br>3c. O sistema valida o acesso.<br>3d. Se autorizado, retorna ao passo 3. Se não autorizado, a solicitação é negada. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-11 Visualizar Sentido do Elevador
| Identificação    | UC-11 Visualizar Sentido do Elevador |
| ---------------- | -------------------- |
| Função           | Exibir o sentido de movimento e o andar atual do elevador. |
| Atores           | Todos os usuários |
| Pré-condição     | O elevador deve estar em operação. |
| Pós-condição     | O usuário visualizará as informações de direção e andar atual. |
| Fluxo Principal  | 1. O sistema exibe o sentido (subindo/descendo) e o andar atual no indicador externo. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-12 Visualizar Próximas Paradas
| Identificação    | UC-12 Visualizar Próximas Paradas |
| ---------------- | -------------------- |
| Função           | Permitir que os usuários vejam as próximas paradas do elevador. |
| Atores           | Todos os usuários |
| Pré-condição     | O elevador deve estar em operação. |
| Pós-condição     | O usuário visualizará os andares em que o elevador vai parar. |
| Fluxo Principal  | 1. O sistema exibe a lista de próximas paradas no display interno. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |
***
### UC-13 Visualizar Andar Atual
| Identificação    | UC-13 Visualizar Andar Atual |
| ---------------- | -------------------- |
| Função           | Exibir o andar atual em que o elevador se encontra. |
| Atores           | Todos os usuários |
| Pré-condição     | O elevador deve estar em operação. |
| Pós-condição     | O usuário visualizará o andar atual. |
| Fluxo Principal  | 1. O sistema exibe o andar atual no display interno ou indicador externo. |
| Fluxo Alternativo | Não se aplica. |
| Fluxo de Exceção | Não se aplica. |