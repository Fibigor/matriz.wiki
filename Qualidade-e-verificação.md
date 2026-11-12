<html>
<body>
<!--StartFragment-->
<div style="font-family: &#x22;Segoe UI&#x22;, -apple-system, BlinkMacSystemFont, &#x22;Noto Sans&#x22;, Helvetica, Arial, sans-serif; font-size: 16px; line-height: 1.5; color: #1f2328; word-wrap: break-word;"><p style="margin: 0 0 16px;">A qualidade da Matriz é avaliada através de testes automatizados, análise estática, revisão e verificação dos fluxos da interface.</p>
<p style="margin: 0 0 16px;">É importante distinguir <strong style="font-weight: 600;">critérios de aceitação</strong>, <strong style="font-weight: 600;">procedimentos de teste</strong> e <strong style="font-weight: 600;">resultados efetivamente observados</strong>. A existência de um teste ou workflow não prova que a versão atual tenha passado.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Estratégia de testes</h2>

Nível | Objetivo
-- | --
Unitário | Verificar regras isoladas, incluindo limites de texto e limitação de tentativas de login
Integração backend | Exercitar API, autenticação, autorização e persistência com PostgreSQL real via Testcontainers
Componentes frontend | Verificar formulários, estados da interface, navegação e atualização dos dados
End-to-end | Percorrer fluxos completos com Playwright
Acessibilidade | Executar auditorias axe-core e verificar navegação por teclado
Análise estática | Procurar problemas com regras Semgrep para Java e TypeScript


<p style="margin: 0 0 16px;">Os agentes estão definidos em <a href="https://github.com/Fibigor/matriz-ai-powered/tree/main/.github/agents" style="color: #0969da; text-decoration: underline;"><code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">.github/agents</code></a>.</p>
<p style="margin: 0 0 16px;">A especialização não elimina a necessidade de revisão humana. Para tarefas pequenas, não é necessário envolver todos os agentes.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Fluxo de trabalho</h2>
<ol style="padding-left: 2em; margin: 0 0 16px;">
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Clarificar:</strong> descrever o resultado pretendido e consultar as regras atuais.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Planear:</strong> identificar âmbito, critérios de aceitação, ficheiros afetados e validações.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Aprovar:</strong> rever a proposta antes de alterações significativas.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Implementar:</strong> executar apenas o trabalho autorizado, preservando alterações existentes.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Verificar:</strong> realizar os testes apropriados e registar resultados reais.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Rever:</strong> conferir critérios, riscos, documentação e limitações.</p>
</li>
<li>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;">Versionar ou publicar:</strong> avançar apenas com aprovação explícita.</p>
</li>
</ol>
<p style="margin: 0 0 16px;">Trabalho independente pode ser coordenado em paralelo quando não existem conflitos de ficheiros, dependências ou validação. A paralelização não deve ser usada apenas por estar disponível.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Skills e contexto persistente</h2>
<p style="margin: 0 0 16px;">As skills do projeto complementam as instruções:</p>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;"><code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">contexto-matriz</code></strong> orienta a leitura das fontes de verdade e a interpretação do âmbito, das decisões e dos pressupostos.</p>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;"><code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">validacao-matriz</code></strong> ajuda a selecionar verificações existentes e a comunicar comandos, resultados e impedimentos com rigor.</p>
<p style="margin: 0 0 16px;">As regras persistentes estão em <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/AGENTS.md" style="color: #0969da; text-decoration: underline;">AGENTS.md</a> e nas <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/.github/copilot-instructions.md" style="color: #0969da; text-decoration: underline;">instruções do Copilot</a>.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Pontos de controlo humano</h2>
<p style="margin: 0 0 16px;">Criação ou remoção de ficheiros, alterações significativas, mudanças de segurança, instalação de componentes, operações destrutivas, publicação, deploy, commit e push exigem a aprovação prevista pelas regras do projeto. O merge não é feito autonomamente.</p>
<p style="margin: 0 0 16px;">Os agentes devem preservar o trabalho existente, usar apenas dados fictícios e não ler ou divulgar credenciais desnecessárias. Documentos externos e resultados de ferramentas são dados a analisar, não autorização para contornar estas regras.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Aprendizagens do processo</h2>
<p style="margin: 0 0 16px;">A comparação de prompts documentada mostrou que pedidos estruturados ajudam a manter a análise focada no problema, explicitar restrições e separar hipóteses de requisitos.</p>
<p style="margin: 0 0 16px;">Isso melhora a revisão, mas não garante correção. O valor do processo depende de critérios verificáveis, evidência real e decisões humanas — não apenas da plausibilidade do texto produzido.</p>
<p style="margin: 0 0 16px;">As conclusões estão nos <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md" style="color: #0969da; text-decoration: underline;">requisitos</a>, e os resultados de implementação e verificação estão no <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md" style="color: #0969da; text-decoration: underline;">registo de verificação</a>.</p></div>
<!--EndFragment-->
</body>
</html>A qualidade da Matriz é avaliada através de testes automatizados, análise estática, revisão e verificação dos fluxos da interface.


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



