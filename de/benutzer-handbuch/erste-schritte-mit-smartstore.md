---
icon: shoe-prints
---

# Erste Schritte mit Smartstore

Ihr Shop ist installiert und Sie möchten ihn für die ersten Bestellungen vorbereiten? Diese Anleitung führt Sie durch die wichtigsten Schritte im Administrationsbereich. Arbeiten Sie die Schritte der Reihe nach durch und prüfen Sie das Ergebnis jeweils im Shop.

{% stepper %}
{% step %}
### Im Administrationsbereich orientieren

Melden Sie sich mit Ihrem Administratorkonto an und öffnen Sie das Backend. Auf der **Übersicht** sehen Sie später unter anderem neue Bestellungen und wichtige Shop-Kennzahlen. Die Hauptnavigation führt zu **Katalog**, **Verkauf**, **CMS** und **Konfiguration**. Eine Einführung in die Oberfläche finden Sie unter [Das Backend entdecken](../entdecken/das-backend-entdecken.md).
{% endstep %}

{% step %}
### Grundeinstellungen prüfen

Beginnen Sie mit den Angaben zu Ihrem Shop. Prüfen Sie unter [Konfiguration](konfiguration/), ob Shopname und Kontaktdaten sowie die benötigten [Sprachen](konfiguration/sprachen-verwalten.md) und [Währungen](konfiguration/wahrungen-verwalten.md) zu Ihrem Angebot passen.

Richten Sie anschließend ein [E-Mail-Konto](konfiguration/e-mail-konten-einrichten.md) für Shopnachrichten ein. Senden Sie eine Testnachricht und prüfen Sie, ob sie ankommt. Kontrollieren Sie auch die Texte und Absender der [Nachrichtenvorlagen](content-management/nachrichtenvorlagen-anpassen.md).
{% endstep %}

{% step %}
### Warengruppen und erstes Produkt anlegen

Erstellen Sie zunächst eine einfache Struktur mit wenigen [Warengruppen](../verwalten/katalog/warengruppen-organisieren.md). Legen Sie dann unter **Katalog > Produktverwaltung** ein [Produkt](../verwalten/katalog/produkte-verwalten/produkte-erstellen-und-bearbeiten.md) an. Erfassen Sie mindestens einen verständlichen Namen, eine Beschreibung, einen Preis und ein Produktbild. Ordnen Sie das Produkt einer Warengruppe zu und prüfen Sie seine Veröffentlichung und Verfügbarkeit.

Wenn Sie bereits einen Produktkatalog haben, können Sie die Daten importieren, statt jedes Produkt einzeln anzulegen. Wie Sie dafür ein Importprofil einrichten und die importierten Produkte prüfen, erfahren Sie unter [Produkte importieren & exportieren](../verwalten/katalog/produkte-verwalten/produkte-importieren-exportieren.md).

Öffnen Sie danach die Produktseite im Shop. Sind Text, Bild und Preis richtig dargestellt? Erscheint das Produkt in der vorgesehenen Warengruppe? Korrigieren Sie diese Grundlagen, bevor Sie einen größeren Katalog erfassen.
{% endstep %}

{% step %}
### Kaufabwicklung einrichten

Richten Sie die [Steuerberechnung](konfiguration/steuerberechnung-einrichten.md) ein und weisen Sie Ihren Produkten die passenden Steuerklassen zu. Richten Sie die [Versandarten und Versandkosten](konfiguration/versandarten-einrichten.md) für die Länder ein, in die Sie liefern. Aktivieren und konfigurieren Sie die [Zahlungsarten](konfiguration/zahlungsarten-einrichten.md), die Sie anbieten möchten. Welche Optionen im Checkout erscheinen, hängt von Ihrer Konfiguration und den verwendeten Plugins ab.

