Operation Plugin
======================
Springfox provides a `OperationBuilderPlugin` to extend the Swagger model at the REST operation (method) level. In this example, we will create a custom method-level annotation to create a new JSON object named `Since`.

## Custom Annotation
Our example annotation `ApiOperationSince` is at the method-level and has two attributes named `value` and `description`. Both the attributes are of string types.

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiOperationSince {
    String value() default "";

    String description() default "";
}
```

## Usage
Here is an example of `ApiOperationSince` used on `create` method of the `TigerController`.
```java
@ApiOperationSince(value = "1.0", description = "Release 1.0")
@RequestMapping(method = RequestMethod.POST, value = TIGER_URL,
        consumes = MediaType.APPLICATION_JSON_VALUE,
        produces = MediaType.APPLICATION_JSON_VALUE)
@ResponseStatus(HttpStatus.CREATED)
public Tiger create(
        @ApiParam(value = "Transaction ID as UUID", defaultValue = TYPE_UUID)
        @RequestHeader(HEADER_TXN_ID) UUID txnId,
        @ApiParam(value = "ISO formatted Transaction Date", defaultValue = TYPE_ISO_DATE_TIME)
        @RequestHeader(HEADER_TXN_DATE) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) Date txnDate,
        @RequestBody MenagerieRequest request) {
    return service.create(request);
}
```

## Custom Plugin

```java
@Component
@Order(SwaggerPluginSupport.SWAGGER_PLUGIN_ORDER + 1002)
@Slf4j
public class SinceOperationBuilder implements OperationBuilderPlugin {

    @Override
    public void apply(OperationContext context) {
        Optional<ApiOperationSince> annotation =
                context.findAnnotation(ApiOperationSince.class);
        if (annotation.isPresent() && annotation.get().value() != null) {
            String value = annotation.get().value();
            String description = annotation.get().description();
            ObjectVendorExtension ext = new ObjectVendorExtension("Since");
            if (description != null) {
                ext.addProperty(
                        new StringVendorExtension("description", description));
            }
            ext.addProperty(new StringVendorExtension("value", value));

            context.operationBuilder().extensions(
                    Collections.singletonList(ext));
            log.debug("Added since ", value);
        }
    }

    @Override
    public boolean supports(DocumentationType documentationType) {
        return true;
    }
}
```

## Result
```javascript
/tigers: {
    post: {
        tags: [
            "A2"
        ],
        summary: "Creates a Tiger.",
        description: "Requires a Tiger name and gender.",
        operationId: "createUsingPOST_2",
        ...
        Since: {
            description: "Release 1.0",
            value: "1.0"
        }
    }
}