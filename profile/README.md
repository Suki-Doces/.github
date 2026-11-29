# 🍰 Suki Doces - E-commerce API & Organization

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0902?style=for-the-badge&logo=typeorm&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

## 📖 Sobre o Projeto

A **Suki Doces** é uma plataforma de e-commerce completa, desenvolvida para oferecer uma experiência moderna, prática e segura na compra de doces e produtos para eventos. O sistema une uma interface intuitiva para o cliente, catálogo organizado, métodos de pagamento modernos e um painel administrativo robusto.

O grande diferencial técnico deste projeto é o seu **Back-end**, construído utilizando os mais altos padrões de mercado: **Clean Architecture**, **NestJS**, testes automatizados com **Jest** e uma esteira de **CI/CD** madura no GitHub Actions.

---

## 🎯 Objetivo do Sistema

Proporcionar uma experiência de compra fluida e segura para os clientes, permitindo busca de produtos, checkout otimizado e acompanhamento de pedidos. Para os administradores, fornecer ferramentas precisas de controle de estoque, gestão de pedidos, dashboard de vendas e sistema de notificações.

---

## 👥 Público-Alvo

*   **Jovens e Universitários (18 a 25 anos):** Foco em praticidade, rapidez e compras para consumo próprio ou pequenas comemorações.
*   **Pais e Responsáveis (35 a 45 anos):** Organização de eventos, compras em maior volume e necessidade de variedade e confiança no pagamento.

---

## ✨ Principais Funcionalidades

### 🛒 Área do Cliente
*   Cadastro, autenticação e verificação de e-mail.
*   Catálogo de produtos com busca, filtros e paginação.
*   Carrinho de compras dinâmico (sincronizado via API).
*   Checkout idempotente (seguro contra duplo clique/reconexão).
*   Pagamento via Pix, Cartão e Boleto.
*   Acompanhamento de status e histórico de compras.
*   Cancelamento de pedidos (dentro da janela permitida).

### 🛡️ Área Administrativa
*   CRUD de produtos e categorias.
*   Controle rigoroso de estoque (protegido contra concorrência).
*   Gestão de pedidos e clientes.
*   Dashboard com métricas de vendas e produtos em destaque.
*   Sistema de notificações assíncronas.
*   Gestão de Webhooks e Feature Flags.

---

## 🏗️ Arquitetura da Aplicação (Clean Architecture)

O back-end foi refatorado para seguir os princípios da **Clean Architecture (Arquitetura Limpa)**, garantindo que as regras de negócio (Domínio) sejam independentes de frameworks, bancos de dados e interfaces de usuário.

### Estrutura Principal
```text
src/
├── domain/          # Entidades puras, enums, erros e interfaces de repositório
├── application/     # Casos de Uso (Use Cases) e Portas (Interfaces de serviços)
├── infrastructure/  # Implementações (TypeORM, Redis, Cloudinary, Sentry, Bcrypt)
└── presentation/    # Controllers, DTOs, Middlewares e módulos HTTP (NestJS)
```

## Princípios Aplicados

- **Inversão de Dependência (DIP):** As camadas internas (`domain` e `application`) não conhecem as camadas externas (`infrastructure` e `presentation`).
- **Composition Root:** O `InfrastructureModule` é responsável pela injeção de todas as dependências.
- **Validação Arquitetural:** Um script customizado (`check:architecture`) é executado no CI para impedir imports inválidos que possam comprometer a arquitetura.

## 🚀 Tecnologias Utilizadas

### Front-end (Sites e Apps)

- **Angular:** Website.
- **React Native / Expo:** Aplicativo mobile.
- **TypeScript, HTML5 e CSS3.**

### Back-end (Núcleo deste Repositório)

- **Framework:** NestJS (Node.js).
- **ORM:** TypeORM.
- **Banco de Dados:** MySQL 8.0.
- **Cache:** Redis (com fallback para memória local).
- **Observabilidade:** Sentry (APM) e Prometheus (métricas).
- **Autenticação:** JWT (Access Tokens e Refresh Tokens rotativos).
- **Testes:** Jest (122 testes e 100% de cobertura nas entidades core).
- **CI/CD:** GitHub Actions e Dependabot.

## ⚖️ Regras de Negócio (Core)

- **RN01 - Frete:** O frete é calculado por zona (CEP/Estado). Há frete grátis para pedidos acima do limite definido para cada zona (ex.: R$ 100 na região metropolitana de SP).

- **RN02 - Controle de Estoque:** O estoque sofre decremento atômico diretamente no banco de dados, evitando *race conditions* (condições de corrida) em compras simultâneas.

- **RN03 - Cancelamento:** Os pedidos podem ser cancelados em até 2 horas após a confirmação. O estoque é devolvido automaticamente.

- **RN04 - Idempotência:** O checkout exige uma `Idempotency-Key` no header da requisição, impedindo a criação de pedidos duplicados em caso de falhas de rede.

- **RN05 - Cupons:** Os cupons são aplicados durante o checkout, com validação de expiração e cálculo de descontos percentuais ou fixos.

## 🗄️ Estrutura do Banco de Dados

O banco de dados foi modelado utilizando **Migrations do TypeORM**, garantindo versionamento e integridade relacional.

### Principais Tabelas

| Tabela | Descrição |
|---|---|
| `usuario` | Clientes |
| `administradores` | Administradores |
| `produtos` | Produtos cadastrados |
| `categorias` | Categorias de produtos |
| `pedidos` | Pedidos realizados |
| `itens_pedido` | Itens associados aos pedidos |
| `carrinho_itens` | Itens dos carrinhos |
| `cupons` | Cupons de desconto |
| `notificacoes` | Notificações do sistema |
| `webhooks` | Integrações via webhooks |
| `featureFlags` | Controle de funcionalidades |
| `refresh_sessions` | Gerenciamento seguro de tokens |

## 🧪 Qualidade de Software e DevOps

Este projeto prioriza a manutenibilidade, a estabilidade e a qualidade do código.

### Testes Automatizados

Mais de 120 testes automatizados, entre testes de integração (E2E) e unitários, validam os principais fluxos da aplicação, incluindo:

- Checkout.
- Webhooks.
- Cache.
- Autenticação.

### Integração Contínua (CI)

A cada `push` na branch `master`, o **GitHub Actions** executa automaticamente as seguintes etapas:

1. Inicializa um banco de dados MySQL efêmero.
2. Executa as migrations.
3. Executa o Linter e o Type-check (`tsc --noEmit`).
4. Executa os 122 testes automatizados com relatório de cobertura.
5. Valida as regras de dependência da arquitetura.
6. Gera o build de produção.

### Outras Práticas

- **Dependabot:** Monitora atualizações de dependências, que são validadas automaticamente pelo CI antes do merge.
- **Conventional Commits:** Padronização do histórico de commits utilizando convenções como `feat`, `fix`, `test` e `ci`.

## 👨‍💻 Equipe e Objetivo Acadêmico

Projeto desenvolvido para a organização e gestão da **Suki Doces**, servindo como aplicação prática de conceitos avançados de Engenharia de Software.

### Conhecimentos Aplicados

- Desenvolvimento Web Full Stack.
- APIs RESTful escaláveis.
- Arquitetura de Software (Clean Architecture e DDD).
- Testes automatizados (TDD/BDD).
- Integração e Entrega Contínuas (CI/CD).
- Observabilidade e Segurança de Aplicações.
