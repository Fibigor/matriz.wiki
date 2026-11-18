# Funcionalidades e permissões

A Matriz organiza trabalho em projetos com participantes, tarefas, responsáveis, comentários, anexos e relações. As permissões são relativas a cada projeto, não cargos globais.

## Contas, projetos e participantes

O registo académico cria uma conta ativa sem confirmação por email. O sucesso regressa ao login sem autenticação automática. A conta nova não herda projetos ou participações; após login pode criar projetos.

Qualquer conta ativa e autenticada pode criar um projeto. O criador torna-se o seu único gestor e participa automaticamente nele. Não existe promoção, transferência de gestão ou remoção do gestor.

Cada pessoa apenas lista, pesquisa pelo nome e consulta projetos em que participa. As listagens têm paginação.

O gestor adiciona contas ativas pelo **email completo conhecido**, sem diretório, sugestões ou convites. A interface mostra nome, função e inatividade, sem IDs. A API conserva a alternativa por `userId` exato: apenas um critério pode estar presente por pedido, inclusive quando o valor é `null`.

Repetir a adição mantém uma única participação e devolve confirmação neutra. Conta inexistente ou inativa recebe a mesma recusa de elegibilidade.

## Quem pode fazer o quê

| Operação | Gestor ativo | Membro ativo | Sem participação |
|---|---|---|---|
| Consultar projeto, tarefas, participantes e progresso | Sim | Sim | Não |
| Editar ou eliminar projeto | Sim | Não | Não |
| Adicionar ou remover membros elegíveis | Sim | Não | Não |
| Criar, editar ou eliminar tarefas | Sim | Sim | Não |
| Alterar estado, prioridade e classificação | Sim | Sim | Não |
| Associar ou retirar responsáveis | Sim | Não | Não |
| Criar ou remover relações entre tarefas | Sim | Sim | Não |
| Adicionar e consultar comentários | Sim | Sim | Não |
| Adicionar, listar e descarregar anexos | Sim | Sim | Não |
| Eliminar anexos | Sim | Apenas os próprios | Não |
| Consultar histórico | Sim | Sim | Não |

O gestor só elimina anexos enquanto conservar participação e conta ativa. A autoria de um ficheiro não conserva acesso após remoção do projeto.

Um participante pode gerir qualquer tarefa do projeto, não apenas as que lhe estão atribuídas. A API verifica autenticação, conta ativa, participação e permissão; esconder botões não substitui autorização.

## Tarefas e classificação

Cada tarefa pertence a um projeto fixo, mantém um UUID e recebe uma chave global estável **`MAT-n`**, sequencial com lacunas permitidas.

| Campo | Valores |
|---|---|
| Estado | Por fazer (`TODO`), Em curso (`IN_PROGRESS`), Concluída (`DONE`) |
| Prioridade | Baixa (`LOW`), Média (`MEDIUM`), Alta (`HIGH`) |
| Tipo | `TASK`, `BUG`, `IMPROVEMENT` |
| Peso opcional | Sem peso ou 1, 2, 3, 5, 8, 13 |
| Motivo de fecho opcional | `COMPLETED`, `CANCELLED`, `DUPLICATE`, `WONT_DO`, apenas em `DONE` |

Uma tarefa nova começa em TODO, prioridade MEDIUM, tipo TASK, sem peso nem responsáveis. Reabrir limpa o motivo de fecho.

Pode haver zero ou vários responsáveis, sempre participantes ativos do mesmo projeto. Apenas o gestor altera atribuições, sem duplicados. Atribuições existentes, mesmo em tarefas concluídas, impedem remover o membro: é necessário retirá-las primeiro.

## Relações e bloqueios

As relações ligam tarefas do mesmo projeto, sem auto-relação:

- **RELATED:** simétrica.
- **BLOCKS:** dirigida; não admite ciclos.
- **DUPLICATES:** dirigida, sem a restrição de aciclicidade de BLOCKS.

Se A bloqueia B, B pode iniciar ou ser editada, mas só pode concluir quando **todos os bloqueadores diretos estiverem DONE**. Não é obrigatório ter responsáveis nem passar por um estado intermédio.

