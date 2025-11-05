## 0) příprava pro viewBinding
```
buildFeatures {
        viewBinding = true
    }
```

```kotlin
private lateinit var binding: ActivityMainBinding

binding = ActivityMainBinding.inflate(layoutInflater)
setContentView(binding.root)

```