Like the extension function, we can add extension property.
```kotlin
 val EditText.trimmedValue: String get() = text.toString().trim()
```
 Uses:
```kotlin
 findViewById<EditText>(R.id.edit_text).trimmedValue

```