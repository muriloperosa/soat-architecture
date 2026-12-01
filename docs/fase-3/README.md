# Fase 3 — Rascunho da arquitetura alvo

**Status:** em discussão; este documento não representa uma arquitetura aprovada pelo grupo nem funcionalidades já implementadas.

Este rascunho acompanha o [C02 — Arquitetura alvo em uma página](https://trello.com/c/TC2QF9Ir), do [planejamento da Fase 3](https://trello.com/b/x2irI4Ml/tech-challenge). Será atualizado conforme a discussão avançar.

## Objetivo e entrega do C02

Dar ao grupo uma visão inicial dos componentes e dos fluxos para apoiar o workshop das RFCs (T09) e o marco de decisões e contratos (M1). Os diagramas definitivos serão consolidados no T35.

- [x] Rascunho do diagrama de componentes: Gateway, Lambdas, EKS, RDS, SSM, Secrets Manager e observabilidade.
- [x] Rascunho da sequência de autenticação por CPF.
- [x] Rascunho da sequência de abertura de OS.
- [ ] Apresentação no kickoff.
- [ ] PR com os diagramas, revisado conforme a definição de pronto do quadro.

## 1. Atores e permissões

**Alinhado nesta discussão:** preservar as permissões atuais do sistema.

| Ator | Responsabilidade |
| --- | --- |
| Funcionário | Abre a OS para um cliente e um veículo e conduz o atendimento, respeitando as permissões do seu papel. |
| Cliente | Consulta suas próprias OS e aprova ou recusa o orçamento. Não abre OS nem conduz suas etapas operacionais. |

A aprovação ou recusa é uma decisão sobre o **orçamento**, refletida no estado da OS. A Fase 3 não amplia o acesso do cliente às ordens de outros clientes.

Os dois diagramas de sequência terão atores distintos: o cliente na autenticação por CPF e o funcionário na abertura da OS. Não representam um único fluxo em que o cliente se autentica e abre uma OS.

## 2. Autenticação do cliente

**Proposta em análise, adotada como base deste rascunho:** CPF e senha, preservando a verificação de identidade do fluxo existente e transferindo a autenticação do cliente para a Lambda.

Fluxo proposto:

1. O cliente envia CPF e senha para `POST /auth/cpf`.
2. O API Gateway encaminha a solicitação à Lambda de autenticação.
3. A Lambda valida o CPF e consulta o cliente no banco.
4. Verifica se o cliente está ativo e confere a senha contra o hash armazenado.
5. Se as verificações passarem, emite um JWT e o devolve ao cliente pelo Gateway.
6. O cliente utiliza o token nas chamadas permitidas: consulta de suas OS e aprovação ou recusa do orçamento.

A senha permanece armazenada apenas como hash e não deve ser registrada nos logs. O contrato de erros, os detalhes do token e o tratamento de refresh/logout ainda precisam ser alinhados com C01, T19 e a RFC de autenticação.

### Sequência proposta: login do cliente

```mermaid
sequenceDiagram
    actor C as Cliente
    participant G as API Gateway
    participant L as Lambda de autenticação
    participant DB as RDS MySQL

    C->>G: POST /auth/cpf (CPF e senha)
    Note over G,L: Rota sem JWT prévio<br/>Exige credenciais no login
    G->>L: Encaminhar credenciais
    L->>L: Validar formato e dígitos do CPF
    alt CPF inválido
        L-->>G: Erro de validação
        G-->>C: Login recusado
    else CPF válido
        L->>DB: Consultar cliente por documento
        DB-->>L: Cadastro, status e hash da senha, se encontrado
        L->>L: Verificar existência, status ativo e senha
        alt Cliente ausente, inativo ou senha incorreta
            L-->>G: Falha de autenticação
            G-->>C: Login recusado
        else Credenciais aceitas
            L->>L: Assinar JWT de cliente
            L-->>G: Access token e expiração
            G-->>C: Resultado do login
        end
    end
```

As mensagens e os códigos HTTP de falha serão fechados no contrato C01. O diagrama não fixa uma política de exposição da existência do cadastro. A obtenção do segredo de assinatura e das credenciais do banco depende de T07/T10 e foi omitida desta sequência de negócio.

### Alternativa a ser avaliada pelo grupo: somente CPF

O T19 descreve inicialmente a emissão do JWT após validar o CPF e consultar a existência e o status ativo do cliente. A inclusão da senha neste rascunho é uma proposta para discussão com o grupo, não uma decisão coletiva já aprovada.

Se o grupo optar por autenticação somente por CPF, a entrada e a verificação de senha serão removidas. Deve ficar registrado na decisão que **conhecer um CPF cadastrado e ativo permitirá obter um token**: validar o documento e localizar o cadastro não comprova que quem o informou é seu titular.

Essa alternativa não altera as permissões do cliente. A escolha final deverá ser refletida no C01, na RFC de autenticação e no T19.

## 3. Proteção das chamadas após o login

**Aprovado nesta discussão para compor o rascunho:** manter a autenticação dos funcionários na aplicação e validar as chamadas protegidas no Gateway e na aplicação. A aprovação aqui não substitui a revisão coletiva das RFCs e dos contratos.

| Componente | Responsabilidade proposta |
| --- | --- |
| Lambda de autenticação | Recebe as credenciais, verifica o cliente e emite o JWT. |
| Login de funcionários na aplicação | Verifica e-mail, senha e status do funcionário e mantém a emissão dos tokens do fluxo atual. |
| Lambda authorizer | Valida o JWT nas chamadas protegidas que chegam ao Gateway e permite ou nega o encaminhamento. |
| Aplicação no EKS | Mantém a validação do token, verifica se o usuário continua ativo e aplica as permissões por tipo, papel e propriedade da OS. |

O authorizer será separado da função de autenticação, no mesmo repositório, conforme T20. Não consulta o banco nem recebe senhas. A aplicação mantém sua própria validação do JWT e consulta o estado atual do usuário; a permissão devolvida pelo authorizer não substitui a autorização de negócio, conforme T26.

### Entradas de autenticação

| Público | Rota no Gateway | Destino | Credenciais |
| --- | --- | --- | --- |
| Cliente | `POST /auth/cpf` | Lambda de autenticação | CPF e senha, como proposta em análise pelo grupo |
| Funcionário | `POST /v1/auth/login` | Aplicação Go no EKS | E-mail e senha |

As duas rotas de login não exigem JWT prévio: ele ainda será emitido. Isso não dispensa a validação das credenciais pelo destino. As chamadas seguintes às rotas protegidas enviam `Authorization: Bearer <access_token>`.

### Sequência: login do funcionário

```mermaid
sequenceDiagram
    actor F as Funcionário
    participant G as API Gateway
    participant A as Aplicação Go no EKS
    participant DB as RDS MySQL

    F->>G: POST /v1/auth/login (e-mail e senha)
    Note over G,A: Sem authorizer nesta rota de login
    G->>A: Encaminhar requisição ao login existente
    A->>DB: Buscar credenciais do funcionário
    DB-->>A: Identidade, papel, status e hash da senha
    A->>A: Conferir status ativo e senha
    alt Credenciais recusadas
        A-->>G: Falha de autenticação
        G-->>F: Login recusado
    else Credenciais aceitas
        A->>A: Gerar JWT interno e refresh token
        A->>DB: Persistir registro do refresh token conforme fluxo atual
        DB-->>A: Registro confirmado
        A-->>G: Access token, refresh token e dados do login
        G-->>F: Resultado do login
    end
```

O Gateway encaminha a resposta; não emite o token. A Lambda de CPF não participa do login de funcionários. O mapa completo de rotas, incluindo refresh, logout, Swagger, healthchecks e aprovação por link, será fechado no C01.

### Contrato de confiança dos tokens

A base aprovada para o rascunho acompanha o planejamento: JWT HS256 com contrato compatível entre os emissores e o authorizer, usando o mesmo segredo **dentro de cada ambiente**. Homologação e produção devem usar segredos distintos, conforme T10.

- `sub` identifica o usuário; `tipo` distingue cliente de funcionário. O par evita confundir IDs iguais nas tabelas de clientes e usuários.
- `papel` representa o papel conforme o contrato; as permissões continuam sendo aplicadas pela API.
- `jti`, `iat` e `exp` identificam o token e seu período de validade.
- A Lambda emite tokens de cliente; a aplicação emite tokens de funcionários; o authorizer valida ambos.

TTL, rotação do segredo, valor de `papel` para clientes, refresh/logout da Lambda e cache do authorizer ainda serão detalhados. A validação deverá respeitar o algoritmo acordado no contrato. Compartilhar um segredo HS256 cria uma fronteira de confiança comum: quem possui esse segredo também tem capacidade criptográfica de assinar tokens, ainda que sua função prevista seja apenas validá-los.

### Sequência: chamada protegida de um cliente

```mermaid
sequenceDiagram
    actor C as Cliente autenticado
    participant G as API Gateway
    participant Z as Lambda authorizer
    participant A as Aplicação Go no EKS
    participant DB as RDS MySQL

    C->>G: Consultar OS ou decidir orçamento + Bearer JWT
    G->>Z: Validar token para a chamada protegida
    Note over G,Z: Sequência sem resultado de autorização em cache
    Z->>Z: Verificar assinatura, validade e contrato do token
    alt Token recusado
        Z-->>G: Negar
        G-->>C: Acesso recusado sem chamar a aplicação
    else Token aceito
        Z-->>G: Permitir encaminhamento
        G->>A: Requisição com Authorization preservado
        A->>A: Validar novamente JWT
        A->>DB: Verificar status ativo e revogação conforme contrato
        DB-->>A: Estado atual da identidade e sessão
        A->>DB: Consultar OS e vínculo com o cliente
        DB-->>A: Dados da OS
        A->>A: Aplicar autorização e regras da operação
        alt Identidade recusada, OS alheia ou operação inválida
            A-->>G: Erro de autenticação, autorização ou negócio
            G-->>C: Operação recusada
        else Operação permitida
            A->>DB: Consultar dados ou persistir decisão sobre orçamento
            DB-->>A: Resultado
            A-->>G: Resposta da operação
            G-->>C: Resultado
        end
    end
```

A sequência resume as verificações; uma falha encerra o processamento sem executar os passos seguintes. A API mantém a checagem de usuário ativo mesmo quando o authorizer permite a chamada. O fluxo atual possui verificação de revogação; sua compatibilidade com os tokens da Lambda será tratada em T19/T26. Requisições sem Bearer token também são recusadas na entrada protegida, sem necessidade de executar o authorizer.

### Sequência: abertura de OS pelo funcionário

```mermaid
sequenceDiagram
    actor F as Funcionário autenticado
    participant G as API Gateway
    participant Z as Lambda authorizer
    participant A as API - middlewares e handler
    participant U as Caso de uso Abrir OS
    participant DB as RDS MySQL

    F->>G: POST /v1/ordens-servico + Bearer JWT + dados
    G->>Z: Validar JWT emitido pela aplicação
    Note over G,Z: Sequência sem resultado de autorização em cache
    Z-->>G: Permitir ou negar
    alt Token recusado
        G-->>F: Acesso recusado
    else Token aceito pelo authorizer
        G->>A: Encaminhar dados e Authorization
        A->>A: Validar JWT
        A->>DB: Verificar revogação e funcionário ativo
        DB-->>A: Estado atual
        A->>A: Exigir identidade interna
        alt Sessão recusada ou identidade de cliente
            A-->>G: Operação recusada
            G-->>F: Erro de autenticação ou autorização
        else Funcionário autorizado
            A->>U: Abrir OS com identidade do funcionário
            U->>DB: Consultar cliente e veículo
            DB-->>U: Cadastros ou ausência
            U->>U: Validar dados e criar OS em RECEBIDA
            alt Dados ou cadastros inválidos
                U-->>A: Erro de negócio
                A-->>G: Operação recusada
                G-->>F: Erro da operação
            else Dados válidos
                U->>DB: Salvar OS e histórico inicial
                DB-->>U: Persistência confirmada
                Note over U: Notificação após persistência conforme fluxo existente<br/>Evolução no T24
                U-->>A: OS criada
                A-->>G: 201 Created
                G-->>F: 201 Created com dados da OS
            end
        end
    end
```

O fluxo de sucesso pressupõe persistência confirmada; falhas de banco retornam erro. O cliente indicado no corpo é o destinatário do atendimento, enquanto a identidade do funcionário autenticado determina quem abriu a OS. Um JWT de cliente válido pode passar pela validação criptográfica do authorizer e ainda assim ser recusado pela aplicação ao tentar abrir uma OS.

### Motivos e consequências da divisão

- Preserva o login dos funcionários e as regras de negócio existentes.
- Centraliza a entrada das APIs no Gateway e acrescenta validação antes do encaminhamento.
- Mantém a checagem de status, sessão e propriedade da OS na aplicação, próxima às regras de negócio.
- Exige compatibilidade entre emissores, authorizer e middleware, além de gestão coordenada dos segredos.
- Acrescenta uma etapa de autorização no Gateway; cache, latência e erros deverão ser validados nos testes ponta a ponta.

Se o spike escolher proxy com Load Balancer público, a validação na aplicação protege também o acesso direto. Isso, sozinho, não torna o Gateway o único caminho de rede possível; a exposição e as restrições do Load Balancer precisam ser resolvidas em T07/T14.

## 4. Componentes e responsabilidades previstas

O diagrama distingue o caminho das requisições das relações de configuração e telemetria. Representa a arquitetura alvo, ainda sujeita aos spikes de infraestrutura e observabilidade.

```mermaid
flowchart TB
    C["Cliente<br/>CPF e senha"] --> G["API Gateway<br/>rotas públicas e protegidas"]
    F["Funcionário<br/>e-mail e senha"] --> G
    G -->|"POST /auth/cpf"| L["Lambda de autenticação<br/>emite JWT de cliente"]
    G -->|"validar chamadas protegidas"| Z["Lambda authorizer<br/>valida JWT dos dois emissores"]
    G -->|"login interno ou chamada autorizada"| I["Integração com Load Balancer<br/>proxy ou VPC Link: T07"]

    subgraph VPC["VPC AWS"]
        L
        subgraph EKS["EKS - aplicação Go"]
            A["API<br/>valida JWT e permissões<br/>emite JWT de funcionário"]
            H["HPA"]
            J["Job de migrations"]
            H -.->|"escala"| A
        end
        DB[("RDS MySQL<br/>clientes, usuários e ordens de serviço")]
        A --> DB
        L -->|"consulta cliente e hash"| DB
        J --> DB
    end
    I --> A
    SM["Secrets Manager<br/>segredos por ambiente"] -.->|"assinatura e credenciais - T10"| L
    SM -.->|"segredo JWT"| Z
    SM -.->|"configuração no deploy"| A
    SSM["SSM Parameter Store<br/>referências entre repositórios"] -.-> P["Pipelines dos quatro repositórios<br/>Terraform e deploy"]
    P -.->|"provisiona e configura"| G
    P -.->|"publica funções"| L
    P -.->|"publica função"| Z
    P -.->|"publica aplicação"| A
    ECR[("ECR<br/>imagens da aplicação")] -.->|"imagem"| A
    G -.->|"logs e métricas"| O["Observabilidade<br/>backend e coleta: T08"]
    L -.->|"telemetria - acesso a definir em T07"| O
    Z -.->|"telemetria"| O
    A -.->|"logs, métricas e traces"| O
```

Setas contínuas indicam comunicação da aplicação; tracejadas representam configuração, operação ou telemetria. As setas de Secrets Manager e observabilidade são relações lógicas: não afirmam que o acesso direto da Lambda em VPC já foi viabilizado. O authorizer fica fora da VPC e não consulta o banco, conforme T20. O desenho omite detalhes de subnets e duplicação por ambiente até as decisões de T04/T07.

O diagrama mostra os componentes principais; a coleta de CPU/memória dos nós e pods e o monitor de uptime serão detalhados em T31/T32. Correlação de requisições e propagação de traces seguem o contrato a definir em C01/T08. Eventos de OS destinados à observabilidade não implicam adoção de um barramento de eventos de negócio.

| Repositório previsto | Escopo principal |
| --- | --- |
| `oficina-app` | API Go, manifestos Kubernetes, migrations, testes e documentação da aplicação. |
| `oficina-auth-lambda` | Lambda de autenticação, Lambda authorizer e seu Terraform e CI/CD. |
| `oficina-infra-k8s` | EKS, ECR, API Gateway e infraestrutura associada. |
| `oficina-infra-db` | RDS e infraestrutura e segredos de banco. |

O planejamento propõe SSM Parameter Store para compartilhar referências entre os repositórios e Secrets Manager para guardar segredos. A divisão de responsabilidades alinhada nesta discussão está detalhada na seção 5 e será levada ao C01 e ao T10.

### Integração Gateway → EKS: duas opções para discussão

**Status:** as duas alternativas abaixo serão discutidas com o grupo. Nenhuma foi escolhida ou validada no Learner Lab. O T07 deve produzir evidências de viabilidade e o T09/T14 devem incorporar a decisão.

Os desenhos detalham apenas o caminho até a aplicação. A Lambda de autenticação do cliente continua ligada diretamente ao Gateway e foi omitida para facilitar a comparação. O authorizer atua nas rotas protegidas, enquanto o login do funcionário passa pelo Gateway sem exigir JWT prévio.

#### Opção A — Proxy HTTP para um Load Balancer público

```mermaid
flowchart LR
    U["Cliente ou funcionário"] -->|"HTTPS"| G["API Gateway<br/>rotas públicas e protegidas"]
    G -->|"validar token nas rotas protegidas"| Z["Lambda authorizer"]
    G -->|"integração HTTP proxy<br/>HTTPS no destino a configurar"| LB["Load Balancer público"]
    subgraph EKS_A["EKS"]
        A["Aplicação Go<br/>validação JWT e autorização"]
    end
    LB --> A
    U -.->|"acesso direto possível<br/>contorna o Gateway"| LB
```

O Gateway encaminha a requisição a um endpoint publicamente acessível do balanceador. Essa alternativa é mais próxima do Service `LoadBalancer` atual, mas o trecho Gateway → balanceador precisa ter HTTPS configurado para transportar credenciais e tokens. HTTPS na entrada do Gateway não configura automaticamente HTTPS no destino.

O endereço público do balanceador cria um caminho alternativo: alguém pode chamar a aplicação sem passar pelo Gateway. A aplicação continua exigindo autenticação e autorização nas rotas protegidas, mas isso não obriga as chamadas a passar pelo authorizer, pelos limites ou pelos logs do Gateway. Portanto, nesta opção, não devemos descrever o Gateway como a única entrada de rede sem implementar e validar restrições adicionais.

A AWS documenta esse modelo como integração HTTP proxy com endpoint publicamente roteável: [integrações HTTP para HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-http.html).

#### Opção B — VPC Link para um Load Balancer interno

```mermaid
flowchart LR
    U["Cliente ou funcionário"] -->|"HTTPS"| G["API Gateway<br/>entrada pública"]
    G -->|"validar token nas rotas protegidas"| Z["Lambda authorizer"]
    G -->|"integração privada"| V["VPC Link<br/>conexão com a VPC"]
    subgraph VPC_B["VPC da oficina"]
        V --> LB["Load Balancer interno<br/>NLB proposto no planejamento"]
        subgraph EKS_B["EKS"]
            A["Aplicação Go<br/>validação JWT e autorização"]
        end
        LB --> A
    end
```

O Gateway mantém a entrada pública e acessa o balanceador por uma conexão privada com a VPC. O balanceador interno não é diretamente acessível pela internet. As regras de rede devem permitir o caminho VPC Link → balanceador → aplicação e evitar exposições paralelas dos workloads.

Para HTTP APIs, a AWS suporta integração privada com ALB ou NLB. O planejamento investiga NLB; o Classic Load Balancer descrito no ambiente atual não serve como destino dessa integração. A implementação precisa definir como o balanceador será criado e mantido no Kubernetes com as permissões disponíveis. A integração utiliza o ARN do listener e o VPC Link, não apenas o hostname utilizado na opção pública. Esses identificadores devem entrar no contrato de outputs do C01 caso esta opção seja escolhida.

Os recursos da integração precisam pertencer à mesma conta AWS. Os detalhes de protocolo/TLS, subnets, security groups e mapeamento de caminhos serão definidos no spike: [integrações privadas para HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html).

#### Comparação para a reunião

| Aspecto | Opção A: proxy público | Opção B: VPC Link e balanceador interno |
| --- | --- | --- |
| Caminho até a aplicação | Endpoint público do balanceador | Integração privada com a VPC |
| Acesso direto ao balanceador pela internet | Possível, sujeito às restrições configuradas | Não disponível no balanceador interno |
| Validação JWT e permissões na aplicação | Mantidas | Mantidas |
| Mudança sobre o ambiente atual | Menor, com configuração de HTTPS e exposição a revisar | Maior, com VPC Link e balanceador compatível |
| Contrato de integração | URL/hostname e protocolo do destino | Identificadores do VPC Link e listener do balanceador |
| Principal validação no Learner Lab | Proxy funcionando, HTTPS e comportamento do acesso direto | Permissões, provisionamento e conectividade privada |

#### O que o T07 precisa comprovar no Learner Lab

As limitações já registradas no projeto incluem restrições de IAM, credenciais temporárias e SES. Elas não comprovam que VPC Link ou NLB estão bloqueados. Uma restrição nova deve ser registrada com a operação testada e o erro observado.

- Verificar as permissões para provisionar Gateway, VPC Link e balanceador compatível, incluindo as dependências do controlador Kubernetes utilizado.
- Confirmar que o healthcheck da aplicação responde através do Gateway.
- Testar login de funcionário e uma chamada protegida com token válido, inválido e ausente.
- Validar encaminhamento de `Authorization`, caminhos de rota, stage do ambiente e identificação da requisição.
- Na opção pública, validar HTTPS até o balanceador e documentar o comportamento do acesso direto.
- Na opção privada, validar listener, subnets, security groups e ausência de acesso público direto ao balanceador.
- Registrar recursos adicionais, custo estimado, tempo de criação e remoção, e o procedimento de teardown.

O resultado deve permitir ao grupo escolher a alternativa com base no funcionamento no lab e nas consequências de exposição e operação. O VPC Link resolve a conexão Gateway → aplicação. Ele não fornece saída de internet à Lambda de autenticação nem resolve seu acesso ao Secrets Manager ou ao backend de observabilidade, que são outra parte do T07.

## 5. Configuração e segredos entre os quatro repositórios

**Aprovado nesta discussão para o rascunho:** usar SSM Parameter Store para publicar configurações e referências, Secrets Manager para os valores secretos, `oficina-infra-k8s` como responsável pela criação do segredo JWT compartilhado e `oficina-infra-db` como responsável pelas credenciais do banco. A validação das permissões e da conectividade no Learner Lab ficará para uma etapa posterior.

### Por que precisamos dessa divisão

Com quatro repositórios, o deploy da aplicação precisa descobrir o cluster, o registry de imagens e o banco provisionados por outros pipelines. O Gateway também precisa descobrir as funções de autenticação e o destino da aplicação. Essas informações não devem depender de alguém copiar manualmente endereços a cada recriação do ambiente.

Cada responsável publica as informações dos recursos que gerencia. Os consumidores consultam um contrato de parâmetros conhecido, sem precisar administrar esses recursos ou acessar o state Terraform inteiro de outro repositório.

### O que vai em cada serviço

| Serviço | Uso acordado no projeto | Exemplos |
| --- | --- | --- |
| SSM Parameter Store | Configurações e referências compartilhadas | Nome do cluster, endereço do ECR, endpoint do RDS, ARN de uma Lambda e ARN de um segredo |
| Secrets Manager | Valores secretos | Senha do banco, segredo de assinatura JWT, senha SMTP |

Essa é uma convenção da arquitetura proposta. O ARN de um segredo identifica onde ele está, mas **não contém seu valor e não concede autorização para lê-lo**. O consumidor precisa da permissão de acesso e de conectividade apropriadas. Nem senhas nem o valor do segredo JWT serão publicados nos parâmetros de referência descritos abaixo.

Exemplo conceitual, sem credenciais reais:

```text
SSM: /oficina/hml/db_endpoint     → endereço do RDS
SSM: /oficina/hml/db_secret_arn   → ARN do segredo de banco
Secrets Manager: segredo de banco → usuário e senha

SSM: /oficina/hml/jwt_secret_arn  → ARN do segredo JWT
Secrets Manager: segredo JWT      → valor usado para assinar e validar tokens
```

### Quem publica e quem consome

Os responsáveis abaixo fazem parte do alinhamento desta discussão. Os caminhos são a proposta de contrato a consolidar no C01, com `{env}` substituído por `hml` ou `prd`.

| Informação publicada no SSM | Responsável por publicar | Consumidor e finalidade |
| --- | --- | --- |
| `/oficina/{env}/cluster_name` | `oficina-infra-k8s` | Deploy da aplicação localiza o cluster |
| `/oficina/{env}/ecr_url` | `oficina-infra-k8s` | Pipeline da aplicação publica e referencia a imagem |
| `/oficina/{env}/db_endpoint` | `oficina-infra-db` | Configuração da aplicação e da Lambda de autenticação |
| `/oficina/{env}/db_secret_arn` | `oficina-infra-db` | Consumidores autorizados localizam as credenciais de banco |
| `/oficina/{env}/sg_lambda_db` | `oficina-infra-db` | Terraform da Lambda configura seu acesso de rede ao banco |
| `/oficina/{env}/jwt_secret_arn` | `oficina-infra-k8s` | Aplicação, Lambda de autenticação e authorizer localizam o mesmo segredo JWT do ambiente |
| `/oficina/{env}/auth_cpf_arn` | `oficina-auth-lambda` | Terraform do Gateway configura a rota de autenticação do cliente |
| `/oficina/{env}/authorizer_arn` | `oficina-auth-lambda` | Terraform do Gateway configura a validação das rotas protegidas |
| `/oficina/{env}/app_lb_hostname` | Deploy de `oficina-app` | Integração pública do Gateway localiza o balanceador da aplicação |
| `/oficina/{env}/gateway_url` | `oficina-infra-k8s` | Aplicação configura a URL pública, inclusive para links de aprovação |

Se a integração privada for escolhida, será necessário acrescentar ao contrato os identificadores do listener e do VPC Link. O hostname sozinho não basta. O responsável pelo controlador/recurso que cria o balanceador deverá publicar o identificador correspondente, sem outro Terraform assumir a gestão do mesmo recurso.

Os parâmetros por ambiente não obrigam a duplicar todos os recursos físicos. Se hml e prd compartilharem cluster ou instância RDS, os parâmetros correspondentes poderão apontar para esses recursos compartilhados. Namespaces, schemas e isolamento serão definidos no T04. **Os segredos JWT serão distintos entre os ambientes**, mesmo que o cluster seja compartilhado.

### Diagrama de publicação e descoberta

```mermaid
flowchart TB
    K["oficina-infra-k8s<br/>cluster, ECR, Gateway e segredo JWT"] -->|"publica referências"| S["SSM Parameter Store<br/>contrato por ambiente"]
    D["oficina-infra-db<br/>RDS e credenciais de banco"] -->|"publica referências"| S
    L["oficina-auth-lambda<br/>autenticação e authorizer"] -->|"publica ARNs das funções"| S
    A["Deploy de oficina-app<br/>Service e balanceador"] -->|"publica destino da aplicação"| S
    S -->|"configurações e ARNs"| C["Pipelines consumidores<br/>aplicação, Lambdas e Gateway"]
    K -->|"cria segredo JWT"| M["Secrets Manager<br/>valores secretos por ambiente"]
    D -->|"cria credenciais do banco"| M
    M -.->|"leitura autorizada<br/>mecanismo a validar"| R["Configuração dos componentes<br/>API, autenticação e authorizer"]
    C -->|"configura e publica"| R
```

As setas representam configuração e deploy, não o caminho de uma requisição de negócio. Cada componente recebe apenas os valores necessários. O Gateway utiliza as referências das funções, mas não precisa receber o segredo JWT: a validação é responsabilidade do authorizer.

### Exemplo: configurar a aplicação para acessar o banco

```mermaid
sequenceDiagram
    participant D as Pipeline infra-db
    participant DB as RDS
    participant M as Secrets Manager
    participant S as SSM Parameter Store
    participant P as Deploy da aplicação
    participant A as Aplicação no EKS

    D->>DB: Provisionar banco
    DB-->>D: Endpoint do banco
    D->>M: Criar ou atualizar credenciais gerenciadas
    M-->>D: ARN do segredo
    D->>S: Publicar db_endpoint e db_secret_arn do ambiente
    P->>S: Consultar referências do ambiente
    S-->>P: Endpoint e ARN
    P->>M: Solicitar credenciais com autorização
    M-->>P: Valores secretos
    P->>A: Configurar acesso ao banco pelo mecanismo de deploy
    A->>DB: Conectar usando a configuração recebida
```

O desenho segue a ideia do deploy atual, que obtém segredos e configura o Kubernetes. O empacotamento exato desses valores e suas permissões serão definidos na implementação. A criação de usuários de banco e schemas é uma etapa própria: provisionar a instância RDS não substitui as migrations/Jobs previstos em T04/T16/T17.

A aplicação não precisa consultar o SSM a cada abertura de OS. Recebe a configuração e usa a conexão com o banco durante as operações. Para as Lambdas, ainda será decidido se os segredos serão obtidos na inicialização ou disponibilizados pelo deploy, considerando permissões, conectividade e atualização dos valores.

### Segredo JWT: um responsável e três consumidores

`oficina-infra-k8s` será o único responsável por criar e gerenciar o segredo JWT de cada ambiente. A aplicação e as Lambdas não gerarão cópias independentes do segredo, pois isso faria um componente rejeitar os tokens emitidos por outro.

```mermaid
flowchart TB
    K["oficina-infra-k8s<br/>único responsável pelo segredo JWT"] --> H["Secrets Manager<br/>JWT de homologação"]
    K --> P["Secrets Manager<br/>JWT de produção"]
    H --> HA["API hml<br/>emite token de funcionário e valida tokens"]
    H --> HL["Lambda de autenticação hml<br/>emite token de cliente"]
    H --> HZ["Authorizer hml<br/>valida ambos os tipos de token"]
    P --> PA["API prd"]
    P --> PL["Lambda de autenticação prd"]
    P --> PZ["Authorizer prd"]
```

As setas indicam consumidores lógicos, sem fixar a forma de leitura do segredo. Dentro de um ambiente, os três consumidores usam o mesmo valor. Entre hml e prd, os valores diferem, de modo que um token assinado com o segredo de hml não seja aceito em prd.

Um deploy comum deve reutilizar o segredo existente. Rotação será uma operação coordenada: alterar o valor sem atualizar os consumidores gera falhas de autenticação, e retirar a chave anterior pode invalidar tokens ainda não expirados. A estratégia de atualização dos consumidores, cache e transição dos tokens será detalhada no T10 e na RFC de autenticação.

### Credenciais de banco e demais segredos

| Segredo | Responsável alinhado ou pendente | Consumidores previstos |
| --- | --- | --- |
| JWT por ambiente | **Alinhado:** `oficina-infra-k8s` | API, Lambda de autenticação e authorizer |
| Credenciais de banco | **Alinhado:** `oficina-infra-db` | Aplicação e Lambda de autenticação, conforme usuários e permissões a definir |
| Segredo dos links de aprovação | **Pendente:** T10 | Aplicação que gera e valida os links |
| Senha SMTP | **Pendente:** T10/T24 | Aplicação ou futura função de notificação, conforme decisão do grupo |
| Credenciais da ferramenta de observabilidade | **Pendente:** T08/T10/T11 | Agentes, coletores e componentes definidos na solução |

O authorizer não precisa de credenciais de banco, pois não consulta o RDS. A referência inicial `db_secret_arn` não determina que API e Lambda usarão o mesmo usuário: T16 deve definir se haverá credenciais próprias de leitura para a Lambda e, nesse caso, acrescentar sua referência ao contrato.

### Ordem de configuração e dependências

O SSM permite descobrir informações, mas não executa os pipelines consumidores automaticamente. Publicar um novo valor não atualiza por si só uma integração do Gateway nem reinicia uma aplicação.

Uma sequência conceitual para a primeira subida é:

1. Provisionar a plataforma base e o segredo JWT, publicando referências de cluster e ECR.
2. Provisionar o banco e suas credenciais, publicando endpoint e referências de acesso.
3. Criar a API e os stages do Gateway para estabelecer sua URL, sem depender ainda de todos os destinos finais.
4. Configurar os schemas e migrations necessários e publicar a aplicação e as funções com as referências disponíveis. O login só será validado após o schema e os cadastros necessários existirem.
5. Publicar os identificadores das funções e o destino da aplicação no SSM.
6. Aplicar as integrações finais do Gateway e testar os fluxos completos.

Essa é uma proposta de ordenação para discussão com T41. A infraestrutura base do Gateway pode existir antes dos destinos, mas o Terraform precisa suportar explicitamente esse provisionamento em etapas. Assim evitamos exigir o balanceador da aplicação para criar o Gateway enquanto o deploy da aplicação exige uma URL de Gateway que ainda não existe.

Atualizações posteriores devem definir quem dispara a reconfiguração dos consumidores. Exemplos: a recriação do balanceador exige atualizar sua integração no Gateway, enquanto uma rotação do JWT exige atualizar os três consumidores. O mecanismo entre pipelines e o tratamento de falhas ficarão em T14/T23/T29/T41.

### O que permanece para validação posterior

- Permissões dos pipelines e dos componentes para publicar parâmetros e ler somente os segredos necessários.
- Forma de disponibilizar segredos às Lambdas e à aplicação, incluindo renovação e cache.
- Conectividade da Lambda em VPC com Secrets Manager e demais serviços.
- Nomes finais dos parâmetros, estrutura dos segredos e separação de credenciais por consumidor e ambiente.
- Disparo dos pipelines dependentes e provisionamento inicial em etapas.

Conforme alinhado na discussão, essas verificações no Learner Lab ficam para depois. Este documento registra a arquitetura proposta e não afirma que o ambiente já suporta todos os mecanismos.

## 6. Decisões ainda pendentes

| Tema | Onde será aprofundado |
| --- | --- |
| Aprovação pelo grupo da proposta CPF e senha ou escolha de somente CPF | T09, T19 e C01 |
| Detalhes do contrato JWT, cache, refresh/logout, mapa de rotas e códigos de erro; divisão de validação já aprovada nesta discussão | C01, T19, T20, T21 e T26 |
| Integração Gateway → aplicação: proxy HTTP público ou VPC Link com NLB | Spike T07, T09 e T14 |
| Acesso da Lambda em VPC a segredos e exportação de telemetria | T07 e T10 |
| Contrato final de parâmetros, distribuição e rotação de segredos e responsáveis pelos demais segredos; responsabilidade pelo JWT e pelas credenciais do banco já alinhada | C01 e T10 |
| Provisionamento em etapas e atualização dos consumidores após mudanças nos parâmetros | T14, T23, T29 e T41 |
| Backend de observabilidade e localização do coletor/agente | Spike T08 e T09 |
| Separação de homologação e produção e fluxo de deploy | T04 |
| Notificações na aplicação ou em função serverless | T24 |

## 7. Próximos passos da discussão

1. Revisar os diagramas deste rascunho e suas fronteiras de responsabilidade.
2. Alinhar com C01 o contrato JWT e o mapa completo de rotas públicas e protegidas.
3. Incorporar os resultados dos spikes de infraestrutura e observabilidade sem antecipar suas conclusões.
4. Apresentar o rascunho no kickoff e registrar o retorno do grupo.
5. Submeter o PR e usar o documento como insumo de T09/M1; consolidar a versão final no T35.

## Referências

- [Enunciado da Fase 3](../challenge/Fase%203%20-%20Tech%20Challenge.pdf)
- [Arquitetura atual](../ARQUITETURA.md)
- [Modelo de domínio](../DOMAIN_MODEL.md)
- [Modelo do banco de dados](../database/DATABASE.md)
- [Decisões arquiteturais existentes](../adr/)

## Registro da discussão

- **30/11/2026:** alinhada a manutenção das permissões atuais: funcionário abre OS; cliente consulta suas OS e decide sobre o orçamento.
- **30/11/2026:** adotada CPF e senha como proposta para continuar o desenho. Registrada a alternativa de somente CPF para avaliação pelo grupo.
- **30/11/2026:** aprovada nesta discussão a divisão entre Lambda de autenticação do cliente, login de funcionários na aplicação, authorizer no Gateway e validação/autorização preservadas na aplicação.
- **30/11/2026:** documentados os diagramas de componentes, login do cliente, login do funcionário, chamada protegida do cliente e abertura de OS pelo funcionário. Aprovação coletiva, kickoff e PR permanecem pendentes.
- **30/11/2026:** incluídos os desenhos de proxy público e VPC Link com balanceador interno para discussão com o grupo. A escolha depende do T07 e permanece aberta.
- **30/11/2026:** alinhada a divisão SSM para configurações/referências e Secrets Manager para valores secretos. A plataforma (`oficina-infra-k8s`) gerencia o JWT compartilhado por ambiente e `oficina-infra-db` gerencia as credenciais de banco. Documentados produtores, consumidores e fluxos de configuração. A validação no Learner Lab foi adiada para uma etapa posterior.
