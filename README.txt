Agricola App – Android-Projekt v1.4

WICHTIG ZUM GITHUB-UPLOAD:
Die Inhalte dieses ZIP-Archivs liegen direkt auf der Repository-Ebene.
Nach dem Entpacken also die Ordner .github, android_app und agricola_android
sowie README.txt hochladen. NICHT den übergeordneten Ordner agricola_app_android_v5.

APK über GitHub Actions erstellen:
1. Ein leeres GitHub-Repository erstellen.
2. Die INHALTE dieses Ordners ins Repository hochladen:
   .github/
   android_app/
   agricola_android/
   README.txt
3. Alle Dateien committen.
4. Im Repository den Reiter Actions öffnen.
5. „Build Agricola App APK“ auswählen und „Run workflow“ starten.
6. Den Lauf öffnen und auf den grünen Haken warten.
7. Unter Artifacts „Agricola-App-debug-APK“ herunterladen.
8. Das heruntergeladene ZIP entpacken; darin liegt app-debug.apk.

Der Workflow baut aus android_app/ und legt die APK als Artefakt ab.
Wenn GitHub einen Fehler zeigt, bitte den vollständigen roten Fehlerabschnitt
aus dem Actions-Lauf sichern.

Lokaler Build:
- android_app/ in Android Studio öffnen.
- JDK 17 und Android SDK Plattform 35 installieren.
- Build > Build Bundle(s) / APK(s) > Build APK(s).

Hinweis:
Dies ist ein eigenständiger, vereinfachter Prototyp und keine offizielle
Umsetzung des Brettspiels Agricola. Der GitHub-Workflow erstellt eine
Debug-APK zum Testen, keine signierte Play-Store-Veröffentlichung.
