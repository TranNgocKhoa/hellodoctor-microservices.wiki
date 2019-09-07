In this project, I build project structure using Multi-module project with Maven. This project structure will make me more easier when manage my modules. I can create some common modules and import them to other modules. Moreover, I can execute common commands for all project like `mvn clean`, `mvn package`,...

### In parent project, I declare **packaging** tag like this:
```
    <packaging>pom</packaging>
```

This will tell Maven that I want to make this is a container of other modules, in other word, the project that aggregate other projects.


### Because of using **Java 11**, I declare these tags:

```
    <!--for java 11-->
    <dependency>
        <groupId>com.sun.xml.bind</groupId>
        <artifactId>jaxb-core</artifactId>
        <version>2.3.0.1</version>
    </dependency>
    <dependency>
        <groupId>javax.xml.bind</groupId>
        <artifactId>jaxb-api</artifactId>
        <version>2.3.1</version>
    </dependency>
    <dependency>
        <groupId>com.sun.xml.bind</groupId>
        <artifactId>jaxb-impl</artifactId>
        <version>2.3.1</version>
    </dependency>
    <!--for java 11-->
```

### dependencyManagement
There are many subprojects using **Spring Cloud**, so I declared **dependencyManagement** in `parent pom` file
```
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
```

### Finally, **modules** tag declares what are submodules in this project

```
    <modules>
        <module>config-server</module>
        <module>discovery</module>
    </modules>
```