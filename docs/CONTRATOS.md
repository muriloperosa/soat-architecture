# Contratos entre frentes (Fase 3)

Referência única do que um repositório pode esperar do outro. Se o código e este documento divergirem, um dos dois está errado: corrija por PR.

**Status:** proposta, aguardando as [aprovações](#aprovações). Itens marcados com ⏳ dependem de decisão do grupo ou de spike e estão reunidos em [Pendências](#pendências); até lá, vale o que está escrito aqui.

**Como mudar:** só por PR, aprovado por um representante de cada frente afetada.

| Frente | Repositório | Publica |
| --- | --- | --- |
| 1 · Plataforma | `oficina-infra-k8s`, `oficina-infra-db` | Cluster, ECR, Gateway, RDS, segredos |
| 2 · Autenticação | `oficina-auth-lambda` | Lambda de autenticação e authorizer |
| 3 · Aplicação e CI/CD | `oficina-app` | API `/v1`, migrations, eventos de OS |
| 4 · Observabilidade, docs e entrega | todos | Padrões de telemetria |

## 1. Ambientes

`{env}` é sempre `hml` ou `prd`, em minúsculas.

| Item | Homologação | Produção |
| --- | --- | --- |
| `{env}` | `hml` | `prd` |
| Branch → tag | `develop` → `X.Y.Z-rc.N` | `main` → `X.Y.Z` |
| GitHub Environment | `homologacao` | `producao` |
| Namespace | `oficina-hml` | `oficina-prd` |
| Schema MySQL (`DB_NAME`) | `oficina_hml` | `oficina_prd` |
| Stage do Gateway | `hml` | `prd` |
| Segredos | `oficina/hml/*` | `oficina/prd/*` |

Cluster, ECR e instância RDS são compartilhados e aplicados só pela `main`; mesmo assim, os parâmetros SSM existem nos dois ambientes, com o mesmo valor. Região: `us-east-1`. Os schemas são criados pelo Job de migration da app, não pelo Terraform.

## 2. JWT (access token)

| Item | Valor |
| --- | --- |
| Algoritmo | `HS256`. Qualquer outro `alg` é recusado |
| Chave | Valor de `JWT_SECRET` do segredo `oficina/{env}/jwt`, usado como bytes UTF-8, sem decodificar |
| TTL | 60 minutos (`JWT_ACCESS_TOKEN_TTL_MINUTES=60`) |
| Emissores | App (funcionário) e Lambda de autenticação (cliente) |
| Validadores | Authorizer e app. Os dois validam sempre |

Todos os claims são obrigatórios:

| Claim | Tipo | Valor |
| --- | --- | --- |
| `sub` | string | `cliente:<id>` (`clientes.id`) ou `funcionario:<id>` (`usuarios.id`) |
| `tipo` | string | `cliente` ou `interno`, em minúsculas |
| `papel` | string | `CLIENTE`, `MECANICO`, `ATENDENTE` ou `ADMINISTRADOR` |
| `jti` | string | 32 bytes aleatórios em base64url sem padding (43 caracteres, limite da coluna `access_token_jti`) |
| `iat`, `exp` | número | Segundos Unix, UTC |

```json
{"sub":"cliente:42","tipo":"cliente","papel":"CLIENTE","jti":"<43 caracteres>","iat":1796040000,"exp":1796043600}
```

O prefixo de `sub` precisa combinar com `tipo`; se não combinar, o token é recusado.

**Ordem de implantação do novo `sub`:** hoje a app emite e aceita só o ID numérico (`"42"`) e responde `401` para `cliente:42`.

1. A app passa a aceitar os dois formatos (T26).
2. Só então a Lambda (T19) e a app passam a emitir o formato novo.
3. O formato numérico deixa de ser aceito 60 minutos depois (um TTL).

**Quem verifica o quê:** o authorizer verifica assinatura, `alg`, `exp` e claims, sem acessar o banco. A app repete essa validação e verifica também revogação por `jti`, usuário ativo, papel e dono da OS. O authorizer roda sem cache (TTL 0).

### Refresh token

| Item | Valor |
| --- | --- |
| Formato | 32 bytes aleatórios em base64url sem padding; opaco, não é JWT |
| TTL | 168 horas (`JWT_REFRESH_TOKEN_TTL_HOURS=168`) |
| Armazenamento | Tabela `refresh_tokens`, com `token_hash` = SHA-256 em hexadecimal. O token bruto nunca é gravado nem logado |
| Dono | `usuario_id` + `tipo`. O ID sozinho é ambíguo entre `clientes` e `usuarios` |
| Par | `access_token_jti` = `jti` do access token emitido junto; revogar o refresh revoga os dois |

A renovação revoga o token antigo e grava o novo na mesma transação. Em duas renovações simultâneas do mesmo token, uma vence e a outra recebe `401`. Usuário inativo não renova. Cada endpoint só aceita refresh tokens do seu `tipo`. O schema da tabela pertence a `oficina-app`; mudança nela exige aprovação da Frente 2.

## 3. Autenticação do cliente (Lambda)

| Operação | Rota | Corpo | Sucesso |
| --- | --- | --- | --- |
| Login | `POST /auth/cpf` | `{"cpf":"...","senha":"..."}` ⏳ | `200` com o par de tokens |
| Renovação ⏳ | `POST /auth/refresh` | `{"refresh_token":"..."}` | `200` com novo par |
| Logout ⏳ | `POST /auth/logout` | `{"refresh_token":"..."}` | `204`, inclusive para token desconhecido ou já revogado |

As três rotas usam a mesma função (`auth_cpf_arn`). A resposta tem o mesmo formato do login de funcionário:

```json
{"access_token":"<jwt>","refresh_token":"<opaco>","access_token_expires_in":3600,"refresh_token_expires_in":604800}
```

`requer_alterar_senha: true` é acrescentado no login quando a coluna de mesmo nome em `clientes` for verdadeira.

| Situação | Status | `type` |
| --- | --- | --- |
| Corpo inválido, CPF com dígito errado ou CNPJ | `400` | `validation` |
| CPF não cadastrado ou senha errada (mesma mensagem) | `401` | `unauthorized` |
| Credenciais corretas, cliente inativo | `403` | `forbidden` |
| Refresh inválido, expirado, revogado ou de cliente inativo | `401` | `unauthorized` |
| Banco indisponível | `503` | `unavailable` |

O CPF é aceito com ou sem máscara e consultado só com dígitos em `clientes.documento`, com `tipo = 'PF'`. A senha é conferida com bcrypt em `clientes.senha_hash`.

## 4. Rotas do Gateway

O Gateway entrega à app o caminho `/v1/...` **sem o prefixo do stage** e preserva o header `Authorization`.

### Públicas (sem authorizer)

| Rota | Destino |
| --- | --- |
| `POST /auth/cpf`, `POST /auth/refresh`, `POST /auth/logout` | Lambda de autenticação |
| `GET /v1/health`, `GET /v1/health/live`, `GET /v1/health/ready` | App |
| `GET /swagger/{proxy+}` | App |
| `POST /v1/auth/login`, `POST /v1/auth/refresh`, `POST /v1/auth/logout` | App (funcionário) |
| `POST /v1/auth/cliente/login`, `/refresh` e `/logout` ⏳ | App (cliente, por e-mail e senha) |
| `GET /v1/orcamentos/aprovacao`, `POST /v1/orcamentos/aprovacao/decisao` | App (link do e-mail, com token próprio) |

O link de aprovação leva o token na query string. **Os access logs do Gateway não podem registrar a query string.**

### Protegidas (com authorizer)

`ANY /v1/{proxy+}`: tudo em `/v1` que não está na tabela acima. Rota nova nasce protegida; torná-la pública exige mudar este documento. O authorizer só decide se o token é válido; a permissão abaixo é aplicada pela app.

| Rotas em `/v1` | Quem acessa |
| --- | --- |
| `GET /ordens-servico`, `/ordens-servico/{id}`, `/ordens-servico/numero/{numero}` | Interno; cliente vê só as próprias |
| `POST /ordens-servico`, `PATCH /ordens-servico/{id}/entregar` | Interno |
| `PATCH /ordens-servico/{id}/iniciar-diagnostico`, `/iniciar-execucao`, `/finalizar`; `PUT /ordens-servico/{id}/diagnostico` | Mecânico, administrador |
| `POST /ordens-servico/{id}/orcamento`, `.../itens-*`, `PATCH .../enviar-aprovacao` | Mecânico, administrador |
| `PATCH /ordens-servico/{id}/orcamento/aprovar` e `/rejeitar` | Cliente dono da OS |
| `PUT /clientes/me/senha` | Cliente |
| `/clientes` (demais), `/servicos` | Interno |
| `GET /pecas`, `GET /veiculos` | Interno |
| `/pecas` e `/veiculos` (escrita), `/usuarios` (gestão), `/relatorios` | Administrador |
| `GET /usuarios/me`, `PUT /usuarios/me/senha` | Interno |

### Erros

App e Lambda de autenticação respondem no mesmo formato. `details` é opcional.

```json
{"type":"validation","message":"CPF inválido.","details":[]}
```

| Status | `type` | | Status | `type` |
| --- | --- | --- | --- | --- |
| `400` | `validation` | | `409` | `conflict` |
| `401` | `unauthorized` | | `500` | `internal` |
| `403` | `forbidden` | | `503` | `unavailable` |
| `404` | `not_found` | | | |

Erros gerados pelo próprio Gateway têm outro corpo (`{"message":"..."}`), sem `type`. Em rota protegida:

| Requisição | Pelo Gateway | Direto na app |
| --- | --- | --- |
| Sem `Authorization` | `401` | `401` |
| Token inválido ou expirado | `403` | `401` |
| Token revogado ou usuário inativo | `401` (da app) | `401` |
| Token válido sem permissão | `403` (da app) | `403` |

Para decidir se deve renovar a sessão, o consumidor trata como token inválido tanto o `401` quanto o `403` sem `type`.

## 5. SSM Parameter Store

Prefixo `/oficina/{env}/`, tipo `String`. Só referências, nunca valores secretos. Quem publica é o único que altera.

| Parâmetro | Publicado por | Usado por | Conteúdo |
| --- | --- | --- | --- |
| `cluster_name` | infra-k8s | app | Nome do cluster EKS |
| `ecr_url` | infra-k8s | app | URL do repositório, sem tag |
| `sg_eks_nodes` | infra-k8s | infra-db | ID do security group dos nós |
| `jwt_secret_arn` | infra-k8s | app, auth-lambda | ARN de `oficina/{env}/jwt` |
| `gateway_url` | infra-k8s | app | URL `https://` com o stage e sem barra final; vira `PUBLIC_BASE_URL` |
| `db_endpoint` | infra-db | app, auth-lambda | Hostname do RDS, sem porta (3306) |
| `db_secret_arn` | infra-db | app, auth-lambda | ARN de `oficina/{env}/db` |
| `sg_lambda_db` | infra-db | auth-lambda | ID do security group da Lambda com acesso ao RDS |
| `auth_cpf_arn` | auth-lambda | infra-k8s | ARN da Lambda de autenticação |
| `authorizer_arn` | auth-lambda | infra-k8s | ARN do authorizer |
| `app_lb_hostname` | app (CD) | infra-k8s | Hostname do load balancer, sem esquema ⏳ |

`sg_eks_nodes` e `jwt_secret_arn` não estavam na lista do cartão; T16 e T10 dependem deles. Publicar um valor não atualiza quem o consome: é preciso rodar de novo o pipeline do consumidor.

### Segredos (Secrets Manager)

| Segredo | Criado por | Lido por | Chaves do JSON |
| --- | --- | --- | --- |
| `oficina/{env}/jwt` | infra-k8s | app, Lambda de autenticação, authorizer | `JWT_SECRET` |
| `oficina/{env}/db` | infra-db | app, Lambda de autenticação ⏳ | `DB_USER`, `DB_PASSWORD` |

Os valores são diferentes entre `hml` e `prd`. `DB_PASSWORD` usa só letras e números, porque entra na URL do Job de migration. Os demais segredos (links de aprovação, SMTP, observabilidade) são definidos no T10.

## 6. Correlação de requisições

1. O Gateway define `X-Request-ID` com `$context.requestId` usando `overwrite:header.X-Request-ID`, descartando o valor enviado pelo chamador.
2. As Lambdas leem o mesmo ID em `event.requestContext.requestId`.
3. A app reaproveita o header; se não vier (acesso direto), gera um UUID.
4. App e Lambda de autenticação devolvem `X-Request-ID` na resposta e gravam o valor em todo log como `request_id`.

## 7. Logs e telemetria ⏳

Base proposta no T08, a confirmar com o resultado do spike. Uma linha JSON por registro:

| Campo | Quando | Exemplo |
| --- | --- | --- |
| `timestamp` | sempre | `2026-12-15T21:30:00.123Z` (RFC 3339, UTC) |
| `level` | sempre | `debug`, `info`, `warn`, `error` |
| `msg` | sempre | `ordem de serviço criada` |
| `service` | sempre | `oficina-api`, `oficina-auth-cpf`, `oficina-authorizer` |
| `env` | sempre | `hml`, `prd` |
| `request_id` | dentro de uma requisição | ID da seção 6 |
| `trace_id`, `span_id` | com trace ativo | Formato W3C |
| `os_id`, `status` | logs de OS | `42`, `EM_EXECUCAO` |

No OpenTelemetry, `service.name` = `service` e `deployment.environment` = `env`; o trace é propagado por `traceparent`.

**Nunca registrar:** senha, access ou refresh token, header `Authorization`, token do link de aprovação, CPF, e-mail ou corpo de e-mail.

## 8. Eventos de OS

São eventos de **telemetria**, para dashboards (T33) e alertas (T34), não um barramento de negócio. A app emite cada evento uma vez, **depois do commit**. Falha ao emitir não afeta a operação.

Campos comuns: `evento`, `timestamp`, `service`, `env`, `request_id` e `trace_id`, como na seção 7.

| Evento | Quando | Campos próprios |
| --- | --- | --- |
| `OsCriada` | OS aberta | `os_id`, `os_numero`, `status` (sempre `RECEBIDA`), `cliente_id`, `veiculo_id` |
| `OsStatusAlterado` | Qualquer transição depois da abertura | `os_id`, `os_numero`, `status_anterior`, `status`, `duracao_status_anterior_s` |
| `OsFalha` | Erro técnico ao processar uma OS | `operacao`, `erro_tipo`, `erro_mensagem`; `os_id`, `status` e `integracao` quando existirem |

- IDs e durações são números; os demais campos são strings.
- `status`: `RECEBIDA`, `EM_DIAGNOSTICO`, `AGUARDANDO_APROVACAO`, `APROVADA`, `REJEITADA`, `EM_EXECUCAO`, `FINALIZADA`, `ENTREGUE`.
- `duracao_status_anterior_s`: segundos desde a entrada no status anterior, calculados por `historicos_status`. Uma OS pode voltar a `AGUARDANDO_APROVACAO`; cada passagem conta separadamente.
- `operacao`: `abrir`, `iniciar_diagnostico`, `informar_diagnostico`, `gerar_orcamento`, `editar_orcamento`, `enviar_aprovacao`, `aprovar`, `rejeitar`, `iniciar_execucao`, `finalizar`, `entregar`, `notificar_cliente`.
- `erro_tipo`: `internal` ou `unavailable`. Recusa de regra de negócio (`400`, `401`, `403`, `404`, `409`) **não** gera `OsFalha`, para não disparar alerta falso.
- `integracao`: `mysql` ou `email`. Falha no envio de e-mail gera `OsFalha` com `operacao=notificar_cliente`, mesmo que a OS tenha sido salva.
- `erro_mensagem`: sem dados pessoais.

```json
{"evento":"OsStatusAlterado","timestamp":"2026-12-15T21:30:00Z","service":"oficina-api","env":"hml","request_id":"abc123","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","os_id":42,"os_numero":"<numero>","status_anterior":"EM_DIAGNOSTICO","status":"AGUARDANDO_APROVACAO","duracao_status_anterior_s":5400}
```

## O que muda em relação ao código atual

| Hoje | Contrato | Cartão |
| --- | --- | --- |
| `sub` numérico; outro formato recebe `401` | Aceitar os dois formatos, depois só o novo | T26 |
| `tipo` diferente de `cliente` é tratado como interno na consulta de usuário ativo | Recusar `tipo` desconhecido ou que não combine com `sub` | T26 |
| A validação aceita qualquer HMAC e token sem `exp` | Só `HS256`, `exp` obrigatório | T26 |
| Renovação sem transação e sem checar usuário ativo; as rotas de cliente e de funcionário aceitam os dois tipos | Regras da seção 2 | T26 |
| O CD recusa `PUBLIC_BASE_URL` com caminho | Aceitar o stage (`https://.../hml`) | T29 |
| O Swagger usa `basePath` `/`, então "Try it out" ignora o stage | Considerar o stage | T39 |
| `DB_NAME=mecanica`, namespace `oficina`, segredo único `oficina/api` | Nomes das seções 1 e 5 | T16, T25, T29 |
| Logs em texto, sem ID de requisição; `EMAIL_PROVIDER=log` grava destinatário e corpo | Seções 6 e 7 | T27 |

## Pendências

| Tema | O que vale até decidir | Decide em |
| --- | --- | --- |
| Login só com CPF ou com CPF e senha | CPF e senha (C02). Só com CPF, `senha` sai do corpo e quem souber um CPF ativo obtém um token | T09 |
| Refresh e logout de cliente na Lambda | Existem (C02). O T19 previa não ter refresh, salvo decisão documentada | T09 |
| Login antigo do cliente (`/v1/auth/cliente/*`) | Continua ativo. É o único acesso de cliente PJ, já que `/auth/cpf` recusa CNPJ | T09, T26 |
| Cache do authorizer | Desligado (C02). O T21 pede cache curto | T09, T21 |
| Proxy público ou VPC Link | Proxy, com `app_lb_hostname`. Com VPC Link, entra um parâmetro com o ARN do listener | T07, T14 |
| Usuário de banco da Lambda | O mesmo da app. Se for próprio, entra um segredo novo | T10, T16 |
| Como a Lambda em VPC lê segredos | Pelo ARN do SSM; o mecanismo sai do spike | T07, T10 |
| Padrões de observabilidade | Seção 7 | T08 |

## Aprovações

Um representante por frente, registrado por aprovação no PR.

- [ ] Frente 1 · Plataforma
- [ ] Frente 2 · Autenticação
- [ ] Frente 3 · Aplicação e CI/CD
- [ ] Frente 4 · Observabilidade, docs e entrega
