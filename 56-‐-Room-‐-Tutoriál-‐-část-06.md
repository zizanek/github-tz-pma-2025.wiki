## 14) Editace poznámky 
- Vytvořit novou aktivitu EditNoteActivity
- V adapteru při kliknutí na tužku zavolat tuto aktivitu
- Do aktivity poslat ID poznámky
- V aktivitě podle ID načíst poznámku z DB
- Naplnit EditTexty

### 14.1) Vytvoření `EditNoteActivity`
- Vytvoříme novou aktivitu včetně layoutu.
- **New → Activity → Empty Views Activity**
- Nyní budeme mít připraven `EditNoteActivity.kt` a `activity_edit_note.xml` 


### 14.2) Úprava `MainActivity.kt`
- V MainActivity spustíme EditNoteActivity

```kotlin
adapter = NoteAdapter(
    onEditClick = { note ->
        val intent = Intent(this, EditNoteActivity::class.java)
        intent.putExtra("note_id", note.id)
        startActivity(intent)
    },
    onDeleteClick = { note ->
        deleteNote(note)
    }
)

```

```xml


```

```xml


```

```xml


```

```xml


```