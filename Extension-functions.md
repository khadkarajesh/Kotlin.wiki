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
If you need to add the extension functions in Activity class you can declare functions as ```Activity.yourFunc()```.

You can explore some useful extension functions used in the android projects over [here](https://github.com/rajeshkumarkhadka/Kotlin/tree/master/app/src/main/java/com/example/kotlin/extensions). 