# Postupy pro přístup k prvkům layoutu:

## ViewBinding vs. findViewById

Při práci s prvky v layoutu je potřeba získat jejich reference v kódu (aplikační logice).  
Existují dva přístupy: 
- starší `findViewById`,
- a modernější **`ViewBinding`**.

### findViewById

- Tradiční způsob, používaný od prvních verzí Androidu.  
- Vyhledává prvek podle jeho ID v layoutu.  
- Náchylný k chybám (např. špatný casting - převod objektu z jednoho typu na jiný).

#### Příklad (Kotlin)
```kotlin
val button = findViewById<Button>(R.id.buttonOk)
button.setOnClickListener {
    Toast.makeText(this, "Kliknuto", Toast.LENGTH_SHORT).show()
}
```


### ViewBinding
- Moderní náhrada za findViewById.
- Generuje automatickou třídu pro každý XML layout.
- Bezpečnější: nevyžaduje casting, ID se kontrolují už při kompilaci.
- Aktivuje se v build.gradle:

```gradle
android {

    // modification for using viewBinding
    buildFeatures {
        viewBinding = true
    }
}
```

 
#### Příklad (Kotlin)
```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.buttonOk.setOnClickListener {
            Toast.makeText(this, "Kliknuto", Toast.LENGTH_SHORT).show()
        }
    }
}

```

### Shrnutí

- **findViewById** – starší, náchylný k chybám, méně pohodlný.  
- **ViewBinding** – moderní, bezpečný a doporučený přístup.  
- V nových aplikacích se používá téměř výhradně **ViewBinding**. 
 