---
icon: house
---

# Das Dashboard

Das Dashboard ist die Startseite der Smartstore-Administration. Hier sehen Sie auf einen Blick, was in Ihrem Shop gerade wichtig ist: neue Bestellungen, offene Vorgänge, Umsatzentwicklungen und Aktivitäten Ihrer Kunden. So erkennen Sie schneller, wo Sie handeln sollten, und können interessante Entwicklungen gezielt prüfen. Welche Informationen erscheinen, hängt von Ihren Berechtigungen und der Zusammenstellung Ihres Dashboards ab.

![Die Startseite im Backend](../.gitbook/assets/backend_dashboard_overview.png)

{% hint style="info" %}
**Farben der Diagramme:** Alle Farben, die in den Verlaufs- und Tortendiagrammen der Dashboard-Karten verwendet werden, werden über die **Theme-Konfiguration** gesteuert. Standardmäßig handelt es sich um die folgenden Farben: **Rot**, **Gelb**, **Blau**, **Grün** und **Grau**.
Sollten Änderungen in der Theme-Konfiguration vorgenommen worden sein, können die Farben entsprechend abweichen.
{% endhint %}

## Widgets im Dashboard

Das Standardlayout enthält die folgenden Widgets. Zusätzlich können Sie weitere verfügbare Widgets über **Widgets** hinzufügen.

### Unvollständige Aufträge

Hier sehen Sie, wie viele Bestellungen noch nicht abgeschlossen sind und welchen Betrag sie ausmachen. Die Zeiträume **Heute**, **Letzte Woche**, **Letzte 28 Tage** und **Dieses Jahr** helfen Ihnen einzuschätzen, ob offene Vorgänge zunehmen.

![Unvollständige Aufträge als Tortendiagrammen](../.gitbook/assets/backend_dashboard_widget_incomplete-orders.png)

Die unvollständigen Bestellungen werden als Tortendiagramm dargestellt. Die Farben zeigen den jeweiligen Status: Rot steht für nicht gelieferte, Sonnengelb für unbezahlte und Blau für neue Bestellungen.

### Aufträge

Das Diagramm zeigt, wie sich Ihre Bestellungen entwickeln. Wechseln Sie zwischen **Heute**, **Gestern**, **Letzte Woche**, **Letzte 28 Tage** und **Dieses Jahr**, um aktuelle Ergebnisse mit anderen Zeiträumen einzuordnen.

![Aufträge mit farbigen Verlaufskurven](../.gitbook/assets/backend_dashboard_widget_orders.png)

Die Aufträge werden in einem Verlaufsdiagramm dargestellt. Farbige Kurven unterscheiden ihren Status: Blau steht für abgeschlossene Aufträge, Grün für Aufträge in Bearbeitung, Sonnengelb für unerledigte und Grau für abgebrochene Aufträge.

### Bestseller

{% columns %}
{% column width="50%" %}
Welche Produkte verkaufen sich besonders häufig, und welche erzielen den höchsten Betrag? Mit **Nach Anzahl** und **Nach Betrag** betrachten Sie beide Seiten Ihrer Verkäufe. Das kann Ihnen helfen, Sortiment und Aktionen zu planen.

Über **Widget konfigurieren** legen Sie fest, wie viele Produkte angezeigt werden, von 1 bis 50.

{% hint style="info" %}
Ein Klick auf den Link des Produktnamens, führt zur **Produktdetailseite**.
{% endhint %}
{% endcolumn %}

{% column %}
![Bestseller nach verkaufter Anzahl sortiert](../.gitbook/assets/backend_dashboard_widget_bestsellers.png)
{% endcolumn %}
{% endcolumns %}

### Top Kunden

Dieses Widget zeigt Ihnen Kunden mit besonders vielen Bestellungen oder hohen Bestellbeträgen. So können Sie wichtige Kundenbeziehungen leichter im Blick behalten. Wechseln Sie mit **Nach Anzahl** und **Nach Betrag** zwischen den beiden Ansichten. Über **Widget konfigurieren** legen Sie die Zahl der angezeigten Kunden fest, von 1 bis 50.

![Top-Kunden mit Bestellanzahl und Bestellbetrag](../.gitbook/assets/backend_dashboard_widget_top-customers.png)

{% hint style="info" %}
Ein Klick auf den Link des Kundennamens, führt zur **Kundenseite**.
{% endhint %}

### Kundenregistrierungen

Das Diagramm zeigt, wie sich die Zahl neuer Kundenkonten entwickelt. Damit können Sie beispielsweise nach einer Werbeaktion prüfen, ob sich mehr Menschen registriert haben. Sie können zwischen **Heute**, **Gestern**, **Letzte Woche**, **Letzte 28 Tage** und **Dieses Jahr** wechseln.

![Diagramm der Kundenregistrierungen](../.gitbook/assets/backend_dashboard_widget_customer-registrations.png)

### Neueste Bestellungen

Diese Tabelle ist Ihr schneller Einstieg in die zuletzt eingegangenen Bestellungen. Sie sehen unter anderem Status, Betrag und Kunde und können eine Bestellung über ihre Nummer direkt öffnen. Über die Bestellnummer öffnen Sie die Bestellung. Über **Widget konfigurieren** legen Sie fest, wie viele Bestellungen angezeigt werden, von 1 bis 50.

