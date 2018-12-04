``` kotlin 
fun Context.isNetworkStatusAvailable(): Boolean {
    val connectivityManager = this
            .getSystemService(Context.CONNECTIVITY_SERVICE) as? ConnectivityManager
    connectivityManager?.let {
        val netInfo = it.activeNetworkInfo
        netInfo?.let {
            if (netInfo.isConnected) return true
        }
    }
    return false
}

```
``` isNetworkStatusAvailable() ``` is extension functions of Context class. It's like adding functions in Context class as:
```
abstract class Context{
  fun Context.isNetworkStatusAvailable(): Boolean {
    val connectivityManager = this
            .getSystemService(Context.CONNECTIVITY_SERVICE) as? ConnectivityManager
    connectivityManager?.let {
        val netInfo = it.activeNetworkInfo
        netInfo?.let {
            if (netInfo.isConnected) return true
        }
    }
    return false
  }
}
```
Extensions functions can be declared by adding prefix of class name as ```Context.isNetworkStatusAvailable()```.
  
Suppose you want to add the extension functions in Activity class you can declare functions as ```Activity.yourFunc()```.

You can explore some useful extension functions used in the android projects over [here](https://github.com/rajeshkumarkhadka/Kotlin/tree/master/app/src/main/java/com/example/kotlin/extensions). 

## Scenarios:
### Case 1:
```
open class A {
    fun add(a: Int, b: Int): Int {
        print("member function")
        return a + b
    }
}

class C : A() {
    fun A.add(a: Int, b: Int): Int {
        print("extended function")
        return a + b
    }
}
```

``` 
fun main(args: Array<String>) {
    var a = C()
    a.add(4, 6)
}
```
**which function will be executed extended or member?**
* Priority will be the member functions.
``` 
Output: extended function
```

### Case 2: Add extension function in Singleton class
```
class MySingleton {
    companion object{}
}

fun MySingleton.Companion.subtract() {
    print("singleton subtract")
}
uses:
MySingleton.subtract()
```

Underthe 
