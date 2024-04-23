
More info and source code click [here](https://github.com/UndefinedCreation/UndefinedAPI/tree/master/src/main/java/com/redmagic/undefinedapi/extension)

We also have a easy and simple way for changing spigot objects to a string and back. This can be used to save the objects. (See below)

# ItemStack
[Source](https://github.com/UndefinedCreation/UndefinedAPI/blob/master/src/main/java/com/redmagic/undefinedapi/extension/string/InventoryUtil.kt#L39)

``` kotlin
val encodedString = itemStack.asString()

val itemStack = encodedString.asItemStack()
```

# Inventory
[Source](https://github.com/UndefinedCreation/UndefinedAPI/blob/master/src/main/java/com/redmagic/undefinedapi/extension/string/InventoryUtil.kt#L18)

``` kotlin
val encodedInventory = inventory.asString()
        
val inventory = encodedInventory.asInventory()
```

# Location
[Source](https://github.com/UndefinedCreation/UndefinedAPI/blob/master/src/main/java/com/redmagic/undefinedapi/extension/string/LocationUtil.kt#L16)

``` kotlin
val encodedLocation = location.asString()
        
val location = encodedLocation.asLocation()
```

