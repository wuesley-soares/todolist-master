# ToDoList — Autenticação e autorização com Spring Security

Projeto adaptado para a atividade prática de Segurança e Auditoria de Sistemas (IFPR).

## 1. Tecnologias

- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Spring Security
- MySQL
- Maven

## 2. O que foi implementado

A API utiliza HTTP Basic para autenticação e autorização por perfil (role).

| Operação | USER | ADMIN |
|---|---:|---:|
| `GET /tarefas` — listar | Permitido | Permitido |
| `GET /tarefas/{id}` — buscar por ID | Permitido | Permitido |
| `POST /tarefas` — cadastrar | Permitido | Permitido |
| `DELETE /tarefas/{id}` — excluir | Negado (403) | Permitido |

Requisições sem credenciais válidas recebem `401 Unauthorized`.

## 3. Usuários fictícios para demonstração

| Perfil | Usuário | Senha |
|---|---|---|
| USER | `usuario` | `user123` |
| ADMIN | `admin` | `admin123` |

Essas credenciais são exclusivamente didáticas. Não as utilize em produção.

As senhas são codificadas em tempo de execução com `BCryptPasswordEncoder`. A aplicação não armazena as senhas em texto puro.

## 4. Pré-requisitos

- JDK 21
- MySQL em execução
- Maven (ou Maven Wrapper incluído no projeto)

Crie o banco de dados:

```sql
CREATE DATABASE todolist;
```

Configure o acesso ao MySQL em `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/todolist
spring.datasource.username=aluno
spring.datasource.password=aluno
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Ajuste usuário e senha conforme a instalação local do MySQL.

## 5. Executar a aplicação

Na pasta do projeto:

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
./mvnw spring-boot:run
```

A API ficará disponível em `http://localhost:8080`.

## 6. Testar no Thunder Client ou Postman

Em cada requisição, selecione **Authorization → Basic Auth** e informe o usuário e a senha da tabela acima. Não é necessário criar uma rota de login: o cliente envia as credenciais no cabeçalho HTTP `Authorization`.

### 6.1 Listar tarefas — USER

- Método: `GET`
- URL: `http://localhost:8080/tarefas`
- Perfil: `USER` (`usuario` / `user123`)
- Resultado esperado: `200 OK`

### 6.2 Buscar tarefa por ID — USER

- Método: `GET`
- URL: `http://localhost:8080/tarefas/1`
- Perfil: `USER`
- Resultado esperado: `200 OK` se a tarefa de ID `1` existir; caso contrário, `404 Not Found`.

### 6.3 Cadastrar tarefa — USER

- Método: `POST`
- URL: `http://localhost:8080/tarefas`
- Perfil: `USER`
- Cabeçalho: `Content-Type: application/json`
- Resultado esperado: `200 OK` (o controlador retorna o objeto salvo).

Exemplo de corpo:

```json
{
  "titulo": "Estudar Spring Security",
  "descricao": "Testar autenticação e autorização",
  "prazo": "2026-12-15"
}
```

### 6.4 Tentar excluir — USER

- Método: `DELETE`
- URL: `http://localhost:8080/tarefas/1`
- Perfil: `USER`
- Resultado esperado: `403 Forbidden`.

Use o ID de uma tarefa existente. A tarefa não deve ser excluída por esse usuário.

### 6.5 Excluir — ADMIN

- Método: `DELETE`
- URL: `http://localhost:8080/tarefas/1`
- Perfil: `ADMIN` (`admin` / `admin123`)
- Resultado esperado: `204 No Content`.

Use uma tarefa existente. Para demonstrar os dois resultados de exclusão sem interferência, primeiro tente excluí-la com USER e depois repita a requisição com ADMIN.

### 6.6 Testes negativos de autenticação

| Cenário | Método e URL | Credenciais | Resultado esperado |
|---|---|---|---|
| Sem credenciais | `GET /tarefas` | Nenhuma | `401 Unauthorized` |
| Senha incorreta | `GET /tarefas` | `usuario` / senha errada | `401 Unauthorized` |

## 7. Evidências dos testes

Registre as evidências reais obtidas no Thunder Client ou Postman. Inclua capturas de tela mostrando a requisição, o perfil/credenciais utilizados (sem expor senhas em material público) e a resposta HTTP.

