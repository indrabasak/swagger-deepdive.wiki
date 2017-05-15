Swagger Default Look and Feel
===================================
The Swagger front page header comes with a green background with a Swagger logo and a `Swagger` text as the title.

[[img/default-swagger-image.png]]

Clicking the logo or the title takes you to the `swagger.io` site. Once you navigate form the front page to another tab on your browser, the Swagger tab displays the Swagger logo as the `favicon`. 

[[img/default-swagger-fav-icon.png]]

## Customizing Logo and Favicon
If you desire to customize the default images, create a folder named `images` under `resources`. Create four images and copy them to `images` folder as shown below: 

[[img/images-folder.png]]

Remove the `springfox-swagger-ui` maven dependency from your `pom.xml`.
```xml
<!--
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.6.1</version>
</dependency>
 -->       
```

Add the following `maven-dependency-plugin` plugin to your `pom.xml`. It downloads `springfox-swagger-ui` jar and unpacks it in the `classes` folder under `target` directory.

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

Add the following `maven-antrun-plugin` plugin task to copy all the image files from the `images` folder under the `resources` directory to `target/classes/META-INF/resources/webjars/springfox-swagger-ui/images` directory. This replaces all the old images.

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
                        <echo>Replacing Images Task</echo>
                        <copy todir="${project.build.directory}/classes/META-INF/resources/webjars/springfox-swagger-ui/images">
                            <fileset dir="${project.build.directory}/classes/images">
                                <include name="**"/>
                            </fileset>
                        </copy>
                    </sequential>
                </tasks>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## Renaming the Title
Add the following `maven-antrun-plugin` plugin task to replace the `Swagger` text to `Menagerie`.

```xml
<echo>Rename Title Task</echo>
<replace token="&quot;logo__title&quot;&gt;swagger" 
        value="&quot;logo__title&quot;&gt;Menagerie" 
        dir="${project.build.directory}/classes/META-INF/resources">
    <include name="swagger-ui.html"/>
</replace>
```

## Disabling the Link
Add the following `maven-antrun-plugin` plugin task to disable the `swagger.io` link:

```xml
<replace token="http://swagger.io" value="" 
        dir="${project.build.directory}/classes/META-INF/resources">
    <include name="swagger-ui.html"/>
</replace>
```

After all the changes, `maven-antrun-plugin` plugin looks like:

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
                        <echo>Replacing Images Task</echo>
                        <copy todir="${project.build.directory}/classes/META-INF/resources/webjars/springfox-swagger-ui/images">
                            <fileset dir="${project.build.directory}/classes/images">
                                <include name="**"/>
                            </fileset>
                        </copy>
                        <echo>Rename Title Task</echo>
                        <replace token="&quot;logo__title&quot;&gt;swagger" value="&quot;logo__title&quot;&gt;Menagerie" 
                                dir="${project.build.directory}/classes/META-INF/resources">
                            <include name="swagger-ui.html"/>
                        </replace>
                        <echo>Disasbling swagger.io Link Task</echo>
                        <replace token="http://swagger.io" value="" 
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

Here is the new Swagger front page with the new custom logo and title:
[[img/custom-swagger-image.png]]

Here is the new custom favicon:

[[img/custom-swagger-fav-icon.png]]