https://dzone.com/articles/how-use-spring-resttemplate-0


https://elbauldelprogramador.com/buenas-practicas-para-el-diseno-de-una-api-restful-pragmatica/


`<?xml version="1.0" encoding="UTF-8"?>`
`<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
    `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`


    `<modelVersion>4.0.0</modelVersion>`
	`<groupId>com.kn.wire</groupId>`
	`<artifactId>WireLogExtractor</artifactId>`
	`<packaging>jar</packaging>`
	`<version>0.0.1-SNAPSHOT</version>`
	`<name>WireLogExtractor</name>`
	`<url>http://maven.apache.org</url>`
	`<description>Java application for easy logging extraction</description>`

	`<properties>`
	 	`<start-class>com.kn.wire.application.WireLogExtractor</start-class>`
		`<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`
		`<java.version>1.8</java.version>`
		`<spring.core.version>5.0.3.RELEASE</spring.core.version>`
		`<junit.version>4.8.1</junit.version>`
		`<maven.compiler.source>1.8</maven.compiler.source>`
    	`<maven.compiler.target>1.8</maven.compiler.target>`
	`</properties> `
    
   
    `<dependencies>`
       `<!-- https://mvnrepository.com/artifact/org.springframework/spring-core -->`
		`<dependency>`
		    `<groupId>org.springframework</groupId>`
		    `<artifactId>spring-core</artifactId>`
		    `<version>${spring.core.version}</version>`
		`</dependency>`
		`<!-- https://mvnrepository.com/artifact/junit/junit -->`
		`<dependency>`
		    `<groupId>junit</groupId>`
		    `<artifactId>junit</artifactId>`
		    `<version>${junit.version}</version>`
		    `<scope>test</scope>`
		`</dependency>`
		
    `</dependencies>`
	`<build>`
        `<plugins>`
                `<plugin>`
                    `<groupId>org.springframework.boot</groupId>`
                    `<artifactId>spring-boot-maven-plugin</artifactId>`
                    `<version>1.5.6.RELEASE</version>`
                    `<configuration>`
                        `<mainClass>com.kn.wire.application.WireLogExtractor</mainClass>`
                    `</configuration>`
                    `<executions>`
                        `<execution>`
                            `<goals>`
                                `<goal>repackage</goal>`
                            `</goals>`
                        `</execution>`
                    `</executions>`
                `</plugin>`
            `<plugin>`
                `<artifactId>maven-compiler-plugin</artifactId>`
                `<version>3.1</version>`
                `<configuration>`
                    `<fork>true</fork>`
                    `<executable>C:\Program Files\Java\jdk1.8.0_144\bin\javac.exe</executable>`
                `</configuration>`
            `</plugin>`
        `</plugins>`
        `<pluginManagement>`
            `<plugins>`
                `<plugin>`
                    `<artifactId>maven-resources-plugin</artifactId>`
                    `<version>2.7</version>`
                `</plugin>`
            `</plugins>`
        `</pluginManagement>`
    `</build>`
    


`</project>`