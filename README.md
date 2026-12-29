# 🌳 Projeto: To-Do API (Java + Spring Boot + PostgreSQL + Docker + CI/CD + Render)

> **Acompanhamento estilo Redmine:** este README é o espelho público do acompanhamento do projeto — tarefa e subtarefa em árvore, com as porcentagens andando conforme o projeto avança. Ele será atualizado a cada etapa concluída. O quadro de tarefas (issues e sub-issues) fica no GitHub Projects deste repositório: <!-- LINK-PROJECTS -->_(link do Projects entra aqui assim que o projeto for criado)_<!-- /LINK-PROJECTS -->

## Objetivo

Um CRUD simples de tarefas para focar no aprendizado do fluxo completo (banco real, containerização, CI/CD e deploy) — do zero até a nuvem.

## Stack

Java 17+, Spring Boot (Maven), PostgreSQL, Docker, Docker Compose, Git/GitHub, GitHub Actions, Jenkins e Render.

## 📊 Progresso geral

`░░░░░░░░░░░░░░░░░░░░` **0%** — 0/113 subtarefas concluídas

**Próximo passo:** Fase 1, item 1.1 — Criar o repositório no GitHub.

| Fase | Progresso | % |
|---|---|---|
| FASE 1: GitHub e Setup Inicial do Repositório | 0/12 | 0% |
| FASE 2: Gerar o Esqueleto Java (Spring Initializr) e Estrutura de Pastas | 0/18 | 0% |
| FASE 3: Subir o Banco de Dados PostgreSQL com Docker | 0/8 | 0% |
| FASE 4: Programar o CRUD em Java | 0/25 | 0% |
| FASE 5: Testes Unitários (Obrigatório para o CI/CD) | 0/7 | 0% |
| FASE 6: Containerizar a API Java (Docker) | 0/8 | 0% |
| FASE 7: Deploy na Nuvem com Render | 0/17 | 0% |
| FASE 8: CI com GitHub Actions | 0/5 | 0% |
| FASE 9: CI/CD com Jenkins Local | 0/13 | 0% |

## ✅ Checklist completo

<details>
<summary><strong>FASE 1: GitHub e Setup Inicial do Repositório</strong> — 0%</summary>

- [ ] **1.1 Criar o repositório no GitHub**
  - [ ] Acesse `github.com` e faça login na sua conta.
  - [ ] Clique no botão verde **New** (ou ícone `+` → *New repository*).
  - [ ] Nome do repositório: `todo-api-java`.
  - [ ] Visibilidade: **Public** (facilita na hora de conectar com Render e Jenkins depois).
  - [ ] Marque **Add a README file**.
  - [ ] Em **Add .gitignore**, digite e selecione `Java`.
  - [ ] Clique em **Create repository**.
- [ ] **1.2 Baixar (clonar) o repositório para o seu PC via Git**
  - [ ] Na página do repositório criado, clique no botão verde `<> Code` e copie a URL HTTPS (ex: `https://github.com/DiegoVBPinho/todo-api-java.git`).
  - [ ] Abra o terminal (PowerShell, Git Bash ou terminal do WSL).
  - [ ] Navegue até a pasta onde você guarda projetos (ex: `cd Documents`).
  - [ ] Execute o comando para clonar: `git clone https://github.com/SEU_USUARIO/todo-api-java.git`
  - [ ] Entre na pasta criada: `cd todo-api-java`

</details>

<details>
<summary><strong>FASE 2: Gerar o Esqueleto Java (Spring Initializr) e Estrutura de Pastas</strong> — 0%</summary>

- [ ] **2.1 Criar o projeto no Spring Initializr**
  - [ ] Acesse `start.spring.io`.
  - [ ] Em **Project**, selecione `Maven`.
  - [ ] Em **Language**, selecione `Java`.
  - [ ] Em **Spring Boot**, deixe a versão estável marcada (sem `SNAPSHOT` ou `M1`).
  - [ ] Em **Project Metadata**: Group `br.com.todo`, Artifact `todo-api`, Name `todo-api`, Package name `br.com.todo`, Packaging `Jar`, Java `17` (ou `21`, a que você tiver instalada no PC).
  - [ ] Em **Dependencies** (botão *ADD DEPENDENCIES*), adicione as 4: `Spring Web`, `Spring Data JPA`, `PostgreSQL Driver`, `Validation`.
  - [ ] Clique em **GENERATE** (vai baixar um `.zip`).
