# todo list project


## Objetivos


### Características

1. Autenticação de conta/criação
1. Criptografia em dados sensíveis
1. Criação de grupos para agrupar tarefas em equipes
1. Compartilhamento de grupos mediante:
    * Links temporários
    * QR code
1. Lista de tarefas contendo:
    * **Título**
    * **Descrição**
    * **Labels**
    * **Prazos**
    * **Comentários**


## Ambiente

### Ferramentas utilizadas:

1. [go](https://go.dev/doc/install) - linguagem principal usada no sistema
    * [gin](github.com/gin-gonic/gin) - pacote usado para facilitar a criação/adição de rotas por meio de blueprints
    * [pgx](https://pkg.go.dev/github.com/jackc/pgx/v5) - pacote usado para acessar o banco de dados postgresSQL
    * [go-redis](https://github.com/redis/go-redis) - pacote usado para acessar o Redis
    * [swag](https://github.com/swaggo/swag) - pacote usado para facilitar a documentação das rotas da API
1. [postgres](https://www.postgresql.org/) - Banco de dados contendo os dados majoritários do sistema
1. [redis](https://redis.io/) - Banco Temporário em memória para acessar dados temporários como sessão do usuário, entre outros
1. [docker](https://www.docker.com/) - ferramenta usada para modularizar o sistema e deixá-lo desprendido do SO, garantindo compatibilidade com os SOs que rodarem o sistema

### Como buildar