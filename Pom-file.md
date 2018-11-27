<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.javasampleapproach.cassandra</groupId>
	<artifactId>SpringDataCassandra</artifactId>
	<version>0.0.1</version>
	<packaging>jar</packaging>

	<name>SpringDataCassandra</name>
	<description>SpringDataCassandra</description>

	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.1.0.RELEASE</version>
		<relativePath /> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<!-- https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-data-cassandra-reactive -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-cassandra-reactive</artifactId>
			<version>2.1.0.RELEASE</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/org.springframework.data/spring-data-cassandra -->
		<dependency>
			<groupId>org.springframework.data</groupId>
			<artifactId>spring-data-cassandra</artifactId>
		</dependency>

		<dependency>
			<groupId>io.vertx</groupId>
			<artifactId>vertx-reactive-streams</artifactId>
			<version>3.5.4</version>
		</dependency>

		<!-- <dependency> <groupId>com.englishtown.vertx</groupId> <artifactId>vertx-cassandra</artifactId> 
			<version>3.6.0</version> </dependency> <dependency> <groupId>com.datastax.cassandra</groupId> 
			<artifactId>cassandra-driver-mapping</artifactId> <version>3.6.0</version> 
			</dependency> -->

		<!-- Optional Dependencies -->
		<!-- <dependency> <groupId>com.englishtown.vertx</groupId> <artifactId>vertx-hk2</artifactId> 
			<version>3.6.0</version> <optional>true</optional> </dependency> <dependency> 
			<groupId>com.englishtown.vertx</groupId> <artifactId>vertx-guice</artifactId> 
			<version>3.6.0</version> <optional>true</optional> </dependency> <dependency> 
			<groupId>com.englishtown.vertx</groupId> <artifactId>vertx-when</artifactId> 
			<optional>true</optional> </dependency> Test Dependencies <dependency> <groupId>com.englishtown.vertx</groupId> 
			<artifactId>vertx-cassandra</artifactId> <type>test-jar</type> <scope>test</scope> 
			</dependency> -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<!-- https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-devtools -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
		</dependency>
	</dependencies>




	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>


</project>
