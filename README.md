# Sony A6300 Live View Mirror

Prototype PlayMemories pour afficher le Live View en miroir haut-bas sur le
Sony ILCE-6300. Le miroir est appliqué au rendu de l’aperçu. Le déclenchement
reste géré par le code de capture de PMCADemo.

## Compilation sous Windows

Le prototype utilise la chaîne de compilation historique de PMCADemo. La
procédure ci-dessous correspond à ses fichiers Gradle. Le build complet
reste à valider.

### Prérequis

- Un clone Git des sources du prototype. Le build lit l’historique Git
  pour calculer la version de l’APK. Si les sources sont fournies sous forme
  de bundle, utiliser `git clone .\sony-a6300-liveview-mirror.bundle Sony-Reversed-Screen`.
- Un **JDK 8** 64 bits et [Gradle 2.14.1](https://services.gradle.org/distributions/gradle-2.14.1-bin.zip).
  Le projet utilise Android Gradle Plugin 2.2.3.
- Un SDK Android avec **Android 2.3.3 (API 10)** et **Build Tools 25.0.2**.
  Rechercher les paquets `platforms;android-10` et `build-tools;25.0.2`
  avec le gestionnaire de SDK. Afficher les paquets obsolètes si nécessaire.
  Les outils récents de gestion du SDK peuvent nécessiter un Java plus récent
  que le JDK utilisé pour compiler le projet.

### Construire l’APK de test

Ouvrir PowerShell à la racine du clone, à côté de `settings.gradle`.
Adapter les trois chemins au poste, puis lancer les commandes suivantes.

```powershell
$env:JAVA_HOME = 'C:\outils\jdk8'
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$gradle = 'C:\outils\gradle-2.14.1\bin\gradle.bat'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"

& $gradle --version
Test-Path "$env:ANDROID_HOME\platforms\android-10\android.jar"
Test-Path "$env:ANDROID_HOME\build-tools\25.0.2\aapt.exe"
& $gradle assembleDebug
Get-ChildItem .\app\build\outputs\apk -Recurse -Filter '*.apk'
```

La commande `--version` doit afficher Gradle 2.14.1 et une JVM 1.8.
Les deux commandes `Test-Path` doivent afficher `True`.

Après un build réussi, l’APK signé avec la clé de débogage se trouve sous
`app/build/outputs/apk/`. Son nom commence par `SonyLiveViewMirror-debug-`.

Si Gradle échoue lors de la résolution des dépendances, relever le premier
artefact introuvable. Le projet dépend d’anciens dépôts, dont JCenter et
JitPack, et de versions `-SNAPSHOT` d’OpenMemories. Un cache Gradle déjà
complet peut permettre de relancer `assembleDebug --offline`.

## Essai sur le boîtier

Installer l’APK par USB avec [Sony Open PMCA](https://github.com/OpenPMCA/Sony-Open-PMCA),
puis lancer **Live View Mirror** depuis la liste des applications du Sony.

1. Viser une mire asymétrique portant les repères haut, bas, gauche et droite.
2. Vérifier que seuls les repères haut et bas échangent leurs places.
3. Vérifier la fluidité, la demi-pression, la prise de vue et la reprise de l’aperçu.
4. Ouvrir la photo enregistrée pour vérifier son orientation.

Le test doit notamment établir si le pilote Sony fournit les images NV21 à
l’application et si leur conversion reste assez rapide pour la mise au point.

Projet dérivé de [PMCADemo](https://github.com/ma1co/PMCADemo), sous licence MIT.
