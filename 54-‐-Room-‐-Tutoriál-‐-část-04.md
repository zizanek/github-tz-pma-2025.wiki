# 11) RecyclerView – Zobrazení seznamu poznámek

- layout pro jednu položku (jednu poznámku) → item_note.xml
- NoteAdapter.kt – adaptér pro RecyclerView
- úprava MainActivity, aby načítala data z Room přes Flow a zobrazovala je
- připojení adaptéru k RecyclerView


## 11.1) Vytvoření layoutu pro jednu poznámku - item_note.xml
- Každá položka v RecyclerView musí mít vlastní layout, který určuje, jak bude jedna poznámka v seznamu vypadat.
- **New → Layout Resource File** (File name: `item_note`; Root element: `LinearLayout`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="12dp"
    android:background="@android:color/white"
    android:foreground="?attr/selectableItemBackground"
    android:elevation="2dp"
    android:layout_marginBottom="8dp">

    <!-- Název poznámky -->
    <TextView
        android:id="@+id/tvNoteTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Název poznámky"
        android:textSize="18sp"
        android:textStyle="bold"
        android:layout_marginBottom="4dp"/>

    <!-- Obsah poznámky -->
    <TextView
        android:id="@+id/tvNoteContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ukázkový obsah..."
        android:textSize="14sp"/>

</LinearLayout>
```


```xml
xxx
```

```xml
xxx
```