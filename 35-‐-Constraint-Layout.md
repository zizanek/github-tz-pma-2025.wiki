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

## Ukázkový XML kód

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/titleText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Nadpis"
        android:textSize="20sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        android:layout_marginTop="32dp"/>

    <Button
        android:id="@+id/buttonOk"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Potvrdit"
        app:layout_constraintTop_toBottomOf="@id/titleText"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        android:layout_marginTop="16dp"/>
</androidx.constraintlayout.widget.ConstraintLayout>
 ```

## Typické možnosti
**Zarovnání na rodiče**
```
app:layout_constraintTop_toTopOf="parent"
 ```

**Zarovnání na jiný prvek**
```
app:layout_constraintLeft_toRightOf="@id/buttonOk"
 ```

## Další pojmy související s CL
- **Bias** – posunutí mezi dvěma constrainty  
  (0.0 = vlevo, 1.0 = vpravo).  

- **Chains** – řetězení více prvků do řady (nahrazuje LinearLayout).  

- **Guideline** – neviditelná čára, na kterou se dá navázat více prvků.  

## Kdy se CL používá

- Pro složitější obrazovky s více prvky.  
- Pokud by jinak vzniklo mnoho zanořených LinearLayoutů.  
- Je doporučený jako výchozí layout v moderních aplikacích.  

## CL - shrnutí

- ConstraintLayout je univerzální a výkonný.  
- Pro jednoduché UI se rychleji pracuje s LinearLayout.  
- Návrh ConstraintLayoutu se většinou provádí ve vizuálním editoru.  

