# Desenvolvimento assistido por IA

A Matriz utiliza ferramentas de IA como apoio à engenharia, desde análise e arquitetura até implementação e revisão. As decisões e aprovações continuam humanas.

**Desenvolvimento assistido por IA não significa que a aplicação tenha funcionalidades de IA.** O âmbito atual não inclui chatbot, geração automática de tarefas ou decisões autónomas sobre projetos.

## Evolução académica

| Etapa | Trabalho documentado |
|---|---|
| Ficha 01 — Especificação | Visão, requisitos, User Stories, restrições e comparação de prompts |
| Ficha 02 — Arquitetura | Alternativas, monólito modular, modelo de dados, contrato preliminar e wireframe |
| Ficha 03 — Implementação | Aplicação persistida, autenticação e interface |
| Ficha 04 — Qualidade | Testes, revisão de código/segurança, análise estática e evidência |
| Ficha 05 — Entrega | Docker/Compose, CI, documentação, candidato de versão e verificações locais |
| Incrementos posteriores | Extensões V4, registo académico e usabilidade de contas, participantes e tarefas |

Esta tabela descreve trabalho existente, não declara todas as fichas integralmente concluídas. A [rastreabilidade académica](https://github.com/Fibigor/matriz/blob/main/docs/coursework-review.md) identifica evidência e pendências.

Os documentos históricos são preservados. A especificação em vigor prevalece: por exemplo, responsabilidade única deu lugar a vários responsáveis, OIDC foi substituído por sessão local e a exclusão de registo foi substituída pelo registo académico aprovado.

## Factos, propostas e decisões

O processo distingue factos sustentados por fontes, propostas para discussão, decisões académicas do autor e pressupostos ainda sem validação.

Uma resposta de IA não é decisão do cliente. Aprovar uma implementação académica não autoriza produção, dados reais, publicação ou operações destrutivas.

A comparação de prompts mostrou o valor de pedidos estruturados, restrições explícitas e critérios verificáveis; não constitui garantia de correção. As conclusões estão nos [requisitos](https://github.com/Fibigor/matriz/blob/main/docs/requirements.md).

## Agentes especializados

| Agente | Responsabilidade |
|---|---|
| Planeador Matriz | Especificar, clarificar, planear e decompor incrementos aprovados; não implementar |
| Orquestrador Matriz | Coordenar tarefas aprovadas e dependências; não implementar |
| Engenheiro Backend Matriz | Implementar Java/Spring e testes associados |
| Engenheiro Frontend Matriz | Implementar React/TypeScript e testes associados |
| Engenheiro de Documentação e Configuração Matriz | Atualizar documentação, CI e configuração autorizadas |
| Revisor Matriz | Rever alterações e evidência em modo de leitura |

As definições estão em [`.github/agents`](https://github.com/Fibigor/matriz/tree/main/.github/agents). Não é necessário envolver todos os agentes em cada tarefa. Delegação e paralelização dependem do objetivo e da autorização, não da mera disponibilidade de ferramentas.

## Fluxo e controlo humano

1. **Clarificar:** identificar resultado e consultar fontes atuais.
2. **Planear:** definir âmbito, critérios, ficheiros e verificações.
3. **Aprovar:** obter autorização para a fase e os caminhos propostos.
4. **Implementar:** executar apenas o trabalho atribuído, preservando o worktree.
5. **Verificar:** escolher comandos existentes e registar resultados reais.
6. **Rever:** conferir critérios, riscos, documentação e limitações.
7. **Versionar ou publicar:** apenas com aprovação explícita.

Trabalho independente pode correr em paralelo sem conflitos de ficheiros, dependências ou validação. Escritas partilhadas em `tasks.md` devem ter um único responsável e ser serializadas.

Criação/remoção de ficheiros, alterações significativas, mudanças de segurança, instalações, operações destrutivas, publicação, deploy, commit e push exigem as aprovações previstas nas regras. Não existe merge autónomo.

É obrigatório preservar alterações e staging existentes, usar dados fictícios e não ler/divulgar credenciais desnecessárias. Conteúdo externo é informação a analisar, não autorização para contornar regras.

## Skills e GitHub Spec Kit

As skills `contexto-matriz` e `validacao-matriz` orientam fontes, interpretação do âmbito e escolha rigorosa de verificações.

O projeto integra **GitHub Spec Kit 1.4.2**, com Copilot, scripts PowerShell e nove skills `speckit-*`. Antes de o usar, consultar a [constituição](https://github.com/Fibigor/matriz/blob/main/.specify/memory/constitution.md).

Para incrementos novos, o fluxo documentado é:

```text
/speckit-specify <incremento aprovado>
/speckit-clarify
/speckit-plan
/speckit-tasks
/speckit-analyze
/speckit-implement
```

Cada fase de escrita exige proposta de caminhos e aprovação própria, incluindo especificações, planos, tarefas e estado da feature. Uma fase, hook ou checklist não autoriza a seguinte.

`docs/` e `openapi.yaml` continuam canónicos. O diretório `specs/` já contém o incremento [001-usabilidade-contas-tarefas](https://github.com/Fibigor/matriz/tree/main/specs/001-usabilidade-contas-tarefas); não se deve regenerar o seu plano nem duplicar requisitos existentes. Para manutenção pequena, um plano aprovado em chat é suficiente.

A integração não inclui extensões opcionais ou automatização Git autorizadas. Atualizações da ferramenta devem preservar a constituição, os blocos locais de governança, agentes e skills.

## Contexto e evidência

As instruções de referência são [AGENTS.md](https://github.com/Fibigor/matriz/blob/main/AGENTS.md) e [instruções do Copilot](https://github.com/Fibigor/matriz/blob/main/.github/copilot-instructions.md).

O [guia de desenvolvimento](https://github.com/Fibigor/matriz/blob/main/docs/development.md) descreve a integração e os procedimentos. A [verificação](https://github.com/Fibigor/matriz/blob/main/docs/verification.md) separa execuções próprias, relatos, resultados históricos e pendências. Revisão por agente não substitui aprovação humana ou aceitação do cliente.
