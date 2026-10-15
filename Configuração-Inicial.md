# Configuração Inicial para execução do sistema

## Requisitos:
- Docker instalado
- Java (JDK 27)
- VS Code + Extensões (_Spring Boot Extension Pack_, _Extension Pack for Java_)
- Algum gerenciador de banco de dados (Recomendo o DBeaver)

## Passo a Passo
1. Faça o clone do repositório para um diretório local.
2. Faça uma cópia do arquivo `.env.example` e renomeie para `.env`.
3. Prencha as variáveis do arquivo `.env`.
4. Após preencher, executar: `docker compose up -d`.

OBS.: O container irá executar. Caso precise reiniciar o container por alguma atualização no compose, execute `docker-compose down -v`.

.env padrão:
```
DB_USER=ticketflow
DB_PASSWORD=ticketflow
DB_NAME=ticketflow_db
RABBITMQ_USER=admin
RABBITMQ_PASSWORD=admin
REDIS_PASSWORD=redis
```