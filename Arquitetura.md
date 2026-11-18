# Arquitetura

A Matriz utiliza um **monólito modular**: uma aplicação implantável, organizada por responsabilidades de negócio, com persistência relacional e transações locais. Os módulos não têm deploy independente.

## Visão geral

```mermaid
flowchart TD
    Browser["React / TypeScript"] --> Client["api.ts: HTTP /api e CSRF"]
    Client --> Security["Spring Security: sessão e conta ativa"]
    Security --> Controllers["Controllers HTTP"]
    Controllers --> Identity["identity"]
    Controllers --> Projects["projects"]
    Controllers --> Tasks["tasks: tarefas, relações, anexos e atividade"]
    Tasks -->|"acesso e progresso"| Projects
    Identity --> JDBC["JDBC / transações"]
    Projects --> JDBC
    Tasks --> JDBC
    JDBC --> DB[("PostgreSQL 17")]
    Flyway["Flyway V1–V4"] --> DB
```

O diagrama representa componentes lógicos do mesmo processo, não microserviços. As fronteiras são de código e disciplina, não isolamento de processos.

## Stack e responsabilidades

| Área | Tecnologia e responsabilidade |
|---|---|
| Interface | React 19.2, TypeScript e Vite; navegação hash, formulários e apresentação |
| Backend | Java 21 e Spring Boot 4.0.9 |
| Identidade | Spring Security; contas locais, scrypt, sessão, CSRF, registo académico, perfil e logout |
| Persistência | PostgreSQL 17, JDBC parametrizado e Flyway |
| Entrega | Dockerfile multi-stage, estáticos React no JAR e Docker Compose |

O código está organizado em `frontend` e `backend`. Os pacotes principais do backend são `identity`, `projects`, `tasks` e `common`.

`tasks` reúne serviços de CRUD/atribuições/comentários, relações, anexos e atividade. `projects` controla projetos, participação, gestão e progresso derivado. `common` concentra DTOs, validação, paginação e erros.

No frontend, `api.ts` centraliza sessão, CSRF e erros. O detalhe de tarefa é partilhado entre painel e página; componentes próprios tratam Markdown, templates, relações, anexos e atividade.

## Identidade e autorização

O login usa email e palavra-passe de uma conta local ativa, hash scrypt e sessão no servidor. A sessão usa cookie HttpOnly/SameSite Strict, Secure configurável para HTTPS e timeout inativo de 30 minutos. O login renova o identificador da sessão; logout invalida-a.

O **registo público exclusivamente académico** cria conta ativa sem envio ou confirmação de email. `POST /api/auth/register` exige CSRF e recebe `displayName`, `email` e `password`; responde 201 apenas com a mensagem “Conta criada. Inicie sessão.”. Não autentica, não devolve perfil e não cria participações. A confirmação da palavra-passe pertence apenas à UI.

Registo e login têm throttles independentes em memória por instância. O registo conta 5 pedidos por endereço remoto observado em 15 minutos após CSRF válido; excesso devolve 429/Retry-After. Não confia em headers forwarded fornecidos pelo cliente nem garante o IP real atrás de proxy.

O email é normalizado e validado por helpers partilhados entre os fluxos de cada camada. Duplicado no registo devolve 409 explícito, divulgação aceite pelo autor para a demonstração. Não existe recuperação de palavra-passe.

Cada operação protegida verifica acesso no servidor. Recurso alheio e inexistente recebem 404 indistinguível; gestão sem permissão recebe 403. A interface não é um mecanismo de autorização e não armazena credenciais em localStorage.

## Dados e migrations

| Tabela | Responsabilidade |
|---|---|
| `app_user` | Conta, email, nome, hash e estado ativo |
| `project` | Projeto, proprietário e versão |
| `participation` | Participação no projeto |
| `task` | Tarefa, chave MAT, estado, prioridade, tipo, peso, motivo e versão |
| `task_assignment` | Vários responsáveis por tarefa |
| `task_comment` | Comentário, autor e data |
| `task_link` | Relações RELATED/BLOCKS/DUPLICATES |
| `task_attachment` | Metadados e bytes dos anexos em BYTEA |
| `task_activity` | Eventos e valores tipados em JSONB |

Flyway aplica V1–V4. V2 conserva uma etapa histórica de OIDC; V3 suporta o login local atual e é suficiente para o registo. V4 acrescenta as extensões de tarefas, preserva UUIDs/datas/versões e não inventa histórico anterior.

A chave `MAT-n` é global e sequencial, com lacunas permitidas; não substitui o UUID. O progresso é calculado a partir das tarefas, sem segunda fonte persistida nem ponderação por peso.

Chaves estrangeiras, restrições, validação e locks complementam-se. O [modelo de dados](https://github.com/Fibigor/matriz/blob/main/docs/database.md) contém o ER e as regras completas.

## Transações e concorrência

Escritas de tarefas, relações, anexos, comentários e histórico bloqueiam a linha do projeto e revalidam participação/conta ativa após espera. Dados e eventos são gravados na mesma transação.

`ProjectService.addMember` tem proteção localizada: autoriza/bloqueia o projeto, revalida o ator e protege a conta-alvo com `FOR SHARE`. Não extrapolar essa garantia para todos os métodos de projetos.

Edições de projeto/tarefa e alterações de atribuição exigem versão atual. Relações explícitas exigem as versões dos dois extremos. Conflitos devolvem 409, sem substituição silenciosa. O lock do projeto serializa verificações do grafo BLOCKS e contagem de anexos.

Comentários com ficheiros e lotes de anexos são atómicos. Comentários/anexos não incrementam a versão da tarefa. Eliminações removem dependentes numa transação.

Listagens e agregados usam um retrato consistente. Na interface, refetch externo não substitui a base de um rascunho sujo; erros preservam texto e escritas não são repetidas automaticamente.

## Entrega e observabilidade

Na entrega Docker, Spring Boot serve os estáticos React e a API na mesma origem. Vite separado com proxy é uma configuração de desenvolvimento.

Compose executa app e PostgreSQL, com publicações no host em loopback e volume persistente. O seed é opt-in e não reinicializa dados. Não editar migrations aplicadas nem presumir que recuar a imagem reverte o schema.

Observabilidade é **local e opt-in**, na mesma porta/processo: health/liveness/readiness mínimos e métricas permitidas com sessão. Liveness não testa a DB; readiness usa JDBC. O healthcheck do Compose base verifica `/`, não readiness; existe override próprio.

O suporte Render é para demonstração temporária, não produção. Pode reagir a checks através de `checksPass`; publicar código ou acionar fluxos remotos exige autorização específica.

## Decisões e limites

Os [ADRs](https://github.com/Fibigor/matriz/blob/main/docs/adr/README.md) documentam as decisões de stack, monólito, identidade local, persistência, demonstração Render e análise estática.

Capacidade BYTEA, crescimento do histórico, backups, retenção, escala e alvo p95 continuam a exigir decisões. Não há purga automática aprovada, certificação de segurança ou prontidão de produção.

Fontes: [arquitetura canónica](https://github.com/Fibigor/matriz/blob/main/docs/architecture.md), [OpenAPI](https://github.com/Fibigor/matriz/blob/main/openapi.yaml), [desenvolvimento](https://github.com/Fibigor/matriz/blob/main/docs/development.md) e [restrições](https://github.com/Fibigor/matriz/blob/main/docs/constraints.md). Resultados observados pertencem a [Qualidade e verificação](https://github.com/Fibigor/matriz/wiki/Qualidade-e-verifica%C3%A7%C3%A3o).