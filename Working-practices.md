# Testing strategy

* Backend
  * Unit / Integration / Acceptance tests
  * JUnit5, Mockito, AssertJ, Spring, Testcontainers
  * Use JUnit5 tags
* Frontend
  * Karma, Jasmine
* API testing
  * API compliance with the contract is tested with *Dredd*. These tests rely on *Docker-compose* so that they can be run autonomously.
* End-to-end tests
  * End-to-end tests are implemented by QA engineers with *Cypress*. They rely on *Docker-compose* so that they can be run autonomously.
* Stress / performance tests
  * Stress and performance tests are implemented by QA engineers with *Gatling*. Reports are published in a HTTP server restricted to internal users.
  * :warning: The requirements of the environment used to run the tests need to be considered in order for test results to prove relevant.
* Pentesting
  * Penetration tests are performed manually by a dedicated team.
* Exploratory
  * Exploratory tests are performed manually by QA engineers.

# Delivery workflow

<picture>
  <source media="(prefers-color-scheme: light)" srcset="[../images/light-shared_kernel.svg](https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/c7401c05-fd79-4639-90cc-cf7f0eb4ccf6)" />
  <img src="[../images/dark-shared_kernel.svg](https://github.com/sylvaindecout/pumpkin-spice-latte/assets/32018249/4bb44461-643b-4907-a7d5-01fa35e26dae)" alt="Pipelines" title="Pipelines" />
</picture>

1. Source code update is pushed to Git repository
2. Push triggers CI/CD pipeline
3. CI/CD pipeline fetches source code to start build
4. During build, static code analysis is published to SonarCloud
5. Built artifact is published to container registry
6. Built artifact is deployed to target environment (only applicable for main branch)

## Git repository

* Branching strategy: [Scaled trunk-based development](https://trunkbaseddevelopment.com)
* Default branch: `main`
* Merging strategy: Only allow rebase merging, no merge commits
* Commit format: [Gitmoji](https://gitmoji.dev/specification)
* Branch name format: [Simplified Git branch naming convention](https://dev.to/varbsan/a-simplified-convention-for-naming-branches-and-commits-in-git-il4)

# Coding conventions

> This page is only meant to contain conventions, adopted to ensure global consistency. Principles universally considered as good practices are not relevant here.

## Spring Boot stack

### Tests

* Structure tests following [Arrange / Act / Assert pattern](https://xp123.com/articles/3a-arrange-act-assert/), with 1 empty line as separator.
  ```kotlin
  @Test
  fun should_map_Drink_to_DTO_with_name() {
      val domainObject = validDrink.copy(name = DrinkName("LATTE"))

      val dto = domainObject.toDto()

      assertThat(dto.name).isEqualTo("LATTE")
  }
  ```
* All test classes are suffixed with `Test`. Test categories are defined with JUnit5 tags.
  ```kotlin
  @Tag("Integration")
  class OrderProcessingRestClientTest {
  ```
* All test methods start with `should_`.
  ```kotlin
  @Test
  fun should_map_Drink_to_DTO_with_name() {
  ```
* Use `given / then` syntax of Mockito rather than `when / verify`
  ```kotlin
  given(client.find(ingredient)).willReturn(response)
  
  then(consumer).should(times(1)).processNext()
  ```

### Hexagonal architecture

* All objects in the domain model are immutable.
  * They never have setters.
  * Fields are `val`.
  * Collections are not mutable.