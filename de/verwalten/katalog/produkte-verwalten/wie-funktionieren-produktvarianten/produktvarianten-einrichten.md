# Attribute am Produkt einrichten

Sie legen fest, welche Attribute und Werte beim jeweiligen Produkt angezeigt und ausgewählt werden können. Den Zusammenhang erklärt die Einführung [Produktattribute und Varianten](../wie-funktionieren-produktvarianten.md).

## Attribute einem Produkt zuweisen <a href="#attribute" id="attribute"></a>

Legen Sie benötigte Attribute zunächst zentral unter **Katalog > Produkt Attribute** an. Die zentrale Verwaltung und wiederverwendbare Options-Sets beschreibt [Produktattribute vorbereiten](../../produktattribute-verwalten.md).

1. Öffnen Sie das Produkt unter **Katalog > Produktverwaltung**. Speichern Sie ein neu angelegtes Produkt zunächst.
2. Wechseln Sie zu **Attribute** und fügen Sie über **Neu** das gewünschte Attribut hinzu.
3. Wählen Sie den **Typ**, legen Sie Pflichtauswahl und Reihenfolge fest und speichern Sie die Zuordnung.
4. Hinterlegen Sie anschließend die Werte des Attributs. Wiederholen Sie die Schritte für weitere Merkmale.

![](<../../../../.gitbook/assets/product-attributes (1).png>)

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Einstellung</strong></td><td><strong>Wirkung</strong></td></tr><tr><td>Attribut</td><td>Wählt das zentral angelegte Produktattribut aus.</td></tr><tr><td>Typ</td><td>Bestimmt, ob Kunden einen Wert auswählen oder selbst etwas eingeben.</td></tr><tr><td>Anzeigetext</td><td>Abweichende Beschriftung für die Eingabe am Produkt. Ohne eigenen Text wird der Attributname verwendet.</td></tr><tr><td>Benutzerdefinierte Daten</td><td>Technische Zusatzdaten für individuelle Erweiterungen. Die Verwendung stimmen Sie mit dem zuständigen Entwickler ab.</td></tr><tr><td>Ist erforderlich</td><td>Verlangt eine Auswahl beziehungsweise Eingabe, bevor das Produkt in den Warenkorb gelegt werden kann.</td></tr><tr><td>Reihenfolge</td><td>Bestimmt die Position des Attributs in der Produktansicht.</td></tr><tr><td>Werte</td><td>Öffnet die Werteverwaltung beziehungsweise übernimmt Werte aus einem Options-Set. Bei freien Eingaben werden keine auswählbaren Werte angelegt.</td></tr></tbody></table>

### Den passenden Eingabetyp wählen <a href="#verfugbare-typen" id="verfugbare-typen"></a>

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Typ</strong></td><td><strong>Geeignet für</strong></td></tr><tr><td>Dropdown-Liste</td><td>Eine Auswahl aus vorgegebenen Werten, beispielsweise S, M oder L.</td></tr><tr><td>Radiobuttonliste</td><td>Eine Einzelauswahl, deren Optionen unmittelbar sichtbar sein sollen, beispielsweise Ja oder Nein.</td></tr><tr><td>Kontrollkästchen</td><td>Mehrere gleichzeitig wählbare Werte, beispielsweise zusätzliche Ausstattungsmerkmale.</td></tr><tr><td>Textbox</td><td>Eine kurze freie Eingabe, beispielsweise einen Gravurtext.</td></tr><tr><td>Mehrzeilige Textbox</td><td>Längere Eingaben, beispielsweise Hinweise zur Individualisierung.</td></tr><tr><td>Kalender</td><td>Die Eingabe eines Datums.</td></tr><tr><td>Datei-Upload</td><td>Eine vom Kunden bereitgestellte Datei, beispielsweise ein Druckmotiv.</td></tr><tr><td>Farb- und Bildmuster</td><td>Eine visuelle Einzelauswahl über Farben, Bilder oder größere Auswahlkarten.</td></tr></tbody></table>

Für Textfelder, Kalender und Datei-Upload legen Sie keine festen Attributwerte an. Der Kunde gibt die Daten direkt selbst ein.

Verwenden Sie den Typ **Farb- und Bildmuster** (auch als Swatches bezeichnet), wenn Sie Ihren Kunden Farben oder Stoffmuster zur Auswahl anbieten möchten. Weitere Informationen finden Sie unter [Farb- und Bildmuster verwenden](farb-und-bildmuster-verwenden.md).

<figure><img src="../../../../.gitbook/assets/swatches-product-details.png" alt=""><figcaption><p>Farb- und Bildmuster mit Namen und Preisen auf einer Produktseite.</p></figcaption></figure>

## Attributwerte festlegen <a href="#attributwerte" id="attributwerte"></a>

