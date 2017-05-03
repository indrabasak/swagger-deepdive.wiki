Request
======================
If a REST operation requires a request body as JSON body, the Swagger requires an input stream looking like a normal 
JSON object. For example, in the case of `Lion API`, the `POST` operation requires a JSON body looking something like this:
```javascript
{
    "name": "Simba", 
    "gender": "MALE" 
}
```

The corresponding Swagger UI will look like:
[[img/simple-request-body.png]]



## Graphical Editor
This becomes relatively painful if the JSON request body is complex. Springfox provides `UiConfiguration` class to 
manipulate the look and feel of the UI in a limited way. Setting the jsonEditor` input parameter to `true` turns the 
request body into a graphical view.

The `UiConfiguration` is declared in the `SwaggerConfiguration` class.
```java
@Configuration
@EnableSwagger2
public class SwaggerConfiguration {
    @Bean
    public UiConfiguration uiConfig() {
        return new UiConfiguration(
             null,
             "none",
             "alpha",
             "schema",
             UiConfiguration.Constants.DEFAULT_SUBMIT_METHODS,
             true,
             true,
             60000L);
        }
}
```

Give this UI configuration, the Swagger UI for `POST` operation of the `Lion API` will look like:
[[img/graphical-request-body.png]]