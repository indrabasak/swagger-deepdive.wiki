API Listing Plugin
======================
Springfox provides a `ApiListingBuilderPlugin` to extend the Swagger model at the REST operation level. An operation is considered as an unique combination of a path and a HTTP method. In terms of Spring, any Java method annotated with `@RequestMapping`.

In this example, we will create a custom method-level annotation which will generate a new JSON object named `Since`. The new JSON object is not reflected on the Swagger UI.

## Custom Annotation
Our example annotation `ApiOperationSince` is at the method-level and has two attributes `value` and `description`. Both the attributes are of string type. The `value` of the annotation specifies the product version when the operation was added to the API specification. The `description` is a short description of the release. 

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Inherited
public @interface Classification {
    String kingdom() default "";

    String phylum() default "";

    String clazz() default "";

    String order() default "";

    String family() default "";

    String genus() default "";

    String species() default "";
}
```

## Usage
The `@ApiOperationSince` is used at the operation level. Here is an example of the annotation used on `create` method of the `TigerController`. For example, the `create` operation was added in Release 1.0, the `value` is stated as 1.0. The `description` is a short description of the release. 

```java
@RestController
@Classification(kingdom = "Animalia", phylum = "Chordata", clazz = "Mammalia",
        order = "Proboscidea", family = "Elephantidae", genus = "Loxodonta",
        species = "Loxodonta africana")
public class ElephantController {
    ...
}
```

## Custom Plugin
The example class `SinceOperationBuilder` implements `OperationBuilderPlugin` interface. In the method `apply`, check if the operation is annotated with `@ApiOperationSince`. If the custom annotation exists, creates a new `ObjectVendorExtension` which will generate a new JSON model called `Since`.

```java
@Component
@Order(SwaggerPluginSupport.SWAGGER_PLUGIN_ORDER + 1001)
public class ClassificationApiListingBuilder implements ApiListingBuilderPlugin {

    @Override
    public void apply(ApiListingContext context) {
        Classification
                annotation = findAnnotation(
                context.getResourceGroup().getControllerClass(),
                Classification.class);
        if (annotation != null) {
            addTagName(context, annotation);
        }
    }

    @Override
    public boolean supports(DocumentationType documentationType) {
        return true;
    }

    private void addTagName(ApiListingContext context, Classification clsfn) {
        ApiListingBuilder builder = context.apiListingBuilder();
        Set<String> newTagNames = newHashSet();
        String value = clsfn.toString();
        int index = value.indexOf("Classification");
        if (index >= 0) {
            value = value.substring(index);
        }
        newTagNames.add(value);
        builder.tagNames(newTagNames);
    }
}
```

## Output
The output of `@ApiOperationSince` will appear as a `Since` JSON object. Here is an example:

```javascript
tags:[  
   {  
      name:"Classification(phylum=Chordata, genus=Loxodonta, species=Loxodonta africana, family=Elephantidae, clazz=Mammalia, kingdom=Animalia, order=Proboscidea)",
      description:"Elephant API"
   },
   {  
      name:"A3",
      description:"Elephant API"
   }
]
```