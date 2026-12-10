# Serviço de Identidade — Sistema de Gestão Veterinária

Microsserviço responsável por autenticação e usuários: tutores, animais, usuários internos (administrador, recepção e veterinário), emissão de tokens JWT e recuperação de senha por e-mail.

## Tecnologias

- Java 21 e Spring Boot 4.1.1
- Spring Web MVC, Spring Data JPA, Spring Security (JWT) e Bean Validation
- PostgreSQL com migrações Flyway
- Spring Mail (Mailpit local ou SMTP)
- springdoc-openapi (Swagger UI)

## Rotas principais

| Recurso | Prefixo |
|---|---|
| Login, renovação e logout | `/api/v1/auth` |
| Recuperação e definição de senha | `/api/v1/auth` |
| Perfil e animais do tutor autenticado | `/api/v1/tutores/me` |
| Tutores (administração) | `/api/v1/admin/tutores` |
| Usuários internos (administração) | `/api/v1/admin/usuarios` |
| Tutores e animais (recepção) | `/api/v1/recepcionista/tutores` |
| Animais sob responsabilidade do veterinário | `/api/v1/veterinario/animais` |
| Veterinários | `/api/v1/veterinarios` |

As rotas exigem o header `Authorization: Bearer <token>`, exceto login, recuperação de senha e a documentação.

Documentação interativa: `http://localhost:8081/swagger-ui.html`.

## Integrações

Este serviço assina os tokens JWT utilizados por todos os demais microsserviços. Clínico, agendamento e faturamento validam a assinatura com o **mesmo** `JWT_SECRET`.

## Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS` | Conexão com o PostgreSQL |
| `JWT_SECRET` | Segredo compartilhado entre os serviços (mínimo de 256 bits) |
| `JWT_ACCESS_TOKEN_EXPIRATION_MS`, `JWT_REFRESH_TOKEN_EXPIRATION_MS` | Validade dos tokens |
| `CORS_ALLOWED_ORIGIN` | Origem liberada para o frontend |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_SMTP_AUTH`, `MAIL_SMTP_STARTTLS`, `MAIL_FROM` | Envio de e-mail (Mailpit por padrão; aceita Gmail) |
| `FRONTEND_URL` | Base usada nos links enviados por e-mail |

### Envio de e-mail real (Gmail)

Em desenvolvimento os e-mails caem no **Mailpit** (`http://localhost:8025`). Para enviar de verdade pelo Gmail:

1. Ative a verificação em 2 etapas na conta Google.
2. Gere uma **Senha de app** em <https://myaccount.google.com/apppasswords> (a senha normal não funciona via SMTP).
3. No `.env` de `vet-infrastructure`, substitua o bloco de e-mail por:

```env
MAIL_HOST=smtp.gmail.com
MAIL_PORT=465
MAIL_USERNAME=seuemail@gmail.com
MAIL_PASSWORD=senhadeappde16letras
MAIL_SMTP_AUTH=true
MAIL_SMTP_STARTTLS=false
MAIL_SMTP_SSL=true
MAIL_FROM=seuemail@gmail.com
```

Porta **465 (SSL)** é a mais confiável: algumas redes/ISPs bloqueiam a 587 (STARTTLS) e o envio falha com `SocketTimeoutException: Read timed out`.

4. Recrie o serviço: `docker compose up -d --force-recreate servico-identidade`

O `MAIL_FROM` deve ser a própria conta Gmail (ou um alias verificado). O limite do Gmail é de ~500 e-mails/dia em conta comum.

## Como executar

Ambiente completo (recomendado), a partir de `vet-infrastructure`:

```bash
docker compose up -d --build servico-identidade
```

Execução local, com um PostgreSQL disponível:

```bash
./mvnw spring-boot:run
```

Testes:

```bash
./mvnw test
```

## Estrutura

```text
src/main/java/br/com/vet/identidade/
├── application/     # serviços de caso de uso, mappers e DTOs
├── domain/          # entidades, enums e repositórios
├── infrastructure/  # segurança, e-mail, integrações e configuração
└── web/             # controllers e tratamento de exceções
```
