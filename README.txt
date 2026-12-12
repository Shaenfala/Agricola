Agricola App – Android-Projekt

Dieses Paket enthält die Web-App und ein Android-Studio-Projekt (WebView-Hülle).
Es handelt sich um einen eigenständigen, vereinfachten Prototypen und nicht um eine
offizielle Umsetzung oder um Originalkarten/-texte des Brettspiels Agricola.

APK lokal erstellen:
1. Den Ordner android_app in Android Studio öffnen.
2. Android SDK Plattform 35 installieren lassen.
3. Build > Build Bundle(s) / APK(s) > Build APK(s) wählen.

APK ohne lokal installierte Android-Entwicklungsumgebung erstellen:
1. Dieses Projekt in ein eigenes GitHub-Repository hochladen.
2. Den Reiter Actions öffnen.
3. Den Workflow „Build Agricola App APK“ auswählen und „Run workflow“ starten.
4. Nach erfolgreichem Lauf das Artefakt „Agricola-App-debug-APK“ herunterladen.
   Darin liegt app-debug.apk, die auf Android testweise installiert werden kann.

Hinweis: Die GitHub-Aktion erstellt eine Debug-APK zum Testen, keine signierte
Play-Store-Veröffentlichung.
