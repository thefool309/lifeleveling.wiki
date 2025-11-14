# Backend

## `ILogger`

This is a logger Interface so we can use abstraction to modify the logging behavior of functions depending on whether they are running in Instrumented, or Unit Tests. I won't include any function definitions for these logger classes. They are fairly self explanatory as they directly mimic the `Android.log` library.

## `AndroidLogger`

This is a logger class based on the [ILogger](https://github.com/thefool309/lifeleveling/wiki/Backend#ilogger) interface. This is specifically making use of the `android.util.Log` library, and was built for production use and using with Integrated/Instrumented tests.

## `TestLogger`

A logger type created for use with Unit Tests or anything that isn't directly connected to the `android` library. This uses println() instead of the typical `android.util.Log` calls, so that it can be executed in the JVM

## `FirestoreRepository`

A library of CRUD functions for our Firestore Cloud Database. This is instantiated as an object, then the functions are called from the object. This is for access to private member variables(properties), to simplify the use of `Firebase.firestore` and `Firebase.auth`.

### `createUser(userData: Map<String, Any>, logger:ILogger)`

**Return Value:** `Users?`

This function creates a user data store in the Firestore Cloud Storage section of the project. It takes a map of userData, with the key being the name of the field to be filled, and an [ILogger](https://github.com/thefool309/lifeleveling/wiki/Backend#ilogger), which is an interface defined in this project to make the code more detachable.

**Example Input:**

```kotlin
val userData = mapOf("displayName" to "Display Name", 
                     "email" to "test@example.com")

val logger = AndroidLogger()
```

**Usage Example:**

```kotlin
val logger = AndroidLogger()
// Just make sure you're authorized before running this function
authorizeFirebaseUser(logger)  // a local helper function.
val createdUser = auth.currentUser
val repo = FirestoreRepository()
val result = repo.createUser(
    mapOf(
        "displayName" to testUsername,
        "email" to testEmail,
    ), logger
)
```

### `editUser(userData: Map<String, Any>, logger: ILogger)`

**Return Value:** Boolean

This Function is now defunct and deprecated in favor of the more specific functions for updating specific fields. For this reason I'm not going to include usage examples. If you really feel you want to use this function, use it with caution, because storing the wrong data type, can actually cause a cascading failure in the getUser function, causing fields to be blank in the user object.

### `editDisplayName(userName: String, logger: ILogger)`

**Return Value:** Boolean

This function is designed for specifically updating the users displayName. The displayName field is synonomous with a "username." This will take the new userName string and replace the value of the "displayName" field.

**Usage Example:**

```kotlin
val logger = AndroidLogger()
// Just make sure you're authorized before running this function
authorizeFirebaseUser(logger) // a local helper function.
val repo = FirestoreRepository()
val result = repo.editDisplayName("Tingle", logger)
```

### `editEmail(email: String, logger: ILogger)`

**Return Value:** Boolean

A function for editing the Users "email" field. This will take the new email and update the field in Firestore Cloud storage.

**Usage Example:**

```kotlin
val logger = AndroidLogger()
// Just make sure you're authorized before running this function
authorizeFirebaseUser(logger) // a local helper function.
val repo = FirestoreRepository()
val result = repo.editEmail("tingle@annoyingasscharacters.com", logger)
```

### `editPhotoUrl(url: String, logger: ILogger)`

**Return Value:** Boolean

A function for editing the value stored as the URL for the users photo they choose to represent themselves.

**Usage Example:**

```kotlin
val logger = AndroidLogger()
// Just make sure you're authorized before running this function
authorizeFirebaseUser(logger) // a local helper function.
val repo = FirestoreRepository()
val result = repo.editPhotoUrl("www.reallycoolpicture.com/123456789.png", logger)
```