Não é possível reabrir A se algum dependente direto estiver DONE, nem criar um bloqueador não concluído para uma tarefa já concluída. Remover a relação ou eliminar o bloqueador não altera automaticamente estados.

Criar ou remover explicitamente uma relação exige as versões atuais dos dois extremos. Uma criação repetida com versões atuais é idempotente.

## Descrições, templates e detalhe

Descrições e comentários permitem Markdown básico: títulos, listas, negrito, ênfase, citações, código e ligações HTTP/HTTPS. Não são suportados HTML, imagens ou extensões GFM.

Existem três templates fixos, associados aos tipos de tarefa. Mudar o tipo não aplica automaticamente um template; substituir uma descrição não vazia exige confirmação.

Cada tipo pode ser aplicado uma vez por ciclo local de criação/edição. Aplicá-lo desativa o controlo; apagar texto, guardar, recuperar dados ou mudar o layout não o reativa. Cancelar a confirmação não o consome. Uma nova criação após sucesso ou o fecho/reabertura efetiva do editor reinicia o ciclo; este estado não é persistido.

O mesmo detalhe funciona em painel a partir da lista desktop, acima de 960 px, e em página no acesso direto ou móvel. Existem proteções de rascunhos, foco e navegação; a cobertura observada está em [Qualidade e verificação](https://github.com/Fibigor/matriz/wiki/Qualidade-e-verifica%C3%A7%C3%A3o).

## Comentários, anexos e histórico

Comentários exigem texto, com autor e data definidos pelo servidor. Podem ser enviados com anexos numa operação atómica: um ficheiro inválido impede a gravação do conjunto.

São permitidos **5 anexos diretos por tarefa e, independentemente, 5 por comentário**, cada um entre 1 byte e **4 MiB**. Formatos: PNG, JPEG, GIF, WebP, PDF, TXT e Markdown, sujeitos a validação limitada de extensão, MIME e conteúdo. Isso não constitui antivírus ou certificação de PDF.

Não existe edição/eliminação isolada de comentários nem upload posterior para um comentário existente. Os anexos podem ser removidos segundo as permissões da tabela.

O histórico apresenta autor, data e alterações tipadas. Não existe API para o editar; não são guardadas cópias integrais dos títulos, descrições ou textos dos comentários. Eliminar uma tarefa remove a sua história; não é uma garantia de retenção perpétua.

## Progresso, validação e consistência

O progresso é a proporção de tarefas DONE, arredondada ao inteiro com meios para cima. Duas concluídas em cinco dão 40%; sem tarefas, 0% e “Sem tarefas”.

Todos os motivos de fecho contam como concluído. O peso não pondera o progresso. Filtros e paginação alteram os resultados apresentados, não os agregados globais.

| Campo | Limite em pontos de código Unicode |
|---|---|
| Nome do projeto | 1–120 após remover espaços nas extremidades |
| Título da tarefa | 1–200 após remover espaços nas extremidades |
| Descrição | Até 2 000 |
| Comentário | 1–2 000 após remover espaços nas extremidades |

Nomes e títulos repetidos são permitidos. Edições usam controlo de versão; conflito não sobrepõe silenciosamente dados. Eliminações exigem confirmação na interface e removem dependentes atomicamente. Uma falha de transporte pode deixar resultado incerto: não há repetição automática de escritas.

## Fora do âmbito

Continuam excluídos recuperação de palavra-passe, envio/confirmação de email, notificações, @mentions, Defcon/Goal, sprints, integrações externas, transferência de tarefas entre projetos e relatórios avançados. Produção está diferida; registo e restantes funcionalidades são académicos.

Fontes: [requisitos em vigor](https://github.com/Fibigor/matriz/blob/main/docs/requirements.md), [User Stories](https://github.com/Fibigor/matriz/blob/main/docs/user-stories.md), [restrições](https://github.com/Fibigor/matriz/blob/main/docs/constraints.md) e [OpenAPI](https://github.com/Fibigor/matriz/blob/main/openapi.yaml).