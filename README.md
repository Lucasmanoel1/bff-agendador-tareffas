# agendador-tarefas
Microsserviço de gerenciamento de tarefas agendadas do sistema Agendador de Tarefas. Persiste tarefas em MongoDB, valida autenticação via JWT e expõe endpoints para criação, consulta, atualização e exclusão de tarefas, com filtro por período.

## Stack
- Java 17
- Spring Boot
- Spring Security + JWT (java-jwt)
- Spring Data MongoDB
- MongoDB
- OpenFeign (comunicação com o serviço usuario)
- MapStruct
- Gradle
- SonarQube

## API
Todas as rotas exigem o header `Authorization` com um JWT válido emitido pelo serviço `usuario`.

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | /tarefas | Criar uma nova tarefa |
| GET | /tarefas | Listar todas as tarefas do usuário autenticado |
| GET | /tarefas/eventos?dataInicial=&dataFinal= | Buscar tarefas pendentes em um período |
| PUT | /tarefas?id= | Atualizar uma tarefa |
| PATCH | /tarefas?id=&status= | Alterar apenas o status da tarefa |
| DELETE | /tarefas?id= | Remover uma tarefa |

## Regras de negocio
- Toda tarefa nasce com status **PENDENTE**.
- Transições de status válidas: `PENDENTE → NOTIFICADO` e `PENDENTE → CANCELADO`.
- A busca por período (`/tarefas/eventos`) retorna apenas tarefas com status PENDENTE.
- O vínculo da tarefa com o usuário é resolvido a partir do token JWT.

## Executando localmente
Requer MongoDB em `localhost:27017`.
```bash
./gradlew bootRun
```
Serviço sobe na porta **8081**.

## Executando com Docker
Este serviço faz parte de um ambiente multi-container. Consulte o repositório principal da organização [agendador-tarefas](https://github.com/Lucasmanoel1) para o `docker-compose.yml` completo.

> Este serviço não deve ser acessado diretamente pelo frontend — toda comunicação passa pelo [bff-agendador](https://github.com/Lucasmanoel1/bff-agendador-tarefas).