Öffnen Sie beim zugewiesenen Attribut die Werteverwaltung und legen Sie seine Auswahlmöglichkeiten an. Für Farbe sind das beispielsweise Blau und Weiß, für Größe S, M und L. Alternativ kopieren Sie Werte aus einem zentralen [Options-Set](../../produktattribute-verwalten.md). Die Kopie bleibt anschließend unabhängig von der Vorlage.

<table data-header-hidden data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Feld</strong></td><td><strong>Bedeutung</strong></td></tr><tr><td>Typ</td><td>Einfach verwendet einen eigenständigen Attributwert. Produkt verknüpft den Wert mit einem vorhandenen Produkt.</td></tr><tr><td>Verknüpftes Produkt / Menge</td><td>Bei Typ Produkt: das verwendete Produkt und dessen Menge je bestelltem Hauptprodukt.</td></tr><tr><td>Attribut-Wert</td><td>Die sichtbare Bezeichnung, beispielsweise Blau. Übersetzungen können je Shopsprache gepflegt werden.</td></tr><tr><td>Alias</td><td>Optionaler SEO-konformer URL-Alias für Suchfilter; ebenfalls übersetzbar.</td></tr><tr><td>Bild / Farben</td><td>Bild beziehungsweise bis zu vier Farben des Werts. Die visuelle Darstellung beschreibt die verlinkte Seite zu Farb- und Bildmustern.</td></tr><tr><td>Mehr-/Minderpreis</td><td>Der Produktpreis wird bei Auswahl um den betreffenden Betrag erhöht oder vermindert.</td></tr><tr><td>Mehr-/Mindergewicht</td><td>Das Produktgewicht wird bei Auswahl um den betreffenden Wert erhöht oder vermindert.</td></tr><tr><td>Versandkostenanpassung</td><td>Die Versandkosten werden bei Auswahl um den betreffenden Betrag erhöht oder vermindert. Die Anpassung wird pro Stück berechnet und mit der vom Kunden gewählten Menge multipliziert.</td></tr><tr><td>Vorausgewählt</td><td>Wählt diesen Wert beim Aufruf der Produktseite vor. Bei einer Einzelauswahl sollten Sie nur einen Wert vorauswählen.</td></tr><tr><td>Reihenfolge</td><td>Bestimmt die Anzeigereihenfolge der Werte.</td></tr></tbody></table>

Beispiel: Das T-Shirt kostet regulär 20 €. Hinterlegen Sie für Weiß einen Mehrpreis von 2 €, kostet die Auswahl Weiß ohne weitere Preisänderungen 22 €. Der Aufpreis wird am Wert Weiß erfasst, nicht am Attribut Farbe. Das Zusammenspiel mit Kombinationspreisen und Rabatten erläutert [Preisregeln verstehen](../preisregeln-verstehen.md).

### Ein vorhandenes Produkt als Attributwert verwenden <a href="#produkt-als-attributwert" id="produkt-als-attributwert"></a>

Ein verknüpftes Produkt eignet sich beispielsweise für ein optionales Zubehör. Wählt der Kunde zu einer Leuchte ein Leuchtmittel, können dessen Preis und Lagerbestand berücksichtigt werden. Die hinterlegte Menge gilt je bestellter Leuchte: Bei Menge 2 und drei Leuchten werden sechs Leuchtmittel berücksichtigt.

Bei dieser Variante stammen Preis- und Gewichtsanpassung aus dem verknüpften Produkt. Die entsprechenden manuellen Felder für einen einfachen Attributwert werden ausgeblendet. Prüfen Sie auch die Bestellbarkeit des verknüpften Produkts.

## Eigene Daten je Ausführung hinterlegen <a href="#attribut-kombinationen" id="attribut-kombinationen"></a>

Soll beispielsweise das blaue T-Shirt in Größe M eine eigene SKU, einen abweichenden Preis oder einen getrennten Lagerbestand erhalten, legen Sie dafür eine Attributkombination an. Das Anlegen und die Bestellbarkeit beschreibt [Attributkombinationen verwalten](attributkombinationen-verwalten.md).

## Plugin-Funktionen <a href="#farb-und-bildmuster" id="farb-und-bildmuster"></a>

Mit dem kostenpflichtigen Enterprise-Plugin [AttributeRules](../../../../benutzer-handbuch/plugins/attributerules-regeln-fur-produktattribute.md) können Sie Attribute abhängig von anderen Auswahlen einblenden, beispielsweise ein Gravurfeld nur bei gewählter Gravur. Das Plugin kann außerdem Attribute einschließlich ihrer Werte und Regeln von einem anderen Produkt übernehmen. Das Kopieren von Werten aus zentralen Options-Sets gehört dagegen zur regulären Attributverwaltung.
