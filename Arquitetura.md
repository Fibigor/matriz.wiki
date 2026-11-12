<html>
<body>
<!--StartFragment-->
<div style="font-family: &#x22;Segoe UI&#x22;, -apple-system, BlinkMacSystemFont, &#x22;Noto Sans&#x22;, Helvetica, Arial, sans-serif; font-size: 16px; line-height: 1.5; color: #1f2328; word-wrap: break-word;"><p style="margin: 0 0 16px;">A Matriz utiliza um <strong style="font-weight: 600;">monólito modular</strong>: uma aplicação implantável, organizada por responsabilidades de negócio, com persistência relacional e transações locais.</p>
<p style="margin: 0 0 16px;">Esta escolha mantém a operação simples sem eliminar as fronteiras entre identidade, projetos e tarefas. Os módulos não têm deploy independente.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Visão geral</h2>
<p style="margin: 0 0 16px;">Diagram</p>
<p style="margin: 0 0 16px;">O diagrama representa componentes lógicos da mesma aplicação, não microserviços.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Stack e organização</h2>

Área | Tecnologia e responsabilidade
-- | --
Interface | React, TypeScript e Vite; navegação, formulários e apresentação dos dados
Backend | Java 21 e Spring Boot; API, validação e regras de negócio
Identidade | Spring Security; autenticação local, sessão, CSRF, perfil e logout
Persistência | PostgreSQL 17 e JDBC parametrizado
Evolução do esquema | Migrations Flyway
Entrega local | Dockerfile multi-stage e Docker Compose


<p style="margin: 0 0 16px;">Estes resultados pertencem à execução documentada. <strong style="font-weight: 600;">Não validam automaticamente alterações posteriores.</strong></p>
<p style="margin: 0 0 16px;">O relatório e o respetivo run estão em <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/quality-security-review.md" style="color: #0969da; text-decoration: underline;">Revisão de qualidade e segurança</a>. Os ensaios anteriores, incluindo a migração de autenticação e a revisão visual, estão em <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md" style="color: #0969da; text-decoration: underline;">Verificação</a>.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Integração contínua</h2>
<p style="margin: 0 0 16px;">O workflow do projeto é acionado em pushes, pull requests para <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">main</code> e manualmente.</p>
<p style="margin: 0 0 16px;">A evidência documentada cobre análise estática, testes backend, testes e build frontend e E2E contra a aplicação completa. A definição versionada do workflow deve ser consultada para conhecer os checks da versão em análise.</p>
<p style="margin: 0 0 16px;">O estado da pipeline deve ser associado ao commit e ao run correspondentes, não inferido de resultados locais.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Acessibilidade</h2>
<p style="margin: 0 0 16px;">A verificação inclui navegação por teclado, foco visível, rótulos, mensagens de erro, apresentação textual dos estados e navegação móvel.</p>
<p style="margin: 0 0 16px;">As auditorias axe-core cobrem critérios selecionados WCAG A/AA. Uma auditoria sem violações reportadas <strong style="font-weight: 600;">não equivale a conformidade integral ou certificação de acessibilidade</strong>.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Limitações</h2>
<p style="margin: 0 0 16px;">A revisão documentada não identificou vulnerabilidades confirmadas no âmbito analisado. Isso não prova ausência de vulnerabilidades.</p>
<p style="margin: 0 0 16px;">Não foi realizada certificação de segurança, avaliação integral de produção ou validação exaustiva de todas as combinações de concorrência e autorização.</p>
<p style="margin: 0 0 16px;">A análise sintática do YAML não substitui validação semântica completa de OpenAPI. Não existe medição p95 com carga de referência e alvo aprovados.</p>
<p style="margin: 0 0 16px;">Cada nova verificação deve registar versão ou commit, ambiente, comando, resultado esperado, resultado observado e limitações.</p></div>
<!--EndFragment-->
</body>
</html>A Matriz utiliza um **monólito modular**: uma aplicação implantável, organizada por responsabilidades de negócio, com persistência relacional e transações locais.


Esta escolha mantém a operação simples sem eliminar as fronteiras entre identidade, projetos e tarefas. Os módulos não têm deploy independente.


## Visão geral

