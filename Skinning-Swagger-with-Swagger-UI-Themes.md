Swagger Look and Feel
======================
Though Swagger provides a decent UI, it doesn't come with any built-in themes. If for any reason you don't like the default green on white look, you have to download the Swagger UI and manipulate the `html` and `css` files to achieve the desired look.

[[img/group-animal.png]]

Luckily for us, quite a few different 3rd party libraries are available for skinning Swagger UI. In this example,skinning of Swagger UI is dependent on [Swagger UI Themes](http://meostrander.com/swagger-ui-themes/) library. Swagger UI Themes is a collection of six different themed stylesheets - `Feeling Blue`, `Flattop`, `Monokai`, `Material`, `Muted`, `Newspaper`, and `Outline`. The `Feeling Blue` is the theme chosen for the `menagerie` project.

## Skinning
Add the `download-maven-plugin` plugin to your `pom.xml` to download the `swagger-ui-themes` version `3.0.0` zip file from the Github repository.

```xml
<plugin>
    <groupId>com.googlecode.maven-download-plugin</groupId>
    <artifactId>download-maven-plugin</artifactId>
    <version>1.3.0</version>
    <executions>
        <execution>
            <phase>process-resources</phase>
            <goals>
                <goal>wget</goal>
            </goals>
            <configuration>
                <url>
                    https://github.com/ostranme/swagger-ui-themes/archive/v3.0.0.zip
                </url>
            <unpack>true</unpack>
            <outputDirectory>${project.build.directory}</outputDirectory>
        </configuration>
    </execution>
    </executions>
</plugin>
```

Once the `swagger-ui-themes` is downloaded, add the `maven-antrun-plugin` plugin to manipulate the `swagger-ui.html` file. Here the content of `header` tag in the `swagger-ui.html` is replaced with `<link href='webjars/springfox-swagger-ui/themes/2.x/theme-feeling-blue.css' rel='stylesheet'/>` to achieve the `Feeling Blue` look and feel.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>1.8</version>
    <executions>
        <execution>
            <phase>prepare-package</phase>
            <goals>
                <goal>run</goal>
            </goals>
            <configuration>
                <tasks>
                    <sequential>
                        <echo>Add theme</echo>
                        <replace token="&lt;/head&gt;"
                                value="&lt;link href='webjars/springfox-swagger-ui/themes/2.x/theme-feeling-blue.css' rel=&quot;stylesheet&quot;/&gt;&lt;/head&gt;"
                                dir="${project.build.directory}/classes/META-INF/resources">
                            <include name="swagger-ui.html"/>
                        </replace>
                    </sequential>
                </tasks>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Here is the new Swagger front page with the new `Feeling Blue` look and feel: 

[[img/skinned-swagger-feeling-blue.png]]