- [ ] **2.2 Colocar os arquivos dentro do repositório clonado**
  - [ ] Extraia o conteúdo do `.zip` e copie tudo (`src`, `pom.xml`, `mvnw`, `mvnw.cmd`, `.mvn`) para dentro da pasta `todo-api-java` que você clonou na Fase 1.
- [ ] **2.3 Abrir no IntelliJ IDEA**
  - [ ] Abra o IntelliJ IDEA → **Open** → selecione a pasta `todo-api-java`.
  - [ ] Aguarde o Maven baixar as dependências no canto inferior direito (barra de progresso).
- [ ] **2.4 Criar a árvore de pastas (packages) do projeto**
  - [ ] No IntelliJ, vá em `src/main/java/br/com/todo`.
  - [ ] Clique com o botão direito em `br.com.todo` → **New → Package** e crie cada uma das pastas abaixo:
  - [ ] `model` (onde ficam as entidades/tabelas)
  - [ ] `repository` (onde fica a ponte com o banco de dados)
  - [ ] `service` (onde fica a lógica/regra de negócio)
  - [ ] `controller` (onde ficam as rotas GET, POST, PUT, DELETE)
  - [ ] Verifique a pasta de testes em `src/test/java/br/com/todo`: ela já existe e vai guardar os seus testes unitários.
- [ ] **2.5 Primeiro Commit e Push (Git)**
  - [ ] No terminal do IntelliJ, rode:
    ```bash
    git status
    git add .
    git commit -m "chore: setup inicial spring boot e estrutura de pacotes"
    git push origin main
    ```

</details>

<details>
<summary><strong>FASE 3: Subir o Banco de Dados PostgreSQL com Docker</strong> — 0%</summary>

- [ ] **3.1 Criar o arquivo `docker-compose.yml`**
  - [ ] Na **raiz** do projeto (mesmo nível do `pom.xml`), clique com o botão direito → **New → File** → nome: `docker-compose.yml`.
  - [ ] Cole o conteúdo abaixo:
    ```yaml
    services:
      postgres:
        image: postgres:16-alpine
        container_name: todo-postgres
        environment:
          POSTGRES_DB: todo_db
          POSTGRES_USER: admin
          POSTGRES_PASSWORD: password123
        ports:
          - "5432:5432"
        volumes:
          - postgres_data:/var/lib/postgresql/data

    volumes:
      postgres_data:
    ```
- [ ] **3.2 Subir o banco local**
  - [ ] Certifique-se de que o **Docker Desktop** está aberto no Windows.
  - [ ] No terminal, rode: `docker compose up -d`
  - [ ] Confirme se subiu rodando `docker ps` (deve aparecer `todo-postgres` com status *Up*).
- [ ] **3.3 Configurar o `application.properties`**
  - [ ] Abra `src/main/resources/application.properties`.
  - [ ] Cole as configurações usando variáveis de ambiente com valores padrão (assim funciona local e no Render depois):
    ```properties
    spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/todo_db}
    spring.datasource.username=${SPRING_DATASOURCE_USERNAME:admin}
    spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:password123}
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true
    ```
- [ ] **3.4 Git Checkpoint**
  - [ ] Rode no terminal:
    ```bash
    git add docker-compose.yml src/main/resources/application.properties
    git commit -m "chore: adiciona docker-compose do postgres e configuracao datasource"
    git push origin main
    ```

</details>

<details>
<summary><strong>FASE 4: Programar o CRUD em Java</strong> — 0%</summary>

