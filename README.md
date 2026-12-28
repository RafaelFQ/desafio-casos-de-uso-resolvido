# 🎬 MovieFlix – Desafio Casos de Uso

## Sobre o desafio

O projeto **MovieFlix** faz parte de um desafio prático de desenvolvimento backend utilizando Java e Spring Boot, com foco na implementação de funcionalidades guiadas por testes de integração previamente definidos (**TDD**), realização de **casos de uso**, **regras de validação (Bean Validation)** e **controle de acesso com Spring Security, OAuth2 e JWT**.

O objetivo foi analisar a suíte de testes disponibilizada (`GenreControllerIT`, `MovieControllerIT` e `ReviewControllerIT`), compreender os comportamentos esperados para cada perfil de usuário (`VISITOR` e `MEMBER`) e implementar todas as camadas necessárias para atender aos **15 cenários** exigidos.

### 🎯 Competências avaliadas
* Desenvolvimento TDD de API REST com Java e Spring Boot
* Realização de casos de uso
* Consultas a banco de dados relacional com Spring Data JPA
* Tratamento de erros com respostas HTTP customizadas
* Controle de acesso por perfil de usuário e rotas

---

## 🧩 Modelo de Domínio
<img width="944" height="465" alt="image" src="https://github.com/user-attachments/assets/4043a17c-9d7a-48f1-99ad-254fbb82e995" />
```
*(Dica: assim como no Event City, você pode arrastar a imagem do diagrama UML do MovieFlix direto no editor do GitHub para substituir o bloco acima pela imagem).*

---

## 📌 Requisitos e Cenários Implementados

O desafio contemplou **15 cenários** obrigatórios validados por testes automatizados:

### Gêneros (`/genres`)
* `GET /genres` deve retornar **401 Unauthorized** para token inválido.
* `GET /genres` deve retornar **200 OK** com todos os gêneros para `VISITOR` logado.
* `GET /genres` deve retornar **200 OK** com todos os gêneros para `MEMBER` logado.

### Filmes (`/movies`)
* `GET /movies/{id}` deve retornar **401 Unauthorized** para token inválido.
* `GET /movies/{id}` deve retornar **200 OK** com o filme para `VISITOR` logado.
* `GET /movies/{id}` deve retornar **200 OK** com o filme para `MEMBER` logado.
* `GET /movies/{id}` deve retornar **404 Not Found** para `id` inexistente.
* `GET /movies` deve retornar **401 Unauthorized** para token inválido.
* `GET /movies` deve retornar **200 OK** com página ordenada de filmes para `VISITOR` logado.
* `GET /movies` deve retornar **200 OK** com página ordenada de filmes para `MEMBER` logado.
* `GET /movies?genreId={id}` deve retornar **200 OK** com página ordenada de filmes filtrados por gênero.

### Avaliações (`/reviews`)
* `POST /reviews` deve retornar **401 Unauthorized** para token inválido.
* `POST /reviews` deve retornar **403 Forbidden** para `VISITOR` logado.
* `POST /reviews` deve retornar **201 Created** com objeto inserido para `MEMBER` logado e dados válidos.
* `POST /reviews` deve retornar **422 Unprocessable Entity** para `MEMBER` logado e dados inválidos.

---

## 🏗️ Solução desenvolvida

Para atender a todos os cenários dos testes, foram implementadas as seguintes camadas e configurações:

* **Entities & Projections**: Mapeamento JPA de `Genre`, `Movie`, `Review`, `User` (`UserDetails`) e `Role` (`GrantedAuthority`), além de `UserDetailsProjection` para otimização da consulta de autenticação.
* **DTOs & Bean Validation**: Objetos de transferência (`GenreDTO`, `MovieCardDTO`, `MovieDetailsDTO` e `ReviewDTO`) com regras declarativas de validação (`@NotBlank`, `@NotNull`).
* **Repositories**: Acesso a dados com Spring Data JPA, incluindo consulta JPQL customizada para filtro opcional por gênero (`findByGenre`).
* **Services**: Regras de negócio, listagem paginada e ordenada alfabeticamente por título, associação automática do usuário autenticado (`AuthService`) na criação de avaliações e implementação de `UserDetailsService`.
* **Controllers**: Exposição dos endpoints REST com `@Valid` e controle de acesso por perfil via `@PreAuthorize`.
* **Security (OAuth2 / JWT)**: Configuração do Authorization Server e Resource Server com tokens JWT e criptografia de senhas com `BCryptPasswordEncoder`.
* **Exception Handling**: Tratamento centralizado com `@ControllerAdvice` retornando respostas padronizadas para erros de recurso não encontrado (`404 Not Found`) e validação (`422 Unprocessable Entity`).

---

## 🛠 Tecnologias utilizadas

* **Java 25**
* **Spring Boot**
* **Spring Security & OAuth2 Authorization / Resource Server (JWT)**
* **Spring Data JPA / Hibernate**
* **Bean Validation (Jakarta Validation)**
* **Maven**
* **JUnit 5 & MockMvc**
* **H2 Database**

---

## 🧪 Testes da API

Os testes automatizados podem ser executados via Maven (`./mvnw test`) ou manualmente utilizando **Bruno** ou **Postman**.

### 1. Autenticação (Obter Token JWT)
**Método:** `POST`  
**URL:** `http://localhost:8080/oauth2/token`  
**Auth:** Basic Auth (`client_id` / `client_secret`)  
**Body (`x-www-form-urlencoded`):**
* `grant_type`: `password`
* `username`: `bob@gmail.com` *(VISITOR)* ou `ana@gmail.com` *(MEMBER)*
* `password`: `123456`

