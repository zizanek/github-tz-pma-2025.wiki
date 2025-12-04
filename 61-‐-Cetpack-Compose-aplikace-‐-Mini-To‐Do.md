Cílem je během jedné hodiny vytvořit jednoduchou, ale hezky vypadající aplikaci v Jetpack Compose, která umí:
- zobrazit seznam úkolů,
- přidávat nové úkoly,
- označit úkol jako splněný,
- mazání úkolů.

Aplikace poběží jen v paměti (žádná databáze) – soustředíme se na **Compose layout a práci se stavem**.

**Návazné úkoly - povinné**
- přidat ikonku "koše" místo textu "Smazat",
- přidat confirm dialog,
- změnit barvu úkolu podle stavu (např. zelená → hotový, jiná barva → nehotový),

**Návazné úkoly - doporučené**
- vymazat všechny hotové úkoly,
- na vhodném místě zobrazit status (např. 3 úkoly celkem, 1 splněný).
 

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

## 3. Vytvoření souboru `ToDoScreen.kt`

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

## 4. Zobrazení `TextField` + `Button` v jednom řádku

Zobrazíme textové pole a vedle něj tlačítko. Zatím bez logiky pro ukládání.

```kotlin
@Composable
fun ToDoScreen(modifier: Modifier = Modifier) {
    /*Text("TO-DO SCREEN",
        modifier = modifier
    )*/

    // 1) Stav pro textové pole
    var text by remember { mutableStateOf("") }

    Column(
        modifier = modifier.padding(16.dp)
    ) {
        Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            TextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("Nový úkol") },
                modifier = Modifier.weight(1f)
            )

            Button(onClick = { /* zatím nic */ }) {
                Text("+")
            }
        }
    }
}
```

**Vysvětlení:**
```kotlin
var text by remember { mutableStateOf("") }
```
- Ukládá aktuální text z TextFieldu.
- Tímto řádkem se nastaví základní Compose stav.

```kotlin
Column
```
- Uspořádání prvků pod sebou.


```kotlin
Row
```
- TextField vlevo, tlačítko vpravo.

```kotlin
Modifier.weight(1f)
```
- TextField se natáhne do šířky → tlačítko jen zabere místo podle textu.


---

## 5. Přidáme jednoduchý seznam úkolů

Upravíme soubor `TodoScreen.kt`

- Reaktivní seznam.
- Když do něj něco přidááme, tak se UI hned překreslí.
```kotlin
// Stav seznamu úkolů
val tasks = remember { mutableStateListOf<String>() }
```

- Úprava akcí pro tlačítko.
```kotlin
            Button(
                onClick = {
                    if (text.isNotBlank()) {
                        tasks.add(text)
                        text = ""  // vymazat pole
                    }
                }
            ) {
                Text("+")
            }
```


- `Spacer` - Prázdné místo mezi částmi UI.
- `LazyColumn` - Efektivní seznam (Compose alternativa k RecyclerView).
- `items(tasks)` - Funkce pro vykreslení každé položky seznamu.
```kotlin
        Spacer(modifier = Modifier.height(16.dp))        

        // ----- Seznam úkolů -----
        LazyColumn(
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(tasks) { task ->
                Text(task)
            }
        }
``` 
V tuto chvíli můžeme vyzkoušet, že funguje "přidávání" úkolů. 
- Když něco napíšeme, tak se text uloží do `tasks`. 
- `LazyColumn` ho zobrazí jako obyčejný textový řádek.
- **UI se překreslí automaticky, protože je to "vlastnost" Compose přístupu = Compose automaticky překreslí tu část UI, která používá data, jež se právě změnila — my jen zajistíme změnu stavu a o zbytek se postará systém.

**Celý aktuální kód:**
<details>
  <summary>Zdrojový kód</summary>

```kotlin
@Composable
fun ToDoScreen(modifier: Modifier = Modifier) {
    /*Text("TO-DO SCREEN",
        modifier = modifier
    )*/

    // Stav pro textové pole
    var text by remember { mutableStateOf("") }

    // Stav seznamu úkolů
    val tasks = remember { mutableStateListOf<String>() }

    Column(
        modifier = modifier.padding(16.dp)
    ) {
         // ----- Řádek s TextField + tlačítkem -----
        Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            TextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("Nový úkol") },
                modifier = Modifier.weight(1f)
            )

            Button(
                onClick = {
                    if (text.isNotBlank()) {
                        tasks.add(text)
                        text = ""  // vymazat pole
                    }
                }
            ) {
                Text("+")
            }
        }


        Spacer(modifier = Modifier.height(16.dp))


        // ----- Seznam úkolů -----
        LazyColumn(
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(tasks) { task ->
                Text(task)
            }
        }

    }
}
```
</details>

---
## 6. Použití vizuálního prvku `Card`

- Použijeme **`Card`** - vizuální prvek z Material Designu, který slouží k zobrazení obsahu v odděleném boxu s pozadím a zaoblenými rohy.

- Úprava v části `LazyColumn`
- Tuto část:
```kotlin
items(tasks) { task ->
    Text(task)
}
```

- Nahradíme tímto kódem:
```kotlin
items(tasks) { task ->
    Card(
        modifier = Modifier.fillMaxWidth()
    ) {
        Text(
            text = task,
            modifier = Modifier.padding(16.dp)
        )
    }
}
```


