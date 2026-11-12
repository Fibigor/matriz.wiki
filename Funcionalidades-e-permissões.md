<html>
<body>
<!--StartFragment-->
<div style="font-family: &#x22;Segoe UI&#x22;, -apple-system, BlinkMacSystemFont, &#x22;Noto Sans&#x22;, Helvetica, Arial, sans-serif; font-size: 16px; line-height: 1.5; color: #1f2328; word-wrap: break-word;"><p style="margin: 0 0 16px;">A Matriz organiza o trabalho em <strong style="font-weight: 600;">projetos</strong>, com participantes, tarefas, responsáveis e comentários.</p>
<p style="margin: 0 0 16px;">As permissões são relativas a cada projeto, não cargos globais.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Projetos e participantes</h2>
<p style="margin: 0 0 16px;">Qualquer utilizador ativo e autenticado pode criar um projeto. O criador torna-se o seu único <strong style="font-weight: 600;">gestor</strong> e participa automaticamente nele.</p>
<p style="margin: 0 0 16px;">Os utilizadores podem listar, pesquisar pelo nome e consultar apenas os projetos em que participam. As listagens têm paginação.</p>
<p style="margin: 0 0 16px;">O gestor pode editar ou eliminar o projeto e adicionar ou remover membros existentes através de um identificador exato. Não existe um diretório público de contas.</p>
<p style="margin: 0 0 16px;">O gestor não pode ser removido, substituído ou promovido através de outro participante. Não existe transferência de gestão no âmbito atual.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Quem pode fazer o quê</h2>

Operação | Gestor | Membro ativo | Pessoa sem participação
-- | -- | -- | --
Consultar projeto, tarefas, membros e progresso | Sim | Sim | Não
Editar ou eliminar o projeto | Sim | Não | Não
Adicionar ou remover membros | Sim | Não | Não
Criar, editar ou eliminar tarefas | Sim | Sim | Não
Alterar estado e prioridade de tarefas | Sim | Sim | Não
Associar ou retirar responsáveis | Sim | Não | Não
Adicionar e consultar comentários | Sim | Sim | Não


<p style="margin: 0 0 16px;">Nome, título e comentário são validados após remover espaços nas extremidades. Nomes e títulos repetidos são permitidos.</p>
<p style="margin: 0 0 16px;">As edições usam controlo de versão. Uma alteração baseada numa versão antiga é recusada com conflito, sem sobrepor silenciosamente o trabalho de outra pessoa.</p>
<p style="margin: 0 0 16px;">As eliminações exigem confirmação na interface e removem os dependentes numa transação. Uma falha de transporte pode deixar o resultado incerto; a aplicação não repete escritas automaticamente.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Fora do âmbito</h2>
<p style="margin: 0 0 16px;">Não estão incluídos registo público, recuperação de palavra-passe, notificações, anexos, sprints, integrações, transferência de tarefas entre projetos ou relatórios avançados.</p>
<p style="margin: 0 0 16px;">As regras completas estão nos <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md" style="color: #0969da; text-decoration: underline;">requisitos</a> e nas <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/user-stories.md" style="color: #0969da; text-decoration: underline;">User Stories</a>.</p></div>
<!--EndFragment-->
</body>
</html>A Matriz organiza o trabalho em **projetos**, com participantes, tarefas, responsáveis e comentários.


As permissões são relativas a cada projeto, não cargos globais.


## Projetos e participantes


Qualquer utilizador ativo e autenticado pode criar um projeto. O criador torna-se o seu único **gestor** e participa automaticamente nele.


Os utilizadores podem listar, pesquisar pelo nome e consultar apenas os projetos em que participam. As listagens têm paginação.


O gestor pode editar ou eliminar o projeto e adicionar ou remover membros existentes através de um identificador exato. Não existe um diretório público de contas.


O gestor não pode ser removido, substituído ou promovido através de outro participante. Não existe transferência de gestão no âmbito atual.


