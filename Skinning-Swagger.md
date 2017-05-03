Swagger Look and Feel
======================


dddd
[[img/group-animal.png]]


## Skinning
TODO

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
                    https://github.com/ostranme/swagger-ui-themes/archive/v${swagger.ui.themes.version}.zip
                </url>
            <unpack>true</unpack>
            <outputDirectory>${project.build.directory}</outputDirectory>
        </configuration>
    </execution>
    </executions>
</plugin>
```
TODO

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

[[img/skinned-swagger-feeling-blue.png]]
