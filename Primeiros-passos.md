<html>
<body>
<!--StartFragment-->
<div style="font-family: &#x22;Segoe UI&#x22;, -apple-system, BlinkMacSystemFont, &#x22;Noto Sans&#x22;, Helvetica, Arial, sans-serif; font-size: 16px; line-height: 1.5; color: #1f2328; word-wrap: break-word;"><p style="margin: 0 0 16px;">Esta página explica como experimentar a Matriz, executar a aplicação localmente e preservar os dados de demonstração.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Experimentar a demonstração</h2>
<p style="margin: 0 0 16px;">O endereço documentado da demonstração temporária é:</p>
<p style="margin: 0 0 16px;"><strong style="font-weight: 600;"><a href="https://matriz-demo-h27u.onrender.com" style="color: #0969da; text-decoration: underline;">Abrir a Matriz</a></strong></p>
<p style="margin: 0 0 16px;">As contas de demonstração estão descritas no <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md" style="color: #0969da; text-decoration: underline;">README</a>. São contas fictícias e públicas, destinadas exclusivamente a este ambiente.</p>
<p style="margin: 0 0 16px;">Não introduzas dados pessoais, informação confidencial ou credenciais reais. Os visitantes utilizam os mesmos dados e podem alterá-los ou eliminá-los através das funcionalidades disponíveis.</p>
<p style="margin: 0 0 16px;">O serviço gratuito pode suspender-se após um período de inatividade. A base de dados atual está documentada para expirar em <strong style="font-weight: 600;">2 de dezembro de 2026</strong>; depois dessa data, a demonstração poderá deixar de estar disponível.</p>
<p style="margin: 0 0 16px;">A expiração da infraestrutura não representa uma política de retenção da aplicação.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Executar com Docker Compose</h2>
<h3 style="font-size: 1.25em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328;">Pré-requisitos</h3>
<p style="margin: 0 0 16px;">Para executar a aplicação completa, é necessário Docker com suporte a Compose e portas locais disponíveis:</p>

Serviço | Endereço local
-- | --
Aplicação | http://localhost:8080
PostgreSQL | 127.0.0.1:55432


<p style="margin: 0 0 16px;">Em PowerShell, na raiz do repositório, cria o ficheiro de configuração <strong style="font-weight: 600;">apenas se ainda não existir</strong>:</p>
<p style="margin: 0 0 16px;">PowerShell</p>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px; margin: 0 0 16px; overflow: auto; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; line-height: 1.45; color: #1f2328;"><code>if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item .env.example .env
}
docker compose -p matriz-ficha3 --env-file .env config --quiet

</code></pre>
<p style="margin: 0 0 16px;">O comando <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">config --quiet</code> valida a configuração sem iniciar serviços nem apresentar os valores das variáveis.</p>
<p style="margin: 0 0 16px;">Se terminar sem erros, inicia a aplicação:</p>
<p style="margin: 0 0 16px;">PowerShell</p>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px; margin: 0 0 16px; overflow: auto; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; line-height: 1.45; color: #1f2328;"><code>docker compose -p matriz-ficha3 --env-file .env up --build -d

</code></pre>
<p style="margin: 0 0 16px;">Abre <strong style="font-weight: 600;"><code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">http://localhost:8080</code></strong>.</p>
<p style="margin: 0 0 16px;">O build inclui a interface React no JAR da aplicação. Não é necessário iniciar Vite para utilizar esta configuração.</p>
<h3 style="font-size: 1.25em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328;">Dados iniciais</h3>
<p style="margin: 0 0 16px;">O seed de demonstração é ativado por <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">DEMO_ENABLED=true</code>. Disponibiliza contas e projetos fictícios sem reinicializar os dados ou redefinir palavras-passe em arranques seguintes.</p>
<p style="margin: 0 0 16px;">As migrations Flyway são aplicadas automaticamente. O volume Docker conserva a base de dados entre arranques.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Cuidados com a configuração</h2>
<p style="margin: 0 0 16px;">O ficheiro <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">.env</code> não deve ser versionado nem partilhado. Não substituas um ficheiro existente pelo exemplo.</p>
<p style="margin: 0 0 16px;">Se o Compose indicar que <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">POSTGRES_PASSWORD</code> está em falta, verifica a configuração local seguindo o README. Definir apenas <code style="background-color: #eff1f3; padding: 0.2em 0.4em; border-radius: 6px; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; color: #1f2328;">DATABASE_PASSWORD</code> não resolve a variável exigida pelo serviço PostgreSQL.</p>
<p style="margin: 0 0 16px;">Num volume já inicializado, alterar a variável de configuração não altera a palavra-passe guardada na base de dados. <strong style="font-weight: 600;">Não apagues o volume para resolver um problema de configuração.</strong></p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Parar e retomar</h2>
<p style="margin: 0 0 16px;">Para parar os serviços sem apagar os dados:</p>
<p style="margin: 0 0 16px;">PowerShell</p>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px; margin: 0 0 16px; overflow: auto; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; line-height: 1.45; color: #1f2328;"><code>docker compose -p matriz-ficha3 stop

