# Projeto Full-Stack: Lista de Tarefas

Este repositório principal descreve a arquitetura e o funcionamento de uma aplicação completa de gerenciamento de tarefas. A solução é composta por três projetos independentes: um backend (API REST), um cliente web (Angular) e um cliente desktop (JavaFX).

---

## Arquitetura da Solução

O sistema foi desenhado com uma arquitetura de microsserviços desacoplada, onde múltiplos clientes consomem uma API central para garantir consistência dos dados.

-   **1. Backend (API REST):**
    -   **Repositório:** `https://github.com/Lucashx2/listadetarefas-api`
    -   **Descrição:** API central construída com **Java e Spring Boot**. Gerencia todas as operações CRUD e utiliza um banco de dados em memória **H2**.

-   **2. Frontend Web (Angular):**
    -   **Repositório:** `https://github.com/Lucashx2/lista-tarefas-web`
    -   **Descrição:** Cliente web moderno e responsivo construído com **Angular**. Consome a API para fornecer uma experiência de usuário fluida no navegador.

-   **3. Frontend Desktop (JavaFX):**
    -   **Repositório:** `https://github.com/Lucashx2/lista-tarefas-desktop`
    -   **Descrição:** Cliente desktop nativo construído com **Java e JavaFX**. Oferece uma interface rica e integrada ao sistema operacional, consumindo a mesma API.

---

## Pré-requisitos de Ambiente

Para compilar e executar a solução completa, você precisará do seguinte software instalado:

* **Git**: Para clonar os repositórios.
* **Java Development Kit (JDK)**: Versão **17** ou superior. (Recomendação: [Adoptium OpenJDK](https://adoptium.net/)).
* **IDE Java**: (Recomendação: [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download/)).
* **Node.js**: Para o ambiente do cliente Angular. (Recomendação: v18 ou superior).
* **Angular CLI**: Interface de linha de comando para Angular (`npm install -g @angular/cli`).
* **Apache Maven**: Ferramenta de build (geralmente já vem embutida nas IDEs Java).

---

## Como Executar o Projeto Completo

Para que a solução funcione, a **API do backend deve ser iniciada primeiro**, pois ambos os clientes dependem dela.

### Etapa 1: Iniciar o Backend (API)

1.  Clone o repositório da API:
    ```bash
    git clone [https://github.com/Lucashx2/listadetarefas-api.git](https://github.com/Lucashx2/listadetarefas-api.git)
    ```
2.  Abra o projeto `lista-tarefas-api` em sua IDE Java.
3.  Aguarde a IDE baixar todas as dependências do Maven.
4.  Encontre a classe principal (`ListaTarefasApiApplication.java`) e execute-a.
5.  Verifique no console se o servidor subiu corretamente. A API estará rodando em **`http://localhost:8080`**.

### Etapa 2: Executar o Frontend Web (Angular)

1.  Em um **novo terminal**, clone o repositório do cliente web:
    ```bash
    git clone [https://github.com/Lucashx2/lista-tarefas-web.git](https://github.com/Lucashx2/lista-tarefas-web.git)
    ```
2.  Navegue até a pasta do projeto: `cd lista-tarefas-web`
3.  Instale as dependências: `npm install`
4.  Inicie o servidor de desenvolvimento: `ng serve --open`
5.  A aplicação web estará disponível em **`http://localhost:4200`**.

### Etapa 3: Executar o Frontend Desktop (JavaFX)

1.  Em um **novo terminal**, clone o repositório do cliente desktop:
    ```bash
    git clone [https://github.com/Lucashx2/lista-tarefas-desktop.git](https://github.com/Lucashx2/lista-tarefas-desktop.git)
    ```
2.  Na sua IDE Java, abra o projeto `lista-tarefas-desktop` (vá em `File` -> `Open...` e selecione a pasta).
3.  Aguarde a IDE reconhecer o projeto Maven e baixar as dependências.
4.  Execute a aplicação:
    -   Navegue até `src/main/java/br/com/curso/listadetarefas/desktop/`.
    -   Encontre a classe `MainApp.java`.
    -   Clique com o botão direito sobre ela e selecione **`Run 'MainApp.main()'`**.
5.  A janela da aplicação desktop será aberta e se conectará à API.

---

## Funcionalidades Detalhadas

Ambos os clientes implementam o CRUD completo de tarefas, com algumas particularidades.

#### Cliente Web (Angular)
-   **Listar Tarefas**: Visualiza todas as tarefas existentes.
-   **Adicionar Tarefas**: Cria novas tarefas através de um formulário.
-   **Atualizar Tarefas**: Marca tarefas como concluídas/pendentes com um clique.
-   **Deletar Tarefas**: Remove tarefas da lista.

#### Cliente Desktop (JavaFX)
-   **Listar Tarefas**: Visualiza todas as tarefas em uma tabela.
-   **Adicionar Tarefas**: Cria novas tarefas através de um campo de texto.
-   **Atualizar Tarefas**:
    -   Marca tarefas como concluídas através de um checkbox na tabela.
    -   Edita a descrição de uma tarefa com um **duplo clique** na célula correspondente.
-   **Deletar Tarefas**: Remove tarefas selecionadas da lista através do menu de contexto (clique direito).
-   **Sincronização Manual**: Um botão "Atualizar" busca os dados mais recentes do servidor, refletindo mudanças feitas por outros clientes em tempo real.

---
**Autor:** Lucas Lopes Gonçalves