### 2. Endpoints disponíveis

| Método | Endpoint | Permissão | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/oauth2/token` | Público (Basic Auth) | Gera o token JWT de acesso |
| `GET` | `/genres` | `ROLE_VISITOR` ou `ROLE_MEMBER` | Lista todos os gêneros (`200 OK`) |
| `GET` | `/movies` | `ROLE_VISITOR` ou `ROLE_MEMBER` | Lista os filmes de forma paginada e ordenada por título (`200 OK`) |
| `GET` | `/movies?genreId={id}` | `ROLE_VISITOR` ou `ROLE_MEMBER` | Lista os filmes filtrados por gênero de forma paginada (`200 OK`) |
| `GET` | `/movies/{id}` | `ROLE_VISITOR` ou `ROLE_MEMBER` | Retorna os detalhes de um filme por ID (`200 OK` ou `404 Not Found`) |
| `POST` | `/reviews` | `ROLE_MEMBER` | Cadastra uma nova avaliação vinculada ao usuário logado (`201 Created`) |

### Exemplos de requisições

#### Listar filmes por gênero (`GET /movies?genreId=1`)
**Header:** `Authorization: Bearer <access_token>`  
* **Sucesso (`VISITOR` ou `MEMBER` logado):** `HTTP 200 OK`
* **Token inválido ou ausente:** `HTTP 401 Unauthorized`

#### Cadastrar avaliação (`POST /reviews`)
**Header:** `Authorization: Bearer <access_token>`  
**Body (JSON):**
```json
{
    "text": "Excelente filme, roteiro muito bem construído!",
    "movieId": 1
}
```
* **Sucesso (`MEMBER` logado com dados válidos):** `HTTP 201 Created`
* **Token inválido ou ausente:** `HTTP 401 Unauthorized`
* **Acesso negado (`VISITOR` logado):** `HTTP 403 Forbidden`
* **Dados inválidos (texto em branco ou `movieId` nulo):** `HTTP 422 Unprocessable Entity`

---

## 📚 Aprendizados

Durante o desenvolvimento deste desafio, foram consolidados conceitos essenciais do ecossistema Spring alinhados às competências avaliadas:

* **Desenvolvimento TDD de API REST com Java e Spring Boot:** Implementação guiada por testes de integração automatizados (`MockMvc`), garantindo conformidade com os contratos e status HTTP esperados em todos os 15 cenários.
* **Realização de casos de uso:** Tradução dos requisitos funcionais (listagem de gêneros, consulta paginada/filtrada de filmes, detalhamento e registro de avaliações) em camadas bem definidas (`Controller`, `Service`, `Repository` e `DTO`).
* **Consultas a banco de dados relacional com Spring Data JPA:** Criação de queries JPQL customizadas com filtros opcionais (`genreId`), paginação (`Pageable`) e ordenação alfabética por título.
* **Tratamento de erros com respostas HTTP customizadas:** Validação declarativa com Bean Validation (`@NotBlank`, `@NotNull`) e interceptação global de exceções (`@ControllerAdvice`) para padronizar respostas de erro como `404 Not Found` e `422 Unprocessable Entity`.
* **Controle de acesso por perfil de usuário e rotas:** Proteção de endpoints com Spring Security, OAuth2 e JWT, restringindo operações por perfil (`ROLE_VISITOR` e `ROLE_MEMBER`) via `@PreAuthorize` e vinculando ações ao usuário autenticado no contexto de segurança.

---

## 👤 Autor e Créditos

**Rafael Artur F Quaresma**

📌 *Implementação de Casos de Uso de uma API REST, desenvolvida a partir de um projeto-base fornecido como atividade prática do curso **Java Spring Expert**, da **DevSuperior**.*


