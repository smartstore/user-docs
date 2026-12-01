# PAYONE

Mit dem kostenpflichtigen Enterprise-Plugin **PAYONE** bieten Sie Kreditkarte, SEPA-Lastschrift, PayPal und Wero als Zahlungsarten in Ihrem Shop an. Kunden wählen die gewünschte Zahlungsart im Checkout aus und schließen die Zahlung auf einer von PAYONE bereitgestellten Zahlungsseite ab. Anschließend kehren sie in den Shop zurück, wo Smartstore den Bestellvorgang abschließt und den Zahlungsstatus am Auftrag festhält.

Die vier PAYONE-Zahlungsarten lassen sich in Smartstore unabhängig voneinander aktivieren und anordnen. Zugangsdaten und grundlegende Einstellungen gelten dagegen gemeinsam für alle PAYONE-Zahlungsarten.

## So bezahlen Kunden mit PAYONE

Nach der Auswahl von **PAYONE Kreditkarte**, **PAYONE SEPA-Lastschrift**, **PAYONE PayPal** oder **PAYONE Wero** bleibt der Kunde zunächst im Smartstore-Checkout. Erst wenn er auf **Jetzt bezahlen** klickt, leitet Smartstore ihn zur von PAYONE bereitgestellten Zahlungsseite weiter. Dort gibt der Kunde die für die gewählte Zahlungsart erforderlichen Daten ein und bestätigt die Zahlung. Nach erfolgreichem Abschluss kehrt er in den Shop zurück.

Bei Kreditkarte, PayPal und Wero können Sie festlegen, ob PAYONE den Betrag sofort einzieht oder zunächst nur autorisiert. Eine autorisierte Zahlung ziehen Sie später über die Auftragsverwaltung ein. Der Auftrag zeigt entsprechend den Zahlungsstatus **Autorisiert** oder **Bezahlt** an.

## So richten Sie Ihr PAYONE-Konto ein

Für die Einrichtung benötigen Sie ein PAYONE-Konto und Zugang zum PAYONE Merchant Portal. Sollte eine gewünschte Zahlungsart dort fehlen, wenden Sie sich an PAYONE.

1. Öffnen Sie in Smartstore unter **Konfiguration > Zahlungsarten** eine der PAYONE-Zahlungsarten. Aktivieren Sie **Testumgebung nutzen**, wenn Sie das PAYONE-Testportal verwenden.
2. Öffnen Sie im PAYONE Merchant Portal **Technische Einstellungen > Zahlungs-API** und wählen Sie **API-Schlüssel hinzufügen**. Das frei wählbare Label kann beispielsweise dem Namen Ihres Shops entsprechen.
3. Übertragen Sie **API-Key Label**, **API-Key** und **API-Secret** in die bereits geöffnete Smartstore-Konfiguration.
4. Erstellen Sie im PAYONE Merchant Portal unter **Webhooks** einen Webhook-Schlüssel. Tragen Sie **Webhook-ID** und **Webhook-Schlüssel** in Smartstore ein.
5. Kopieren Sie die in Smartstore angezeigte **Webhook-URL** und fügen Sie im PAYONE Merchant Portal einen Webhook-Endpunkt mit dieser Adresse hinzu.
6. Speichern Sie die Smartstore-Konfiguration. Mit **Verbindung testen** prüfen Sie abschließend, ob Smartstore PAYONE mit den eingetragenen API-Zugangsdaten in der ausgewählten Umgebung erreicht.

## Konfiguration

Mit **Testumgebung nutzen** verbindet sich Smartstore mit der PAYONE-Preproduction-Umgebung. Verwenden Sie dort die zugehörigen Testzugangsdaten. Für den Livebetrieb deaktivieren Sie die Einstellung und tragen die Zugangsdaten Ihres produktiven PAYONE-Kontos ein.

Über den eingerichteten Webhook-Endpunkt erhält Smartstore Statusänderungen zu PAYONE-Zahlungen und aktualisiert damit den Zahlungsstatus des zugehörigen Auftrags.

Da die Zahlung auf einer externen PAYONE-Seite abgeschlossen wird, kann der Rückweg zum Shop in seltenen Fällen unterbrochen werden, etwa wenn der Kunde das Browserfenster unmittelbar nach der Zahlung schließt. Mit **Fehlende Aufträge wiederherstellen** kann Smartstore den Bestellvorgang in diesem Fall anhand der bestätigten PAYONE-Zahlung und der noch vorhandenen Warenkorbdaten abschließen. Die Mindestwartezeit ermöglicht, dass die reguläre Auftragserstellung im Smartstore-Checkout zunächst abgeschlossen werden kann. Die Höchstdauer begrenzt, wie lange nach der Zahlung noch ein Wiederherstellungsversuch erfolgen darf.

Die **Transaktionsart** gilt gemeinsam für Kreditkarte, PayPal und Wero. Die Option **Sofort abbuchen** fordert den Einzug direkt beim Auftragseingang an. Bei **Autorisierung sofort, Abbuchung später** reserviert PAYONE den Betrag zunächst; den Einzug lösen Sie später in der Smartstore-Auftragsverwaltung aus.

Bei Wero muss die gewählte Transaktionsart dem Betriebsmodus des PAYONE-Kontos entsprechen: **SingleImmediate** steht für den sofortigen Einzug, **EventDependent** für den späteren Einzug. Der zusätzlich auswählbare **Zeitpunkt des Wero-Einzugs** teilt dem Kunden mit, zu welchem Anlass der Einzug vorgesehen ist. Diese Angabe löst selbst keine automatische oder zeitgesteuerte Abbuchung aus.

Mit **Auftragsnotizen anlegen** dokumentiert Smartstore relevante PAYONE-Statusänderungen und eine gegebenenfalls ausgeführte Wiederherstellung am Auftrag. Unter **Zusätzliche Gebühr** können Sie außerdem einen festen oder prozentualen Aufschlag für die Zahlungsart hinterlegen.

## Zahlungen verwalten

Eine zunächst autorisierte Zahlung können Sie in der Auftragsverwaltung einziehen oder vor dem Einzug stornieren. Für bereits eingezogene Zahlungen unterstützt das Plugin vollständige und teilweise Erstattungen.

PAYONE informiert Smartstore auch über spätere Statusänderungen. Dadurch werden beispielsweise Erstattungen berücksichtigt, die direkt im PAYONE-Portal ausgelöst wurden. Lehnt PAYONE eine zuvor in Smartstore angeforderte Erstattung nachträglich ab, korrigiert das Plugin den am Auftrag gespeicherten Erstattungsbetrag.

Weitere Informationen zu den verfügbaren Aktionen finden Sie unter [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md) und [Funktionen von Zahlart-Plugins](../konfiguration/zahlungsarten-einrichten.md#funktionen-von-zahlart-plugins).

## Weiterführende Informationen

* [Zahlungsanbieter und Zahlungsarten](paymentproviders.md)
* [Zahlungsarten einrichten](../konfiguration/zahlungsarten-einrichten.md)
* [Aufträge verwalten](../../verwalten/verkauf/auftrage-verwalten.md)
