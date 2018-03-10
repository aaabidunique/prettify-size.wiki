# Including in your project
prettify-size is made available through [jitpack.io](https://jitpack.io).

**There is mainly two way to integrate this plugin.**

#### Using pom for fetching dependency from jitpack.io
Use pom based repository for fetching plugin  i.e
1. Add  this in your pom.xml 
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```
#### Using proxy repository in private nexus repository


2. If you are using private nexus repository then,<br/>
2.1. Add https://jitpack.io as a new maven2 (proxy) repository in Nexus.<br/>
2.2. Add that repository to Maven-public group.<br/>

#### At last add plugin in your pom.xml

[![JitPack](https://img.shields.io/jitpack/v/aaabidunique/prettify-size.svg)](https://jitpack.io/#aaabidunique/prettify-size)

Add this to your `pom.xml` file (make sure to change LATEST with the version in the JitPack badge above):
```xml
    <dependency>
		<groupId>com.github.aaabidunique</groupId>
		<artifactId>prettify-size</artifactId>
		<version>LATEST</version>
	</dependency>
```

or
Add this to your `build.gradle` file (make sure to change LATEST with the version in the JitPack badge above):
```xml
    compile 'com.github.aaabidunique:prettify-size:LATEST'
```