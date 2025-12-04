# Jetpack Compose – moderní přístup k tvorbě UI v Androidu

Tento materiál slouží jako úvod do **Jetpack Compose** – moderního deklarativního přístupu k tvorbě uživatelského rozhraní v Android aplikacích.  
Zároveň vysvětluje rozdíly oproti tradičnímu (imperativnímu) přístupu pomocí XML layoutů.

---

## Co je Jetpack Compose

**Jetpack Compose** je framework od Googlu pro tvorbu UI v Kotlinu, který:
- zjednodušuje a zrychluje vývoj uživatelského rozhraní,
- používá **deklarativní přístup** (deklarativní přístup znamená, že "neříkáme" systému jak má něco udělat, ale co má být výsledkem),
- plně integruje Kotlin (žádné XML),
- podporuje reaktivní přístup – UI se automaticky přizpůsobuje změnám dat.

Ukázka jednoduchého UI v Compose:

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Ahoj, $name!")
}

@Composable
fun MyApp() {
    Column {
        Greeting("Ondra")
        Greeting("Studenti")
    }
}
```

## Tradiční přístup (XML + Views)
- Rozhraní se definuje v XML souborech (activity_main.xml).
- Každý prvek UI je instance třídy z hierarchie View.
- V Kotlinu se k prvkům přistupuje pomocí findViewById() nebo View Bindingu.
- Logika a vzhled jsou oddělené – XML vs. Kotlin/Java kód.

```xml
<!-- activity_main.xml -->
<LinearLayout
xmlns:android="http://schemas.android.com/apk/res/android"
android:orientation="vertical"
android:padding="16dp">


<TextView
android:id="@+id/textView"
android:text="Ahoj, Ondra!"
android:textSize="20sp" />


<Button
android:id="@+id/button"
android:text="Klikni" />
</LinearLayout>
```


```kotlin
// MainActivity.kt
class MainActivity : AppCompatActivity() {
override fun onCreate(savedInstanceState: Bundle?) {
super.onCreate(savedInstanceState)
setContentView(R.layout.activity_main)


val textView = findViewById<TextView>(R.id.textView)
val button = findViewById<Button>(R.id.button)


button.setOnClickListener {
    textView.text = "Tlačítko bylo stisknuto!"
    }
}}
```

## Výhody Jetpack Compose
- Méně kódu, více logiky v Kotlinu
- Snadné vytváření dynamických a reaktivních UI
- Lepší správa stavu a integrace s ViewModely
- Snazší testování a údržba
- Kompatibilita s existujícími View komponentami

---

## Souhrn:
- Jetpack Compose staví uživatelské rozhraní deklarativně — vývojář pouze popíše, jak má UI vypadat podle aktuálních dat, a při změně dat se rozhraní automaticky překreslí.
- Tradiční Android (XML + findViewById) je imperativní, kde se nejprve vytvoří layout a poté se musí jednotlivé prvky ručně aktualizovat příkazy typu „změnit text“, „skrýt tlačítko“ nebo „aktualizovat seznam“, tedy vývojář systému říká co a kdy má udělat.

