# Seznámení s Android Studiem

## Základní pojmy

### Gradle
_Stručně:_ **Gradle** je build systém, který řídí proces překladu, sestavení a balení aplikace do APK/AAB. Bez Gradlu Android Studio nesestaví aplikaci.

- Gradle je nástroj pro automatizaci sestavení (build) projektů, který se v Android vývoji používá k sestavování aplikací. Umožňuje spravovat závislosti (knihovny, které aplikace používá), kompilovat kód, vytvářet APK balíčky, testovat aplikaci a spouštět různé úlohy (tasky), jako je například spuštění testů nebo optimalizace. 
- V Android Studiu je `Gradle` klíčový pro správu projektu – umožňuje nastavit verzi SDK, definovat závislosti, rozlišit mezi vývojovými a produkčními buildy a zjednodušuje celý proces vývoje tím, že automatizuje mnohé úkoly, které by jinak musely být prováděny ručně.

### APK
**APK - Android Package Kit:** výsledný instalační balíček aplikace (něco jako .exe ve Windows). Nahrává se přímo do zařízení.

### AAB
**AAB - Android App Bundle:** Modernější formát. Nahraje se do Google Play a ten z něj generuje optimalizované APK pro konkrétní zařízení (menší velikost). 

Pro testování mimo Google Play se používá spíše APK. 