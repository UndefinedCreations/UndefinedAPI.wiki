Inside the spigot API there is a base system to send messages inside of console. I wanted to make it quicker to do this. 

# Info
A info message is a message that can be used to send information. (See below)
```kotlin
sendLog("Hello")
```
Are are also able to send multiple message by sending a list. (See below)
```kotlin
sendLog(listOf("line1", "line2"))
```

# Warning
A warning message is a message that should be used to send messages when something went wrong but it didn't break anything. (See below)
```kotlin
sendWarning("Warning")
```

As same a normal message you can send a list to. (See below)
```kotlin
sendWarning(listOf("Warning1", "Warning2"))
```

# Error
A errir message should only be send if something went wrong and the plugin won't run without. (See below)
```kotlin
sendError("Error")
```

And again you can send it as a list
```kotlin
sendError(listOf("Error1", "Error2"))
```