![Liste der neuesten Bestellungen](../.gitbook/assets/backend_dashboard_widget_latest-orders.png)

{% hint style="info" %}
Ein Klick auf den Link der Kundennummer oder des Auftragsstatus, führt zur **Auftragsseite**. Der Link des Kundennamens führt zur **Kundenseite**.
{% endhint %}

### Statistiken

Die Shopstatistik bündelt Kennzahlen etwa zu Produkten, Kunden, Bestellungen, Medien, Warenkörben und Wunschlisten. Sie eignet sich für einen schnellen Überblick über Umfang und Aktivität Ihres Shops.

![Relevante Daten zu Katalog, Kunden und Bestellungen](../.gitbook/assets/backend_dashboard_widget_statistics.png)

### Kontaktanfragen

Behalten Sie neue Kontaktanfragen im Blick und gelangen Sie direkt zur jeweiligen Nachricht. Angezeigt werden neu erfasste Anfragen, deren E-Mail noch vorhanden ist. Über **Widget konfigurieren** legen Sie die Zahl der angezeigten Anfragen fest, von 1 bis 50.

![Kontaktanfragen mit Nachrichtverweis](../.gitbook/assets/backend_dashboard_widget_contact-inquiries.png)

### Zahlungsarten

{% columns %}
{% column width="50%" %}
Welche aktiven Zahlungsarten Ihre Kunden nutzen und welche Bestellbeträge darüber zusammenkommen. Wechseln Sie zwischen **Nach Anzahl** und **Nach Betrag**, um die Nutzung zu vergleichen. Über **Widget konfigurieren** bestimmen Sie die Zahl der angezeigten Zahlungsarten, von 1 bis 50.

Im Reiter **Zahlungsgebühren** können Sie für jede aktive Zahlungsart einen festen Betrag oder einen Prozentsatz hinterlegen. Das Widget schätzt damit die Gebühren für bezahlte Bestellungen: Bei einem Prozentsatz dient der Bestellgesamtbetrag einschließlich Steuern und Versand als Grundlage, ein fester Betrag wird je bezahlter Bestellung berechnet. Die Werte sind Schätzungen, da Erstattungen nicht berücksichtigt werden. Wenn Sie einen Gebührensatz ändern, ändert sich auch die Schätzung für frühere Bestellungen.
{% endcolumn %}

{% column %}
![Zahlungsarten nach Bestellanzahl](../.gitbook/assets/backend_dashboard_widget_payment-methods.png)
{% endcolumn %}
{% endcolumns %}

### Aktuelles

Das Widget zeigt aktuelle Meldungen von Smartstore. So bleiben Sie über Neuigkeiten rund um die Plattform informiert. Es ist fester Bestandteil des Dashboards und kann nicht verändert werden.

## Dashboard anpassen

Wenn Sie die [entsprechende Berechtigung](#mein-dashboard-und-gemeinsames-dashboard) haben, öffnen Sie das Dashboard und klicken Sie auf **Dashboard anpassen**. Im Bearbeitungsmodus können Sie:

1. Über **Widgets** ein Widget hinzufügen, ein ausgeblendetes Widget wieder einblenden und Widgets im Raster per Drag-and-drop frei anordnen.
2. Die Breite oder Höhe eines Widgets ändern, sofern das jeweilige Widget dies erlaubt.
3. Über **Widget konfigurieren** die Einstellungen eines konfigurierbaren Widgets bearbeiten.
4. Eine Änderung rückgängig machen oder wiederholen.

Das Dashboard ist responsiv: Widgets können auf schmalen und breiten Bildschirmen unterschiedlich angeordnet sein. Mit den Schaltflächen für die **Layoutbreite** wechseln Sie zwischen den Bildschirmgrößen und legen die Anordnung für jede Ansicht fest.

![Dashboard-Bearbeitungsleiste](../.gitbook/assets/backend_dashboard_toolbar.png)

**In dieser Ansicht ausblenden** blendet ein Widget nur für die gewählte Layoutbreite aus. **Aus allen Ansichten entfernen** entfernt es aus sämtlichen Layoutbreiten. Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen. Mit **Abbrechen** beenden Sie die Bearbeitung ohne Speichern.

## Mein Dashboard und gemeinsames Dashboard

Mit der Berechtigung **Eigenes Dashboard anpassen** können Sie **Mein Dashboard** bearbeiten. Diese Anpassungen gelten für Ihr eigenes Dashboard.

Mit der Berechtigung **Gemeinsames Dashboard verwalten** können Sie auch das **Gemeinsame Dashboard** bearbeiten und **Für alle speichern**. Es dient als gemeinsame Vorgabe. Bereits vorhandene persönliche Dashboards bleiben beim Speichern der gemeinsamen Vorgabe erhalten.

Über **Auf gemeinsames Layout zurücksetzen** entfernen Sie Ihre persönliche Anpassung. **Auf Systemstandard zurücksetzen** entfernt die Anpassung des gemeinsamen Dashboards. Beim Zurücksetzen werden ungespeicherte Änderungen verworfen.