## Quem pode fazer o quê
























































| Operação | Gestor | Membro ativo | Pessoa sem participação |
| --- | --- | --- | --- |
| Consultar projeto, tarefas, membros e progresso | Sim | Sim | Não |
| Editar ou eliminar o projeto | Sim | Não | Não |
| Adicionar ou remover membros | Sim | Não | Não |
| Criar, editar ou eliminar tarefas | Sim | Sim | Não |
| Alterar estado e prioridade de tarefas | Sim | Sim | Não |
| Associar ou retirar responsáveis | Sim | Não | Não |
| Adicionar e consultar comentários | Sim | Sim | Não |



Um membro pode gerir qualquer tarefa do projeto, não apenas as tarefas que lhe estão atribuídas.


A API verifica autenticação, conta ativa, participação e permissão. Esconder um botão na interface não substitui estes controlos.


## Tarefas, estados e prioridades


Cada tarefa pertence a um projeto fixo e contém título, descrição opcional, estado, prioridade, responsáveis e comentários.


Uma tarefa nova começa em **Por fazer**, com prioridade **Média** e sem responsáveis.
























| Estado apresentado | Valor na API |
| --- | --- |
| Por fazer | `TODO` |
| Em curso | `IN_PROGRESS` |
| Concluída | `DONE` |



As prioridades disponíveis são **Baixa**, **Média** e **Alta**, correspondentes a `LOW`, `MEDIUM` e `HIGH`.


As transições entre estados são livres. É possível reabrir uma tarefa concluída ou concluir uma tarefa sem responsáveis, sem passagem obrigatória por um estado intermédio.


Os filtros por estado e prioridade afetam os resultados apresentados, não o progresso global do projeto.


## Responsáveis e remoção de membros


Uma tarefa pode ter zero, um ou vários responsáveis. Só o gestor altera estas associações.


Os responsáveis têm de ser participantes ativos do mesmo projeto. A mesma pessoa não pode aparecer duplicada na atribuição de uma tarefa.


Um membro com atribuições não pode ser removido, mesmo que as tarefas estejam concluídas. O gestor deve primeiro retirar essas associações. Depois de removido, o membro perde acesso nas operações seguintes.


## Comentários


Os participantes ativos podem adicionar e consultar comentários nas tarefas.


O autor e a data são atribuídos pelo servidor. O conteúdo é tratado como texto, não como código executável.


Não existe edição ou eliminação isolada de comentários no âmbito atual. A eliminação da tarefa remove os seus comentários.


## Progresso


O progresso apresenta o total de tarefas, as contagens por estado e a percentagem concluída.


Por exemplo, duas tarefas concluídas num projeto com cinco tarefas representam **40%**. Um projeto sem tarefas apresenta **0%** e a indicação **Sem tarefas**.


Esta medida conta tarefas; não mede esforço, tempo gasto ou produtividade individual.


## Validação e consistência




























| Campo | Limite |
| --- | --- |
| Nome do projeto | 1–120 pontos de código Unicode |
| Título da tarefa | 1–200 pontos de código Unicode |
| Descrição | Até 2 000 pontos de código Unicode |
| Comentário | 1–2 000 pontos de código Unicode |



Nome, título e comentário são validados após remover espaços nas extremidades. Nomes e títulos repetidos são permitidos.


As edições usam controlo de versão. Uma alteração baseada numa versão antiga é recusada com conflito, sem sobrepor silenciosamente o trabalho de outra pessoa.


As eliminações exigem confirmação na interface e removem os dependentes numa transação. Uma falha de transporte pode deixar o resultado incerto; a aplicação não repete escritas automaticamente.


## Fora do âmbito


Não estão incluídos registo público, recuperação de palavra-passe, notificações, anexos, sprints, integrações, transferência de tarefas entre projetos ou relatórios avançados.


As regras completas estão nos [[requisitos](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/requirements.md) e nas [[User Stories](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/user-stories.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/docs/user-stories.md).