# To-Do API — Ciclo Completo Java + DevOps

API REST de tarefas (CRUD) construída do zero até a nuvem: banco de dados real, containerização, testes automatizados, CI/CD e deploy.

## Objetivo

Projeto de estudo com foco no fluxo completo de desenvolvimento e entrega de uma aplicação Java: da estrutura inicial do repositório ao deploy em nuvem, passando por PostgreSQL, Docker, GitHub Actions e Jenkins. O CRUD é simples de propósito — o aprendizado está no caminho inteiro.

## Stack

| Área | Tecnologia |
|---|---|
| Linguagem | Java 17+ |
| Framework | Spring Boot (Maven) |
| Banco de dados | PostgreSQL |
| Containers | Docker e Docker Compose |
| Versionamento | Git e GitHub |
| CI | GitHub Actions |
| CI/CD local | Jenkins |
| Deploy | Render |

## Progresso geral

`█░░░░░░░░░░░░░░░░░░░` **6%** — 7/113 subtarefas concluídas

**Próximo passo:** item 1.2 — clone do repositório.

| Fase | Progresso | % |
|---|---|---|
| FASE 1: GitHub e Setup Inicial do Repositório | 7/12 | 58% |
| FASE 2: Esqueleto Java (Spring Initializr) e Estrutura de Pastas | 0/18 | 0% |
| FASE 3: Banco de Dados PostgreSQL com Docker | 0/8 | 0% |
| FASE 4: CRUD em Java | 0/25 | 0% |
| FASE 5: Testes Unitários | 0/7 | 0% |
| FASE 6: Containerização da API Java (Docker) | 0/8 | 0% |
| FASE 7: Deploy na Nuvem com Render | 0/17 | 0% |
| FASE 8: CI com GitHub Actions | 0/5 | 0% |
| FASE 9: CI/CD com Jenkins Local | 0/13 | 0% |

## Checklist do projeto

<details>
<summary><strong>FASE 1: GitHub e Setup Inicial do Repositório</strong> — 58%</summary>

- [x] **1.1 Repositório no GitHub**
  - [x] Conta GitHub
  - [x] Novo repositório
  - [x] Nome `todo-api-java`
  - [x] Visibilidade pública
  - [x] README na raiz
  - [x] `.gitignore` para Java
  - [x] Repositório criado
- [ ] **1.2 Clone do repositório**
  - [ ] URL HTTPS do repositório
  - [ ] Terminal de trabalho
  - [ ] Pasta local de projetos
  - [ ] Clone via Git
  - [ ] Pasta `todo-api-java` local

</details>

<details>
<summary><strong>FASE 2: Esqueleto Java (Spring Initializr) e Estrutura de Pastas</strong> — 0%</summary>

- [ ] **2.1 Projeto no Spring Initializr**
  - [ ] Spring Initializr
  - [ ] Build Maven
  - [ ] Linguagem Java
  - [ ] Spring Boot estável
  - [ ] Metadados: `br.com.todo` / `todo-api` / Jar / Java 17–21
  - [ ] Dependências: Spring Web, Spring Data JPA, PostgreSQL Driver, Validation
  - [ ] Pacote inicial do projeto
- [ ] **2.2 Arquivos no repositório clonado**
  - [ ] Estrutura inicial (`src`, `pom.xml`, `mvnw`, `mvnw.cmd`, `.mvn`) na pasta `todo-api-java`
- [ ] **2.3 Projeto no IntelliJ IDEA**
  - [ ] Pasta `todo-api-java` aberta na IDE
  - [ ] Dependências Maven baixadas
- [ ] **2.4 Pacotes do projeto**
  - [ ] Pacote base `src/main/java/br/com/todo`
  - [ ] Pacotes internos do projeto
  - [ ] Pacote `model` (entidades)
  - [ ] Pacote `repository` (acesso ao banco)
  - [ ] Pacote `service` (regras de negócio)
  - [ ] Pacote `controller` (rotas da API)
  - [ ] Pacote de testes `src/test/java/br/com/todo`
- [ ] **2.5 Primeiro commit e push**
  - [ ] Setup inicial versionado na branch `main`

</details>

<details>
<summary><strong>FASE 3: Banco de Dados PostgreSQL com Docker</strong> — 0%</summary>

- [ ] **3.1 Arquivo `docker-compose.yml`**
  - [ ] Arquivo na raiz do projeto
  - [ ] Serviço `postgres` (`postgres:16-alpine`, banco `todo_db`, porta 5432, volume de dados)
- [ ] **3.2 Banco local no Docker**
  - [ ] Docker Desktop ativo
  - [ ] Container do PostgreSQL no ar
  - [ ] Container `todo-postgres` validado
- [ ] **3.3 Configuração `application.properties`**
  - [ ] Arquivo `src/main/resources/application.properties`
  - [ ] Datasource por variáveis de ambiente, com valores padrão locais
- [ ] **3.4 Git Checkpoint**
  - [ ] Compose e datasource versionados

</details>

<details>
<summary><strong>FASE 4: CRUD em Java</strong> — 0%</summary>

- [ ] **4.1 Entidade `Task` (`model/Task.java`)**
  - [ ] Classe `Task` no pacote `model`
  - [ ] Anotações `@Entity` e `@Table(name = "tasks")`
  - [ ] Atributos `id`, `titulo` e `concluida`
  - [ ] Construtores, getters e setters
- [ ] **4.2 Interface `TaskRepository` (`repository/TaskRepository.java`)**
  - [ ] Interface no pacote `repository`
  - [ ] Herança de `JpaRepository<Task, Long>`