- [ ] **4.1 Criar a classe `Task` (`model/Task.java`)**
  - [ ] Clique com botão direito no pacote `model` → **New → Java Class** → `Task`.
  - [ ] Adicione as anotações `@Entity` e `@Table(name = "tasks")`.
  - [ ] Atributos: `id` (`Long`, `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)`), `titulo` (`String`, `@NotBlank(message = "Título é obrigatório")`), `concluida` (`boolean`, padrão `false`).
  - [ ] Crie o construtor vazio, o construtor com `titulo`, e os **Getters e Setters** (no IntelliJ: `Alt + Insert` → *Getter and Setter*).
- [ ] **4.2 Criar a interface `TaskRepository` (`repository/TaskRepository.java`)**
  - [ ] Botão direito em `repository` → **New → Java Class** → selecione **Interface** → `TaskRepository`.
  - [ ] Faça ela estender `JpaRepository<Task, Long>`:
    ```java
    public interface TaskRepository extends JpaRepository<Task, Long> {
    }
    ```
- [ ] **4.3 Criar a classe `TaskService` (`service/TaskService.java`)**
  - [ ] Botão direito em `service` → **New → Java Class** → `TaskService`.
  - [ ] Anote com `@Service`.
  - [ ] Injete o `TaskRepository` via construtor.
  - [ ] Crie os métodos: `listarTodas()`, `criar(Task task)`, `atualizar(Long id, Task taskAtualizada)` e `deletar(Long id)`.
- [ ] **4.4 Criar a classe `TaskController` (`controller/TaskController.java`)**
  - [ ] Botão direito em `controller` → **New → Java Class** → `TaskController`.
  - [ ] Anote com `@RestController` e `@RequestMapping("/tasks")`.
  - [ ] Injete o `TaskService` via construtor.
  - [ ] Crie os endpoints:
  - [ ] `@GetMapping` → chama `listarTodas()`
  - [ ] `@PostMapping` → recebe `@Valid @RequestBody Task task` e chama `criar(task)`
  - [ ] `@PutMapping("/{id}")` → recebe `@PathVariable Long id` e `@Valid @RequestBody Task task` e chama `atualizar(id, task)`
  - [ ] `@DeleteMapping("/{id}")` → recebe `@PathVariable Long id` e chama `deletar(id)`
- [ ] **4.5 Testar a API rodando local**
  - [ ] Clique no botão **Play** (verde) na classe `TodoApiApplication.java`.
  - [ ] Abra o Postman ou Insomnia e teste:
  - [ ] `POST http://localhost:8080/tasks` com Body JSON: `{"titulo": "Aprender Docker", "concluida": false}`
  - [ ] `GET http://localhost:8080/tasks` (deve retornar a tarefa salva com `id: 1`).
  - [ ] `PUT http://localhost:8080/tasks/1` com Body JSON: `{"titulo": "Aprender Docker", "concluida": true}`
  - [ ] `DELETE http://localhost:8080/tasks/1`
- [ ] **4.6 Git Checkpoint**
  - [ ] Rode:
    ```bash
    git add src/
    git commit -m "feat: implementa CRUD completo de tarefas"
    git push origin main
    ```

</details>

<details>
<summary><strong>FASE 5: Testes Unitários (Obrigatório para o CI/CD)</strong> — 0%</summary>

- [ ] **5.1 Criar a classe de teste `TaskServiceTest`**
  - [ ] No pacote `src/test/java/br/com/todo`, crie o pacote `service` e dentro dele a classe `TaskServiceTest`.
  - [ ] Anote com `@ExtendWith(MockitoExtension.class)`.
  - [ ] Use `@Mock private TaskRepository repository;` e `@InjectMocks private TaskService service;`.
  - [ ] Escreva 2 testes simples: `deveListarTodasAsTarefas()` (verifica se retorna a lista mockada) e `deveCriarTarefaComSucesso()` (verifica se chama `repository.save()`).
- [ ] **5.2 Rodar os testes via Maven**
  - [ ] No terminal do IntelliJ, rode: `./mvnw test` (no Windows PowerShell, use `.\mvnw.cmd test`).
  - [ ] Confirme que aparece `BUILD SUCCESS` no final.
