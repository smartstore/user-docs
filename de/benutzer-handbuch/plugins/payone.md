# PAYONE

Das Plugin **PAYONE** bindet den Zahlungsdienstleister PAYONE in Smartstore ein. Es stellt Kreditkarte, SEPA-Lastschrift, PayPal und Wero als eigenständige Zahlungsarten bereit. Unterstützt werden Autorisierung und späterer Einzug bei geeigneten Zahlungsarten, vollständige und teilweise Erstattungen sowie die Aktualisierung des Zahlungsstatus über Webhooks.

{% hint style="info" %}
Die Zahlungsarten müssen sowohl im PAYONE-Konto freigeschaltet als auch in Smartstore aktiviert sein. Einen Vergleich mit anderen Zahlungsplugins finden Sie unter [Zahlungsanbieter und Zahlungsarten](paymentproviders.md).
{% endhint %}

## Unterstützte Zahlungsarten

Das Plugin stellt vier Zahlungsarten bereit:

- PAYONE Kreditkarte
- PAYONE SEPA-Lastschrift
- PAYONE PayPal
- PAYONE Wero.

Jede Zahlungsart kann unter **Konfiguration > Zahlungsarten** separat aktiviert, sortiert und eingeschränkt werden. Die Zugangsdaten und grundlegenden PAYONE-Einstellungen werden gemeinsam verwendet. Weitere Informationen finden Sie unter [Zahlungsarten einrichten](../konfiguration/zahlungsarten-einrichten.md).

## Voraussetzungen

Für den Betrieb benötigen Sie ein PAYONE-Konto, die Freischaltung der gewünschten Zahlungsarten und Zugang zum PAYONE Merchant Portal. Dort erstellen Sie einen API-Schlüssel und einen Webhook-Schlüssel. Der Shop muss für die Webhook-Verarbeitung über eine öffentlich erreichbare HTTPS-Adresse verfügen.

{% hint style="info" %}
Für Tests kann die PAYONE-Preproduction-Umgebung verwendet werden. Verwenden Sie Zugangsdaten und Webhook-Schlüssel der jeweils ausgewählten Test- oder Live-Umgebung.
{% endhint %}

## Konfiguration

Die Konfiguration verbindet Smartstore mit PAYONE und legt unter anderem Webhook-Verarbeitung und optionale Zahlungsgebühren fest. Die folgende Tabelle enthält die Einstellungen, die bei allen vier Zahlungsarten angezeigt werden.

![Konfiguration der Zahlungsart PAYONE-Wero](../../.gitbook/assets/module_payone_configuration.png)

| Einstellung | Beschreibung |
|---|---|
| **Testumgebung nutzen** | Verwendet die PAYONE-Preproduction-Umgebung. Die Option ist nach der Installation aktiviert. Für den Livebetrieb deaktivieren und die passenden Live-Zugangsdaten eintragen. |
| **API-Key Label** | Die beim Anlegen des API-Schlüssels vergebene Bezeichnung. PAYONE verwendet sie in API-Anfragen als Händlerkennung. |
| **API-Key** | Schlüssel zur Authentifizierung der API-Anfragen. |
| **API-Secret** | Geheimer Schlüssel zum Signieren der API-Anfragen. |
| **Verbindung testen** | Prüft das API-Key Label und die API-Zugangsdaten gegen die ausgewählte Umgebung, ohne eine Zahlung anzulegen. |
| **Webhook-URL** | Die von Smartstore angezeigte Adresse für PAYONE-Benachrichtigungen. Kopieren Sie sie in die Webhook-Konfiguration des PAYONE-Portals. |
| **Webhook-ID** | Kennung des im PAYONE-Portal erstellten Webhook-Schlüssels. Sie ist nicht der API-Key. |
| **Webhook-Schlüssel** | Geheimer Schlüssel zur Prüfung der Signatur eingehender Webhooks. Er ist nicht das API-Secret. |
| **Fehlende Aufträge wiederherstellen** | Ermöglicht die Wiederherstellung einer Bestellung anhand eines erfolgreichen Zahlungs-Webhooks, wenn sie beim regulären Rückweg nicht angelegt wurde. |
| **Fehlenden Auftrag x Sekunden nach Zahlung wiederherstellen** | Mindestwartezeit vor einem Wiederherstellungsversuch. Standardmäßig **10 Sekunden**. |
| **Fehlenden Auftrag nur bis x Stunden nach Zahlung wiederherstellen** | Höchstalter für eine Wiederherstellung. Standardmäßig **24 Stunden**; `0` hebt die Altersgrenze auf. |
| **Auftragsnotizen anlegen** | Dokumentiert verarbeitete Zahlungsereignisse als interne Auftragsnotizen. |
| **Zusätzliche Gebühr** | Zahlungsaufschlag als Festbetrag in der primären Shopwährung oder als Prozentsatz. |

