# Backend

## `ILogger`

## `AndroidLogger`

## `TestLogger`

## `FirestoreRepository`

### `createUser(userData: Map<String, Any>, logger:ILogger)`

This function creates a User Data Store in the Firestore Cloud Storage section of the project. It takes a map of userData, with the key being the name of the field to be filled, and an [ILogger](https://github.com/thefool309/lifeleveling/wiki/Backend#ilogger), which is an interface defined in this project to make the code more detachable.

**Example Input:**

```kotlin
val userData = mapOf("displayName" to "Display Name", 
                     "email" to "test@example.com")

val logger = AndroidLogger()
```

**Usage Example:**

```kotlin
val logger = AndroidLogger()
authorizeFirebaseUser(logger) // a local helper function.  
                              // Just make sure you're authorized before running this function
val createdUser = auth.currentUser
val repo = FirestoreRepository()
val result = repo.createUser(
    mapOf(
        "displayName" to testUsername,
        "email" to testEmail,
    ), logger
)
```
