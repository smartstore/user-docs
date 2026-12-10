# PAYONE

Mit **PAYONE** bieten Sie Kreditkarte, SEPA-Lastschrift, PayPal und Wero als Zahlungsarten in Ihrem Shop an. Kunden wählen die gewünschte Zahlungsart im Checkout aus und schließen die Zahlung auf einer von PAYONE bereitgestellten Zahlungsseite ab. Anschließend kehren sie in den Shop zurück, wo Smartstore den Bestellvorgang abschließt und den Zahlungsstatus am Auftrag festhält.

Die vier PAYONE-Zahlungsarten lassen sich in Smartstore unabhängig voneinander aktivieren und anordnen. Zugangsdaten und grundlegende Einstellungen gelten dagegen gemeinsam für alle PAYONE-Zahlungsarten.

## Mit PAYONE bezahlen

Nach der Auswahl von **PAYONE Kreditkarte**, **PAYONE SEPA-Lastschrift**, **PAYONE PayPal** oder **PAYONE Wero** bleibt der Kunde zunächst im Smartstore-Checkout. Erst wenn er auf **Jetzt bezahlen** klickt, leitet Smartstore ihn zur von PAYONE bereitgestellten Zahlungsseite weiter. Dort gibt der Kunde die für die gewählte Zahlungsart erforderlichen Daten ein und bestätigt die Zahlung. Nach erfolgreichem Abschluss kehrt er in den Shop zurück.

Bei Kreditkarte, PayPal und Wero können Sie festlegen, ob PAYONE den Betrag sofort einzieht oder zunächst nur autorisiert. Eine autorisierte Zahlung ziehen Sie später über die Auftragsverwaltung ein. Der Auftrag zeigt entsprechend den Zahlungsstatus **Autorisiert** oder **Bezahlt** an.

## Konto einrichten

Für die Einrichtung benötigen Sie ein PAYONE-Konto und Zugang zum PAYONE Merchant Portal. Sollte eine gewünschte Zahlungsart dort fehlen, wenden Sie sich an PAYONE.

1. Öffnen Sie in Smartstore unter **Konfiguration > Zahlungsarten** eine der PAYONE-Zahlungsarten. Aktivieren Sie **Testumgebung nutzen**, wenn Sie das PAYONE-Testportal verwenden.
2. Öffnen Sie im PAYONE Merchant Portal **Technische Einstellungen > Zahlungs-API** und wählen Sie **API-Schlüssel hinzufügen**. Das frei wählbare Label kann beispielsweise dem Namen Ihres Shops entsprechen.
3. Übertragen Sie **API-Key Label**, **API-Key** und **API-Secret** in die bereits geöffnete Smartstore-Konfiguration.
4. Erstellen Sie im PAYONE Merchant Portal unter **Webhooks** einen Webhook-Schlüssel. Tragen Sie **Webhook-ID** und **Webhook-Schlüssel** in Smartstore ein.
5. Kopieren Sie die in Smartstore angezeigte **Webhook-URL** und fügen Sie im PAYONE Merchant Portal einen Webhook-Endpunkt mit dieser Adresse hinzu.
6. Speichern Sie die Smartstore-Konfiguration. Mit **Verbindung testen** prüfen Sie abschließend, ob Smartstore PAYONE mit den eingetragenen API-Zugangsdaten in der ausgewählten Umgebung erreicht.

## Konfiguration

