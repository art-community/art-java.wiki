# Okey, ART. Lets start!

### Open Intellij IDEA and create new project with Gradle template
![](https://i.ibb.co/9q93W4y/2019-08-26-140804.png)
![](https://i.ibb.co/BNRz30D/image.png)
![](https://i.ibb.co/Th3Dqvy/image.png)
### Create Gradle youre project directory and place build.gradle.kts file into:

```kotlin
plugins {
    id("io.github.art.project") version "1.0.68" // apply ART plugin for simplify project Gradle configuring
}

repositories {
   jcenter()
}

art {
  idea() // apply Intellij IDEA Gradle configuration
  lombok() // add Lombok
  embeddedModules {
    kit() // add ART modules to project as embedded dependencies (include into result *jar)
  }
}
```

### Create MainModule.java inside src/main/java directory
```
public class MainModule {
   public static void main(String[] args) {
      useAgileConfigurations(MainModule.class);
      httpGet("/hello")
         .responseMapper(StringPrimitive.fromModel)
         .produce(() -> "Hello, Art!");
     httpServer().await();
   }
}
```

### Look into logs

### Open browser and see magic