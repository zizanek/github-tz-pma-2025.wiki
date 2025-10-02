# Jednotky při vývoji Android aplikací
Při tvorbě UI v Androidu se používají speciální jednotky, které zajišťují správné zobrazení na různých zařízeních.

## Nejčastější jednotky

- **px (pixels)** – fyzické pixely na displeji.  
  - Nepoužívá se přímo, protože displeje mají různou hustotu. 

- **dp (density-independent pixels)** – „nezávislé pixely“.  
  - Hlavní jednotka pro **rozměry prvků** (šířky, výšky, okraje).  
  - 1 dp ≈ 1 px na standardním displeji (160 dpi).

- **sp (scale-independent pixels)** – podobné jako `dp`, ale navíc reaguje na **nastavení velikosti textu** v systému.  
  - Používá se hlavně pro **písmo**. 

- **pt, in, mm** – méně časté, vycházejí z fyzických jednotek (points, inches, millimeters).  
  - V praxi se skoro nepoužívají.

## Doporučení

- Pro **layouty** používat `dp`.  
- Pro **texty** používat `sp`.  
- `px` používat jen výjimečně (např. v grafických výpočtech).

## Podrobnější vysvětlení k `dp`
- Každý telefon má jinak velký displej a jinou hustotu pixelů (některý má „řidší“ pixely, jiný jich má na cm² více).
- Pokud by se použily obyčejné pixely (px), na jednom telefonu by **tlačítko bylo obrovské a na jiném úplně titěrné**.
- Řešením jsou tedy **dp**: „1 dp bude vždycky vypadat přibližně stejně velké na všech telefonech“. Android zařízení si následně na pozadí **přepočítá dp na skutečné pixely**.
  - Na displeji s nízkým rozlišením: 1 dp ≈ 1 px.
  - Na displeji s vysokým rozlišením: 1 dp může být klidně 3 px nebo víc
- Příklad: Pokud zadáme `100dp`, tak na všech telefonech bude mít tlačítko opticky přibližně stejnou velikost, i když v pixelech to bude pokaždé jinak.  




---

# Layouty v Androidu

Layout určuje, **jak jsou prvky aplikace uspořádány na obrazovce**. 

Každý layout je kontejner – dědí ze třídy `ViewGroup`, která může obsahovat další prvky (`View` nebo další layouty).  

## Nejčastější layouty

- [**LinearLayout**]() – řadí prvky **pod sebe** (vertikálně) nebo **vedle sebe** (horizontálně).  
- [**RelativeLayout**]() – prvky se umisťují relativně vůči sobě nebo rodiči.  
- [**ConstraintLayout**]() – moderní, flexibilní, doporučený pro složitější UI (nahrazuje RelativeLayout).  
- [**FrameLayout**]() – jednoduchý layout pro překrývání prvků.  
- [**TableLayout**]() – uspořádání do tabulky s řádky a sloupci.  
- [**GridLayout**]() – podobné tabulce, ale flexibilnější pro mřížky.  
- [**ScrollView**]() – speciální kontejner umožňující **posouvání obsahu**. 
- [**RecyclerView**]() – moderní kontejner pro efektivní práci se seznamy a velkým množstvím dat.

## Doporučení pro praxi

- Pro moderní aplikace se používá zejména **ConstraintLayout** (je nejvýkonnější a univerzální).  
- Kombinace layoutů je možná, ale čím méně vnoření, tím lepší výkon.  
- Pro seznamy prvků se používá **RecyclerView** místo dlouhého ScrollView. 

---

# Activity a jejich životní cyklus

**Activity** představuje jednu obrazovku aplikace.  
Každá aplikace může mít jednu nebo více aktivit, mezi kterými se přechází pomocí **Intentů**.

## Životní cyklus Activity

Životní cyklus určuje, v jakém stavu se aktivita nachází a jaké metody se volají.  
Hlavní metody jsou:

- `onCreate()` – aktivita se vytváří, probíhá inicializace (nastavení layoutu, proměnné, binding).  
- `onStart()` – aktivita je viditelná, ale ještě není v popředí.  
- `onResume()` – aktivita je v popředí a uživatel s ní může pracovat.  
- `onPause()` – aktivita je částečně zakrytá (např. dialogem), aplikace by měla uložit stav.  
- `onStop()` – aktivita není viditelná.  
- `onDestroy()` – aktivita se ukončuje, uvolňují se zdroje.  
- `onRestart()` – aktivita se znovu spouští po `onStop()`.

---

# Intent v Androidu

_Stručně:_ **Intent** je objekt, který slouží ke komunikaci mezi komponentami v Androidu. Pomocí intentů se spouštějí **Activity**, **Service** nebo se posílají data jiným aplikacím.

V Androidu je Intent objekt, který umožňuje aplikacím komunikovat mezi sebou nebo v rámci jedné aplikace. Slouží k vyjádření záměru provést nějakou akci, například spustit novou aktivitu, odeslat data nebo vyvolat interakci s jinou aplikací. Intenty mohou být explicitní, kdy cíl (např. konkrétní aktivita) je přesně definován, nebo implicitní, kdy se systém pokusí najít vhodnou aplikaci nebo komponentu, která je schopna provést požadovanou akci. Intenty také umožňují předávat data mezi aktivitami pomocí tzv. "extras", což jsou klíč-hodnota páry přenášené v objektu Intent.

## Typy Intentů

- **Explicitní Intent**  
  - Přesně určuje, **která komponenta** se má spustit.  
  - Nejčastěji pro přechod mezi aktivitami v rámci jedné aplikace.  

- **Implicitní Intent**  
  - Neurčuje konkrétní komponentu, ale **akci** (např. otevření webu, vyfocení fotky).  
  - Android vybere vhodnou aplikaci, která umí akci obsloužit.  

## Ukázky kódu (Kotlin)

### Explicitní Intent (spuštění nové aktivity)
```kotlin
val intent = Intent(this, SecondActivity::class.java)
intent.putExtra("username", "Ondra") // předání dat
startActivity(intent)
```
### Přijetí dat ve druhé aktivitě
```kotlin
val username = intent.getStringExtra("username")
```


### Implicitní Intent (otevření webu)
```kotlin
val uri = Uri.parse("https://www.example.com")
val intent = Intent(Intent.ACTION_VIEW, uri)
startActivity(intent)
```

### Implicitní Intent (focení)
```kotlin
val intent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
startActivity(intent)
```

## Intent - shrnutí
- Intent = prostředník pro komunikaci mezi komponentami.
- Může být explicitní (přesná třída) nebo implicitní (akce + data).
- Přes Intent se často posílají data (putExtra / getExtra).