| Teste | Método | Endereço | Perfil | Código esperado/obtido |
|---|---|---|---|---|
| Listar sem autenticação | GET | `/tarefas` | Nenhum | 401 |
| Senha incorreta | GET | `/tarefas` | USER | 401 |
| Listar tarefas | GET | `/tarefas` | USER | 200 |
| Cadastrar tarefa | POST | `/tarefas` | USER | 200 |
| Excluir tarefa | DELETE | `/tarefas/{id existente}` | USER | 403 |
| Excluir tarefa | DELETE | `/tarefas/{id existente}` | ADMIN | 204 |

> Os códigos acima são os resultados esperados pela configuração. Preencha a coluna de evidência com os resultados que você efetivamente observou durante os testes. Não apresente esta tabela, sozinha, como prova de execução.

## 8. Respostas às questões

### 1. Qual é a diferença entre autenticação e autorização? Exemplifique com o projeto.

Autenticação é o processo de verificar a identidade de quem está fazendo a requisição. Neste projeto, ela acontece quando o usuário informa nome de usuário e senha por HTTP Basic. O Spring Security verifica as credenciais.

Autorização é a verificação do que essa pessoa pode fazer depois de autenticada. Por exemplo, tanto `usuario` quanto `admin` podem consultar e cadastrar tarefas, mas somente `admin` pode excluir uma tarefa.

### 2. Para que servem SecurityFilterChain, UserDetailsService e PasswordEncoder?

- **SecurityFilterChain:** define como as requisições HTTP serão protegidas. Nela configuramos autenticação HTTP Basic, regras de autorização, CSRF e gerenciamento de sessão.
- **UserDetailsService:** fornece ao Spring Security os dados dos usuários. Neste projeto, os usuários são mantidos em memória por `InMemoryUserDetailsManager`, que implementa essa interface.
- **PasswordEncoder:** codifica senhas e permite verificar uma senha informada em relação ao valor codificado. Foi utilizado `BCryptPasswordEncoder`, evitando armazenar senhas em texto puro.

### 3. Qual é a diferença entre os códigos HTTP 401 e 403?

- **401 Unauthorized:** indica que a requisição não apresentou credenciais válidas ou não apresentou credenciais.
- **403 Forbidden:** indica que o acesso foi recusado. No cenário desta atividade, o usuário `USER` está autenticado, mas não possui autorização para excluir tarefas.

Portanto, `401` está relacionado à autenticação e `403`, neste caso, à autorização.

### 4. Como as regras de acesso foram configuradas?

As regras foram configuradas no método `securityFilterChain`, utilizando `authorizeHttpRequests` e `requestMatchers`:

- Requisições `GET` para `/tarefas` e `/tarefas/**` exigem os perfis `USER` ou `ADMIN`.
- Requisições `POST` para `/tarefas` exigem `USER` ou `ADMIN`.
- Requisições `DELETE` para `/tarefas/**` exigem `ADMIN`.
- Qualquer outra rota exige autenticação.

O método `hasRole` considera o prefixo `ROLE_` automaticamente. Assim, `hasRole("ADMIN")` verifica a autoridade `ROLE_ADMIN`, criada por `.roles("ADMIN")`.

### 5. O que é CSRF e como foi tratado no projeto?

CSRF (Cross-Site Request Forgery, ou falsificação de requisição entre sites) é um tipo de ataque em que um site malicioso tenta induzir o navegador de uma pessoa autenticada a enviar uma requisição indesejada para outro sistema.

Nesta atividade, a proteção CSRF foi desabilitada com `csrf(csrf -> csrf.disable())`, pois a aplicação foi configurada como uma API REST stateless, que recebe as credenciais explicitamente pelo cabeçalho HTTP Basic e não utiliza autenticação baseada em sessão/cookie. O gerenciamento de sessão também foi configurado como `STATELESS`.

Essa decisão é adequada ao cenário didático de cliente de API, como Postman ou Thunder Client. Em aplicações web que usam cookies ou sessões autenticadas automaticamente pelo navegador, a proteção CSRF deve ser avaliada e normalmente mantida.

É importante entender que um `403 Forbidden` não significa necessariamente falta de permissão do perfil. Com CSRF habilitado, uma requisição de escrita sem token CSRF válido também pode receber `403`, mesmo que o usuário tenha a role necessária. Por isso, ao investigar um `403`, verifique tanto as regras de autorização quanto a proteção CSRF.

## 9. Arquivos alterados

- `pom.xml`: inclusão da dependência `spring-boot-starter-security`.
- `src/main/java/br/edu/ifpr/todolist/config/SecurityConfig.java`: configuração de usuários em memória, BCrypt, HTTP Basic, autorização e CSRF.
- `README.md`: instruções, credenciais fictícias, roteiro de testes e respostas teóricas.

O controlador e as entidades originais foram mantidos.
