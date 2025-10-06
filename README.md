# Consult Credit - Docker Compose Setup

![Docker](https://img.shields.io/badge/Containerization-Docker-blue.svg)
![Docker Compose](https://img.shields.io/badge/Orchestration-Docker%20Compose-blue.svg)
![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot-brightgreen.svg)
![Angular](https://img.shields.io/badge/Frontend-Angular-red.svg)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue.svg)
![Kafka](https://img.shields.io/badge/Messaging-Apache%20Kafka-black.svg)
![Nginx](https://img.shields.io/badge/Web%20Server-Nginx-yellowgreen.svg)

---

## 📄 Sobre este Setup

Este arquivo `README.md` descreve como usar o **Docker Compose** para orquestrar e gerência o ambiente de desenvolvimento completo da aplicação **Consult Credit**. Com um único comando, você pode levantar todos os serviços necessários, incluindo o backend Spring Boot, o frontend Angular, o banco de dados PostgreSQL e o cluster Kafka, com a ferramenta de monitoramento.

Este setup foi pensado para auxiliar ao avaliador técnico no teste de funcionamento da aplicação.

### Projetos que compoe o ambiente:

* Backend: [consult-credit](https://github.com/JoelMarSDS/consult-credit)
* Frontend: [consult-credit-app](https://github.com/JoelMarSDS/consult-credit-app)
---

## 🚀 Serviços Orquestrados

O `docker-compose.yml` neste projeto orquestra os seguintes serviços:

* **`backend`**: A API de backend Spring Boot (`consult-credit`), responsável pela lógica de negócio.
* **`frontend`**: A aplicação frontend Angular (`consult-credit-app`), servida por Nginx.
* **`postgres`**: Uma instância do banco de dados PostgreSQL para consulta.
* **`zookeeper`**: Necessário para coordenar o cluster Kafka.
* **`kafka`**: Apache Kafka para armazenamento de logs.
* **`kafka-ui`**: Uma interface web para monitora e gerenciar o cluster Kafka.

---

## ⚙️ Pré-requisitos

Para usar este `docker-compose.yml`, você precisa ter:

* **Docker Desktop** (ou Docker Engine e Docker Compose) instalado em sua máquina.
* **Projetos** ter o backend e o frontend no mesmo workspace

---

## 🛠️ Configuração e Execução

Para iniciar toda a aplicação usando Docker Compose, siga estes passos:

1.  **Clone os Repositórios:**
    Clone os projetos na sua máquina, deixando-os no mesmo workspace:
    ```bash
    git clone https://github.com/JoelMarSDS/consult-credit.git
    git clone https://github.com/JoelMarSDS/consult-credit-app.git
    ```
    
2. **Baixe o Docker Compose:** Baixe o `docker-compose.yml` e coloque-o no workspace onde se localiza os projetos. 

3. **Verifique os Contextos de Build:**
    Certifique-se de que os `context` nos blocos `build` do seu `docker-compose.yml` apontam corretamente para os projetos no workspace (`consult-credit-api` e `consult-credit-app`).

    Exemplo no `docker-compose.yml`:
    ```yaml
    services:
      backend:
        build:
          context: ./consult-credit # Caminho para o módulo do backend
          dockerfile: Dockerfile
        # ...
      frontend:
        build:
          context: ./consult-credit-app # Caminho para o módulo do frontend
          dockerfile: Dockerfile
        # ...
    ```

4.  **Inicie os Serviços:**
    Abra o workspace no terminal (onde está o `docker-compose.yml`), execute o seguinte comando:
    ```bash
    docker-compose up --build -d
    ```
    Constrói as imagens e inicia todos os serviços deixando o terminal livre
    
5. ### ou (dependendo da versão do docker)

    ```bash
    docker compose up --build -d
    ```
    > Este processo pode levar alguns minutos na primeira vez, pois ele baixará as imagens base e construirá as imagens da sua aplicação.

---

## 🏃 Acessando a Aplicação e Serviços

Após todos os serviços estarem em execução (você pode verificar o status com `docker-compose ps`), você pode acessá-los:

* **Aplicação Frontend (Angular):** `http://localhost:4000`
    * Esta é a interface principal da aplicação.
* **Backend API (Swagger UI):** `http://localhost:8080/api/swagger-ui.html`
    * A API do backend também está exposta para acesso direto e documentação interativa.
* **Kafka UI:** `http://localhost:9000`
    * Para monitora seus tópicos, mensagens e o estado do cluster Kafka.

---
## Troubleshooting Comum

* **Portas em Uso:** Se você vir erros como "port already in use", certifique-se de que nenhum outro programa na sua máquina esteja usando as portas `4000`, `8080`, `5432`, `9092` ou `9000`.
* **Problemas de Build:** Se o `docker-compose up --build` falhar, verifique os ‘logs’ do build para o serviço específico (ex: `backend` ou `frontend`). Pode ser um problema de dependências ou de compilação no código-fonte.

---

## 🤝 Contribuição

Para contribuir com o projeto, por favor, clone o repositório e siga as instruções para desenvolvimento local dos módulos `backend` e `frontend` nos seus respectivos README.

---
