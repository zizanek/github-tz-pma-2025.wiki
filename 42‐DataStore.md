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
```kotlin
```
