35 - Constraint Layout

[Mastering ConstraintLayout in Android Studio | Beginner Friendly Tutorial](https://www.youtube.com/watch?v=nKForMnT0Cs)

`ConstraintLayout` (CL) je moderní a univerzální layout, který umožňuje vytvářet složité rozvržení obrazovky s minimem vnořených layoutů.  
Nahrazuje starší `RelativeLayout` a často i kombinace vícenásobného použití `LinearLayout`.

## Základní princip

- Každý prvek má **constrainty** – vazby na jiný prvek nebo na rodiče.  
- Constrainty určují **pozici** a **velikost** prvku.  
- CL je **výkonnější** než hluboké vnořování LinearLayoutů.

## Vizuální editor vs. XML

- **Vizuální editor (Design mode v Android Studiu)** – jednodušší práce, přetahování prvků myší, editor vytvoří constrainty automaticky.  
- **XML kód** – méně přehledný u složitých rozvržení, ale dává plnou kontrolu.  
- V praxi se často kombinuje: návrh ve vizuálním editoru + drobné úpravy v XML.  