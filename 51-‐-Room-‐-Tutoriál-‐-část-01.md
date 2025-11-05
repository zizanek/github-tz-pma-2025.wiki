## 0) příprava pro viewBinding

```kotlin
buildFeatures {
        viewBinding = true
}
```

```kotlin
private lateinit var binding: ActivityMainBinding

binding = ActivityMainBinding.inflate(layoutInflater)
setContentView(binding.root)

```

## 1) Databázová vrstva aplikace - gradle soubory
https://developer.android.com/training/data-storage/room#kts
https://kotlinlang.org/docs/ksp-quickstart.html#add-a-processor


Projektový `build.gradle.kts`
- přidáme: `id("com.google.devtools.ksp") version "2.2.10-2.0.2" apply false`
- Deklarujeme plugin KSP s touto verzí, ale zatím ho neaplikujeme automaticky.
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false

    //id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
    id("com.google.devtools.ksp") version "2.2.10-2.0.2" apply false
}
```

Modulový `build.gradle.kts`
- 
```kotlin

```