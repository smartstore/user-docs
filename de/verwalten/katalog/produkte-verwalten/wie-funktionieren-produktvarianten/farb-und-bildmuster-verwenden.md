# Farb- und Bildmuster verwenden

Farb- und Bildmuster präsentieren Attributwerte auf der Produktseite als anklickbare Farbfelder oder Bilder. Ein Farbmuster kann aus einer oder mehreren Farben bestehen. Für ein Bildmuster wird ein Bild am Attributwert hinterlegt.

Größe, Form und Beschriftung der Muster lassen sich anpassen. Zusätzlich können der Name des Attributwerts und Preise angezeigt werden.

## Farb- und Bildmuster im Shop <a href="#darstellung-waehlen" id="darstellung-waehlen"></a>

Bei den Größen XS bis M besteht das Muster nur aus der Farbe oder dem Bild. Ab Größe L können zusätzlich der Name des Attributwerts und Preise innerhalb des Musters angezeigt werden.

<figure><img src="../../../../.gitbook/assets/attribute_swatches_layouts.png" alt="Farb- und Bildmuster auf einer Produktseite."><figcaption><p>Farb- und Bildmuster auf einer Produktseite</p></figcaption></figure>

## Farben oder Bilder hinterlegen <a href="#bilder-und-farben" id="bilder-und-farben"></a>

1. Öffnen Sie das Produkt und wechseln Sie zu **Attribute**. Wählen Sie für das Attribut den Typ **Farb- und Bildmuster**.
2. Klicken Sie in der Zeile des Attributs auf **Optionen bearbeiten** und anschließend beim gewünschten Attributwert auf **Bearbeiten**.
3. Legen Sie im Feld **Farbe** eine bis vier Farben fest oder wählen Sie im Feld **Bild** ein Bild aus.
4. Speichern Sie den Attributwert. Wiederholen Sie die Schritte für die übrigen Attributwerte und prüfen Sie die Darstellung auf der Produktseite.

Sind mehrere Farben festgelegt, werden sie innerhalb des Musters in gleich großen Bereichen dargestellt. Ohne Farbe und Bild erscheint der Name des Attributwerts.

## Darstellung festlegen <a href="#einstellungen-vererbung" id="einstellungen-vererbung"></a>

Unter **Konfiguration > Einstellungen > Katalog-Einstellungen** legen Sie die Standardgröße und Standardform für Farb- und Bildmuster fest.

Unter **Katalog > Produkt Attribute** können Sie für ein Attribut die Mustergröße, das Seitenverhältnis, die Form sowie die Anzeige von Namen und Preisen festlegen. Diese Einstellungen gelten für alle Produkte, denen das Attribut zugewiesen ist.

Um für ein einzelnes Produkt abweichende Einstellungen festzulegen, wählen Sie dort unter **Attribute** beim betreffenden Attribut **Farb- und Bildmuster bearbeiten**. Die dort festgelegten Werte gelten für dieses Produkt. Für alle übrigen Einstellungen gelten weiterhin die Vorgaben des Attributs.

## Größe, Form und Beschriftung einstellen <a href="#darstellung-konfigurieren" id="darstellung-konfigurieren"></a>

Für die **Mustergröße** stehen die Werte XS bis XXL zur Verfügung. Bei XS bis M zeigt das Muster nur die Farbe oder das Bild. Ab L können zusätzlich der Name und ein Preis im Muster stehen. Dafür muss jeder Attributwert eine Farbe oder ein Bild besitzen.

Das **Muster-Seitenverhältnis** bestimmt das Verhältnis von Höhe zu Breite. Der Wert 1 erzeugt ein Quadrat. Bei 0,5 ist das Muster doppelt so breit wie hoch. Die Einstellung wirkt nur ab Größe L, wenn ein Name oder Preis im Muster angezeigt wird.

Als **Musterform** stehen Abgerundet, Rechteckig und Rund zur Verfügung. Rund wird als Abgerundet dargestellt, sobald im Muster ein Name oder Preis angezeigt wird. Das gilt auch, wenn mindestens ein Attributwert weder eine Farbe noch ein Bild besitzt.

Mit **Optionsnamen anzeigen** zeigen Sie den Namen des Attributwerts im Muster. Bei aktivierter Preisanzeige wird der Name ebenfalls angezeigt.

## Preise anzeigen <a href="#preise-im-muster" id="preise-im-muster"></a>

Über **Preisanzeige im Muster** legen Sie fest, welche Preisangabe im Muster erscheint:

| **Preisanzeige im Muster**           | **Anzeige**                                                                                                     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Keine                                | Kein Preis am Muster.                                                                                           |
| Preisanpassung                       | Der Mehr- oder Minderpreis des Attributwerts, beispielsweise +20 €.                                             |
| Produkt-, Vergleichs- und Grundpreis | Der berechnete Produktpreis für die jeweilige Auswahl sowie vorhandene Vergleichs- und Grundpreisinformationen. |

<figure><img src="../../../../.gitbook/assets/attribute_swatches_price_preview.png" alt="Bildmuster mit angezeigten Preisen."><figcaption><p>Bildmuster mit angezeigten Preisen</p></figcaption></figure>

Weitere Informationen zur Preisberechnung finden Sie unter [Preisregeln verstehen](../preisregeln-verstehen.md). Die allgemeine Anzeige von Mehr- und Minderpreisen wird in den [Katalogeinstellungen](../../../../benutzer-handbuch/konfiguration/einstellungen/katalogeinstellungen.md) festgelegt.

## Darstellung prüfen <a href="#darstellung-pruefen" id="darstellung-pruefen"></a>

* **Name oder Preis werden nicht im Muster angezeigt:** Stellen Sie mindestens Mustergröße L ein. Aktivieren Sie **Optionsnamen anzeigen** oder wählen Sie unter **Preisanzeige im Muster** eine Preisangabe. Jeder Attributwert benötigt außerdem eine Farbe oder ein Bild.
* **Das Seitenverhältnis hat keine sichtbare Wirkung:** Es wird erst ab Größe L angewendet, wenn ein Name oder Preis im Muster angezeigt wird und jeder Attributwert eine Farbe oder ein Bild besitzt.
* **Rund wird als Abgerundet dargestellt:** Dies geschieht, wenn im Muster ein Name oder Preis angezeigt wird oder mindestens ein Attributwert weder Farbe noch Bild besitzt.
* **Eine Änderung am Attribut wird für ein Produkt nicht übernommen:** Prüfen Sie beim Produkt unter **Attribute > Farb- und Bildmuster bearbeiten**, ob für diese Einstellung ein abweichender Wert festgelegt ist.
