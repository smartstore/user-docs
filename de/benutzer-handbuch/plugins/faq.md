# FAQ

Mit dem Plugin **FAQ** zeigen Sie häufig gestellte Fragen und Antworten auf Produktdetailseiten oder auf Seiten, die Sie mit dem [Page Builder](pagebuilder.md) gestaltet haben. Fragen und Antworten pflegen Sie in der [Plugin-Konfiguration](#fragen-anlegen) oder ordnen sie direkt im [Produkt- oder Warengruppen-Editor](#zuordnungen-bearbeiten) zu. Fragen aus Warengruppen können von den zugehörigen Produkten übernommen werden.

![FAQ-Block im Shop](../../.gitbook/assets/module_faq_pagebuilder_overview.png)

## Fragen anlegen

Fragen, die Sie zentral anlegen, können Sie später auf mehreren Produktseiten und in FAQ-Blöcken im Page Builder verwenden.
Öffnen Sie dazu **CMS > FAQ** oder die Konfiguration des FAQ-Plugins unter **Plugins > Plugins verwalten**.

Öffnen Sie den Tab **Faqs** und klicken Sie auf **Neu**. Geben Sie **Frage** und **Antwort** ein. Schalten Sie **Ist aktiv** ein, damit die Frage im Shop angezeigt werden kann, und speichern Sie.

![Neue FAQ mit ausgewählter Anzeigegruppe](../../.gitbook/assets/module_faq_create.png)

Mit einer Anzeigegruppe fassen Sie Fragen zu einem Thema zusammen. Im Feld **Gruppierung** können Sie eine vorhandene Gruppe auswählen oder den Namen einer neuen Gruppe eingeben und auswählen. Die neue Gruppe wird beim Speichern der Frage angelegt. Eine Frage kann auch ohne Gruppierung gespeichert werden.

Unter **Konfiguration > Listen > Anzeigegruppen** verwalten Sie die Gruppen für das Objekt **FAQ**. Hier können Sie eine Gruppe auch vorab anlegen. Wenn Sie eine Anzeigegruppe löschen, bleiben die Fragen und ihre Zuordnungen zu Produkten und Warengruppen erhalten.

![Anzeigegruppen für FAQs](../../.gitbook/assets/module_faq_collection_groups.png)

Beim Update werden bisherige FAQ-Kategorien samt ihren Fragen in Anzeigegruppen übernommen. Die Auswahl in bestehenden FAQ-Blöcken bleibt erhalten.

Die **Reihenfolge** der Anzeigegruppen und die **Anzeigereihenfolge** der Fragen bestimmen die Reihenfolge im Shop. Kleinere Zahlen stehen zuerst. Gruppennamen, Fragen und Antworten können Sie auch in [mehreren Sprachen](../allgemeine-konzepte/mit-mehreren-sprachen-arbeiten.md) pflegen.

## Anzeige

Auf der Produktdetailseite finden Ihre Kunden Antworten auf Fragen zum jeweiligen Produkt. Welche Fragen dort erscheinen, legen Sie beim Bearbeiten des Produkts fest.
Öffnen Sie dazu unter **Katalog > Produkte** das gewünschte [Produkt](../../verwalten/katalog/produkte-verwalten/produkte-erstellen-und-bearbeiten.md) und wechseln Sie zum Tab **Faq**.

![FAQ-Tab im Produkt-Editor](../../.gitbook/assets/module_faq_product_tab_faq.png)

| Option | Beschreibung |
| --- | --- |
| **FAQs auf der Produktseite anzeigen** | Der Tab erscheint im Shop, sobald für das Produkt mindestens eine aktive Frage verfügbar ist. Gehört eine Frage zu einer Anzeigegruppe, muss diese veröffentlicht sein. |
| **Zusätzlich FAQs aus Warengruppen übernehmen** | Ergänzt den FAQ-Tab um Fragen aus den Warengruppen des Produkts, wenn **FAQs auf der Produktseite anzeigen** eingeschaltet ist. |

{% hint style="info" %}
Ist dieselbe Frage dem Produkt auf mehreren Wegen zugeordnet, erscheint sie auf der Produktdetailseite nur einmal.
{% endhint %}

Öffnen Sie die **Vorschau**, um den Tab **FAQ** auf der Produktdetailseite zu prüfen.

![FAQ-Tab auf der Produktdetailseite](../../.gitbook/assets/module_faq_frontend_product_overview.png)

### Für Warengruppen

Fragen aus einer Warengruppe erscheinen auf den Produktdetailseiten der zugehörigen Produkte, wenn diese Fragen aus Warengruppen übernehmen.
Auf der Warengruppenseite selbst erscheinen die zugeordneten Fragen nicht automatisch.

{% hint style="info" %}
Für einen FAQ-Bereich auf der Warengruppenseite können Sie den [FAQ-Block im Page Builder](#page-builder-einbindung) verwenden.
{% endhint %}

Öffnen Sie unter **Katalog > Warengruppen** die gewünschte [Warengruppe](../../verwalten/katalog/warengruppen-organisieren.md) und wechseln Sie zum Tab **Faq**. Die Liste zeigt die Fragen, die dieser Warengruppe direkt zugeordnet sind. Mit **FAQs übergeordneter Warengruppen übernehmen** geben Sie zusätzlich Fragen aus den darüberliegenden Warengruppen an die Produkte weiter. Der Schalter wird nur angezeigt, wenn die Warengruppe eine übergeordnete Warengruppe hat.

Das Beispiel zeigt, welche Fragen für die **Tour Distance Golfbälle** erscheinen. Jede Warengruppe und das Produkt haben je eine direkt zugeordnete FAQ. Die Einstellung **FAQs auf der Produktseite anzeigen** ist in allen drei Fällen eingeschaltet.

```mermaid
flowchart TD
    A1["Golf & Sport<br/><i>FAQ Golf</i>"] -->|Vererbung an| B1["Golfbälle<br/><i>FAQ Golf</i><br/><i>FAQ Golfbälle</i>"]
    B1 -->|Übernahme an| C1[["Tour Distance Golfbälle<br/><i>FAQ Golf</i><br/><i>FAQ Golfbälle</i><br/><i>FAQ Tour</i>"]]

    A2["Golf & Sport<br/><i>FAQ Golf</i>"] --x|Vererbung aus| B2["Golfbälle<br/><i>FAQ Golfbälle</i>"]
    B2 -->|Übernahme an| C2[["Tour Distance Golfbälle<br/><i>FAQ Golfbälle</i><br/><i>FAQ Tour</i>"]]

    A3["Golf & Sport<br/><i>FAQ Golf</i>"] --x|Vererbung aus| B3["Golfbälle<br/><i>FAQ Golfbälle</i>"]
    B3 --x|Übernahme aus| C3[["Tour Distance Golfbälle<br/><i>FAQ Tour</i>"]]
```

### Page-Builder-Einbindung

Mit dem FAQ-Block zeigen Sie häufig gestellte Fragen auf Shopseiten an, etwa auf einer Serviceseite oder einer Warengruppenseite. Der Block verwendet die Fragen aus [**CMS > FAQ**](#fragen-anlegen). Eine Zuordnung zu einem Produkt ist dafür nicht erforderlich.

![FAQ-Block im Page-Builder-Editor](../../.gitbook/assets/module_faq_pagebuilder_block.png)

1. Öffnen Sie unter **CMS > Page Builder** eine Story und fügen Sie den [Block **FAQ**](pagebuilder/blocks.md) ein.
2. Wählen Sie im Feld **Gruppierung** eine Anzeigegruppe, um die Fragen auf dieses Thema zu beschränken. Lassen Sie das Feld bei **Alle**, wenn der Block alle aktiven Fragen anzeigen soll. Mit **Gruppierungsnamen ausblenden** blenden Sie die Gruppennamen aus. Eine eigene **Überschrift** bleibt sichtbar.
3. Prüfen Sie den Block in der Vorschau und [platzieren und veröffentlichen Sie die Story](pagebuilder.md#story-im-shop-platzieren).

![FAQ-Block auf der Seite „Golf-Service“](../../.gitbook/assets/module_faq_pagebuilder_frontend.png)

Unter **CMS > FAQ > Einstellungen** können Sie mit **Seiten-Navigation darstellen** eine seitliche Navigation zu den Anzeigegruppen einblenden.

{% hint style="info" %}
Sie können diese Einstellung [pro Shop festlegen](../konfiguration/einstellungen/den-einstellungsbereich-festlegen.md). Der FAQ-Tab auf der Produktdetailseite verwendet diese Einstellung nicht.
{% endhint %}

## Zuordnungen bearbeiten

Im Tab **Faq** eines Produkts oder einer Warengruppe können Sie neue Fragen direkt anlegen oder vorhandene Fragen aus **CMS > FAQ** zuordnen.

- **Neue Frage zuordnen.** Klicken Sie auf **Neu**, füllen Sie das Formular aus und speichern Sie. Die neue Frage erscheint in der FAQ-Konfiguration und wird dem Produkt oder der Warengruppe direkt zugeordnet.
- **Vorhandene Fragen zuordnen.** Klicken Sie auf **Vorhandene FAQs zuordnen…**. Filtern Sie bei Bedarf nach **Frage** und **Gruppierung**. Markieren Sie die gewünschten Fragen und klicken Sie auf **Vorhandene FAQs zuordnen**.
- **Zuordnung entfernen.** Öffnen Sie in der Zeile der Frage das Menü mit den drei Punkten und wählen Sie **Zuordnung entfernen**. Für mehrere Fragen markieren Sie die Zeilen und klicken auf **Ausgewählte Zuordnungen entfernen**. Die Fragen bleiben unter **CMS > FAQ** erhalten.

## Wenn eine FAQ am Produkt fehlt

- Ist **FAQs auf der Produktseite anzeigen** eingeschaltet und das Produkt gespeichert?
- Ist die Frage aktiv? Falls sie zu einer Anzeigegruppe gehört, prüfen Sie, ob diese veröffentlicht ist.
- Soll die Frage aus einer Warengruppe kommen? Prüfen Sie, ob am Produkt **Zusätzlich FAQs aus Warengruppen übernehmen** eingeschaltet ist. Die Warengruppe, aus der die Frage kommt, muss für den Besucher im Shop sichtbar sein. Wenn die Frage einer übergeordneten Warengruppe zugeordnet ist, prüfen Sie auch die Übernahme in den Warengruppen darunter.

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}
