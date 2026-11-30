# Wie installiere ich eine Erweiterung?

{% hint style="info" %}
Gekaufte Erweiterungen können Sie über ihre Detailseite im [Smartstore Community Marketplace](http://community.smartstore.com/marketplace) erneut herunterladen.
{% endhint %}

Mit Erweiterungen passen Sie Ihren Smartstore-Shop an:

- Plugins ergänzen Funktionen
- Themes verändern das Erscheinungsbild
- Sprachressourcen stellen übersetzte Texte bereit.

Die Installation erfolgt im Administrationsbereich. Für Plugins und Themes benötigen Sie ein Paket im **.zip**-Format. Sprachressourcen können Sie direkt im Administrationsbereich herunterladen oder aus einer **.xml**-Datei importieren.

### Plugins

Ein Pluginpaket laden Sie zunächst hoch. Danach installieren Sie das Plugin über die Pluginverwaltung.

1. Öffnen Sie **Plugins > Plugins verwalten** und klicken Sie auf **Plugin hochladen**.
2. Wählen Sie die **.zip**-Datei, die Sie erhalten haben, und klicken Sie auf **Paket-Datei hochladen & installieren**. Smartstore entpackt das Paket.
3. Klicken Sie unter **Bearbeiten** auf **Plugin-Liste erneut laden**. Suchen Sie das neue Plugin und klicken Sie dort auf **Installieren**.
4. Klicken Sie auf **Aufgaben ausführen**, um die Installation abzuschließen. Anschließend können Sie das Plugin, falls erforderlich, konfigurieren.

![Ein Plugin hochladen](../../.gitbook/assets/extend-smartstore_how-to-install_plugin.png)

### Themes

Ein Theme wird beim Hochladen des Pakets installiert. Anschließend können Sie es für den gewünschten Shop aktivieren und anpassen.

1. Öffnen Sie **Konfiguration > Themes** und klicken Sie auf **Theme hochladen**.
2. Wählen Sie die **.zip**-Datei, die Sie erhalten haben, und klicken Sie auf **Paket-Datei hochladen & installieren**.
3. Klicken Sie auf **Themes aktualisieren**. Wählen Sie bei Bedarf den Shop aus und aktivieren oder konfigurieren Sie das installierte Theme.

![Ein Theme hochladen](../../.gitbook/assets/extend-smartstore_how-to-install_theme.png)

### Sprachressourcen

Verfügbare Sprachen können Sie direkt in Smartstore herunterladen. Wenn Sie eigene oder bereits exportierte Sprachressourcen als **.xml**-Datei erhalten haben, importieren Sie diese in eine bestehende Sprache.

1. Öffnen Sie **Konfiguration > Regionale Einstellungen > Sprachen**. Unter **Verfügbare Sprachen** können Sie eine angebotene Sprache mit **Download** installieren. Ist die gewünschte Sprache dort nicht aufgeführt, legen Sie sie mit **Neu** an und speichern Sie die Sprache.
2. Um eine **.xml**-Datei zu importieren, öffnen Sie die Sprache unter **Installierte Sprachen**. Wählen Sie **Ressourcen > Ressourcen importieren**, lassen Sie den Reiter **XML-Datei** ausgewählt, wählen Sie die Datei und klicken Sie auf **Ressourcen importieren**.
3. Soll die Sprache im Shop auswählbar sein, aktivieren Sie in den Spracheinstellungen **Veröffentlichen** und speichern Sie die Änderung.

![Sprachenverwaltung mit installierten und verfügbaren Sprachen](../../.gitbook/assets/extend-smartstore_how-to-install_language.png)
