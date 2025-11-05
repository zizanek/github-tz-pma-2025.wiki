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