- [ ] **4.3 Classe `TaskService` (`service/TaskService.java`)**
  - [ ] Classe no pacote `service`
  - [ ] Anotação `@Service`
  - [ ] Injeção do `TaskRepository` via construtor
  - [ ] Métodos `listarTodas`, `criar`, `atualizar` e `deletar`
- [ ] **4.4 Classe `TaskController` (`controller/TaskController.java`)**
  - [ ] Classe no pacote `controller`
  - [ ] Anotações `@RestController` e `@RequestMapping("/tasks")`
  - [ ] Injeção do `TaskService` via construtor
  - [ ] Endpoints do CRUD
  - [ ] Endpoint GET de listagem
  - [ ] Endpoint POST de criação
  - [ ] Endpoint PUT de atualização
  - [ ] Endpoint DELETE de remoção
- [ ] **4.5 API local testada**
  - [ ] Aplicação em execução local
  - [ ] Testes via Postman/Insomnia
  - [ ] POST `/tasks` validado
  - [ ] GET `/tasks` validado
  - [ ] PUT `/tasks/1` validado
  - [ ] DELETE `/tasks/1` validado
- [ ] **4.6 Git Checkpoint**
  - [ ] CRUD completo versionado

</details>

<details>
<summary><strong>FASE 5: Testes Unitários</strong> — 0%</summary>

- [ ] **5.1 Classe de teste `TaskServiceTest`**
  - [ ] Classe em `src/test/java/br/com/todo/service`
  - [ ] Extensão do Mockito
  - [ ] Mocks do repository e injeção no service
  - [ ] Testes `deveListarTodasAsTarefas()` e `deveCriarTarefaComSucesso()`
- [ ] **5.2 Testes via Maven**
  - [ ] Suíte de testes executada
  - [ ] `BUILD SUCCESS`
- [ ] **5.3 Git Checkpoint**
  - [ ] Testes unitários versionados

</details>

<details>
<summary><strong>FASE 6: Containerização da API Java (Docker)</strong> — 0%</summary>

- [ ] **6.1 `Dockerfile` multi-stage**
  - [ ] Arquivo `Dockerfile` na raiz
  - [ ] Build Maven e runtime JRE em estágios separados
  - [ ] Versão do Java alinhada ao projeto
- [ ] **6.2 Serviço da API no `docker-compose.yml`**
  - [ ] Serviço `api` conectado ao `postgres`
- [ ] **6.3 Stack completa no Docker**
  - [ ] Porta 8080 livre
  - [ ] API e banco em containers
  - [ ] GET `/tasks` respondendo via Docker
- [ ] **6.4 Git Checkpoint**
  - [ ] Dockerfile e compose versionados

</details>

<details>
<summary><strong>FASE 7: Deploy na Nuvem com Render</strong> — 0%</summary>

- [ ] **7.1 Banco de dados no Render**
  - [ ] Conta Render
  - [ ] Serviço PostgreSQL
  - [ ] Banco `todo-db-render` (plano Free)
  - [ ] Banco provisionado
  - [ ] Credenciais do banco registradas
- [ ] **7.2 Web Service da API no Render**
  - [ ] Web Service
  - [ ] Repositório `todo-api-java` conectado
  - [ ] Nome `todo-api-render`
  - [ ] Ambiente Docker
  - [ ] Plano Free
  - [ ] Variáveis de ambiente do serviço
  - [ ] `SPRING_DATASOURCE_URL` em formato JDBC
  - [ ] `SPRING_DATASOURCE_USERNAME`
  - [ ] `SPRING_DATASOURCE_PASSWORD`
  - [ ] Primeiro deploy concluído
- [ ] **7.3 API pública validada**
  - [ ] URL pública do Render
  - [ ] POST e GET `/tasks` na nuvem

</details>

<details>
<summary><strong>FASE 8: CI com GitHub Actions</strong> — 0%</summary>

- [ ] **8.1 Workflow de CI**
  - [ ] Estrutura `.github/workflows`
  - [ ] Arquivo `ci.yml`
  - [ ] Pipeline de build e testes em push e pull request
- [ ] **8.2 Pipeline verde**
  - [ ] Workflow versionado
  - [ ] Execução verde na aba Actions

</details>

<details>
<summary><strong>FASE 9: CI/CD com Jenkins Local</strong> — 0%</summary>

- [ ] **9.1 `Jenkinsfile` na raiz**
  - [ ] Arquivo `Jenkinsfile`
  - [ ] Pipeline declarativa (Checkout, Build, Test)
- [ ] **9.2 Jenkins local via Docker**
  - [ ] Container `jenkins-local` na porta 8081
- [ ] **9.3 Jenkins configurado**
  - [ ] Senha inicial do Jenkins
  - [ ] Plugins sugeridos instalados
  - [ ] Usuário admin do painel
- [ ] **9.4 Job da pipeline**
  - [ ] Job `todo-api-pipeline`
  - [ ] Definição `Pipeline script from SCM`
  - [ ] SCM Git com a URL do repositório
  - [ ] Branch `*/main`
  - [ ] Script Path `Jenkinsfile`
  - [ ] Primeira execução da pipeline
- [ ] **9.5 Git Checkpoint final**
  - [ ] `Jenkinsfile` versionado

</details>

## Endpoints planejados

| Método | Rota | Descrição |
|---|---|---|
| GET | `/tasks` | Lista as tarefas |
| POST | `/tasks` | Cria uma tarefa |
| PUT | `/tasks/{id}` | Atualiza uma tarefa |
| DELETE | `/tasks/{id}` | Remove uma tarefa |

## Acompanhamento

O progresso deste projeto segue o estilo Redmine: fases, itens e subitens em árvore, com a porcentagem de conclusão subindo em cascata conforme cada etapa é concluída. Este README é atualizado ao longo do desenvolvimento.
