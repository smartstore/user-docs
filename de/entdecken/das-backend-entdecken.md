---
icon: gear
---

# Das Backend entdecken

Im Backend bearbeiten Sie Produkte und Bestellungen, betreuen Kunden und richten Ihren Shop ein. Die Hauptnavigation bringt Sie zum passenden Arbeitsbereich. Im Aktionsmenü finden Sie Funktionen für Ihr Konto, Hilfe und Wartung.

![Das Smartstore Backend](../.gitbook/assets/backend_dashboard.png)

Melden Sie sich mit einem berechtigten Konto im Shop an und wählen Sie **Admin** in der Shop-Navigation oder im Kontomenü. Alternativ öffnen Sie `<Shop-Adresse>/admin` direkt im Browser.

![Link zum Backend](../.gitbook/assets/frontend_menu_navigation_admin.png)

## Hauptnavigation

Über die Hauptnavigation erreichen Sie die Aufgaben Ihres Shopalltags, etwa die Produktpflege unter **Katalog** oder die Bearbeitung von Bestellungen unter **Verkauf**. Die Bereiche öffnen ihre jeweiligen Untermenüs, während **Dashboard** Sie direkt zur Übersicht bringt.

{% hint style="info" %}
Mit der Schaltfläche am unteren Rand der Hauptnavigation klappen Sie diese ein oder aus. Auf schmalen Bildschirmen öffnen und schließen Sie die Navigation über die Menüschaltfläche.
{% endhint %}

