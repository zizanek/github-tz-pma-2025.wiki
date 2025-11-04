# Úvod do Room Database (Android)

Room je **součást Android Jetpacku**, která zjednodušuje práci s databází **SQLite**.  
Umožňuje ukládat data přímo do zařízení (offline), ale místo psaní SQL dotazů se pracuje s **objekty (entity)** a **rozhraními (DAO)**.

---

## Základní princip

Room má tři hlavní části:

### 1. Entity (tabulka)
- Třída s anotací `@Entity`
- Každý objekt = jeden řádek v tabulce

```kotlin
@Entity
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val content: String
)
```

### 2. DAO (Data Access Object)
- Rozhraní s metodami pro práci s daty
- Používá se `@Insert`, `@Update`, `@Delete`, `@Query`

```kotlin
@Dao
interface NoteDao {
    @Insert
    suspend fun insert(note: Note)

    @Query("SELECT * FROM Note")
    suspend fun getAll(): List<Note>
}
```

### 3. Database
- Abstraktní třída s anotací `@Database`
- Spojuje entity a DAO

```kotlin
@Database(entities = [Note::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}
```

---

## Použití v aplikaci

```kotlin
val db = Room.databaseBuilder(
    context,
    AppDatabase::class.java, "notes.db"
).build()

val noteDao = db.noteDao()
```

---

## Shrnutí

| Pojem | Význam |
|-------|--------|
| **Room** | Objektová vrstva nad SQLite |
| **Entity** | Tabulka v databázi |
| **DAO** | Operace nad daty (insert, select, delete…) |
| **Database** | Spojuje entity a DAO |
| **Výhoda** | Bezpečnější, přehlednější, méně chyb než čisté SQL |

---

> Room = jednoduchý způsob, jak uložit a načíst data v Android aplikaci pomocí objektů místo SQL dotazů.

---
---


