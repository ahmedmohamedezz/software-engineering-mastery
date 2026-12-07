# Tesing

- `unit testing`: verifies a **single unit of logic** (typically a service method, calculator, mapper, or policy rule) in isolation. Dependencies like repositories, HTTP clients, or payment gateways are replaced with test doubles (**mocks** or stubs). No Spring container boots, and no database or network is touched.

- `integration testing`: verifies that multiple components or **layers work together** properly—such as a controller, service, repository, SQL query mapping, serialization, or database constraints. This can be a slice (testing only the web layer or only JPA) or a full/containerized integration test against a real database.

- why do we need tests?
  - fast feedback without wiring up the whole project
  - focusing on single thing to test mocking it's dep. can help us find bugs early
  - offers safe refactoring, as it tell if the behavior shifted after a change
  - certain situations (error handling, concurrency) are easier to test using code rather manually

- sometimes, we want to test just the controller, repository layer. no need to wire-up the full context. that's where we use slices (slice of the app context) like `@WebMvcTest`, `@DataJpaTest`

## Best Practices

- follow the testing pyramid, keep the majority of tests (unit tests), then a focused set of (IT), and finally few E2E flows

![testing pyramid](./testing-pyramid.jpg)

- tests should be independent & isolated
  - reset state between tests
  - avoid share mutable state

- stick to specific arrangment (Arrange, Act, Assert) aka `AAA`
  - setup inputs
  - invoke
  - call assertions on return values, edge cases, thrown exceptions, method calls, ...

- test edge cases, not just the happy path

## Main Annotations

### JUnit and Mockito

- `@Test`: mark a method as a runnable test case
- `@AfterEach/@BeforeEach`: prevent state leaks by running setups & teardowns
- `@ExtendWith(MockitoExtension.class)`: init. mock annotations
- `@Mock`: create a mock instance dependency
- `@Captor`: mocks objects passed into mocked methods (ensure exact values)

### Spring Boot Test

- `@SpringBootTest` : boots the full application context
- `@SpringBootTest` : boots the full application context
