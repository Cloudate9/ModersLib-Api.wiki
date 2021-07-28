This project uses Jitpack.

Add JitPack repository using Maven

```Maven

	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>

```

Add ModersLib as dependency using Maven

```Maven

	<dependency>
	    <groupId>com.github.awesomemoder316</groupId>
	    <artifactId>moderslibapi</artifactId>
	    <version>(Replace with version found in releases)</version>
            <scope>provided</scope>
	</dependency>

```

Relocate using Maven Shade

```Maven

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-shade-plugin</artifactId>
      <version>3.1.0</version>
      <configuration>
        <relocations>
          <relocation>
            <pattern>dev.triumphteam</pattern>
            <pattern>kotlin</pattern>
            <pattern>net.kyori</pattern>
            <pattern>net.wesjd</pattern>
            <pattern>org.bstats</pattern>
            <!-- Do **NOT** replace this with your package! -->
            <shadedPattern>me.awesomemoder316.lib.api</shadedPattern>
          </relocation>
        </relocations>
      </configuration>
      <executions>
        <execution>
          <phase>package</phase>
          <goals>
            <goal>shade</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>

```

Add JitPack repository using Gradle Groovy

```Gradle

	repositories {
		...
		maven { url 'https://jitpack.io' }
	}

```

Add ModersLib as dependency using Gradle Groovy

```Gradle

	dependencies {
	        compileOnly 'com.github.awesomemoder316:moderslibapi:(Replace with version found in releases)'
	}

```

Relocate using Shadow on Gradle Groovy

```Gradle

plugins {
  id "com.github.johnrengelman.shadow" version "7.0.0"
}

shadowJar {
    relocate 'dev.triumphteam', 'me.awesomemoder316.lib.api')
    relocate('kotlin', 'me.awesomemoder316.lib.dependencies')
    relocate('net.kyori', 'me.awesomemoder316.lib.api')
    relocate('net.wesjd', 'me.awesomemoder316.lib.api')
    relocate('org.bstats', 'me.awesomemoder316.lib.api')
}

```

Add JitPack repository using Gradle Kotlin

```Gradle

	repositories {
		...
		maven { url = uri("https://jitpack.io") }
	}

```

Add ModersLib as dependency using Gradle Kotlin

```Gradle

	dependencies {
	        compileOnly("com.github.awesomemoder316:moderslibapi:(Replace with version found in releases)")
	}

```

Relocate using Shadow on Gradle Kotlin

```Gradle

plugins {
    id("com.github.johnrengelman.shadow") version ("7.0.0")
}

artifacts.archives(tasks.shadowJar)

tasks.shadowJar {
    archiveFileName.set(rootProject.name + "-" + rootProject.version + ".jar")

    relocate("dev.triumphteam", "me.awesomemoder316.lib.api")
    relocate("kotlin", "me.awesomemoder316.lib.dependencies")
    relocate("net.kyori", "me.awesomemoder316.lib.api")
    relocate("net.wesjd", "me.awesomemoder316.lib.api")
    relocate("org.bstats", "me.awesomemoder316.lib.api")
}

```
