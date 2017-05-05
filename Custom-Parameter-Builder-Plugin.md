Parameter Plugin
======================
Springfox provides a `ParameterBuilderPlugin` to extend the Swagger model at the method parameter level. In terms of Spring, a API resource is any Java class annotated with `@RestController` or `@Controller` annotation.

In this example, we will create a custom class-level annotation which will generate a new JSON tag named `Classification` which contains all the grouping information of a menagerie resident (animal or bird). The new tag is not shown on the Swagger UI.

## Maven Dependency Changes
Make sure to add the `Springfox Spi` library.

```xml
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-spi</artifactId>
    <version>2.6.1</version>
</dependency>
```

## Usage
Here is an example of `@ApiParam` annotation with default values used on `LionController` class. In this example, the 
default values of a `@ApiParam` matching strings `ISO_DATE_TIME` or `UUID` gets replaced with the current date time 
in ISO 8601 format and a randowm UUID string respectively.

Given this annotated class,
```java
@RequestMapping(method = RequestMethod.POST, value = LION_URL,
            consumes = MediaType.APPLICATION_JSON_VALUE,
            produces = MediaType.APPLICATION_JSON_VALUE)
@ResponseStatus(HttpStatus.CREATED)
public Lion create(
    @ApiParam(value = "Transaction ID as UUID", defaultValue = TYPE_UUID)
    @RequestHeader(HEADER_TXN_ID) UUID txnId,
    @ApiParam(value = "ISO formatted Transaction Date", defaultValue = TYPE_ISO_DATE_TIME)
    @RequestHeader(HEADER_TXN_DATE) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) Date txnDate,
    @RequestBody MenagerieRequest request) {
    return service.create(request);
}
```

The output will appear like this:

[[img/uiid-date-default-values.png]]

## Custom Plugin
The example class `UiidAndDateParameterBuilder` implements the `ParameterBuilderPlugin` interface. In the method `apply`, 
it checks if a method paramter is annotated with `@ApiParam`. If the annotation exists, the plugin checks if the
default value matches `ISO_DATE_TIME` or `UUID`. If it's `ISO_DATE_TIME`, it replaces it with current date time in 
ISO 8601 format. Im case of `UUID`, it replaces it with a random UUID string.

```java
@Component
@Order(SwaggerPluginSupport.SWAGGER_PLUGIN_ORDER + 1000)
public class UiidAndDateParameterBuilder implements ParameterBuilderPlugin {

    public static final String TYPE_ISO_DATE_TIME = "ISO_DATE_TIME";

    public static final String TYPE_UUID = "UUID";

    @Override
    public boolean supports(DocumentationType delimiter) {
        return pluginDoesApply(delimiter);
    }

    public void apply(ParameterContext context) {
        Optional<ApiParam> apiParam =
                context.resolvedMethodParameter().findAnnotation(
                        ApiParam.class);

        if (apiParam.isPresent() && apiParam.get().defaultValue() != null &&
                (apiParam.get().defaultValue().equals(TYPE_ISO_DATE_TIME) ||
                        apiParam.get().defaultValue().equals(TYPE_UUID))) {
            context.parameterBuilder().name(emptyToNull(apiParam.get().name()));
            context.parameterBuilder().description(
                    emptyToNull(apiParam.get().value()));
            context.parameterBuilder().parameterAccess(
                    emptyToNull(apiParam.get().access()));

            String defaultValue = apiParam.get().defaultValue();
            if (TYPE_UUID.equals(defaultValue)) {
                defaultValue = UUID.randomUUID().toString();
            } else if (TYPE_ISO_DATE_TIME.equals(defaultValue)) {
                defaultValue = ZonedDateTime.now().format(
                        DateTimeFormatter.ISO_INSTANT);
            }
            context.parameterBuilder().defaultValue(defaultValue);

            context.parameterBuilder().allowMultiple(
                    apiParam.get().allowMultiple());
            context.parameterBuilder().required(apiParam.get().required());
        }
    }
}
```