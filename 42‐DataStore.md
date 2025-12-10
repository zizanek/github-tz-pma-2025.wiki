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

Každý klíč představuje jednu položku nastavení – podobně jako proměnná v databázi nebo v SharedPreferences.


```kotlin
```


--
```kotlin
```


```kotlin
```
