## 1) Do modulového Gradle souboru vložíme
```
buildFeatures {
        viewBinding = true
    }
```

a dále následující `dependencies` a následně provedeme synchronizaci

```
implementation("androidx.datastore:datastore-preferences:1.2.0")
implementation("androidx.datastore:datastore-core:1.2.0")
```

---
## 2) Vytvoříme soubor `DataStoreModule.kt`

Tento soubor obsahuje definici **DataStore** pro celou aplikaci.

Pomocí extension (rozšíření) `val Context.settingsDataStore by preferencesDataStore("settings")` vytvoří jedinou sdílenou instanci Preferences DataStore, kterou lze z libovolné části aplikace používat přes `context.settingsDataStore`.

```kotlin
import android.content.Context
import androidx.datastore.preferences.preferencesDataStore

val Context.settingsDataStore by preferencesDataStore("settings")
```

Uvedený kód (řádek)
- vytvoří DataStore pojmenovaný "settings",
- zajistí, že existuje pouze **jedna instance** (singleton),
- automaticky ho připojí ke každému `Contextu` (Activity, Fragment, Application).

Bez tohoto souboru bychom museli DataStore inicializovat ručně.

Takto nám stačí, ve kterékoliv třídě napsat `val dataStore = context.settingsDataStore `.  

---
## 3) Vytvoříme soubor `UserPreferencesKeys.kt`

Soubor `UserPreferencesKeys.kt` obsahuje seznam klíčů, které používá DataStore k ukládání hodnot.

Každý klíč představuje jednu položku nastavení – podobně jako proměnná v databázi nebo v SharedPreferences. Je to místo, **kde definujeme, co všechno chceme ukládat**.

**Ukázka tří smysluplných klíčů**

```kotlin
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.intPreferencesKey
import androidx.datastore.preferences.core.stringPreferencesKey

object UserPreferencesKeys {

    // 1) Zapnutí / vypnutí Dark Mode
    val DARK_MODE = booleanPreferencesKey("dark_mode")

    // 2) Uložené jméno uživatele
    val USERNAME = stringPreferencesKey("username")

    // 3) Velikost fontu (např. 14, 16, 18…)
    val FONT_SIZE = intPreferencesKey("font_size")
}
```

Každý klíč:
- má **datový typ** (Boolean, Int, String, apod.),
- je **jednoznačně identifikován textovým názvem**,
- slouží k ukládání do DataStore.

Princip ukládání:
```
prefs[UserPreferencesKeys.DARK_MODE] = true
prefs[UserPreferencesKeys.USERNAME] = "Adam"
prefs[UserPreferencesKeys.FONT_SIZE] = 18
```

---
## 4) Soubor `UserPreferencesRepository.kt`

`UserPreferencesRepository.kt` je třída, která má na starosti veškerou komunikaci s DataStore. Třída „repozitáře“ zajišťuje, že DataStore používáme správně, bezpečně a přehledně.

UI (Activity nebo ViewModel) s DataStore přímo nepracuje — vše řeší tato třída.

Zajišťuje dvě hlavní věci:
1) Ukládá hodnoty (edit blok)
2) Načítá hodnoty jako Flow (map blok)

V naší ukázce obsluhuje tři různé typy hodnot:
- `dark_mode` → Boolean
- `username` → String
- `font_size` → Int

```kotlin
import android.content.Context
import androidx.datastore.preferences.core.edit
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

class UserPreferencesRepository(private val context: Context) {


    private val dataStore = context.settingsDataStore

    // ------------------------
    // 1) DARK MODE (Boolean)
    // ------------------------

    suspend fun setDarkMode(enabled: Boolean) {
        dataStore.edit { prefs ->
            prefs[UserPreferencesKeys.DARK_MODE] = enabled
        }
    }

    val darkModeFlow: Flow<Boolean> = dataStore.data.map { prefs ->
        prefs[UserPreferencesKeys.DARK_MODE] ?: false
    }


    // ------------------------
    // 2) USERNAME (String)
    // ------------------------

    suspend fun setUsername(name: String) {
        dataStore.edit { prefs ->
            prefs[UserPreferencesKeys.USERNAME] = name
        }
    }

    val usernameFlow: Flow<String> = dataStore.data.map { prefs ->
        prefs[UserPreferencesKeys.USERNAME] ?: ""
    }

    // ------------------------
    // 3) FONT SIZE (Int)
    // ------------------------

    suspend fun setFontSize(size: Int) {
        dataStore.edit { prefs ->
            prefs[UserPreferencesKeys.FONT_SIZE] = size
        }
    }

    val fontSizeFlow: Flow<Int> = dataStore.data.map { prefs ->
        prefs[UserPreferencesKeys.FONT_SIZE] ?: 16
    }
}
```

Krátké vysvětlení:
- `edit {}` → ukládání do DataStore
- `map {}` → převod uložených hodnot na Flow stream
- `?:` → výchozí hodnota, pokud DataStore ještě nic neobsahuje



---

