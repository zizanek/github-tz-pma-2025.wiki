## 18) Implementace nových atributů do UI
- XXX

### 18.1) Úprava layoutu `activity_add_note.xml`
- Přidáme `spinner` pro výběr kategorie.

<details>
  <summary>Zdrojový kód</summary>

```xml
<!-- Kategorie (Spinner) -->
<Spinner
  android:id="@+id/spinnerCategory"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:layout_marginBottom="20dp" />
```
</details>

- Můžeme přidat i sekci pro datum, byť zde nebude mít žádný velký význam.

<details>
  <summary>Zdrojový kód</summary>

```xml
        <!-- Datum vytvoření - pouze info -->
        <TextView
            android:id="@+id/textCreatedAtInfo"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Vytvořeno: ---"
            android:textColor="@android:color/darker_gray"
            android:layout_marginBottom="20dp" />
```
</details>


### 18.2) Úprava logiky `AddNoteActivity.kt`

- naplnění kategorií a logika pro spinner

<details>
  <summary>Zdrojový kód</summary>

```kotlin
        // ---------- Kategorie (Spinner) ----------
        val categories = listOf("General", "Škola", "Práce", "Osobní")

        val adapter = ArrayAdapter(
            this,
            R.layout.simple_spinner_item,
            categories
        )
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
```
</details>

- logika pro datum

<details>
  <summary>Zdrojový kód</summary>

```kotlin
        // ---------- Datum vytvoření ----------
        val now = System.currentTimeMillis()
        val formatted = SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.getDefault())
            .format(Date(now))

        binding.textCreatedAtInfo.text = "Vytvořeno: $formatted"
```
</details>

- do `binding.btnSaveNote.setOnClickListener` přidáme

<details>
  <summary>Zdrojový kód</summary>

```kotlin
         val category = binding.spinnerCategory.selectedItem.toString()
```
</details>

- a také zde v `binding.btnSaveNote.setOnClickListener` upravíme `val note`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
            val note = Note(
                title = title,
                content = content,
                category = category,
                createdAt = now)
```
</details>



<details>
  <summary>Zdrojový kód</summary>

```kotlin
XXX
```
</details>



<details>
  <summary>Zdrojový kód</summary>

```kotlin
XXX
```
</details>



<details>
  <summary>Zdrojový kód</summary>

```kotlin
XXX
```
</details>



<details>
  <summary>Zdrojový kód</summary>

```kotlin
XXX
```
</details>



<details>
  <summary>Zdrojový kód</summary>

```kotlin
XXX
```
</details>