---
## 7. Označení úkolu jako hotového
- Místo prostého Stringu vytvoříme **datový model**.

- Do souboru `TodoScreen.kt` přidáme nahoru:
```kotlin
data class TodoItem(
    val title: String,
    val isDone: Boolean = false
)
```


- Upravíme seznam: 
```kotlin
val tasks = remember { mutableStateListOf<TodoItem>() }
```

- Upravíme přidávání nového úkolu:
```kotlin
tasks.add(TodoItem(title = text))
```

- Upravíme vykreslení Card:
```kotlin
items(tasks) { task ->
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable {
                // po kliknutí toggle isDone
                val index = tasks.indexOf(task)
                tasks[index] = task.copy(isDone = !task.isDone)
            }
    ) {
        Text(
            text = task.title,
            modifier = Modifier.padding(16.dp),
            textDecoration = if (task.isDone) {
                TextDecoration.LineThrough
            } else {
                TextDecoration.None
            }
        )
    }
}
```

**Nyní funguje označení úkolu jako hotového - hotový úkol se přeškrtne.**

**Celý aktuální kód:**

<details>
  <summary>Zdrojový kód</summary>

```kotlin
data class TodoItem(
    val title: String,
    val isDone: Boolean = false
)
@Composable
fun ToDoScreen(modifier: Modifier = Modifier) {
    /*Text("TO-DO SCREEN",
        modifier = modifier
    )*/

    // Stav pro textové pole
    var text by remember { mutableStateOf("") }

    // Stav seznamu úkolů
    //val tasks = remember { mutableStateListOf<String>() }
    val tasks = remember { mutableStateListOf<TodoItem>() }

    Column(
        modifier = modifier.padding(16.dp)
    ) {
        // ----- Řádek s TextField + tlačítkem -----
        Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            TextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("Nový úkol") },
                modifier = Modifier.weight(1f)
            )

            Button(
                onClick = {
                    if (text.isNotBlank()) {
                        tasks.add(TodoItem(title = text))
                        text = ""  // vymazat pole
                    }
                }
            ) {
                Text("+")
            }
        }


        Spacer(modifier = Modifier.height(16.dp))


        // ----- Seznam úkolů -----
        LazyColumn(
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(tasks) { task ->
                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable {
                            // po kliknutí toggle isDone
                            val index = tasks.indexOf(task)
                            tasks[index] = task.copy(isDone = !task.isDone)
                        }
                ) {
                    Text(
                        text = task.title,
                        modifier = Modifier.padding(16.dp),
                        textDecoration = if (task.isDone) {
                            TextDecoration.LineThrough
                        } else {
                            TextDecoration.None
                        }
                    )
                }
            }
        }

    }
}
```
</details>

---
## 8. Mazání úkolů

- Přidáme pomocí `Row` možnost **smazat úkol**. Vlevo bude text, vpravo tlačítko.
- V aktuální kódu najdeme blok s `Card` a nahradíme ho tímto kódem:

```kotlin
Card(
    modifier = Modifier
        .fillMaxWidth()
        .clickable {
            val index = tasks.indexOf(task)
            tasks[index] = task.copy(isDone = !task.isDone)
        }
) {
    Row(
        modifier = Modifier
            .padding(16.dp)
            .fillMaxWidth(),
        horizontalArrangement = Arrangement.SpaceBetween
    ) {
        Text(
            text = task.title,
            textDecoration = if (task.isDone) TextDecoration.LineThrough else TextDecoration.None
        )

        TextButton(onClick = {
            tasks.remove(task)
        }) {
            Text("Smazat")
        }
    }
}
```

**Celý aktuální kód:**

<details>
  <summary>Zdrojový kód</summary>

```kotlin
data class TodoItem(
    val title: String,
    val isDone: Boolean = false
)
@Composable
fun ToDoScreen(modifier: Modifier = Modifier) {
    /*Text("TO-DO SCREEN",
        modifier = modifier
    )*/

    // Stav pro textové pole
    var text by remember { mutableStateOf("") }

    // Stav seznamu úkolů
    //val tasks = remember { mutableStateListOf<String>() }
    val tasks = remember { mutableStateListOf<TodoItem>() }

    Column(
        modifier = modifier.padding(16.dp)
    ) {
        // ----- Řádek s TextField + tlačítkem -----
        Row(
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            TextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("Nový úkol") },
                modifier = Modifier.weight(1f)
            )

            Button(
                onClick = {
                    if (text.isNotBlank()) {
                        tasks.add(TodoItem(title = text))
                        text = ""  // vymazat pole
                    }
                }
            ) {
                Text("+")
            }
        }


        Spacer(modifier = Modifier.height(16.dp))


        // ----- Seznam úkolů -----
        LazyColumn(
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(tasks) { task ->
                Card(
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable {
                            val index = tasks.indexOf(task)
                            tasks[index] = task.copy(isDone = !task.isDone)
                        }
                ) {
                    Row(
                        modifier = Modifier
                            .padding(16.dp)
                            .fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween
                    ) {
                        Text(
                            text = task.title,
                            textDecoration = if (task.isDone) TextDecoration.LineThrough else TextDecoration.None
                        )

                        TextButton(onClick = {
                            tasks.remove(task)
                        }) {
                            Text("Smazat")
                        }
                    }
                }
            }
        }

    }
}
```
</details>

---

```kotlin

```