### Einstellungen je Zahlungsart

#### Kreditkarte und PayPal

Bei beiden Zahlungsarten bietet die Einstellung **Transaktionsart** die Optionen **Autorisierung sofort, Abbuchung später** und **Sofort abbuchen**.

#### Wero

Zusätzlich zur **Transaktionsart** erscheint **Zeitpunkt des Wero-Einzugs**. Zur Auswahl stehen Versand, Zustellung, Verfügbarkeit, Erbringung der Dienstleistung und ein anderer Zeitpunkt. Diese Angabe informiert den Käufer lediglich über den vorgesehenen Einzug, sie löst jedoch weder eine automatische noch eine zeitgesteuerte Buchung aus. Die Transaktionsart muss zum bei PAYONE konfigurierten Wero-Betriebsmodus passen: **SingleImmediate** entspricht **Sofort abbuchen**, **EventDependent** entspricht **Autorisierung sofort, Abbuchung später**. Die Auswahl in Smartstore ändert den PAYONE-Betriebsmodus nicht.

{% hint style="info" %}
Die angezeigte **Transaktionsart** ist ein gemeinsamer PAYONE-Einstellungswert für Kreditkarte, PayPal und Wero. Eine Änderung in einer dieser Konfigurationsansichten gilt auch für die beiden anderen Zahlungsarten.
{% endhint %}

### PAYONE Merchant Portal vorbereiten

1. Melden Sie sich im Test- oder Live-Portal von PAYONE an.
2. Erstellen Sie einen API-Schlüssel und übertragen **API-Key Label**, **API-Key** und **API-Secret** nach Smartstore und speichern Sie die Konfiguration.
3. Prüfen Sie die Zugangsdaten mit **Verbindung testen**.
4. Erzeugen Sie unter **Webhooks** einen Webhook-Schlüssel. Tragen Sie dessen **Webhook-ID** und **geheimen Webhook-Schlüssel** in Smartstore ein.
5. Fügen Sie im PAYONE-Portal einen Webhook-Endpunkt hinzu und übernehmen Sie die in Smartstore angezeigte **Webhook-URL**.
6. Aktivieren Sie im PAYONE-Portal die gewünschten Zahlungsarten.

{% hint style="info" %}
Bei mehreren Shops wählen Sie vor der Konfiguration den passenden Shop-Geltungsbereich. Weitere Informationen finden Sie unter [Den Einstellungsbereich festlegen](../konfiguration/einstellungen/den-einstellungsbereich-festlegen.md).
{% endhint %}

### Autorisierung und Abbuchung

Bei Kreditkarte, PayPal und Wero fordert das Plugin mit **Sofort abbuchen** den Einzug im Zahlungsablauf an. Bei **Autorisierung sofort, Abbuchung später** wird die Zahlung zunächst autorisiert und kann anschließend in der Smartstore-Auftragsverwaltung gebucht werden. Die verfügbaren Aktionen hängen vom tatsächlichen Zahlungsstatus ab. Weitere allgemeine Einstellungen zum automatischen Einzug finden Sie unter [Zahlung](../konfiguration/einstellungen/zahlung.md).

