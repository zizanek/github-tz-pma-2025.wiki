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

Android Studio nám vytvoří základ s funkcí `setContent { ... }` a ukázkovou @Composable funkcí `Greeting`.

---

## 2. "Úklid" startovací šablony

V souboru `MainActivity.kt` si necháme jen to, co potřebujeme. Přidáme volání funkce `ToDoScreen()`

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

```kotlin
package com.example.minitodocompose

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface {
                    TodoScreen()
                }
            }
        }
    }
}


