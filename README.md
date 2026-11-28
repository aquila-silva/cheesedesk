# 🧀 CheeseDesk

> Sistema de gestão de clientes, encomendas e prazos desenvolvido para artistas independentes.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)

## Sobre o Projeto

O **CheeseDesk** nasceu com o objetivo de centralizar e simplificar o controle operacional de artistas independentes (ilustradores, designers, músicos e criadores digitais). A aplicação substitui planilhas descentralizadas por um fluxo estruturado onde é possível gerenciar clientes (pessoas físicas avulsas ou empresas), classificar tipos de serviço, detalhar briefings e acompanhar prazos de entrega.

---

## Funcionalidades (MVP)

- **Gestão de Clientes:** Cadastro, edição, listagem e exclusão de clientes avulsos (PF) ou empresas (PJ).
- **Categorização de Serviços:** Organização dos trabalhos por categoria (ex.: *Retrato de Personagem*, *Identidade Visual*, *Capa de Álbum*, *Assets*).
- **Controle de Encomendas:** Registro de projetos vinculados a clientes e categorias, com descrição, valor acordado, data de início, prazo e status (*Orçamento*, *Em Andamento*, *Em Revisão*, *Concluído*, *Cancelado*).
- **Monitoramento de Prazos:** Identificação automática de entregas atrasadas e filtragem de projetos por status, categoria ou cliente.
- **Resumo Operacional:** Painel inicial com indicadores de trabalhos ativos, prazos próximos e valores previstos.

---

## Tecnologias Utilizadas

- **Back-end:** Java, Spring Boot (Spring MVC / Web)
- **Persistência de Dados:** Spring JDBC (`JdbcTemplate`) / Spring Data JPA
- **Banco de Dados:** H2 Database (desenvolvimento) e PostgreSQL (produção)
- **Front-end:** Thymeleaf, HTML5 e CSS3
- **Gerenciador de Dependências:** Maven

---

## Documentação

O planejamento detalhado, escopo e regras de negócio do sistema estão documentados na pasta `docs/`:

- 📄 [Especificação de Requisitos de Software (ERS)](./docs/ERS.md)

---

## Como Executar o Projeto

### Pré-requisitos
- Java JDK 17 ou superior instalado
- Git instalado

### Passo a passo

1. Clone o repositório:
   ```bash
   git clone [https://github.com/aquilaartz/cheesedesk.git](https://github.com/aquila-silva/cheesedesk.git)# cheesedesk
# cheesedesk
