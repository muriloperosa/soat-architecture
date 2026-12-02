# C02 — Arquitetura alvo da Fase 3

**Rascunho para discussão no kickoff.** Este resumo atende ao C02: visão dos componentes e duas sequências. A versão final dos diagramas será consolidada no T35. Decisões e explicações completas estão em [DECISOES-E-DETALHES.md](DECISOES-E-DETALHES.md).

## Componentes

```mermaid
flowchart LR
    C["Cliente"] --> G["API Gateway"]
    F["Funcionário"] --> G
    G -->|"POST /auth/cpf"| L["Lambda de autenticação<br/>CPF e senha - proposta"]
    G -->|"rotas protegidas"| Z["Lambda authorizer<br/>cache desativado"]
    G -->|"login interno e APIs"| LB["Integração Gateway → app<br/>proxy público ou VPC Link - decidir"]
    subgraph VPC["AWS / VPC"]
        L --> DB[("RDS MySQL")]
        subgraph EKS["EKS"]
            A["Aplicação Go<br/>valida JWT e aplica permissões"]
        end
        LB --> A
        A --> DB
    end
    I["Secrets Manager<br/>JWT e credenciais"] -. "segredos" .-> L
    I -. "segredos" .-> Z
    I -. "segredos" .-> A
    S["SSM Parameter Store<br/>referências de recursos"] -. "configuração" .-> G
    S -. "configuração" .-> L
    S -. "configuração" .-> A
    O["Observabilidade<br/>ferramenta a escolher"] -. "logs, métricas e traces" .-> G
    O -. "logs, métricas e traces" .-> L
    O -. "logs, métricas e traces" .-> A
```

SSM publica referências; Secrets Manager guarda valores secretos. O authorizer verifica cada chamada protegida; a aplicação também valida o token e aplica as regras de negócio. A conexão do Gateway com a aplicação e a ferramenta de observabilidade continuam em discussão. Acesso do Lambda ao banco/segredos depende de validação posterior no Learner Lab.

## Sequência de autenticação do cliente

```mermaid
sequenceDiagram
    actor C as Cliente
    participant G as API Gateway
    participant L as Lambda de autenticação
    participant DB as RDS MySQL

    C->>G: POST /auth/cpf (CPF e senha - proposta)
    G->>L: Encaminhar login
    L->>L: Validar CPF
    L->>DB: Consultar cadastro, status e hash da senha
    DB-->>L: Dados do cliente
    L->>L: Verificar cliente ativo e senha
    L->>DB: Persistir hash do refresh token
    L-->>G: Access JWT + refresh token
    G-->>C: Par de tokens
```

CPF + senha é a proposta em análise pelo grupo; o T19 original considera autenticação somente por CPF. O token segue os claims atuais: `sub=cliente:<id>`, `tipo=cliente`, `papel=CLIENTE`, além de `jti`, `iat` e `exp`. A tabela `refresh_tokens` existente será compartilhada; a rotação da Lambda deverá ser atômica.

## Sequência de abertura de OS

```mermaid
sequenceDiagram
    actor F as Funcionário autenticado
    participant G as API Gateway
    participant Z as Lambda authorizer
    participant A as Aplicação Go no EKS
    participant DB as RDS MySQL

    F->>G: POST /v1/ordens-servico + Bearer JWT
    G->>Z: Validar token (cache TTL=0)
    Z-->>G: Permitir ou negar
    G->>A: Encaminhar chamada autorizada
    A->>A: Validar JWT, usuário ativo e papel
    A->>DB: Consultar cliente e veículo
    DB-->>A: Cadastros válidos
    A->>DB: Persistir OS e histórico inicial
    DB-->>A: Confirmação
    A-->>G: 201 Created
    G-->>F: OS criada
```

Funcionários abrem OS. Clientes consultam apenas suas próprias OS e aprovam ou recusam o orçamento. O Gateway valida o token antes de encaminhar; a aplicação mantém a autorização de negócio.

## Alinhamentos e pontos para o grupo

- Alinhado nesta discussão: `sub` composto (`cliente:<id>` / `funcionario:<id>`), `tipo` (`cliente` / `interno`) e `papel` conforme os valores atuais.
- Proposta em análise: autenticação do cliente com CPF e senha, mantendo refresh e logout.
- Decidido para a configuração inicial: cache do authorizer desativado (TTL zero).
- A decidir: proxy público ou VPC Link; ferramenta de observabilidade; notificações serverless.
- Validação das limitações do Learner Lab será feita depois.

**Artefato de apoio:** [decisões, contratos propostos e detalhes dos fluxos](DECISOES-E-DETALHES.md).
