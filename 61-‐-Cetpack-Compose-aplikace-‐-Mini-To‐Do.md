Cílem je během jedné hodiny vytvořit jednoduchou, ale hezky vypadající aplikaci v Jetpack Compose, která umí:
- zobrazit seznam úkolů,
- přidávat nové úkoly,
- označit úkol jako splněný.

Aplikace poběží jen v paměti (žádná databáze) – soustředíme se na **Compose layout a práci se stavem**.

----

## 1. Vytvoření Compose projektu

Projekt vyučujícího:
```
MyApp006JetpackComposeMiniToDo 
```

- V Android Studiu zvolíme **New Project → Empty Activity** (poznáme podle loga Jetpack Compose.
- Název např. `MyApp006JetpackComposeMiniToDo`.
- Minimum SDK např. API 24+.
- Dokončíme průvodce.

Android Studio nám vytvoří základ s funkcí `setContent { ... }` a ukázkovou `@Composable` funkcí `Greeting`.

---

## 2. "Úklid" startovací šablony

V souboru `MainActivity.kt` si necháme jen to, co potřebujeme. Přidáme volání vlastní composable funkce `ToDoScreen()`

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        setContent {
            MyApp006JetpackComposeMiniToDoTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ToDoScreen()
                }
            }
        }
    }
}
```

## 3. Vytvoření souboru `TodoScreen.kt`

- Vytvoříme soubor s názvem `TodoScreen.kt` (`New` → `Kotlin Class/File` → `File`)
 

```kotlin
@Composable
fun ToDoScreen() {
    Text("TODO SCREEN")
}
```

Nyní můžeme zkusit aplikaci spustit. Měl by se zobrazit text "TO-DO SCREEN". V emulátoru (PIXEL 4)se nám text zobrazí přes horní lištu (STATUS BAR). Na reálném telefonu by se text měl zobrazit těsně pod horní lištou.


Můžeme udělat úpravy následující úpravy v `TodoScreen()`, aby uměla přijmout modifier:
```kotlin
@Composable
fun TodoScreen(modifier: Modifier = Modifier) {
    Text(
        text = "Todo Screen",
        modifier = modifier
    )
}
```

V `MainActivity.kt` upravíme kód, tak abychom předávali **padding**


```kotlin
Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
   ToDoScreen(modifier = Modifier
       .padding(innerPadding) // systémový padding (status bar apod.)
       .padding(16.dp) // náš vlastní padding navíc
   )
}
```


---
```kotlin

```


---
```kotlin

```

