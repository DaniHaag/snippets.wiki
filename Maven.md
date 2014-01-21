### Access maven dependency paths

to reference the maven dependencies in the pom.xml there are two ways artifacts need to be in the dependency tree already
[see stackoverflow](http://stackoverflow.com/questions/2359872/can-i-use-the-path-to-a-maven-dependency-as-a-property)

1. the easiest is the following that seems to be supported in maven-antrun-plugin only
    `${maven.dependency.<groupid>.<artifactid>[.<classifier>].<packaging>.path}`
    eg `${maven.dependency.junit.junit.jar.path}`

2. this is reported to work in more plugins. It does not work for all plugins so. 
    `${<groupid>:<artifactid>:<packaging>[:<classifier>]}`
    eg `${junit:junit:jar}`
```
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <executions>
               <execution>
                     <goals>
                         <goal>properties</goal>
                     </goals>
               </execution>
            </executions>
    </plugin>
```

3. a more dirty alternative is to export the path from the maven-antrun-plugin
```
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-antrun-plugin</artifactId>
				<version>1.7</version>
				<executions>
					<execution>
						<phase>process-resources</phase>
						<id>get dependencies</id>
						<configuration>
							<target>
								<property name="ant-junit" value=">${junit:junit:jar}"></property>
							</target>
							<exportAntProperties>true</exportAntProperties>
						</configuration>
						<goals>
							<goal>run</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
    ```