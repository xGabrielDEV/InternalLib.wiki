# Introduction

To use it in your projects, first add the project as a dependency in your ``plugin.yml``, it should look like this:

```yaml
name: ProjectName
main: me.gabriel.project.com.Name
version: 1.0
depend: [InternalLib] 
```

Now, if you're not using Maven or Gradle, all you need to do
is download the jar of the project and put it as a library in your plugin. Else, check the tutorials below:

<h2>Maven</h2>

Inside your pom.xml, put that in:
```xml
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
    
    <dependency>
        <groupId>com.github.xGabrielDEV</groupId>
        <artifactId>InternalLib</artifactId>
        <version>Tag</version>
    </dependency>
```

<h2>Gradle</h2>

Inside your build.gradle, put that in:

```groovy
    repositories {
        maven { url 'https://jitpack.io' }
    }
    
    dependencies {
        implementation 'com.github.xGabrielDEV:InternalLib:Tag'
    }
```

Now you can finnaly move to the [second page](https://github.com/xGabrielDEV/InternalLib/wiki/InternalLib-Basics)!
