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
- V **MainActivity** přidáme část kódu, která spustí **EditNoteActivity**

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

### 14.3) Layout pro EditNoteActivity - `activity_edit_note.xml`
- Použijeme stejnou strukturu jako u AddNote, ale idčka elementů budou jiná.

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    tools:context=".AddNoteActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <EditText
            android:id="@+id/etEditTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Upravit název"
            android:layout_marginBottom="12dp"
            />

        <EditText
            android:id="@+id/etEditContent"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:hint="Upravit obsah"
            android:layout_marginTop="12dp"
            android:inputType="textMultiLine"
            />

        <Button
            android:id="@+id/btnSaveChanges"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Uložit změny"
            android:layout_marginTop="20dp" />
    </LinearLayout>
</ScrollView>

```
### 14.) Logika v `EditNoteActivity.kt`



```xml


```

```xml


```

```xml


```