- [ ] **5.3 Git Checkpoint**
  - [ ] Rode:
    ```bash
    git add src/test/
    git commit -m "test: adiciona testes unitarios para TaskService"
    git push origin main
    ```

</details>

<details>
<summary><strong>FASE 6: Containerizar a API Java (Docker)</strong> — 0%</summary>

- [ ] **6.1 Criar o `Dockerfile` (Multi-stage build)**
  - [ ] Na **raiz** do projeto, crie um arquivo chamado exatamente `Dockerfile` (sem extensão).
  - [ ] Cole o conteúdo abaixo:
    ```dockerfile
    FROM maven:3.9-eclipse-temurin-17 AS build
    WORKDIR /app
    COPY pom.xml .
    COPY src ./src
    RUN mvn clean package -DskipTests

    FROM eclipse-temurin:17-jre-alpine
    WORKDIR /app
    COPY --from=build /app/target/*.jar app.jar
    EXPOSE 8080
    ENTRYPOINT ["java", "-jar", "app.jar"]
    ```
  - [ ] Ajuste `17` para `21` se você escolheu Java 21.
- [ ] **6.2 Adicionar a API ao `docker-compose.yml`**
  - [ ] Atualize seu `docker-compose.yml` para ficar assim:
    ```yaml
    services:
      postgres:
        image: postgres:16-alpine
        container_name: todo-postgres
        environment:
          POSTGRES_DB: todo_db
          POSTGRES_USER: admin
          POSTGRES_PASSWORD: password123
        ports:
          - "5432:5432"
        volumes:
          - postgres_data:/var/lib/postgresql/data

      api:
        build: .
        container_name: todo-api
        ports:
          - "8080:8080"
        environment:
          SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/todo_db
          SPRING_DATASOURCE_USERNAME: admin
          SPRING_DATASOURCE_PASSWORD: password123
        depends_on:
          - postgres

    volumes:
      postgres_data:
    ```
- [ ] **6.3 Testar tudo rodando dentro do Docker**
  - [ ] Pare a aplicação no IntelliJ (para liberar a porta 8080).
  - [ ] No terminal, rode: `docker compose up --build -d`
  - [ ] Teste `GET http://localhost:8080/tasks` no Postman. Se responder, sua API + Banco estão 100% containerizados!
- [ ] **6.4 Git Checkpoint**
  - [ ] Rode:
    ```bash
    git add Dockerfile docker-compose.yml
    git commit -m "build: adiciona Dockerfile multi-stage e servico da api no compose"
    git push origin main
    ```

</details>

<details>
<summary><strong>FASE 7: Deploy na Nuvem com Render</strong> — 0%</summary>

- [ ] **7.1 Criar conta e Banco de Dados no Render**
  - [ ] Acesse `render.com` e faça login com a sua conta do **GitHub**.
  - [ ] Clique em **New +** → **PostgreSQL**.
  - [ ] Name: `todo-db-render` | Region: `Oregon` ou `Ohio` | Instance Type: **Free**.
  - [ ] Clique em **Create Database**.
  - [ ] Na tela do banco criado, copie e guarde: `Internal Database URL`, `Username` e `Password`.
- [ ] **7.2 Criar o Web Service da API no Render**
  - [ ] Clique em **New +** → **Web Service**.
  - [ ] Conecte o repositório `todo-api-java` do seu GitHub.
  - [ ] Name: `todo-api-render`.
  - [ ] Language/Environment: selecione **Docker**.
  - [ ] Instance Type: **Free**.
  - [ ] Role até **Environment Variables** e adicione estas 3:
  - [ ] `SPRING_DATASOURCE_URL` = cole a URL no formato JDBC (troque `postgres://` do começo por `jdbc:postgresql://` e verifique se tem a porta `:5432`).
  - [ ] `SPRING_DATASOURCE_USERNAME` = usuário copiado do Render.
  - [ ] `SPRING_DATASOURCE_PASSWORD` = senha copiada do Render.
  - [ ] Clique em **Create Web Service** e aguarde o log terminar (pode levar alguns minutos no primeiro build).