</code></pre>
<p style="margin: 0 0 16px;">Para voltar a iniciá-los:</p>
<p style="margin: 0 0 16px;">PowerShell</p>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px; margin: 0 0 16px; overflow: auto; font-family: ui-monospace, SFMono-Regular, &#x22;SF Mono&#x22;, Menlo, Consolas, &#x22;Liberation Mono&#x22;, monospace; font-size: 85%; line-height: 1.45; color: #1f2328;"><code>docker compose -p matriz-ficha3 start

</code></pre>
<p style="margin: 0 0 16px;">Evita comandos de remoção de volumes: eliminam a base de dados persistida.</p>
<h2 style="font-size: 1.5em; font-weight: 600; margin: 24px 0 16px; line-height: 1.25; color: #1f2328; border-bottom: 1px solid #d1d9e0b3; padding-bottom: 0.3em;">Desenvolvimento e próximos passos</h2>
<p style="margin: 0 0 16px;">Para desenvolvimento fora dos contentores, o projeto documenta Java 21, Maven 3.9+, Node 22.12+ e npm. O <a href="https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md" style="color: #0969da; text-decoration: underline;">README</a> contém os comandos para executar backend e Vite separadamente e explica as variáveis necessárias.</p>
<p style="margin: 0 0 16px;">Depois de iniciares sessão, experimenta criar um projeto, adicionar uma tarefa, alterar o estado e consultar o progresso. Para perceber quem pode executar cada operação, consulta Funcionalidades e permissões.</p></div>
<!--EndFragment-->
</body>
</html>Esta página explica como experimentar a Matriz, executar a aplicação localmente e preservar os dados de demonstração.


## Experimentar a demonstração


O endereço documentado da demonstração temporária é:


**[[Abrir a Matriz](https://matriz-demo-h27u.onrender.com/)](https://matriz-demo-h27u.onrender.com)**


As contas de demonstração estão descritas no [[README](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md). São contas fictícias e públicas, destinadas exclusivamente a este ambiente.


Não introduzas dados pessoais, informação confidencial ou credenciais reais. Os visitantes utilizam os mesmos dados e podem alterá-los ou eliminá-los através das funcionalidades disponíveis.

O serviço gratuito pode suspender-se após um período de inatividade. A base de dados atual está documentada para expirar em **2 de dezembro de 2026**; depois dessa data, a demonstração poderá deixar de estar disponível.


A expiração da infraestrutura não representa uma política de retenção da aplicação.


## Executar com Docker Compose


### Pré-requisitos


Para executar a aplicação completa, é necessário Docker com suporte a Compose e portas locais disponíveis:




















| Serviço | Endereço local |
| --- | --- |
| Aplicação | `http://localhost:8080` |
| PostgreSQL | `127.0.0.1:55432` |



Em PowerShell, na raiz do repositório, cria o ficheiro de configuração **apenas se ainda não existir**:


PowerShell






```
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item .env.example .env
}
docker compose -p matriz-ficha3 --env-file .env config --quiet

```





O comando `config --quiet` valida a configuração sem iniciar serviços nem apresentar os valores das variáveis.


Se terminar sem erros, inicia a aplicação:


PowerShell






```
docker compose -p matriz-ficha3 --env-file .env up --build -d

```





Abre **`http://localhost:8080`**.


O build inclui a interface React no JAR da aplicação. Não é necessário iniciar Vite para utilizar esta configuração.


### Dados iniciais


O seed de demonstração é ativado por `DEMO_ENABLED=true`. Disponibiliza contas e projetos fictícios sem reinicializar os dados ou redefinir palavras-passe em arranques seguintes.


As migrations Flyway são aplicadas automaticamente. O volume Docker conserva a base de dados entre arranques.


## Cuidados com a configuração


O ficheiro `.env` não deve ser versionado nem partilhado. Não substituas um ficheiro existente pelo exemplo.


Se o Compose indicar que `POSTGRES_PASSWORD` está em falta, verifica a configuração local seguindo o README. Definir apenas `DATABASE_PASSWORD` não resolve a variável exigida pelo serviço PostgreSQL.


Num volume já inicializado, alterar a variável de configuração não altera a palavra-passe guardada na base de dados. **Não apagues o volume para resolver um problema de configuração.**


## Parar e retomar


Para parar os serviços sem apagar os dados:


PowerShell






```
docker compose -p matriz-ficha3 stop

```





Para voltar a iniciá-los:


PowerShell






```
docker compose -p matriz-ficha3 start

```





Evita comandos de remoção de volumes: eliminam a base de dados persistida.


## Desenvolvimento e próximos passos


Para desenvolvimento fora dos contentores, o projeto documenta Java 21, Maven 3.9+, Node 22.12+ e npm. O [[README](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md)](https://github.com/Fibigor/matriz-ai-powered/blob/main/README.md) contém os comandos para executar backend e Vite separadamente e explica as variáveis necessárias.


Depois de iniciares sessão, experimenta criar um projeto, adicionar uma tarefa, alterar o estado e consultar o progresso. Para perceber quem pode executar cada operação, consulta Funcionalidades e permissões.