{% hint style="warning" %}
Zahlungsaufschläge können abhängig von Land, Kundengruppe und Zahlungsmittel rechtlich eingeschränkt oder unzulässig sein. Prüfen Sie die für Ihren Shop geltenden Anforderungen, bevor Sie eine zusätzliche Gebühr aktivieren.
{% endhint %}

## Checkout und Zahlungsstatus

Nach Auswahl einer PAYONE-Zahlungsart führt Smartstore den Kunden zum gehosteten PAYONE-Checkout. Die Bestellung erhält danach zunächst den Zahlungsstatus **Ausstehend**, **Autorisiert** oder **Bezahlt**. Abgebrochene oder abgelehnte Zahlungen führen nicht zu einem erfolgreichen Zahlungsabschluss.

PAYONE meldet spätere Änderungen per Webhook (Autorisierungen, Abbuchungen, abgelehnte oder stornierte Zahlungen sowie Erstattungen). Damit diese Meldungen verarbeitet werden können, müssen **Webhook-ID** und **Webhook-Schlüssel** hinterlegt und der Endpunkt im PAYONE-Portal eingerichtet sein.

Ist **Fehlende Aufträge wiederherstellen** aktiviert, kann ein passender Zahlungs-Webhook eine beim regulären Rückweg fehlende Bestellung aus den vorhandenen Warenkorbdaten wiederherstellen. Die eingestellte Mindestwartezeit gibt dem normalen Bestellablauf Vorrang; nach Ablauf der Höchstdauer wird kein Wiederherstellungsversuch mehr unternommen. Aktivierte Auftragsnotizen dokumentieren relevante Webhook-Ereignisse und eine erfolgreiche Wiederherstellung.

## Zahlungen bearbeiten

Das Plugin unterstützt abhängig vom aktuellen Zahlungsstatus folgende Aktionen in der Smartstore-Auftragsverwaltung:

- Einzug einer zuvor autorisierten Zahlung
- vollständige Erstattung
- teilweise Erstattung
- Stornierung einer noch nicht gebuchten Zahlung.

PAYONE-Webhooks gleichen bestätigte Erstattungen mit dem Auftrag ab, auch wenn sie im PAYONE-Portal ausgelöst wurden. Wird eine über Smartstore angeforderte Erstattung später abgelehnt, korrigiert das Plugin den lokal verbuchten Erstattungsbetrag.

Weitere Informationen zu den Zahlungsaktionen finden Sie unter [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md) und [Funktionen von Zahlart-Plugins](../konfiguration/zahlungsarten-einrichten.md#funktionen-von-zahlart-plugins).

## Cookies und Datenschutz

Die Zahlung wird auf der gehosteten Zahlungsseite von PAYONE durchgeführt. Nach der Weiterleitung gelten die Cookie- und Datenschutzhinweise von PAYONE und gegebenenfalls der gewählten Zahlungsart.

Bei der Einleitung der Zahlung übermittelt Smartstore insbesondere Betrag, Währung und Referenzen zur Zuordnung von Kunde und Bestellung an PAYONE. Berücksichtigen Sie die Zahlungsabwicklung und die Datenübermittlung in den Datenschutzhinweisen Ihres Shops. Allgemeine Informationen zur Verwaltung von Cookie-Hinweisen finden Sie unter [Cookie-Manager](../konfiguration/cookie-manager.md).

## Weiterführende Informationen

- [Zahlungsanbieter und Zahlungsarten](paymentproviders.md)
- [Zahlungsarten einrichten](../konfiguration/zahlungsarten-einrichten.md)
- [Zahlungseinstellungen](../konfiguration/einstellungen/zahlung.md)
- [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md)
- [Den Einstellungsbereich festlegen](../konfiguration/einstellungen/den-einstellungsbereich-festlegen.md)
- [Cookie-Manager](../konfiguration/cookie-manager.md)
