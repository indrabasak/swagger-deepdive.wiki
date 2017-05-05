Swagger Default Look and Feel
===================================
The Swagger front page header comes with a green background with a Swagger logo and a `Swagger` text as the title.

[[img/default-swagger-image.png]]

Clicking the logo or the title takes you to the `swagger.io` site. Once you navigate form the front page to another tab on your browser, the Swagger tab displays the Swagger logo as the `favicon`. 

[[img/default-swagger-fav-icon.png]]

## Customizing Logo and Favicon

```xml
<!--
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>${swagger.version}</version>
</dependency>
 -->       
```

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <version>3.0.0</version>
    <executions>
        <execution>
            <id>unpack</id>
            <phase>prepare-package</phase>
             <goals>
                 <goal>unpack</goal>
             </goals>
         </execution>
    </executions>
    <configuration>
        <artifactItems>
            <artifactItem>
                <groupId>io.springfox</groupId>
                <artifactId>springfox-swagger-ui</artifactId>
                <version>2.6.1</version>
                <type>jar</type>
                outputDirectory>${project.build.directory}/classes</outputDirectory>
            </artifactItem>
        </artifactItems>
    </configuration>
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
                        <echo>Replacing images</echo>
                        <copy todir="${project.build.directory}/classes/META-INF/resources/webjars/springfox-swagger-ui/images">
                            <fileset dir="${project.build.directory}/classes/images">
                                <include name="**"/>
                            </fileset>
                        </copy>
                        <echo>Rename swagger to Menagerie</echo>
                        <replace token="&quot;logo__title&quot;&gt;swagger" value="&quot;logo__title&quot;&gt;Menagerie" dir="${project.build.directory}/classes/META-INF/resources">
                            <include name="swagger-ui.html"/>
                        </replace>
                        <echo>Replace swagger.io link to blank</echo>
                        <replace token="http://swagger.io" value="" dir="${project.build.directory}/classes/META-INF/resources">
                            <include name="swagger-ui.html"/>
                        </replace>
                    </sequential>
                </tasks>
            </configuration>
        </execution>
    </executions>
</plugin>
```
TODO

[[img/custom-swagger-image.png]]

TODO

[[img/custom-swagger-fav-icon.png]]