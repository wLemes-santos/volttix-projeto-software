# Volttix Relatórios – repositório acadêmico

Repositório público da disciplina **Projeto de Software** (Cruzeiro do Sul Virtual – CST em Análise e Desenvolvimento de Sistemas), aluno **Willian Augusto Lemes dos Santos**.

## Por que existem dois repositórios

O **Volttix Relatórios** é um produto real, em uso pela **Volttix Energia Solar** (Londrina/PR), parceira deste projeto extensionista. O código-fonte do produto fica em um **repositório privado** (`wLemes-santos/volttix`) porque:

- é o sistema em produção do cliente, com integração ao CRM comercial (Groner) e à infraestrutura que eu administro (VPS com Docker, Jenkins para CI/CD, Prometheus e Grafana);
- expor o código e o histórico completo publicamente aumentaria a superfície de ataque do sistema de um cliente real e envolve propriedade e dados de negócio do parceiro.

Este repositório público reúne a **documentação acadêmica, as evidências e os artefatos** pedidos nas Experiências Práticas. O acesso de leitura ao repositório privado pode ser concedido ao professor ou tutor como colaborador, mediante solicitação.

## O problema

Os relatórios de instalação e de serviços técnicos eram preenchidos em **prancheta de papel**, fotografados e anexados manualmente ao CRM. Isso gerava retrabalho, registros ilegíveis ou incompletos e falta de controle de execução e pagamento dos instaladores.

## A solução (MVP)

- Disparo do relatório para o técnico por link no WhatsApp (link de uso único).
- Preenchimento pelo celular, sem login, com fotos da instalação.
- Geração automática do PDF no padrão visual da Volttix e anexo automático no negócio do CRM Groner.
- Painel com status de execução, pagamento, indicadores e controle de acesso por papéis (RBAC: SuperAdmin, Admin, Usuário).

## Arquitetura e tecnologias

- **Back-end:** Java 21 + Spring Boot 4, monolito modular (Spring Modulith: users, reports, contacts, shared), PostgreSQL 17 + Flyway.
- **Front-end:** React 19 + TypeScript + Vite (SPA responsiva).
- **Autenticação:** Keycloak (OAuth2/OIDC com PKCE), senhas apenas como hash no Keycloak.
- **Infraestrutura:** Docker Compose em VPS Ubuntu, proxy Caddy com HTTPS automático, Prometheus + Grafana.
- **Qualidade e CI/CD:** testes JUnit, Testcontainers e verificação de módulos (`./mvnw verify`); pipeline de build, testes e deploy automatizado com **Jenkins** no servidor.

## Situação do domínio

O sistema está publicado no endereço técnico do servidor (`*.nip.io`). O domínio definitivo será configurado junto com o **novo site da Volttix**, que está sendo construído para substituir o site atual.

## Experiências Práticas

1. Diagnóstico e planejamento com o parceiro.
2. Fundamentação e desenho do MVP (arquitetura, dados, requisitos, segurança, acessibilidade e protótipo).
3. Execução e evidências (versionamento, testes, CI/CD e validação com a comunidade).
4. Avaliação de impacto e encerramento.
