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