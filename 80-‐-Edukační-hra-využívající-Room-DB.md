## Co je potřeba promyslet:
- Jak využiji DB
- Jak zapojit identitu hráče
- Herní mechanika
- UI

Tohle je pouze ukázka toho, jak lze nad hrou uvažovat. Osobité a individuální přístupy samozřejmě vítány.

# 1) Využití DB
Vaším úkolem je navrhnout hru, která bude využívat **Room Database**.  
Níže máte několik návrhů, jakým způsobem můžete databázi využít.  
**Můžete si však vymyslet i úplně vlastní variantu**, pokud v ní bude Room DB dávat smysl.

## Návrh A – databáze otázek (kvízová hra)

**Možná struktura tabulky:** `questions`  
- `id`  
- `questionText`  
- `correctAnswer`  
- `wrongAnswer1`  
- `wrongAnswer2`

**Možné použití:**
- hra náhodně vybírá otázky z databáze  
- hráč volí z možností, ukládá se skóre nebo počet správných odpovědí  

---

## Návrh B – ukládání výsledků hráče

**Možná struktura tabulky:** `results`  
- `id`  
- `score`  
- `createdAt`  

**Možné použití:**
- po každé hře uložíte výsledek  
- můžete zobrazit žebříček nebo historii posledních X her  

---

## Návrh C – ukládání herního postupu (progress)

**Možná struktura tabulky:** `progress`  
- `id`  
- `level`  
- `xp`  
- `lastPlayed`

**Možné použití:**
- hra pokračuje tam, kde hráč minule skončil  
- možnost levelování, odemykání úrovní nebo obtížnosti  

---

## Vlastní varianta

Pokud máte jiný nápad na využití Room DB (např. slovíčka, zápis špatných odpovědí, inventář, denní úkoly…),  
**můžete si vytvořit vlastní strukturu databáze a vlastní typ hry**.

Hlavní podmínka:  
> Aplikace musí alespoň někde **ukládat a načítat data pomocí Room DB**.

---
---

# 2) Identita hráče
Aplikace by alespoň jednoduchým způsobem měla pracovat s identitou hráče.

---
---

# 3) Herní mechanika

Nápady:
- Kvízová hra
- Matematické / fyzikální příklady
- Slovní zásoba
- Geometrické obrazce
- Jiná hra podle fantazie

---
---

# 4) Uživatelské rozhraní
- Hlavní menu
- Herní obrazovka
- Obrazovka s výsledky / historií / herním progresem
- ??? Nastavení aplikace
- ??? Editor otázek

---
---
# 5) Funkční požadavky
 
Aplikace musí:
- používat Room Database,
- mít alespoň jedno místo, kde probíhá zápis do databáze,
- mít alespoň jedno místo, kde probíhá čtení z databáze,
- reagovat na změny dat,
- fungovat i při prázdné databázi (např. zobrazit „Žádné výsledky“),
- pracovat nějakým způsobem s identitou hráče
- ...
- ...




---
---