Prüfen Sie die Kombinationen aus Lieferland, Versandart und Zahlungsart aus Kundensicht, auch ohne Anmeldung als Gast. So erkennen Sie früh, wenn eine gewünschte Kaufoption fehlt oder unerwartete Kosten angezeigt werden.
{% endstep %}

{% step %}
### Shop-Inhalte vervollständigen

Ergänzen Sie die Informationen, die Kunden vor einer Bestellung benötigen. Eigene Seiten bearbeiten Sie unter **CMS > Seiten und Inhalte**. Prüfen Sie Ihre Kontaktinformationen sowie die Angaben zu Versand und Zahlung. Die Anleitung [Seiten und Inhalte verwalten](content-management/seiten-inhalte-verwalten.md) zeigt, wie Sie Seiten anlegen und bearbeiten.

Prüfen und ergänzen Sie die rechtlichen Inhalte Ihres Shops, etwa Impressum, AGB, Datenschutzerklärung und Widerrufsbelehrung. Berücksichtigen Sie auch besondere rechtliche Hinweise oder Haftungsausschlüsse, wenn Ihr Angebot sie erfordert. Kontrollieren Sie, ob Kunden diese Seiten leicht finden können.

Sehen Sie sich den Shop anschließend auf einem Smartphone und auf einem größeren Bildschirm an. Prüfen Sie Navigation, Lesbarkeit und die Darstellung Ihrer Produktbilder.
{% endstep %}

{% step %}
### Eine Testbestellung durchführen

Gehen Sie den gesamten Kaufprozess wie ein Kunde durch: Produkt finden, in den Warenkorb legen, Adresse eingeben, Versand- und Zahlungsart auswählen und die Bestellung abschließen. Wiederholen Sie den Test auch als Gast ohne Kundenkonto. Verwenden Sie nach Möglichkeit eine Zahlungsart wie Vorkasse, bei der während des Tests kein Geld abgebucht wird. Wenn Sie einen Zahlungsanbieter mit sofortiger Zahlung testen, kann eine echte Zahlung entstehen.

Prüfen Sie danach:

* Stimmen Produktpreis, Versandkosten, Steuern und Gesamtbetrag?
* Sind die erwarteten Zahlungs- und Versandarten verfügbar?
* Erhält der Kunde die vorgesehenen E-Mails?
* Erscheint die Bestellung unter **Verkauf > Aufträge** mit den richtigen Daten?
{% endstep %}
{% endstepper %}

Die Anleitung [Aufträge verwalten](../verwalten/verkauf/auftrage-verwalten.md) zeigt Ihnen, wie Sie eine eingegangene Bestellung prüfen und bearbeiten. Wenn Sie Waren versenden, erfahren Sie unter [Sendungen verwalten](../verwalten/verkauf/sendungen-verwalten.md), wie Sie die Lieferung im Backend erfassen und verfolgen.

## Bereit für den Start?

Ihr Shop ist für die ersten echten Bestellungen vorbereitet, wenn die Produkte sichtbar sind, der Checkout für Ihre Zielkunden funktioniert, Shopnachrichten ankommen und Sie eine Testbestellung im Backend vollständig nachvollziehen können. Prüfen Sie nach dem Start regelmäßig das [Dashboard](../entdecken/dashboard.md) und neue Aufträge. Wie Sie das Verhalten Ihrer Kunden auswerten, beschreibt [Kundenverhalten analysieren](kunden/kundenverhalten-analysieren.md).

{% hint style="info" %}
**Sie benötigen Unterstützung?** Auf der Seite [Support erhalten](../loslegen/support-erhalten.md) finden Sie die verfügbaren Services und Supportmöglichkeiten.
{% endhint %}

{% hint style="info" %}
**Sie möchten Ihren Shop erweitern?** Zusätzliche Funktionen können Sie mit Plugins einrichten. Unter [Smartstore erweitern](../loslegen/smartstore-erweitern.md) erfahren Sie, wo Sie Plugins finden und wie Sie sie installieren.
{% endhint %}
