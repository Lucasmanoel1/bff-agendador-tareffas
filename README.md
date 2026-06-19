# bff-agendador
Backend for Frontend do sistema Agendador de Tarefas. Ponto de entrada único para o frontend, orquestrando chamadas para os três microsserviços internos: `usuario`, `agendador-tarefas` e `notificacao`. Possui também um job agendado que dispara notificações de tarefas próximas do vencimento.

## Stack
- Java 17
- Spring Boot
- OpenFeign (comunicação com os microsserviços)
- Spring Scheduling (`@Scheduled`)
- Springdoc OpenAPI (Swagger)
- Maven

## API
Rotas marcadas com 🔒 exigem o header `Authorization` com um JWT válido.

### Usuário (`/usuario`)
| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| POST | /usuario | Cadastrar novo usuário | - |
| POST | /usuario/login | Autenticar e obter token JWT | - |
| GET | /usuario?email= | Buscar usuário por e-mail | 🔒 |
| PUT | /usuario | Atualizar dados do usuário | 🔒 |
| DELETE | /usuario/{email} | Remover usuário | 🔒 |
| POST | /usuario/endereco | Cadastrar endereço | 🔒 |
| PUT | /usuario/endereco?id= | Atualizar endereço | 🔒 |
| POST | /usuario/telefone | Cadastrar telefone | 🔒 |
| PUT | /usuario/telefone?id= | Atualizar telefone | 🔒 |
| GET | /usuario/endereco/{cep} | Consultar CEP via ViaCEP | - |

### Tarefas (`/tarefas`)
| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| POST | /tarefas | Criar nova tarefa | 🔒 |
| GET | /tarefas | Listar tarefas do usuário | 🔒 |
| GET | /tarefas/eventos?dataInicial=&dataFinal= | Buscar tarefas por período | 🔒 |
| PUT | /tarefas?id= | Atualizar tarefa | 🔒 |
| PATCH | /tarefas?id=&status= | Alterar status da tarefa | 🔒 |
| DELETE | /tarefas?id= | Remover tarefa | 🔒 |

## Regras de negocio
- O frontend se comunica exclusivamente com o BFF; os microsserviços internos não ficam expostos.
- Um job agendado (`CronService`) roda em intervalo configurável, autentica automaticamente no serviço `usuario`, busca tarefas pendentes com vencimento na próxima hora e, para cada uma, dispara o e-mail via `notificacao` e atualiza o status para `NOTIFICADO`.

## Executando localmente
Requer os serviços `usuario`, `agendador-tarefas` e `notificacao` no ar, com as URLs configuradas via variáveis de ambiente:

| Variável | Descrição |
|----------|-----------|
| `USUARIO_URL` | URL do serviço usuario |
| `AGENDADOR_TAREFAS_URL` | URL do serviço agendador-tarefas |
| `NOTIFICACAO_URL` | URL do serviço notificacao |
| `usuario.email` | E-mail usado pelo CronService para autenticar |
| `usuario.senha` | Senha usada pelo CronService |
| `cron.horario` | Expressão cron do job (ex: `0 */5 * * * *`) |

```bash
./mvnw spring-boot:run
```
Serviço sobe na porta **8083**.

## Documentação
Com o serviço no ar, o Swagger fica disponível em `/swagger-ui.html`.

## Executando com Docker
Este serviço é o ponto de entrada da stack. Consulte o repositório principal da organização [agendador-tarefas](https://github.com/Lucasmanoel1) para o `docker-compose.yml` completo, que sobe automaticamente PostgreSQL, MongoDB e os quatro serviços.
