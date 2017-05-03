API Listing Plugin
======================
Springfox provides a `ApiListingBuilderPlugin` to extend the Swagger model at the REST API resource level. In terms of Spring, a API resource is any Java class annotated with `@RestController` or `@Controller` annotation.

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

## Custom Annotation
Our example annotation, `Classification`, is at the class-level and has the following attributes: `kingdom`, `phylum`, `clazz`, `order`, `family`, `genus`, and `species`. All the attributes are of string type.  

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
The `@Classification` is used at the class level. Here is an example of the annotation used on `ElephantController` class with all the details of an elephant taxonomy. 

Given this annotated class,
```java
@RestController
@Classification(kingdom = "Animalia", phylum = "Chordata", clazz = "Mammalia",
        order = "Proboscidea", family = "Elephantidae", genus = "Loxodonta",
        species = "Loxodonta africana")
public class ElephantController {
    ...
}
```

The output of `@Classification` will appear like this:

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

## Custom Plugin
The example class `ClassificationApiListingBuilder` implements the `ApiListingBuilderPlugin` interface. In the method `apply`, it checks if the controller class is annotated with `@Classification`. If the annotation exists, the plugin creates a new tag name with the attributes specified in the `@Classification`.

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