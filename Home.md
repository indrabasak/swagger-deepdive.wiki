[[img/menagerie.jpg]]

Menagerie
======================
This is an example Springfox example project where different features of Swagger and Springfox are explored in depth. The project consist of endpoints of different animals and birds which are part of a menagerie. According to wikipedia, "A menagerie is a collection of captive animals, frequently exotic, kept for display; or the place where such a collection is kept, a precursor to the modern zoological garden."

The menagerie project consist of multiple controllers exposing different REST endpoints: `ElephantController`, `LionController`, `ParrotController`, `TigerController`, and `ToucanController`. The backend services are supported by HSQLDB, a in-memory database, and JPA.

The menagerie application is based on **Springfox 2.6.1** version. To begin with, the following Maven dependencies should be added to your `pom/xml`. 

```xml
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>2.6.1</version>
</dependency>
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.6.1</version>
</dependency>
```
As we go over different examples, we will add or remove dependencies as needed.

The customization of Springfox and Swagger can be classified into two broad categories:

1. **Custom Swagger UI:** Changes which directly affects the Swagger UI.
   1. [[Multiple Swagger Groups]]
   1. [[Renaming and Sorting REST Controllers]]
   1. [[Graphical Editing of Request Body]]
   1. [[Custom Swagger Images]]
   1. [[Skinning Swagger with Swagger UI Themes]]

1. **Springfox Extension:** Changes affecting the Swagger model (in some cases UI) by extending the Springfox plugins.
   1. [[Custom API Listing Builder Plugin]]
   1. [[Custom Operation Builder Plugin]]
   1. [[Custom Parameter Builder Plugin]]





