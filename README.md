# user-api-tests

Projeto Spring Boot pronto para a atividade de:
- exceção customizada `UserNotFoundException`
- teste unitário com `when(...).thenReturn(...)`
- validação com `verify(...)`
- teste de integração com `@SpringBootTest`, `MockMvc` e banco H2

## Requisitos
- Java 17
- Maven

## Rodar os testes
```bash
mvn clean test
```

## Subir a aplicação
```bash
mvn spring-boot:run
```

## Endpoint
```http
GET /users/{id}
```

## Observações
- O projeto usa H2 em memória para facilitar a execução.
- Os testes de integração salvam os dados necessários antes de executar a chamada REST.
