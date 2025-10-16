## Aktivity
[IT-Network - Intenty](https://www.itnetwork.cz/java/android/intenty)

<a href="https://www.itnetwork.cz/java/android/intenty" target="_blank">IT-Network – Intenty</a>

## Fragmenty
[IT-Network - Fragmenty](https://www.itnetwork.cz/java/android/fragmenty/android-fragmenty-uvod)


---
---

# Aktivita vs. Fragment v Androidu

## Aktivita (Activity)

### Základní vlastnosti
- Představuje **jednu obrazovku** aplikace (např. hlavní menu, detail položky).
- Je **samostatná jednotka** životního cyklu – spravována systémem Android.
- Má vlastní layout (typicky `activity_main.xml` nebo Compose `setContent`).
- Každá aplikace má alespoň **jednu aktivitu**, která se spouští jako první.
- Umí spouštět jiné aktivity pomocí `Intent`.
- Může komunikovat s jinými aktivitami přes `Intent` nebo `ViewModel`.

### Typické použití
- Hlavní vstupní bod aplikace.
- Samostatné logické části aplikace (např. přihlášení, nastavení, profil).

---

## Fragment

### Základní vlastnosti
- Představuje **část uživatelského rozhraní** v rámci aktivity.
- Nemůže existovat samostatně – **vždy musí být v aktivitě**.
- Sdílí životní cyklus s aktivitou (je na ní závislý), ale může mít své vlastní fáze (v podstatě obdoba životního cyklu).
- Lze ho **opakovaně používat** v různých aktivitách nebo rozloženích.
- Podporuje **modulární design** – aplikaci lze rozdělit na menší části.
- Umožňuje přidávání do `BackStacku`, čímž simuluje navigaci uvnitř jedné aktivity.

### Typické použití
- Znovupoužitelné části UI (např. seznam + detail).
- Dynamické rozložení (např. tablety, dual-pane layout).
- Navigace v rámci jedné aktivity (pomocí `FragmentManager` nebo Navigation Component).

---

## Srovnání

| Vlastnost | Aktivita | Fragment |
|------------|-----------|-----------|
| **Samostatnost** | Ano, může běžet samostatně | Ne, musí být uvnitř aktivity |
| **Životní cyklus** | Řídí Android systém | Řídí aktivita. Má své vlastní fáze uvnitř životního cyklu aktivity. |
| **Použití layoutu** | Má vlastní rozhraní (XML / Compose) | Vložené do layoutu aktivity |
| **Navigace** | Přechod mezi aktivitami (`Intent`) | Přechod mezi fragmenty (`FragmentManager`) |
| **Znovupoužitelnost** | Omezená | Vysoká (možno použít na více místech) |
| **Komunikace** | Přes `Intent` | Přes `ViewModel` nebo rozhraní |
| **Výkon** | Vyšší náklady při přepínání aktivit | Lehká navigace mezi fragmenty |
| **Použití v Compose** | Slouží jako hlavní vstupní bod (`setContent`) | Nahrazováno `Composable` funkcemi |

---

## Shrnutí
- **Aktivita** = hlavní kontejner, který drží logiku celé obrazovky.  
- **Fragment** = menší, znovupoužitelná část rozhraní uvnitř aktivity.  
- V moderních aplikacích (zejména s Jetpack Compose) se fragmenty často **nahrazují composable funkcemi**, protože Compose zvládá modulární UI přirozeněji.
