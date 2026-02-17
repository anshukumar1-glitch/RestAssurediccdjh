### What is RequestSpecification?
✅ Definition

RequestSpecification is an interface in Rest Assured that represents the complete configuration of an HTTP request before it is sent.

In simple words:
It is a blueprint of your HTTP request.
It contains:

Base URI
Base Path
Headers
Query parameters
Path parameters
Cookies
Authentication
Body
Logging configuration
Filters
Timeouts
Everything that defines a request lives inside it.

RequestSpecification solves:

✔ Reusability
✔ Centralized configuration
✔ Cleaner test methods
✔ Framework-level abstraction

->Basic Example Without Builder
```java
RequestSpecification reqSpec = 
    RestAssured.given()
        .baseUri("https://reqres.in")
        .contentType(ContentType.JSON);

using the reqSpec part:

given()
    .spec(reqSpec)
.when()
    .get("/api/users/2")
.then()
    .statusCode(200);

```

### What is RequestSpecBuilder?
✅ WHAT

RequestSpecBuilder is a builder class in Rest Assured used to construct a RequestSpecification object in a clean, structured, reusable way.

It follows the Builder Design Pattern.
In simple words:
RequestSpecBuilder helps you build a RequestSpecification step by step.
It does NOT send requests.
It only builds configuration.

```java
import io.restassured.builder.RequestSpecBuilder;
import io.restassured.specification.RequestSpecification;

public class BaseTest {

    protected RequestSpecification requestSpec;

    @BeforeClass
    public void setup() {

        requestSpec = new RequestSpecBuilder()
                .setBaseUri("https://reqres.in")
                .addHeader("Content-Type", "application/json")
                .build();
    }
}

using it

given()
    .spec(requestSpec)
.when()
    .get("/api/users/2")
.then()
    .statusCode(200);
```
With Builder Design pattern 
  ->Cleaner separation of concerns codes.
