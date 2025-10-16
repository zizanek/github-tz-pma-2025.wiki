# Jetpack Compose – moderní přístup k tvorbě UI v Androidu

Tento materiál slouží jako úvod do **Jetpack Compose** – moderního deklarativního přístupu k tvorbě uživatelského rozhraní v Android aplikacích.  
Zároveň vysvětluje rozdíly oproti tradičnímu (imperativnímu) přístupu pomocí XML layoutů.

---

## Co je Jetpack Compose

**Jetpack Compose** je framework od Googlu pro tvorbu UI v Kotlinu, který:
- zjednodušuje a zrychluje vývoj uživatelského rozhraní,
- používá **deklarativní přístup**,
- plně integruje Kotlin (žádné XML),
- podporuje reaktivní přístup – UI se automaticky přizpůsobuje změnám dat.

Ukázka jednoduchého UI v Compose:

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Ahoj, $name!")
}

@Composable
fun MyApp() {
    Column {
        Greeting("Ondra")
        Greeting("Studenti")
    }
}
```