| Einstellung | Beschreibung |
|---|---|
| **Testumgebung nutzen** | Verbindet Smartstore mit der PAYONE-Preproduction-Umgebung. Verwenden Sie dafür die zugehörigen Testzugangsdaten. Für den Livebetrieb deaktivieren Sie die Einstellung und tragen die produktiven Zugangsdaten ein. |
| **API-Key Label** | Die frei wählbare Bezeichnung des API-Schlüssels aus dem PAYONE Merchant Portal. PAYONE verwendet sie als Händlerkennung. |
| **API-Key** | Der Schlüssel zur Authentifizierung von API-Anfragen. |
| **API-Secret** | Das Geheimnis zum Signieren von API-Anfragen. |
| **Verbindung testen** | Prüft das API-Key Label und die Zugangsdaten in der ausgewählten Umgebung, ohne eine Zahlung anzulegen. |
| **Webhook-URL** | Die von Smartstore angezeigte Adresse für PAYONE-Statusmeldungen. Hinterlegen Sie sie als Webhook-Endpunkt im PAYONE Merchant Portal, damit Smartstore den Zahlungsstatus des zugehörigen Auftrags aktualisieren kann. |
| **Webhook-ID** | Die Kennung des im PAYONE Merchant Portal erstellten Webhook-Schlüssels. Sie unterscheidet sich vom API-Key. |
| **Webhook-Schlüssel** | Das Geheimnis zur Prüfung eingehender Webhook-Nachrichten. Es unterscheidet sich vom API-Secret. |
| **Transaktionsart** | Gilt gemeinsam für Kreditkarte, PayPal und Wero. **Sofort abbuchen** fordert den Einzug direkt beim Auftragseingang an. Bei **Autorisierung sofort, Abbuchung später** autorisiert PAYONE den Betrag zunächst. Den Einzug lösen Sie später in der Auftragsverwaltung aus. Bei Wero muss die Auswahl zum Betriebsmodus des PAYONE-Kontos passen: **SingleImmediate** für den sofortigen und **EventDependent** für den späteren Einzug. |
| **Zeitpunkt des Wero-Einzugs** | Nur bei Wero verfügbar. Teilt dem Kunden den vorgesehenen Anlass für einen späteren Einzug mit. Die Auswahl löst keine automatische oder zeitgesteuerte Abbuchung aus. |
| **Fehlende Aufträge wiederherstellen** | Ermöglicht, einen Auftrag nach bestätigter PAYONE-Zahlung aus den noch vorhandenen Warenkorbdaten wiederherzustellen, falls der reguläre Rückweg zum Shop und damit der Bestellabschluss unterbrochen wurden. |
| **Fehlenden Auftrag x Sekunden nach Zahlung wiederherstellen** | Mindestwartezeit vor einem Wiederherstellungsversuch. Sie gibt dem regulären Bestellvorgang Zeit, den Auftrag abzuschließen. Standard: **10 Sekunden**. |
| **Fehlenden Auftrag nur bis x Stunden nach Zahlung wiederherstellen** | Begrenzt das Alter einer Zahlung, für die noch ein Wiederherstellungsversuch erfolgt. Standard: **24 Stunden**. Mit `0` entfällt die zeitliche Begrenzung. |
| **Auftragsnotizen anlegen** | Dokumentiert relevante PAYONE-Statusänderungen und eine gegebenenfalls ausgeführte Wiederherstellung am Auftrag. |
| **Zusätzliche Gebühr** | Hinterlegt einen festen oder prozentualen Aufschlag für die Zahlungsart. |

## Zahlungen verwalten

Eine zunächst autorisierte Zahlung können Sie in der Auftragsverwaltung einziehen oder vor dem Einzug stornieren. Für bereits eingezogene Zahlungen unterstützt das Plugin vollständige und teilweise Erstattungen.

PAYONE informiert Smartstore auch über spätere Statusänderungen. Dadurch werden beispielsweise Erstattungen berücksichtigt, die direkt im PAYONE-Portal ausgelöst wurden. Lehnt PAYONE eine zuvor in Smartstore angeforderte Erstattung nachträglich ab, korrigiert das Plugin den am Auftrag gespeicherten Erstattungsbetrag.

Weitere Informationen zu den verfügbaren Aktionen finden Sie unter [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md) und [Funktionen von Zahlart-Plugins](../konfiguration/zahlungsarten-einrichten.md#funktionen-von-zahlart-plugins).

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}

## Weiterführende Informationen

* [Zahlungsanbieter und Zahlungsarten](paymentproviders.md)
* [Zahlungsarten einrichten](../konfiguration/zahlungsarten-einrichten.md)
* [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md)
