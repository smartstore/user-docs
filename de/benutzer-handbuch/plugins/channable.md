# Channable

> Produktdaten für alle Kanäle.

Mit dem Plugin **Channable** stellen Sie Produktdaten aus Smartstore als CSV-, XML- oder JSON-Feed für den Import in [Channable](https://www.channable.com/de) bereit. Welche Produkte und Angaben im Feed erscheinen, legen Sie in einem Exportprofil fest.

{% hint style="info" %}
Grundlagen zur Bereitstellung von Katalogdaten finden Sie unter [Produkt-Feeds exportieren](../../verwalten/katalog/produkte-verwalten/produkt-feeds-exportieren.md).
{% endhint %}

## Exportprofil erstellen

Für jedes gewünschte Dateiformat legen Sie ein eigenes Exportprofil an. So können Sie beispielsweise für unterschiedliche Channable-Importe verschiedene Produktauswahlen oder Sprachen verwenden.

![Anlegen eines Exportprofils](../../.gitbook/assets/module_channable_export_profile_provider-selection.png)

1. Öffnen Sie **Konfiguration > Exportieren** und wählen Sie **Neues Profil**.
2. Wählen Sie **Channable CSV-Produktfeed**, **Channable XML-Produktfeed** oder **Channable JSON-Produktfeed**.
3. Geben Sie dem Profil unter **Allgemein** einen aussagekräftigen Namen und speichern Sie es.
4. Stellen Sie auf den Registerkarten **Filter** und **Projektion** die Produktauswahl und die Feed-Inhalte ein.

Die allgemeinen Funktionen eines Profils, etwa Dateinamen, Ausführung und Bereitstellung, finden Sie unter [Exportprofile verwalten](../datenaustausch/export/exportprofile-verwalten.md).

## Feed konfigurieren

Alle folgenden Einstellungen befinden sich im geöffneten Exportprofil. Unter **Projektion** legen Sie fest, wie Smartstore die ausgewählten Produktdaten für den Feed aufbereitet. Für den Channable-Feed sind vor allem diese Einstellungen relevant:

| Einstellung | Beschreibung |
| --- | --- |
| **Shop**, **Sprache** und **Währung** | Bestimmen den Kontext für Links, übersetzte Texte und Preise. |
| **Attributkombinationen exportieren** | Gibt Varianten als eigene Feed-Einträge aus. Ihre zugehörigen Produkt- und Attributdaten werden dabei berücksichtigt. |
| **Keine Gruppenprodukte exportieren** | Lässt gruppierte Produkte aus dem Feed weg. |
| **Produktpreis** | Bestimmt die verwendete Preisart. |
| **Lieferzeit**, **Versandkosten** und **Kostenloser Versand ab** | Legen Ersatzwerte und eine Freigrenze für Versandangaben fest. |
| **Anzahl der Bilder** und **Produktbildgröße** | Steuern die berücksichtigten Bilder und die Größe des Hauptbilds. |
| **Hersteller\\Marke** | Liefert einen Ersatzwert, wenn am Produkt keine Marke ermittelt werden kann. |
| **Artikelbeschreibung** | Bestimmt die Aufbereitung der ausführlichen Produktbeschreibung. |

## Produktdaten im Feed

Der Feed enthält unter anderem Produkt-ID, Artikelnummer, GTIN, Hersteller-Artikelnummer, Marke, Titel, Beschreibungen, Kategorie, Produkt-URL, Bilder, Preis, Währung, Bestand, Verfügbarkeit, Lieferzeit und Versandkosten. Welche Angaben gefüllt sind, hängt von den gepflegten Produktdaten und den Einstellungen des Exportprofils ab.

Bei einem reduzierten Preis gibt der Feed den regulären Preis und den aktuellen Angebotspreis getrennt als `price` und `sale_price` aus. Den Artikelzustand überträgt Smartstore als `new`, `used` oder `refurbished`. Die Verfügbarkeit wird je nach Produkt- und Bestandseinstellungen als `in_stock`, `out_of_stock`, `backorder` oder `preorder` ausgegeben.

## Varianten zuordnen

Aktivieren Sie im Reiter **Projektion** die Option **Attributkombinationen exportieren**, wenn Varianten mit eigenen Daten im Feed erscheinen sollen. Smartstore gibt sie dann als eigene Einträge aus und ordnet sie automatisch dem übergeordneten Produkt zu.

Die Werte für Farbe, Größe, Material, Geschlecht und Altersgruppe können aus den Attributen der jeweiligen Variante stammen. Die dafür nötige Zuordnung tragen Sie beim Produktattribut ein, beispielsweise bei **Farbe**. Sie gilt dann für die Varianten der Produkte, die dieses Attribut verwenden.

1. Öffnen Sie **Katalog > Produkt Attribute** und bearbeiten Sie das gewünschte Attribut.
2. Tragen Sie unter **Zuordnungen zu Exportfeldern** den passenden Eintrag ein. Verwenden Sie für jede Zuordnung eine eigene Zeile.
3. Speichern Sie das Attribut.

| Eintrag | Angabe im Feed |
| --- | --- |
| `channable:color` | Farbe |
| `channable:size` | Größe |
| `channable:material` | Material |
| `channable:gender` | Geschlecht |
| `channable:age_group` | Altersgruppe |

Smartstore verwendet für diese Angaben den ausgewählten Wert der jeweiligen Variante in der Sprache des Exportprofils. Zusätzlich erscheinen die ausgewählten Variantenattribute zusammengefasst im Feed, beispielsweise als `Farbe=Blau|Größe=M`.

Wie Sie Attribute anlegen und Produkten zuweisen, lesen Sie unter [Produktattribute vorbereiten](../../verwalten/katalog/produktattribute-verwalten.md) und [Attribute am Produkt einrichten](../../verwalten/katalog/produkte-verwalten/wie-funktionieren-produktvarianten/produktvarianten-einrichten.md).

## Feed bereitstellen

Beim Anlegen eines Channable-Exportprofils erstellt Smartstore eine aktive Bereitstellung vom Typ **Öffentlicher Ordner**. Auf der Registerkarte **Bereitstellung** sehen Sie das Veröffentlichungsziel und nach einem erfolgreichen Export die öffentliche Feed-Datei. Verwenden Sie deren URL für den Abruf in Channable.

![Bereitstellung des Channable-Feeds](../../.gitbook/assets/module_channable_export_profile_tab_deployment.png)

Starten Sie den ersten Export in der Profilliste mit **Jetzt ausführen** oder im geöffneten Profil mit **Exportieren**. Kontrollieren Sie danach anhand der Ergebnisdatei und des **Ereignisprotokolls**, ob die erwarteten Produkte und Angaben enthalten sind. Für einen regelmäßigen Abruf unter derselben URL wählen Sie ein Dateinamenmuster ohne wechselnden Zeitstempel oder Zufallswert.

Eine regelmäßig aktualisierte Datei erhalten Sie, indem Sie die zum Exportprofil gehörende geplante Aufgabe aktivieren und einen Zeitplan festlegen. Das Profil muss ebenfalls aktiv sein. Die Aktualisierung erfolgt bei jeder Ausführung, nicht unmittelbar nach einer Produktänderung. Die Einrichtung ist unter [Geplante Aufgaben verwalten](../system-wartung/geplante-aufgaben-verwalten.md) beschrieben.

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}

## Weiterführende Informationen

- [Produkt-Feeds exportieren](../../verwalten/katalog/produkte-verwalten/produkt-feeds-exportieren.md)
- [Exportprofile verwalten](../datenaustausch/export/exportprofile-verwalten.md)
- [Produktattribute vorbereiten](../../verwalten/katalog/produktattribute-verwalten.md)
- [Attributkombinationen verwalten](../../verwalten/katalog/produkte-verwalten/wie-funktionieren-produktvarianten/attributkombinationen-verwalten.md)
- [Geplante Aufgaben verwalten](../system-wartung/geplante-aufgaben-verwalten.md)
