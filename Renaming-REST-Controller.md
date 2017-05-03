Resource Naming
=====================
In absence of any class-level `@Api` annotation, a controller's tag and description depends based on its class name. In the case of `TigerController` class, the generated JSON will look like,

```javascript
{
    name: "tiger-controller",
    description: "Tiger Controller"
}
```

The corresponding Swagger UI will look like, 

[[img/default-contoller-name.png]]

The controllers are rendered on the UI sorted based on their controller names in descending order. 

## Renaming 
If you don't like the internal implementation, such as the controller name, to be leaked to the outside world, you can take advantage of Swagger `@Api` annotation.

You can use the `description` attribute of `@Api` to rename the controller and use the `tag` attribute to sort the controllers. 

Given this annotated controllers with `@Api` annotation, 

```java
@RestController
@Slf4j
@Api(description = "Lion API", produces = "application/json", tags = {"A1"})
public class LionController {

}
```

```java
@RestController
@Api(description = "Tiger API", produces = "application/json", tags = {"A2"})
public class TigerController {

}
```

```java
@RestController
@Slf4j
@Api(description = "Elephant API", produces = "application/json", tags = {"A3"})
public class ElephantController {

}
```

The UI will look like,
[[img/renamed-sorted-controller.png]]

The corresponding JSON will look like,
```javascript
tags: [
    {
        name: "A1",
        description: "Lion API"
    },
    {
        name: "A2",
        description: "Tiger API"
    },
    {
        name: "A3",
        description: "Elephant API"
    }
]
```
