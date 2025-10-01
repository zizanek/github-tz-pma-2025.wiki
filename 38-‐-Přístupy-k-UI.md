# Postupy pro přístup k prvkům layoutu:

## ViewBinding vs. findViewById

Při práci s prvky v layoutu je potřeba získat jejich reference v kódu (aplikační logice).  
Existují dva přístupy: 
- starší `findViewById`,
- a modernější **`ViewBinding`**.

### findViewById

- Tradiční způsob, používaný od prvních verzí Androidu.  
- Vyhledává prvek podle jeho ID v layoutu.  
- Náchylný k chybám (např. špatný casting).

#### Příklad (Kotlin)
```kotlin
val button: Button = findViewById(R.id.buttonOk)
button.setOnClickListener {
    Toast.makeText(this, "Kliknuto", Toast.LENGTH_SHORT).show()
}

### ViewBinding

 