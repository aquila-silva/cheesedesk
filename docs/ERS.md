# Especificação de Requisitos de Software (ERS)
**Projeto:** CheeseDesk — Sistema de Gestão de Clientes e Encomendas para Artistas Independentes  
**Versão:** 1.0 (MVP)

---

## 1. Visão Geral e Objetivo
O **CheeseDesk** é uma aplicação web desenvolvida para centralizar e organizar o fluxo de trabalho de artistas independentes (ilustradores, designers, músicos e criadores digitais). O sistema permite cadastrar clientes (pessoas físicas avulsas ou empresas), registrar encomendas e projetos, classificar tipos de serviço, detalhar briefings e controlar prazos de entrega e status de execução.

---

## 2. Escopo e Entidades de Domínio
Para atender ao modelo CRUD com integridade relacional, o MVP é estruturado em torno de três entidades principais:

* **Cliente:** Representa o contratante. Suporta tanto **Clientes Avulsos (Pessoa Física)** quanto **Empresas (Pessoa Jurídica)**, armazenando nome ou razão social, tipo de cliente, meio de contato principal (e-mail, telefone ou rede social), documento (CPF/CNPJ opcional) e observações gerais.
* **Categoria de Trabalho:** Classificação que organiza o portfólio de serviços do artista (ex.: *Retrato de Personagem*, *Identidade Visual*, *Capa de Álbum*, *Assets/Props*, *Vetorização*).
* **Trabalho (Encomenda):** O núcleo operacional do sistema. Vincula um **Cliente** e uma **Categoria**, contendo título do projeto, descrição/briefing detalhado, valor acordado, data de início, prazo de entrega e status atual (*Orçamento*, *Em Andamento*, *Em Revisão*, *Concluído*, *Cancelado*).

---

## 3. Requisitos Funcionais (RF)

| Código | Requisito | Descrição |
| :--- | :--- | :--- |
| **RF01** | **Gerenciar Clientes (CRUD)** | O sistema deve permitir cadastrar, visualizar, editar e excluir clientes, identificando se o cadastro pertence a um cliente avulso ou a uma empresa. |
| **RF02** | **Gerenciar Categorias (CRUD)** | O sistema deve permitir criar, listar, editar e remover categorias para classificar os tipos de trabalhos realizados. |
| **RF03** | **Gerenciar Trabalhos (CRUD)** | O sistema deve permitir registrar novos trabalhos associando-os a um cliente e a uma categoria, além de permitir alterar descrições, valores, prazos e remover registros. |
| **RF04** | **Controle de Status e Prazos** | O usuário deve poder atualizar o estágio de produção do trabalho e registrar a data limite de entrega. |
| **RF05** | **Consulta e Filtragem** | O sistema deve permitir filtrar a listagem de trabalhos por status, categoria, cliente específico ou ordem de vencimento de prazo. |
| **RF06** | **Resumo Operacional** | A tela inicial deve exibir indicadores rápidos: total de trabalhos em andamento, trabalhos com prazo próximo do vencimento e valor total dos projetos ativos. |

---

## 4. Regras de Negócio (RN)

* **RN01 — Vínculo Obrigatório:** Nenhum trabalho pode ser cadastrado sem estar associado a um cliente válido e a uma categoria previamente registrada.
* **RN02 — Consistência de Datas:** A data definida como prazo de entrega não pode ser anterior à data de início do trabalho.
* **RN03 — Proteção de Integridade:** Não é permitido excluir um cliente ou uma categoria que possua trabalhos vinculados a eles (o sistema deve bloquear a exclusão até que os trabalhos associados sejam removidos ou reatribuídos).
* **RN04 — Alerta de Atraso:** Todo trabalho cuja data de prazo seja anterior à data atual e cujo status não seja *Concluído* ou *Cancelado* deve ser destacado visualmente como **Atrasado**.
* **RN05 — Valores Monetários:** O valor do trabalho deve ser maior ou igual a zero, permitindo o valor `0.00` apenas para projetos pessoais, estudos ou permutas.

---

## 5. Requisitos Não Funcionais (RNF)

| Código | Categoria | Descrição |
| :--- | :--- | :--- |
| **RNF01** | **Tecnologia Back-end** | Desenvolvido em Java com o ecossistema **Spring Boot** (Spring Web / Spring MVC). |
| **RNF02** | **Persistência de Dados** | Banco de dados relacional (**H2** para desenvolvimento/testes e **PostgreSQL** para produção), utilizando **JDBC / JdbcTemplate** ou **Spring Data JPA**. |
| **RNF03** | **Validação e Integridade** | Validação de dados no back-end (Bean Validation) reforçada por restrições (`NOT NULL`, `CHECK`, `FOREIGN KEY`) diretamente no banco de dados. |
| **RNF04** | **Interface e Usabilidade** | Interface web limpa e responsiva (com **Thymeleaf**, HTML5 e CSS3), destacando prazos críticos e status de forma clara. |

---

## 6. Evoluções Futuras (Pós-MVP)
Após a conclusão do fluxo principal, o sistema poderá ser expandido com:
* Controle de pagamentos fracionados (sinal de 50% + quitação na entrega final).
* Campo para links externos de referências e arquivos finais (Google Drive, ArtStation, etc.).
* Geração de recibo ou comprovante simples em PDF para envio ao cliente.