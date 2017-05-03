Renaming
=====================


## @Api

```java
@RestController
@Slf4j
@Api(value = "Lion API", description = "Lion API", 
    produces = "application/json")
public class LionController {

}
```

```java
@RestController
@Api(value = "Tiger API", description = "Tiger API",
    produces = "application/json")
public class TigerController {

}
```

```java
@RestController
@Slf4j
@Api(value = "Elephant API", description = "Elephant API",
    produces = "application/json")
public class ElephantController {

}
```