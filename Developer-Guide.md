This guide covers how to work on your individual service locally, run and write tests without needing the full stack running, and how to test everything together as a team.

## Project Structure

Each team member owns one service. You should only need to work inside your own service folder day-to-day.

| Service | Port |
|---|---|
| `user-service` | 8081 |
| `book-service` | 8082 |
| `loan-service` | 8083 |
| `recommendation-service` | 8084 |
| `api-gateway` | 8080 |

> **config-server** (8888) and **discovery-server** (8761) are shared infrastructure — avoid editing these unless agreed with the team.

---

## Working on Your Service Locally

You do **not** need Docker or any other service running to develop and test your own service.

### Run your service locally

From inside your service folder:

```bash
./mvnw spring-boot:run        # Mac/Linux
.\mvnw spring-boot:run        # Windows PowerShell
```

Spring Boot will start on your service's port. The config-server and Eureka connections are marked as `optional`, so the service will start fine without them — it just uses its local `application.yaml` defaults instead.

### Check it is running

Open your browser or use curl:

```
http://localhost:<your-port>/actuator/health
```

Expected response:
```json
{ "status": "UP" }
```

---

## Running Tests

From inside your service folder, run:

```bash
./mvnw test        # Mac/Linux
.\mvnw test        # Windows PowerShell
```

Tests are fully isolated — they **do not** require config-server, Eureka, Docker, or any other service to be running. This is enforced by `src/test/resources/application.yaml` in each service, which disables those connections during tests:

```yaml
spring:
  cloud:
    config:
      enabled: false
eureka:
  client:
    enabled: false
```

> Never remove this file or change these values. Doing so will cause the test suite to hang waiting for infrastructure that isn't there.

---

## Writing Tests with Mocking

There are two main approaches depending on what you are testing.

### Unit Tests — no Spring context (fastest)

Use `@ExtendWith(MockitoExtension.class)` to test a single class in isolation. Mock any dependencies with `@Mock` and inject them with `@InjectMocks`. No Spring context is loaded, so these run in milliseconds.

```java
@ExtendWith(MockitoExtension.class)
class BookServiceTest {

    @Mock
    private BookRepository bookRepository;

    @InjectMocks
    private BookService bookService;

    @Test
    void shouldReturnBookById() {
        Book book = new Book(1L, "Clean Code", "Robert Martin");
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));

        Book result = bookService.getBookById(1L);

        assertThat(result.getTitle()).isEqualTo("Clean Code");
    }
}
```

### Controller Tests — web layer only

Use `@WebMvcTest` to test your REST endpoints without loading the full application context. Mock the service layer with `@MockBean`.

```java
@WebMvcTest(BookController.class)
class BookControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private BookService bookService;

    @Test
    void shouldReturn200WhenBookFound() throws Exception {
        when(bookService.getBookById(1L)).thenReturn(new Book(1L, "Clean Code", "Robert Martin"));

        mockMvc.perform(get("/books/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.title").value("Clean Code"));
    }
}
```

### Integration Tests — full Spring context

Use `@SpringBootTest` when you want to test the whole application context wiring together (e.g. database interactions with H2). These are slower but still run without Docker thanks to the test `application.yaml`.

```java
@SpringBootTest
class BookServiceApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

---

## Full Stack Integration Testing

Once your service is ready and you want to test it alongside the rest of the system, use Docker Compose from the **root of the repository**.

### Build and start all services

```bash
docker-compose up --build        # foreground, shows all logs
docker-compose up --build -d     # detached/background mode
```

### Check all containers are running

```bash
docker-compose ps
```

All services should show `Up`. If any show `Exit`, check its logs (see below).

### View logs for a specific service

```bash
docker-compose logs -f <service-name>

# Examples
docker-compose logs -f book-service
docker-compose logs -f loan-service
```

### Verify all services registered with Eureka

Open **http://localhost:8761** in your browser. All five services should appear under *"Instances currently registered with Eureka"*.

### Health check endpoints

| Service | URL |
|---|---|
| API Gateway | http://localhost:8080/actuator/health |
| User Service | http://localhost:8081/actuator/health |
| Book Service | http://localhost:8082/actuator/health |
| Loan Service | http://localhost:8083/actuator/health |
| Recommendation Service | http://localhost:8084/actuator/health |
| Eureka Dashboard | http://localhost:8761 |

### Restart a single service after a code change

If you change code and only want to rebuild your service without restarting everything:

```bash
docker-compose up --build -d <service-name>

# Example
docker-compose up --build -d book-service
```

### Tear down

```bash
docker-compose down          # stop and remove containers
docker-compose down -v       # also remove volumes (clears H2 data)
```

