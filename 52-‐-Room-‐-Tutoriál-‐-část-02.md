## 2) Databázová vrstva aplikace - Entity - Note.kt

- Vytvoříme složku/package `data` a v ní `Data class` soubor `Note.kt`.
- Tento soubor představuje jednu tabulku v databázi – tzv. Entity.
- Každá instance třídy Note odpovídá jednomu řádku v tabulce.
- Pomocí anotace `@Entity` Room pozná, že má podle této třídy vytvořit tabulku, a anotace `@PrimaryKey` určuje, který sloupec bude unikátní identifikátor (ID).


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
package com.example.myapp012amynotehub.data

import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import kotlinx.coroutines.flow.Flow

@Dao
interface NoteDao {

    // CREATE - Vloží novou poznámku do databáze
    @Insert
    suspend fun insert(note: Note)

    // READ - Načte všechny poznámky a vrátí je jako Flow, které umožňuje pozorování změn
    @Query("SELECT * FROM note_table ORDER BY id DESC")
    fun getAllNotes(): Flow<List<Note>>

    // UPDATE - Aktualizuje existující poznámku
    @Update
    suspend fun update(note: Note)

    // DELETE - Smaže poznámku
    @Delete
    suspend fun delete(note: Note)
}
```


```kotlin
xxx
```

```kotlin
xxx
```