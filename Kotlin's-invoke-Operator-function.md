``` kotlin
class ReleaseHandler {
    operator fun invoke() {
        print("invoke method called")
    }
}

var release = ReleaseHandler()

Output: invoke method called
```
If you want to execute a function without specifying the function name then you can define invoke function as:
```kotlin
operator fun invoke() {}
```
This will be great trick in case of class having the single method. 