## 5) Layout `activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView 
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:orientation="vertical"
        android:padding="24dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <!-- DARK MODE -->
        <Switch
            android:id="@+id/switchDarkMode"
            android:text="Dark mode"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>


        <!-- USERNAME -->
        <EditText
            android:id="@+id/editUsername"
            android:hint="Zadej jméno"
            android:layout_marginTop="24dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/buttonSaveUsername"
            android:text="Uložit jméno"
            android:layout_marginTop="8dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>


        <!-- FONT SIZE -->
        <TextView
            android:id="@+id/textFontSizeValue"
            android:text="Velikost: 16"
            android:textSize="16sp"
            android:layout_marginTop="24dp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>

        <SeekBar
            android:id="@+id/seekFontSize"
            android:max="30"
            android:progress="16"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

    </LinearLayout>

</ScrollView>

```

## 6) Kód pro `MainActivity.kt`

`MainActivity.kt` je místo, kde se propojí **UI aplikace** s daty uloženými v DataStore.

Co se zde děje:
1) Pozoruje hodnoty z DataStore přes Flow: změna v DataStore = okamžitá změna v UI
2) Reaguje na akce uživatele: kliknutí, psaní, posouvání
3) Předává změny do UserPreferencesRepository: aby se správně uložily

```kotlin

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.myapp015adatastore.databinding.ActivityMainBinding
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.launch


class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var repo: UserPreferencesRepository

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        repo = UserPreferencesRepository(this)

        // ---------------------------------------
        // SLEDOVÁNÍ HODNOT (Flow → UI)
        // ---------------------------------------

        // 1) Dark mode
        lifecycleScope.launch {
            repo.darkModeFlow.collectLatest { value ->
                binding.switchDarkMode.isChecked = value
            }
        }

        // 2) Username
        lifecycleScope.launch {
            repo.usernameFlow.collectLatest { value ->
                binding.editUsername.setText(value)
            }
        }

        // 3) Font size
        lifecycleScope.launch {
            repo.fontSizeFlow.collectLatest { value ->
                binding.seekFontSize.progress = value
                binding.textFontSizeValue.text = "Velikost: $value"
            }
        }


        // ---------------------------------------
        // REAKCE NA UI A ULOŽENÍ DO DATASTORE
        // ---------------------------------------

        // 1) Přepnutí dark mode
        binding.switchDarkMode.setOnCheckedChangeListener { _, isChecked ->
            lifecycleScope.launch {
                repo.setDarkMode(isChecked)
            }
        }

        // 2) Uložení username po kliknutí na tlačítko
        binding.buttonSaveUsername.setOnClickListener {
            val name = binding.editUsername.text.toString()
            lifecycleScope.launch {
                repo.setUsername(name)
            }
        }

        // 3) Změna velikosti fontu
        binding.seekFontSize.setOnSeekBarChangeListener(
            object : android.widget.SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(seekBar: android.widget.SeekBar?, value: Int, fromUser: Boolean) {
                    binding.textFontSizeValue.text = "Velikost: $value"
                }

                override fun onStartTrackingTouch(seekBar: android.widget.SeekBar?) {}

                override fun onStopTrackingTouch(seekBar: android.widget.SeekBar?) {
                    seekBar?.let {
                        lifecycleScope.launch {
                            repo.setFontSize(it.progress)
                        }
                    }
                }
            }
        )
    }
}
```
Krátké vysvětlení:
- **Flow → UI**
  - Flow se odebírá pomocí collectLatest, takže při každé změně v DataStore se UI aktualizuje.

- **UI → DataStore**
  - Akce v UI (kliknutí, posun, text) se ukládají přes metody v Repository.

- **lifecycleScope**
  - Zajišťuje, že Flow se odpojí, když Activity zanikne.

Díky tomuto propojení aplikace okamžitě reaguje na změny nastavení bez restartu.

## 7) Doplnění aplikace - **ukázka reálně změny...**

Nyní chceme zajistit přímou návaznost nastavení na UI.

Přidáme do layoutu jeden velký TextView
- jeho velikost se bude měnit podle `font_size`
- jeho barva/hodnota se bude měnit podle `dark_mode`
- uvnitř zobrazíme `username`

```xml
        <!-- Preview sekce -->
        <TextView
            android:id="@+id/textPreview"
            android:text="Ukázkový text"
            android:layout_marginTop="32dp"
            android:textSize="16sp"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>
```


Bez úpravy `MainActivity.kt` to nepůjde...

Do collectLatest bloků doplníme reakci:
**Reakce na username:**
```kotlin
    binding.textPreview.text = value.ifEmpty { "Ukázkový text" }
```

**Reakce na font size:**
```kotlin
binding.textPreview.textSize = value.toFloat()
```

**Reakce na dark mode:**
```kotlin
    binding.textPreview.setTextColor(
        if (value) android.graphics.Color.WHITE else android.graphics.Color.BLACK
    )
    binding.root.setBackgroundColor(
        if (value) android.graphics.Color.DKGRAY else android.graphics.Color.WHITE
    )
```