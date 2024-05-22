Welcome to the UndefinedAPI. This api adds util classes ontop of spigotmc to make more complex tasks easy and faster.

If you want to read more documentation [Click here](https://documentation.undefinedcreation.com/)

Discord: [![](https://dcbadge.limes.pink/api/server/https://discord.gg/NtWa9e3vv3?style=flat)](https://discord.gg/NtWa9e3vv3)

# Imports

Latest version: ![](https://repo.undefinedcreation.com/api/badge/latest/repo/com/redmagic/UndefinedAPI/)

If you are using maven you are able to add this to your `pom.xml`:

```<repositories>
<repository>
  <id>undefinedapi-repo</id>
  <name>UndefinedAPI</name>
  <url>https://repo.undefinedcreation.com/repo</url>
</repository>
```

```<repositories>
<dependency>
  <groupId>com.redmagic</groupId>
  <artifactId>UndefinedAPI</artifactId>
  <version>VERSION</version>
</dependency>
```


If you want to add it to your gradle project you are able to add this to your `build.gradle.kts`:

```<repositories>
maven {
    name = "undefinedapiRepo"
    url = uri("https://repo.undefinedcreation.com/repo")
}
```

```<repositories>
implementation("com.redmagic:UndefinedAPI:VERSION")
```

# Setup
The setup for the api is very simple. When you are done adding it to your build tool. You need to create a new instance of the `UndefinedAPI` class in your onEnable. (See below)

```kotlin
override fun onEnable() {
    UndefinedAPI(this) 
}
```

# Documentation
The rest of the documentation is in this wiki with source code links with more in depth information.

*  [Encoding](https://github.com/UndefinedCreation/UndefinedAPI/wiki/Encoding)
*  [Events](https://github.com/UndefinedCreation/UndefinedAPI/wiki/Events)
*  [ItemBuilder](https://github.com/UndefinedCreation/UndefinedAPI/wiki/ItemBuilder)
*  [Menu](https://github.com/UndefinedCreation/UndefinedAPI/wiki/Menu)
*  [Tasks](https://github.com/UndefinedCreation/UndefinedAPI/wiki/Tasks)
*  [Logger](https://github.com/UndefinedCreation/UndefinedAPI/wiki/Logger)

