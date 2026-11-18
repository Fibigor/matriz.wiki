# Qualidade e verificação

A qualidade da Matriz é avaliada através de testes automatizados, análise estática, revisão e verificação dos fluxos da interface.

É necessário distinguir **critérios de aceitação**, **procedimentos** e **resultados observados**. A existência de um teste ou workflow não prova que a versão atual tenha passado.

## Estratégia

| Nível | Objetivo |
|---|---|
| Unitário | Regras isoladas, limites de texto e throttles |
| Integração backend | API, sessão/CSRF, autorização, concorrência e persistência com PostgreSQL via Testcontainers |
| Componentes frontend | Formulários, erros, foco, navegação e rascunhos |
| End-to-end | Fluxos completos com Playwright |
| Acessibilidade | Axe em estados selecionados e verificação de teclado/foco |
| Análise estática | Semgrep para Java/TypeScript |
| Dependências | Trivy para bibliotecas npm/JAR e conferência de cobertura |

Os cenários são rastreáveis aos [requisitos](https://github.com/Fibigor/matriz/blob/main/docs/requirements.md), às [User Stories](https://github.com/Fibigor/matriz/blob/main/docs/user-stories.md) e ao [plano de testes](https://github.com/Fibigor/matriz/blob/main/docs/test-plan.md).

## Evidência documentada em 18-11-2026

O candidato mantém-se **`0.4.0-rc.1`**, sem nova release, validação do cliente ou certificação integral. Os resultados seguintes são uma síntese do registo existente, não execuções realizadas para atualizar a wiki.

| Evidência | Resultado e proveniência |
|---|---|
| Usabilidade / T024 | 28/28 tarefas fechadas; execução E2E completa de 11:55:02.541 a 11:56:16.986 UTC, **11/11 PASS**, sem soma de seleções; revisão independente `review-t024-full-closure` PASS e gates B5/T028 PASS documentados |
| Visual humano | Aprovação do autor às 09:42:49Z, separada do E2E; não atribui cobertura integral de dispositivos, teclado ou acessibilidade |
| Backend | **58 testes PASS** documentados em B1; não reexecutados pelo full E2E ou pela atualização documental |
| Frontend, B3 | **141 testes em 10 ficheiros e build PASS**, com proveniência anterior ao full E2E |
| Correção posterior de assertions de foco | Em 18-11, às 18:33:05 UTC, nova execução local **141/141 PASS em 10 ficheiros** e build PASS após usar `waitFor` nas três assertions de foco pós-registo; não confirma CI remoto, browser/E2E ou visual |
| CI remoto | O log fornecido às 14:08 UTC bloqueou num HIGH antes de E2E; outro log fornecido às 18:31 reportou 140/141 testes frontend PASS com uma falha temporal de foco; nenhum deles comprova sucesso remoto após as respetivas alterações |

A correção de foco teve também uma seleção histórica de 74 testes/build, distinta do full E2E e da execução posterior das 18:33.

Os resultados de 05-11 (12 Java, 13 frontend e 5 E2E) e de 13-11 (41/43/6 e scans então documentados) são **históricos**. Não devem ser convertidos em evidência atual de alterações posteriores.

Consultar [verificação atual e cronologia](https://github.com/Fibigor/matriz/blob/main/docs/verification.md) para comandos, artefactos, fontes e limitações.

## Executar verificações

Estes comandos são procedimentos, não autorização para instalar componentes, reutilizar serviços ou executar testes contra destinos alheios.

Backend, na raiz, com Docker disponível para Testcontainers:

```powershell
mvn -f backend\pom.xml test '-Dapi.version=1.44'
```

O parâmetro `api.version` assegura compatibilidade do cliente de testes com Docker Desktop 29.

Frontend, com dependências já instaladas:

```powershell
Set-Location frontend
npm test
npm run build
```

E2E contra Compose, com app, seed fictício e Chromium já disponíveis e autorizados:

```powershell
Set-Location frontend
$env:PLAYWRIGHT_BASE_URL='http://localhost:8080'
npm run test:e2e
Remove-Item Env:PLAYWRIGHT_BASE_URL
```

Confirmar versão servida, destino, quota de registo e diretório de artefactos antes de executar. Os testes escrevem dados fictícios e podem deixá-los após falha; não autorizam limpeza adicional. Instalar o navegador é uma operação separada.

O [guia de desenvolvimento](https://github.com/Fibigor/matriz/blob/main/docs/development.md) contém pré-requisitos, execução direta, observabilidade e procedimentos completos.

## Integração contínua e dependências

O workflow define push/PR para `main` e execução manual, com `contents: read`. Semgrep, backend e testes/build frontend executam em paralelo; o job integrado depende dos três, valida Compose, constrói uma imagem e verifica dependências antes de iniciar stack/E2E na mesma imagem.

Trivy 0.76.2 está fixado por digest e analisa bibliotecas, não o sistema operativo: pares nome/versão do lock npm, incluindo desenvolvimento, e JARs entregues. Erros de scanner/DB, JSON inválido e cobertura incompleta bloqueiam.

### Exceção temporária exata

Aprovada pelo autor em **18-11-2026T14:30:17Z**, aceita exclusivamente:

| Condição | Valor exigido |
|---|---|
| Report / ecossistema | Frontend / npm |
| Pacote e versão | `picomatch@4.0.7` |
| Vulnerabilidade / severidade | `CVE-2026-112366` / HIGH |
| Lock | Todas as ocorrências dessa versão com `dev: true` |
| Correção | Sem `FixedVersion` reportada |
| Validade | Antes de **2026-11-25T00:00:00Z**, exclusivo, sem renovação automática |

Outro finding, dependência de produção, fix disponível ou expiração volta a bloquear. Findings e contagens reais permanecem nos reports. Não é remediação, exclusão de dependências dev ou “scan limpo”.

O código do gate foi exercitado localmente com **23/23 cenários simulados PASS**, segundo o registo. Isso não é um novo scan nem confirmação remota da política modificada.

A retenção de artefactos está configurada para sete dias; configuração não prova upload/retenção reais. A evidência atual positiva/negativa de CI e esses uploads permanecem pendentes no registo consultado.

Fontes: [workflow](https://github.com/Fibigor/matriz/blob/main/.github/workflows/ci.yml) e [política aprovada](https://github.com/Fibigor/matriz/blob/main/docs/constraints.md).

## Acessibilidade e limites

A cobertura inclui teclado, foco, rótulos, estados textuais, rascunhos e verificações de geometria em cenários documentados. Axe sem violações em estados selecionados não equivale a conformidade WCAG integral.

Revisões e testes não provam ausência de vulnerabilidades ou cobertura exaustiva de concorrência. A [revisão de qualidade e segurança de 05-11](https://github.com/Fibigor/matriz/blob/main/docs/quality-security-review.md) conserva o seu âmbito histórico, não certifica o estado atual.

Continuam pendentes aceitação do cliente e decisões de capacidade, backups, retenção, carga/alvo p95 e produção. Cada nova execução deve registar versão/commit, ambiente, comando, resultado esperado, resultado observado e limitações.