- [ ] **7.3 Validar na Internet**
  - [ ] Copie o link gerado pelo Render (ex: `https://todo-api-render.onrender.com`).
  - [ ] No Postman, faça um `POST` em `https://SEU-LINK.onrender.com/tasks` e depois um `GET`.

</details>

<details>
<summary><strong>FASE 8: CI com GitHub Actions</strong> — 0%</summary>

- [ ] **8.1 Criar a pasta e o arquivo de workflow**
  - [ ] Na **raiz** do projeto, crie a estrutura de pastas: `.github/workflows`.
  - [ ] Dentro de `workflows`, crie o arquivo `ci.yml`.
  - [ ] Cole o conteúdo abaixo:
    ```yaml
    name: Java CI

    on:
      push:
        branches: [ "main" ]
      pull_request:
        branches: [ "main" ]

    jobs:
      build-and-test:
        runs-on: ubuntu-latest
        steps:
          - name: Checkout do codigo
            uses: actions/checkout@v4

          - name: Configurar Java 17
            uses: actions/setup-java@v4
            with:
              java-version: '17'
              distribution: 'temurin'
              cache: maven

          - name: Compilar e rodar testes
            run: mvn clean test
    ```
- [ ] **8.2 Subir e ver a mágica acontecer**
  - [ ] Rode:
    ```bash
    git add .github/
    git commit -m "ci: adiciona pipeline de testes com GitHub Actions"
    git push origin main
    ```
  - [ ] Abra o seu repositório no GitHub → aba **Actions** → clique na execução para ver os passos ficando verdes.

</details>

<details>
<summary><strong>FASE 9: CI/CD com Jenkins Local</strong> — 0%</summary>

- [ ] **9.1 Criar o `Jenkinsfile` na raiz do projeto**
  - [ ] Na raiz do projeto, crie o arquivo `Jenkinsfile` (sem extensão).
  - [ ] Cole a pipeline declarativa:
    ```groovy
    pipeline {
        agent any
        stages {
            stage('Checkout') {
                steps {
                    checkout scm
                }
            }
            stage('Build') {
                steps {
                    sh 'mvn clean package -DskipTests'
                }
            }
            stage('Test') {
                steps {
                    sh 'mvn test'
                }
            }
        }
    }
    ```
- [ ] **9.2 Subir o Jenkins via Docker**
  - [ ] No terminal, rode: `docker run -d --name jenkins-local -p 8081:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts` (Usamos a porta 8081 para não bater com a sua API que usa 8080)
- [ ] **9.3 Configurar o Jenkins no navegador**
  - [ ] Pegue a senha inicial rodando: `docker exec jenkins-local cat /var/jenkins_home/secrets/initialAdminPassword`.
  - [ ] Acesse `http://localhost:8081`, cole a senha e clique em **Install suggested plugins**.
  - [ ] Crie seu usuário admin e entre no painel.
- [ ] **9.4 Criar o Job da Pipeline**
  - [ ] Clique em **New Item** → nome: `todo-api-pipeline` → selecione **Pipeline** → **OK**.
  - [ ] Em **Pipeline** → **Definition**, mude para `Pipeline script from SCM`.
  - [ ] Em **SCM**, selecione `Git` e cole a URL do seu repositório GitHub.
  - [ ] Em **Branch Specifier**, coloque `*/main`.
  - [ ] Em **Script Path**, deixe `Jenkinsfile`.
  - [ ] Clique em **Save** e depois em **Build Now**.
- [ ] **9.5 Git Checkpoint Final**
  - [ ] Suba o `Jenkinsfile` antes de clicar em *Build Now*:
    ```bash
    git add Jenkinsfile
    git commit -m "ci: adiciona Jenkinsfile declarativo"
    git push origin main
    ```

</details>

---

_Progresso atualizado conforme o projeto avança: cada subtarefa marcada no acompanhamento estilo Redmine reflete aqui no README e nas issues/sub-issues do GitHub Projects._
