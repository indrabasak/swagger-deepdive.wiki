fffff


[[img/default-swagger-image.png]]

TODO

[[img/default-swagger-fav-icon.png]]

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