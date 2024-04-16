# **ItemBuilder** 
More info and source code click [here](https://github.com/UndefinedCreation/UndefinedAPI/blob/master/src/main/java/com/redmagic/undefinedapi/builders/ItemBuilder.kt)

Any `ItemBuilder` is a very powerfull util class to be able to change / modify a `ItemStack`. Instead of getting the `ItemMeta` changing it then setting it back. (See below)

```kotlin
val itemStack = ItemStack(Material.DIAMOND)
val itemMeta = itemStack.itemMeta
itemMeta?.setDisplayName("Diamond")
itemStack.itemMeta = itemMeta
```

You are able to create a new instance of the `ItemBuilder` class and modfiy it so much as you want. (See below)

```kotlin
val itemStack = ItemBuilder(Material.DIAMOND)
    .setName("Diamond")
    .build()
```