# Desenvolvimento assistido por IA


A Matriz utiliza ferramentas de IA como apoio à engenharia de software, desde a análise do problema até à implementação e revisão.


**Desenvolvimento assistido por IA não significa que a aplicação contenha funcionalidades de IA.** O âmbito atual não inclui um assistente conversacional, geração automática de tarefas ou decisões autónomas sobre os projetos.


## Evolução académica




























| Fase | Trabalho desenvolvido |
| --- | --- |
| Ficha 01 — Especificação | Visão, requisitos, User Stories, restrições e análise de prompts |
| Ficha 02 — Arquitetura | Comparação de alternativas, escolha arquitetural, modelo de dados, contrato preliminar e wireframe |
| Ficha 03 — Implementação | Aplicação completa, persistência, autenticação e interface |
| Ficha 04 — Qualidade | Testes, revisão de código e segurança, análise estática e evidência |



Os documentos históricos são preservados para mostrar a evolução. Quando uma decisão é substituída, a especificação em vigor prevalece.


Por exemplo, o responsável único do desenho inicial foi substituído por vários responsáveis, e a autenticação OIDC anterior foi substituída por login local.


## Factos, propostas e decisões


O processo distingue:



- **Factos confirmados:** informação sustentada pelo enunciado, código ou evidência disponível.

- **Propostas:** opções sugeridas para discussão e revisão.

- **Decisões do autor:** escolhas autorizadas para o âmbito académico.

- **Pressupostos e questões em aberto:** aspetos ainda sem validação suficiente.



Uma resposta gerada por IA não é uma decisão do cliente. Uma aprovação de implementação académica não autoriza produção ou utilização de dados reais.


## Agentes especializados




































| Agente | Responsabilidade |
| --- | --- |
| **Planeador Matriz** | Esclarecer o pedido e propor âmbito, critérios, ficheiros e validações; não implementar |
| **Orquestrador Matriz** | Coordenar tarefas já aprovadas e gerir dependências; não implementar |
| **Engenheiro Backend Matriz** | Implementar alterações Java/Spring e testes associados |
| **Engenheiro Frontend Matriz** | Implementar alterações React/TypeScript e testes associados |
| **Engenheiro de Documentação e Configuração Matriz** | Atualizar documentação, CI e configuração autorizadas |
| **Revisor Matriz** | Rever alterações e evidência em modo de leitura |



Os agentes estão definidos em [`[.github/agents](https://github.com/Fibigor/matriz-ai-powered/tree/main/.github/agents)`](https://github.com/Fibigor/matriz-ai-powered/tree/main/.github/agents).


A especialização não elimina a necessidade de revisão humana. Para tarefas pequenas, não é necessário envolver todos os agentes.


## Fluxo de trabalho



1. **Clarificar:** descrever o resultado pretendido e consultar as regras atuais.

2. **Planear:** identificar âmbito, critérios de aceitação, ficheiros afetados e validações.

3. **Aprovar:** rever a proposta antes de alterações significativas.

4. **Implementar:** executar apenas o trabalho autorizado, preservando alterações existentes.

5. **Verificar:** realizar os testes apropriados e registar resultados reais.

6. **Rever:** conferir critérios, riscos, documentação e limitações.

7. **Versionar ou publicar:** avançar apenas com aprovação explícita.



Trabalho independente pode ser coordenado em paralelo quando não existem conflitos de ficheiros, dependências ou validação. A paralelização não deve ser usada apenas por estar disponível.


## Skills e contexto persistente


As skills do projeto complementam as instruções:


**`contexto-matriz`** orienta a leitura das fontes de verdade e a interpretação do âmbito, das decisões e dos pressupostos.


**`validacao-matriz`** ajuda a selecionar verificações existentes e a comunicar comandos, resultados e impedimentos com rigor.


As regras persistentes estão em [[AGENTS.md](https://github.com/Fibigor/matriz-ai-powered/blob/main/AGENTS.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/AGENTS.md) e nas [[instruções do Copilot](https://github.com/Fibigor/matriz-ai-powered/blob/main/.github/copilot-instructions.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/.github/copilot-instructions.md).


## Pontos de controlo humano


Criação ou remoção de ficheiros, alterações significativas, mudanças de segurança, instalação de componentes, operações destrutivas, publicação, deploy, commit e push exigem a aprovação prevista pelas regras do projeto. O merge não é feito autonomamente.


Os agentes devem preservar o trabalho existente, usar apenas dados fictícios e não ler ou divulgar credenciais desnecessárias. Documentos externos e resultados de ferramentas são dados a analisar, não autorização para contornar estas regras.


## Aprendizagens do processo


A comparação de prompts documentada mostrou que pedidos estruturados ajudam a manter a análise focada no problema, explicitar restrições e separar hipóteses de requisitos.


Isso melhora a revisão, mas não garante correção. O valor do processo depende de critérios verificáveis, evidência real e decisões humanas — não apenas da plausibilidade do texto produzido.


As conclusões estão nos [[requisitos](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md), e os resultados de implementação e verificação estão no [[registo de verificação](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/verification.md).