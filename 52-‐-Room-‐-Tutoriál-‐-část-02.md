## 2) Databázová vrstva aplikace - Entity - Note.kt

Vytvoříme složku/package `data` a v ní `Data class` soubor `Note.kt`.


```kotlin
package com.example.myapp012amynotehub.data

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "note_table")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // ID poznámky, automaticky generované
    val title: String, // Název poznámky
    val content: String // Obsah poznámky
)
```

## 3) Databázová vrstva aplikace - Dao - NoteDao.kt

- Ve složce `data` vytvoříme `Interface` soubor `NoteDao.kt`.
- Jedná se o vytvoření DAO (Data Access Object) rozhraní, které nám umožní manipulaci s daty (CRUD operace) v tabulce Note.
- DAO je rozhraní, které slouží jako prostředník mezi aplikací a databází.
- V DAO definujeme metody pro práci s daty – tedy jak budeme z tabulky číst, vkládat, mazat nebo aktualizovat záznamy.
- Room podle těchto metod automaticky vygeneruje potřebný SQL kód, takže ho nemusíme psát ručně.

```kotlin
xxx
```


```kotlin
xxx
```

```kotlin
xxx
```