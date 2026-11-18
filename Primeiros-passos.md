# Primeiros passos

Esta página explica como experimentar a Matriz e executar a aplicação localmente, preservando a configuração e os dados existentes.

## Experimentar a demonstração

[Abrir a Matriz no Render](https://matriz-demo-h27u.onrender.com/).

Este é o endereço documentado no repositório; a disponibilidade e a versão servida não foram reconfirmadas nesta atualização. O serviço gratuito pode suspender-se após inatividade. A expiração da base gratuita está registada para **2 de dezembro de 2026**, informação a reconfirmar nas [condições do Render Free](https://render.com/docs/free).

Usar apenas dados fictícios, nunca informação pessoal, confidencial ou credenciais reutilizadas. Os dados de demonstração são partilhados e descartáveis: outros visitantes podem alterá-los ou eliminá-los de acordo com as permissões da aplicação.

## Criar conta e iniciar sessão

No login, escolher **Criar conta**. Indicar nome, email, palavra-passe e confirmação.

O registo é exclusivamente académico: a conta fica ativa sem confirmação por email. Após sucesso, a aplicação regressa ao login com a mensagem **“Conta criada. Inicie sessão.”**, sem iniciar sessão automaticamente nem transportar a palavra-passe para o login.

A palavra-passe de registo exige um mínimo de 6 caracteres; não são impostas regras de composição. A confirmação é local ao formulário. Não existe recuperação de palavra-passe.

Depois de iniciar sessão explicitamente, a conta nova não tem projetos ou participações herdados, mas pode criar projetos. Uma conta ativa não constitui prova de posse do email.

O registo tem um limite independente do login: **5 pedidos por endereço remoto observado em 15 minutos**, após CSRF válido. Um proxy pode agregar visitantes; não se promete o endereço real de cada visitante. O limite é mantido em memória por instância e reinicia com o serviço.

## Executar com Docker Compose

Pré-requisitos: Git, Docker com Compose e portas locais disponíveis.

```powershell
git clone https://github.com/Fibigor/matriz.git
Set-Location matriz
```

Se já existe um checkout, usar a respetiva pasta em vez de clonar novamente.

Na raiz, preparar a configuração **apenas se `.env` ainda não existir**:

```powershell
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item .env.example .env
}
docker compose -p matriz-ficha3 --env-file .env config --quiet
```

O exemplo contém configuração fictícia local. `POSTGRES_PASSWORD` deve ter valor: é usado pela base de dados e pela aplicação. Definir apenas `DATABASE_PASSWORD` não satisfaz a variável exigida pelo serviço PostgreSQL.

`config --quiet` valida sem iniciar serviços nem mostrar a configuração expandida. Após validação sem erros:

```powershell
docker compose -p matriz-ficha3 --env-file .env up --build -d
```

Abrir **http://localhost:8080**.

| Serviço | Endereço por omissão |
|---|---|
| Aplicação e API | `http://localhost:8080` |
| PostgreSQL | `127.0.0.1:55432` |

As portas do host são publicadas apenas em loopback por omissão. O build inclui a interface React no JAR: não é necessário iniciar Vite nesta configuração.

## Dados e configuração

Flyway aplica as migrations V1–V4 e o volume conserva os dados. Não editar migrations já aplicadas.

O seed fictício é opt-in, com `DEMO_ENABLED=true`, e não reinicializa dados nem redefine credenciais existentes. O [guia de desenvolvimento](https://github.com/Fibigor/matriz/blob/main/docs/development.md) descreve as contas e os projetos de demonstração sem substituir o registo académico.

Não versionar, divulgar ou substituir um `.env` existente. Num volume inicializado, alterar a variável de configuração não altera a palavra-passe guardada no PostgreSQL. **Não apagar o volume para resolver um problema de configuração.**

Para parar e retomar os contentores existentes sem eliminar dados:

```powershell
docker compose -p matriz-ficha3 stop
docker compose -p matriz-ficha3 start
```

Não usar `docker compose down -v`: remove os dados persistidos.

## Desenvolvimento e utilização

Para execução direta, os pré-requisitos documentados são Java 21, Maven 3.9+, Node 22.12+, npm e Docker para PostgreSQL/Testcontainers. Os comandos de backend, Vite, testes e observabilidade estão no [guia de desenvolvimento](https://github.com/Fibigor/matriz/blob/main/docs/development.md).

Após login, criar um projeto, adicionar tarefas e consultar o progresso. Para colaborar, o gestor adiciona uma conta ativa pelo email completo conhecido.

Consultar [Funcionalidades e permissões](https://github.com/Fibigor/matriz/wiki/Funcionalidades-e-permiss%C3%B5es) antes de explorar atribuições, bloqueios, anexos e eliminações.