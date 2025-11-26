# 01) Vytvoření Firebase projektu

Přihlásíme se ke Google účtu.

Zadáme adresu: https://console.firebase.google.com/

Přidáme nový projekt.

Zadáme jeho název např. `MyApp014aSharedTaskList` (pozn: já použiji `MyApp014aSharedTaskList2025`).

Zadáním názvu se nám vytvoří se nám také project ID - to případně můžeme upravit.

V dalším kroku můžeme přidat možnosti Google Analytics - ale pro naše účely nepotřebujeme, takže toto vypneme. Je s tím totiž spojené další zbytečné nastavovaní (souhlasy apod.)

Pokračujeme až k tlačítku Create project - projekt se následně chvíli připravuje.

# 02) Propojení Android Studia s Firebase projektem

Připojíme aplikaci k Firebase, aby se ti automaticky stáhl google-services.json a upravil Gradle.
