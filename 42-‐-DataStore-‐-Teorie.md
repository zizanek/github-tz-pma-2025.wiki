# 🗂️ DataStore – stručná teorie pro výuku

**DataStore** je moderní mechanismus pro ukládání malých dat v Androidu.  
Slouží jako náhrada za starší **SharedPreferences**, kterou řeší bezpečnější, rychlejší a spolehlivější architekturou.

DataStore využívá **Kotlin Coroutines** a **Flow**, takže funguje asynchronně a umožňuje sledovat změny hodnot v reálném čase (UI se automaticky aktualizuje).

---

## 🧩 Typy DataStore

### 1) **Preferences DataStore**
- ukládá jednoduché hodnoty ve formátu **klíč–hodnota**
- nemá pevně dané schéma
- vhodné pro nastavení jako:
  - dark mode (boolean)
  - jméno uživatele (string)
  - font size (int)

### 2) **Proto DataStore**
- pracuje s **protocol buffers**
- má pevně definované schéma dat
- vhodné pro komplexnější struktury (profil uživatele, nastavení aplikace jako objekt)

---

## 🚀 Hlavní vlastnosti DataStore

### ✔ Asynchronní (neblokuje hlavní vlákno)
Na rozdíl od SharedPreferences nikdy neprovádí operace synchronně v UI threadu.

### ✔ Bezpečný zápis (atomický)
Zapisuje data postupně a bezpečně – nehrozí přepsání nebo poškození při pádu aplikace.

### ✔ Flow → automatické sledování změn
UI může „naslouchat“ hodnotám.  
Jakmile se změní data → UI se samo aktualizuje.

### ✔ Lepší struktura, čistější architektura
Kód se dělí na:
- definici klíčů
- repository (logika ukládání/čtení)
- UI (pozorování změn)

---

## ⚖️ DataStore vs SharedPreferences

| Vlastnost | DataStore | SharedPreferences |
|----------|-----------|-------------------|
| **Asynchronní** | Ano (Coroutines, Flow) | Ne (synchronní, blokuje) |
| **Bezpečnost zápisu** | Vysoká (atomická operace) | Nízká (možné ztráty dat) |
| **Reaktivní čtení** | Ano, přes Flow | Ne |
| **Výkon** | Stabilní, prediktivní | Může lagovat při častých zápisech |
| **Jednoduchost** | O něco komplexnější | Velmi jednoduché |
| **Budoucnost** | Moderní, Google ho doporučuje | Legacy (udržované, ale zastaralé) |

---

## ❗ Nevýhody DataStore

- **Složitější pro úplné začátečníky**  
  (Flow, coroutines, repository přístup)

- **Vyžaduje více souborů a architektury**  
  oproti SharedPreferences, která je „jednořádková“

- **Zápis je pomalejší než SharedPreferences**  
  (ale bezpečnější a neblokuje UI)

- **Nevhodné pro velká data**  
  není náhradou za SQLite / Room

---

## 📝 Kdy použít DataStore
- ukládání nastavení aplikace  
- režimy aplikace (dark mode, jazyk, rozložení, přihlášení)  
- preference uživatele (velikost fontu, barvy, přezdívka)  
- malé konfigurační hodnoty

---

## 📝 Kdy NEpoužívat DataStore
- práce s většími množstvími dat  
- ukládání seznamů, tabulek, komplexních objektů  
- situace, kde potřebujeme transakce (→ Room)

---

## 📌 Shrnutí
DataStore je moderní, bezpečný a reaktivní způsob ukládání nastavení aplikace.  
Díky Flow umí aplikace okamžitě reagovat na změny bez restartu a díky coroutines neblokuje hlavní vlákno. SharedPreferences je jednodušší, ale technicky zastaralé řešení.

DataStore je tedy ideální volba pro každou novou Android aplikaci, která potřebuje ukládat menší množství stavových nebo uživatelských dat.