{% columns %}
{% column width="75%" %}
* **[Dashboard](dashboard.md):** Sehen Sie auf einen Blick neue und unvollständige Aufträge, Umsatzentwicklung und Bestseller. Welche Karten erscheinen, bestimmen Sie beim [Anpassen des Dashboards](dashboard.md#dashboard-anpassen).
* **[Katalog](../verwalten/katalog/README.md):** Nehmen Sie [Produkte](../verwalten/katalog/produkte-verwalten/produkte-erstellen-und-bearbeiten.md) ins Sortiment auf, ändern Sie Preise und Bilder oder prüfen Sie den Lagerbestand. Hier pflegen Sie auch [Warengruppen](../verwalten/katalog/warengruppen-organisieren.md), Varianten und Bewertungen.
* **[Verkauf](../verwalten/verkauf/README.md):** Bearbeiten Sie [Aufträge](../verwalten/verkauf/auftrage-verwalten.md) vom Zahlungseingang bis zum Versand und behandeln Sie Retouren. [Aktuelle Warenkörbe, Wunschlisten und Verkaufsberichte](../verwalten/verkauf/verkaufsberichte-analysieren.md) zeigen, was Kunden interessiert und was sich verkauft.
* **[Kunden](../handbuch/kunden/README.md):** Ändern Sie [Kundenkonten](../benutzer-handbuch/kunden/kunden-verwalten.md), ordnen Sie Kundengruppen zu und sehen Sie, wer zuletzt im Shop aktiv war. [Kundenauswertungen](../benutzer-handbuch/kunden/kundenverhalten-analysieren.md) zeigen unter anderem Bestellwerte und Registrierungen.
* **[Marketing](../handbuch/marketing-and-promotion/README.md):** Planen Sie [Rabatte](../benutzer-handbuch/marketing-promotion/rabatte-verwalten.md) und [Newsletter-Kampagnen](../benutzer-handbuch/marketing-promotion/newsletter-kampagnen-verwalten.md). Auch Abonnenten und Partnerprogramme verwalten Sie hier.
* **[CMS](../handbuch/content-management/README.md):** Bearbeiten Sie [Shopseiten](../benutzer-handbuch/content-management/seiten-inhalte-verwalten.md), [Menüs](../benutzer-handbuch/content-management/menus.md) und Nachrichtenvorlagen. Widgets ergänzen Inhalte an vorgesehenen Stellen im Shop.
* **[Konfiguration](../benutzer-handbuch/konfiguration/README.md):** Richten Sie [Shops](../benutzer-handbuch/konfiguration/shops-verwalten.md), Sprachen, Währungen, Zahlung, Versand und Steuern ein. Für den Datenaustausch erstellen Sie hier [Importprofile](../benutzer-handbuch/datenaustausch/import/importprofile-verwalten.md) und [Exportprofile](../benutzer-handbuch/datenaustausch/export/exportprofile-verwalten.md).
* **[System](../handbuch/system-and-wartung/README.md):** Kontrollieren Sie Protokolle, ausstehende E-Mails und geplante Aufgaben. Unter [Wartung](../benutzer-handbuch/system-wartung/grundlegende-wartungsaufgaben-ausfuhren.md) finden Sie Werkzeuge für den laufenden Betrieb.
* **[Plugins](../benutzer-handbuch/plugins/README.md):** Sehen Sie nach, welche Erweiterungen installiert sind, oder [verwalten und konfigurieren Sie Plugins](../benutzer-handbuch/plugins/plugins-verwalten.md). Neue Erweiterungen können Sie [installieren](../benutzer-handbuch/plugins/plugins-installieren.md).
{% endcolumn %}

{% column width="25%" %}
![Die Hauptnavigation](../.gitbook/assets/backend_menu_main.png)
{% endcolumn %}
{% endcolumns %}

{% hint style="info" %}
Welche Menüpunkte und Funktionen Sie sehen, hängt von Ihren Berechtigungen, der Shopkonfiguration und den installierten Plugins ab. Plugins können der Navigation zusätzliche Einträge hinzufügen.
{% endhint %}

## Aktionsmenü

Klicken Sie unten in der Navigation auf **Aktionen** (Zahnrad-Symbol). Dort finden Sie folgende Schaltflächen:

![Das Aktionsmenü](../.gitbook/assets/backend_menu_action.png)

| Schaltfläche | Was passiert? |
| --- | --- |
| **Shops** | Zeigt Ihre Shops. Ein Klick auf einen Shopnamen öffnet dessen öffentliche Seite. Über **Vorschaumodus** prüfen Sie ein Theme oder einen Shop in der [Vorschau](../benutzer-handbuch/allgemeine-konzepte/vorschau-fur-designs-shops.md), ohne die aktive Darstellung zu ändern. |
| **Sprachen** | Wählen Sie eine andere Sprache für die Backend-Oberfläche. Die Seite lädt danach neu. **Sprachen verwalten** bringt Sie zu den [Spracheinstellungen](../benutzer-handbuch/konfiguration/sprachen-verwalten.md). Diese Schaltfläche erscheint nur bei mehreren verfügbaren Sprachen. |
| **Hilfe** | Enthält **Dokumentation** für die Smartstore-Anleitungen, **Community** für die Community und **Über Smartstore** für Informationen zur Anwendung. |
| **Konto** | Zeigt Ihr eigenes Konto in der Kundenverwaltung. Dort können Sie Ihre bearbeitbaren Angaben ändern. |
| **Cache leeren** | Entfernt zwischengespeicherte Anwendungsdaten, etwa wenn eine Änderung im Shop noch nicht sichtbar ist. |
| **Datenbankcache leeren** | Entfernt zwischengespeicherte Daten des Datenbankcaches, sofern dieser eingerichtet ist. |
| **Anwendung neu starten** | Zeigt zunächst eine Bestätigungsseite. Nach Ihrer Bestätigung startet die Anwendung neu. Der Shop ist dabei kurzzeitig nicht erreichbar. |
| **Update verfügbar** | Erscheint, wenn Smartstore eine neuere Version erkannt hat, und zeigt Informationen zum Update an. |
| **Abmelden** | Beendet Ihre Anmeldung im Backend. |

Für die Wartungsfunktionen finden Sie weitere Hinweise unter [Grundlegende Wartungsaufgaben ausführen](../benutzer-handbuch/system-wartung/grundlegende-wartungsaufgaben-ausfuhren.md) und [Cache bereinigen](../benutzer-handbuch/system-wartung/cache-bereinigen.md).

Wenn Sie einen neuen Shop einrichten, führt Sie [Erste Schritte mit Smartstore](../benutzer-handbuch/erste-schritte-mit-smartstore.md) durch die wichtigsten Aufgaben bis zur ersten Testbestellung.