<img width="2166" height="339" alt="image" src="https://github.com/user-attachments/assets/b5e657a4-1a70-4e7c-9053-611193836e51" />

O diagrama representa componentes lógicos da mesma aplicação, não microserviços.

<img width="2166" height="339" alt="Captura de ecrã 2026-11-12 203851" src="https://github.com/user-attachments/assets/3f0d4623-be25-4e46-9050-b29f41414753" />


## Stack e organização




































| Área | Tecnologia e responsabilidade |
| --- | --- |
| Interface | React, TypeScript e Vite; navegação, formulários e apresentação dos dados |
| Backend | Java 21 e Spring Boot; API, validação e regras de negócio |
| Identidade | Spring Security; autenticação local, sessão, CSRF, perfil e logout |
| Persistência | PostgreSQL 17 e JDBC parametrizado |
| Evolução do esquema | Migrations Flyway |
| Entrega local | Dockerfile multi-stage e Docker Compose |



O código está organizado em `frontend` e `backend`. No backend, os módulos principais são `identity`, `projects`, `tasks` e `common`.


O módulo transversal reúne elementos como DTOs, erros, validação Unicode e paginação.


## Autenticação e autorização


A autenticação utiliza email e palavra-passe de contas locais ativas, com hashes scrypt e sessão no servidor.


A sessão usa cookie HttpOnly/SameSite Strict, tem expiração por inatividade e é renovada no login. CSRF protege o login e as restantes escritas. O logout invalida a sessão.


A identidade do gestor ou do autor de um comentário é obtida da autenticação no servidor, não de campos fornecidos pelo cliente.


A autorização é verificada em cada operação. Recursos alheios e inexistentes recebem uma resposta 404 indistinguível; um participante sem permissão de gestão recebe 403.


Não existe registo público nem armazenamento de credenciais em localStorage.


## Modelo de dados




































| Entidade | Função |
| --- | --- |
| `app_user` | Conta e identificação do utilizador |
| `project` | Projeto, gestor e versão |
| `participation` | Associação entre utilizador e projeto |
| `task` | Trabalho, estado, prioridade e versão |
| `task_assignment` | Associação de vários responsáveis a uma tarefa |
| `task_comment` | Comentário, autor e data |



As chaves estrangeiras e restrições asseguram integridade referencial e unicidade das associações.


O progresso é calculado a partir das tarefas, não guardado como uma segunda fonte de verdade. A autoria de um comentário permanece referenciada à conta mesmo após a remoção da participação.


