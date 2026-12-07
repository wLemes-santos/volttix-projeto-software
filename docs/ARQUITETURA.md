# Arquitetura do Volttix Relatórios

## Visão geral

Cliente-servidor com back-end em **monolito modular** (Spring Modulith) e front-end SPA.

| Parte | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Front-end | React 19 + TypeScript + Vite | Painel do escritório e formulário público de preenchimento pelo celular |
| Back-end | Java 21 + Spring Boot 4 | API REST, regras de negócio, geração do PDF e integração com o CRM Groner |
| Autenticação | Keycloak (OAuth2/OIDC + PKCE) | Login, hash de senhas e papéis SuperAdmin, Admin e Usuário |
| Banco | PostgreSQL 17 + Flyway | Usuários, contatos, modelos, disparos e respostas (JSONB) |
| Infra | Docker Compose, Caddy (HTTPS), Prometheus, Grafana, Jenkins | Deploy, monitoramento e CI/CD |

## Módulos do back-end

- `users`: usuários, convites (token com hash e expiração) e papéis.
- `reports`: campos, modelos, disparos, preenchimento público, PDF e integração com o Groner.
- `contacts`: técnicos e responsáveis.
- `shared`: componentes comuns.

As fronteiras entre módulos são verificadas automaticamente nos testes (`./mvnw verify`).

## Fluxo principal

1. O Admin cria um **Novo envio** (modelo + técnico + link do negócio no CRM).
2. O sistema gera um **link curto de uso único** e a mensagem para o WhatsApp.
3. O técnico preenche pelo celular, sem login, com fotos.
4. A API valida, comprime as imagens, gera o PDF no padrão Volttix e anexa ao negócio no Groner.
5. O envio passa a **Completo**; o Admin confere e marca como **Pago**.

## Segurança (resumo)

- Autorização por papel em cada endpoint, aplicada no servidor (403 para o papel Usuário em operações de escrita).
- Consultas via JPA parametrizadas; React escapa a saída (XSS).
- Segredos só em variáveis de ambiente; banco em rede interna do Docker.
