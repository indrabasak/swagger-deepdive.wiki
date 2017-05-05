Parameter Plugin
======================
Swagger provides a `@ApiParam` annotation to add more details on the parameters. The `defaultvalue` attribute of the `@ApiParam` allows you to specify a default value. Swagger will use the value of the `defaultvalue` if one exists. 

Springfox provides a `ParameterBuilderPlugin` plugin to extend the Swagger model at the method parameter level. Our example plugin will modify the default values stated in the `defaultvalue` attribute of the `@ApiParam` annotation.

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
Here is an example of `@ApiParam` annotation with default values used on the `LionController` class. In this example, a default value of a `@ApiParam` matching the value `ISO_DATE_TIME` or `UUID` gets replaced with the current date time in ISO 8601 format or a random UUID string respectively.

Given this annotated method parameter,
```java
@RequestMapping(method = RequestMethod.POST, value = LION_URL,
            consumes = MediaType.APPLICATION_JSON_VALUE,
            produces = MediaType.APPLICATION_JSON_VALUE)
@ResponseStatus(HttpStatus.CREATED)
public Lion create(
    @ApiParam(value = "Transaction ID as UUID", 
        defaultValue = TYPE_UUID)
    @RequestHeader(HEADER_TXN_ID) UUID txnId,
    @ApiParam(value = "ISO formatted Transaction Date", 
        defaultValue = TYPE_ISO_DATE_TIME)
    @RequestHeader(HEADER_TXN_DATE) 
        @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) Date txnDate,
    @RequestBody MenagerieRequest request) {

    return service.create(request);
}
```

The output will appear like this:

[[img/uiid-date-default-values.png]]

## Custom Plugin
The example class `UiidAndDateParameterBuilder` implements the `ParameterBuilderPlugin` interface. In the method `apply`, checks if a method parameter is annotated with `@ApiParam`. If the annotation exists, the plugin checks if the default value matches the value `ISO_DATE_TIME` or `UUID`. If it's `ISO_DATE_TIME`, it replaces the default value with current date time in ISO 8601 format. Im case of `UUID`, it replaces it with a random UUID string.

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