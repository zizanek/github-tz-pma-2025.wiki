# 1) Vytvoření Firebase projektu

Přihlásíme se ke Google účtu.

Zadáme adresu: https://console.firebase.google.com/

Přidáme nový projekt.

Zadáme jeho název např. `MyApp014aSharedTaskList` (pozn: já použiji `MyApp014aSharedTaskList2025`).

Zadáním názvu se nám vytvoří se nám také project ID - to případně můžeme upravit.

V dalším kroku můžeme přidat možnosti Google Analytics - ale pro naše účely nepotřebujeme, takže toto vypneme. Je s tím totiž spojené další zbytečné nastavovaní (souhlasy apod.)

Pokračujeme až k tlačítku Create project - projekt se následně chvíli připravuje.

# 2) Propojení Android Studia s Firebase projektem

Připojíme aplikaci k Firebase, aby se nám automaticky stáhl google-services.json a upravil Gradle.

1. Otevřeme projekt **MyApp014aSharedTaskList** v Android Studiu.
2. V horním menu klikneme na **Tools → Firebase**.
3. V pravém panelu zvolíme **Cloud Firestore → Get started with Cloud Firestore**.
4. V sekci **Connect your app to Firebase** klikneme na tlačítko **Connect to Firebase**.
5. Vybereme náš vytvořený Firebase projekt.
6. Potvrdíme připojení a počkáme na dokončení.

<img width="651" height="326" alt="image" src="https://github.com/user-attachments/assets/46408ea3-0a33-4a40-8864-5711eb3226f3" />


Po úspěšném připojení Android Studio automaticky:
- stáhne soubor **google-services.json** do složky `app/`,
- upraví `build.gradle` soubory,
- provede **Gradle Sync**.

Pokračujeme až když synchronizace proběhne bez chyby.


https://firebase.google.com/docs/firestore/quickstart#android
## 2.1) Úprava Gradle
```kotlin
    // Import the BoM for the Firebase platform
    implementation(platform("com.google.firebase:firebase-bom:34.6.0"))

    // Declare the dependency for the Cloud Firestore library
    // When using the BoM, you don't specify versions in Firebase library dependencies
    implementation("com.google.firebase:firebase-firestore")
```
```kotlin
buildFeatures {
    viewBinding = true
}
```
