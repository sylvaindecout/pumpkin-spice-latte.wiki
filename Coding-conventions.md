> This page is only meant to contain conventions, adopted to ensure global consistency. Principles universally considered as good practices are not relevant here.

# Spring Boot stack

## Tests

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

## Hexagonal architecture

* All objects in the domain model are immutable.
  * They never have setters.
  * Fields are `val`.
  * Collections are not mutable.