O [[modelo de dados](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/database.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/database.md) inclui o diagrama ER e as regras de integridade.


## Transações e concorrência


As escritas são coordenadas por projeto. O bloqueio da linha do projeto permite verificar autorização e executar alterações no mesmo contexto transacional.


As edições verificam a versão atual antes de gravar. Uma versão desatualizada produz um conflito em vez de substituir silenciosamente os dados.


As eliminações removem os dependentes atomicamente. As listagens de tarefas e os agregados são obtidos num retrato consistente, mantendo a distinção entre resultados filtrados e progresso global.


## API e entrega


O contrato está documentado em [[OpenAPI 3.1](https://github.com/Fibigor/matriz-ai-powered/blob/main/openapi.yaml)](https://github.com/Fibigor/matriz-ai-powered/blob/main/openapi.yaml).


Na entrega Docker, a interface é compilada e incluída no JAR. O backend serve a aplicação e a API na mesma origem. Em desenvolvimento, Vite pode executar separadamente e encaminhar `/api` para o backend.


O suporte Render destina-se exclusivamente à demonstração temporária, não a uma configuração de produção.


## Decisões registadas


Os [[Architecture Decision Records](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/adr/README.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/adr/README.md) documentam as decisões aceites sobre:



- Monólito modular e stack.

- Autenticação local por sessão.

- PostgreSQL, JDBC e Flyway.

- Demonstração temporária no Render.

- Análise estática com Semgrep.



A documentação completa está em [[Arquitetura](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/architecture.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/architecture.md). As decisões em aberto, incluindo produção, retenção e metas de desempenho, estão nas [[restrições](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/constraints.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/constraints.md).



# Qualidade e verificação


A qualidade da Matriz é avaliada através de testes automatizados, análise estática, revisão e verificação dos fluxos da interface.


É importante distinguir **critérios de aceitação**, **procedimentos de teste** e **resultados efetivamente observados**. A existência de um teste ou workflow não prova que a versão atual tenha passado.


## Estratégia de testes




































| Nível | Objetivo |
| --- | --- |
| Unitário | Verificar regras isoladas, incluindo limites de texto e limitação de tentativas de login |
| Integração backend | Exercitar API, autenticação, autorização e persistência com PostgreSQL real via Testcontainers |
| Componentes frontend | Verificar formulários, estados da interface, navegação e atualização dos dados |
| End-to-end | Percorrer fluxos completos com Playwright |
| Acessibilidade | Executar auditorias axe-core e verificar navegação por teclado |
| Análise estática | Procurar problemas com regras Semgrep para Java e TypeScript |



Os critérios são rastreáveis aos requisitos e às User Stories. O [[plano de testes](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/test-plan.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/test-plan.md) descreve os cenários.


## Executar as verificações


### Backend


Na raiz do repositório, com Docker disponível:


PowerShell






```
mvn -f backend\pom.xml test '-Dapi.version=1.44'

```





Os testes utilizam PostgreSQL isolado através de Testcontainers. O parâmetro `api.version` está documentado para compatibilidade com o ambiente Docker Desktop usado no projeto.


### Frontend


Na pasta `frontend`, com as dependências instaladas:


PowerShell






```
npm test
npm run build

```





O build inclui a verificação TypeScript e a compilação da interface.


### End-to-end


Os E2E requerem a aplicação e o seed local disponíveis, além do navegador Playwright instalado.


Para testar a aplicação completa em Docker Compose:


PowerShell






```
Set-Location frontend
$env:PLAYWRIGHT_BASE_URL='http://localhost:8080'
npm run test:e2e

```





Os testes criam e eliminam os seus próprios projetos de ensaio. Não devem ser executados contra dados reais ou ambientes sem autorização.


As instruções completas estão no [[README](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md).


## Evidência documentada


O registo da ficha 04, de **5 de novembro de 2026**, apresenta:




































| Verificação | Resultado registado |
| --- | --- |
| Testes Java | 12 testes passaram |
| Componentes frontend | 13 testes passaram |
| Build frontend | TypeScript e Vite concluíram |
| E2E | 5 de 5 testes passaram |
| Semgrep | 135 regras em 29 ficheiros, sem findings |
| GitHub Actions | Todos os jobs passaram no run associado ao commit `71d9fd7` |



Estes resultados pertencem à execução documentada. **Não validam automaticamente alterações posteriores.**


O relatório e o respetivo run estão em [[Revisão de qualidade e segurança](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/quality-security-review.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/quality-security-review.md). Os ensaios anteriores, incluindo a migração de autenticação e a revisão visual, estão em [[Verificação](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md).


## Integração contínua


O workflow do projeto é acionado em pushes, pull requests para `main` e manualmente.


A evidência documentada cobre análise estática, testes backend, testes e build frontend e E2E contra a aplicação completa. A definição versionada do workflow deve ser consultada para conhecer os checks da versão em análise.


O estado da pipeline deve ser associado ao commit e ao run correspondentes, não inferido de resultados locais.


## Acessibilidade


A verificação inclui navegação por teclado, foco visível, rótulos, mensagens de erro, apresentação textual dos estados e navegação móvel.


As auditorias axe-core cobrem critérios selecionados WCAG A/AA. Uma auditoria sem violações reportadas **não equivale a conformidade integral ou certificação de acessibilidade**.


## Limitações


A revisão documentada não identificou vulnerabilidades confirmadas no âmbito analisado. Isso não prova ausência de vulnerabilidades.


Não foi realizada certificação de segurança, avaliação integral de produção ou validação exaustiva de todas as combinações de concorrência e autorização.


A análise sintática do YAML não substitui validação semântica completa de OpenAPI. Não existe medição p95 com carga de referência e alvo aprovados.


Cada nova verificação deve registar versão ou commit, ambiente, comando, resultado esperado, resultado observado e limitações.