# Base para Projetos API

Uma base enxuta para iniciar APIs REST com **Java 21**, **Spring Boot** e **PostgreSQL**. Comece com a estrutura essencial e adapte o projeto ao domínio da sua aplicação.

> **Status:** projeto inicial. Use como ponto de partida para adicionar entidades, regras de negócio e endpoints próprios.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Java 21 | Linguagem e plataforma |
| Spring Boot 3.5 | Configuração e execução da aplicação |
| Spring Web | Construção de APIs REST |
| Spring Data JPA | Persistência e acesso a dados |
| PostgreSQL | Banco de dados para desenvolvimento e produção |
| Lombok | Redução de código repetitivo, como getters e setters |
| H2 | Banco em memória para testes |
| Maven | Gerenciamento de dependências e build |

## Começando

### Pré-requisitos

- JDK 21
- Maven 3.6.3 ou superior
- PostgreSQL

### Configurar o banco

Crie um banco PostgreSQL para a aplicação. No arquivo `api/src/main/resources/application.properties`, configure a conexão usando variáveis de ambiente:

```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/minha_api}
spring.datasource.username=${DB_USER:postgres}
spring.datasource.password=${DB_PASSWORD:postgres}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
```

Os valores após `:` são padrões locais para desenvolvimento. Defina `DB_URL`, `DB_USER` e `DB_PASSWORD` no ambiente ao usar suas próprias credenciais. Não versione senhas reais.

### Executar

Os comandos Maven devem ser executados dentro da pasta `api`:

```bash
cd api
mvn spring-boot:run
```

Para executar os testes:

```bash
mvn test
```

## Usando Lombok e JPA

Uma entidade pode combinar `@Entity` para persistência com anotações Lombok, como `@Data`, para gerar métodos comuns:

```java
@Entity
@Data
public class Exemplo {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nome;
}
```

No Spring, `@Autowired` permite injetar dependências gerenciadas pelo framework. Para novos componentes, prefira injeção pelo construtor: ela deixa as dependências explícitas e facilita os testes.

## Próximos passos

- Criar entidades e repositórios para o domínio da aplicação.
- Implementar serviços e controladores REST.
- Adicionar validação, tratamento de erros e testes conforme a necessidade.
- Revisar a estratégia de atualização do schema antes de publicar em produção.

## Licença

Defina a licença do projeto antes de distribuir ou reutilizar este modelo.
