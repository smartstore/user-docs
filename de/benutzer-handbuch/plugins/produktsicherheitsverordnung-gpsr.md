# Produktsicherheitsverordnung (GPSR)

Das GPSR-Plugin ergänzt Smartstore um Funktionen zur Pflege und Anzeige von Produktinformationen im Zusammenhang mit [der Verordnung (EU) 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj/deu) (GPSR).

Es können insbesondere folgende Angaben gepflegt und auf der Produktdetailseite angezeigt werden:

* Angaben zum Hersteller
* Produkthinweise
* Sicherheitshinweise

{% hint style="info" %}
Die in diesem Artikel angeführten Beispiele sind weder rechtsverbindlich noch rechtskonform. Sie dienen lediglich der Erläuterung und Anwendung.
{% endhint %}

## Herstellerdaten anzeigen

Die Angaben zum Hersteller hinterlegen Sie im Backend unter **Katalog** → **Hersteller** im Tab **GPSR**.

![Angaben zum Hersteller im GPSR-Tab](../../.gitbook/assets/module_gpsr_manufacturer_tab.png)

| **Option**              | **Beschreibung**                                                                                                                           | **Beispiel**                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Angaben zum Hersteller  | <p>- Hersteller- bzw. Markenname<br>- Postanschrift<br>- Elektronische Adresse (E-Mail / Website)</p>                                      | Fairway Vennix Sports Equipment Ltd., 18 Sample Lane, Manchester M1 1AA, Vereinigtes Königreich; safety@fairway-vennix.example |
| Produktverantwortlicher | <p>- Wenn der Hersteller nicht in der EU niedergelassen ist<br>- Name<br>- Postanschrift<br>- Elektronische Adresse (E-Mail / Website)</p> | Fairway Vennix Europe GmbH, Musterweg 12, 12345 Musterstadt, Deutschland; gpsr@fairway-vennix.example                          |

Die hinterlegten GPSR-Angaben eines zugeordneten Herstellers können auf der Produktdetailseite angezeigt werden. Sind einem Produkt mehrere Hersteller zugeordnet, berücksichtigt das Plugin standardmäßig nur den ersten. Diese Einstellung lässt sich in der Plugin-Konfiguration ändern.

![Herstellerinformationen auf der Produktdetailseite](../../.gitbook/assets/module_gpsr_productdetail_manufacturer-information.png)

## Textbausteine hinzufügen

Warnungs- und Sicherheitshinweise können als Textbausteine manuell, oder automatisch per Regeln hinzugefügt werden. Navigieren Sie dazu im Backend auf **CMS** → **Textbausteine.**

![Übersicht aller Textbausteine](../../.gitbook/assets/module_gpsr_textblock_overview.png)

Über **Neu** können weitere Textbausteine hinzugefügt werden.

![Eingabe der Textbaustein-Daten](../../.gitbook/assets/module_gpsr_textblock_new.png)

| **Option**                        | **Beschreibung**                                                                                                               | **Beispiel**                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Veröffentlicht                    |                                                                                                                                | An                                                                                                                                                                                                                                                                                                                                                                                                        |
| Reihenfolge                       | Legt die Anzeige-Priorität fest. 1 steht bspw. für das erste Element in der Liste.                                             | 5                                                                                                                                                                                                                                                                                                                                                                                                         |
| Hintergrundfarbe                  | Legt die Hintergrundfarbe der Hinweis-Box fest. Leer lassen, wenn der Text nicht in einer Hinweis-Box angezeigt werden soll.   | warning                                                                                                                                                                                                                                                                                                                                                                                                   |
| Titel anzeigen                    | Legt fest, ob der Titel angezeigt wird.                                                                                        | An                                                                                                                                                                                                                                                                                                                                                                                                        |
| Regeln für automatische Zuordnung | Der Textbaustein wird automatisch Produkten zugeordnet, wenn diese eine der gewählten Regeln erfüllen und die Regel aktiv ist. | _\<Nicht spezifiziert>_                                                                                                                                                                                                                                                                                                                                                                                   |
| Titel                             | Der Titel des Textbausteins.                                                                                                   | _Sicherheitshinweise für Fairway Vennix Produkte_                                                                                                                                                                                                                                                                                                                                                         |
| Text                              | Der Textinhalt des Textbausteins.                                                                                              | _Verwenden Sie das Produkt nur für den in der Produktbeschreibung angegebenen Zweck. Prüfen Sie es vor der Verwendung auf Beschädigungen und verwenden Sie beschädigte Produkte nicht weiter. Halten Sie Verpackungsmaterial und gegebenenfalls enthaltene Kleinteile von Kindern fern. Beachten Sie bei Produkten mit eigener Bedienungsanleitung zusätzlich die dort aufgeführten Sicherheitshinweise._ |

{% hint style="info" %}
Auch Medien, wie Bilder und PDFs lassen sich problemlos über Textbausteine per Link in HTML einbinden.
{% endhint %}

## Textbausteine zuweisen

Um einem Produkt ein oder mehrere Textbausteine zuzuweisen, navigieren Sie zum gewünschten Produkt und wählen Sie den GPSR-Tab aus.

![GPSR-Tab im Produkt-Editor](../../.gitbook/assets/module_gpsr_product-editor_tab.png)

Wählen Sie die gewünschten Textbausteine aus der Liste aus, um sie auf der Produktdetailseite anzuzeigen.

![Textbausteine auf der Produktdetailseite](../../.gitbook/assets/module_gpsr_productdetail_textblock.png)

Die Darstellung der Herstellerdaten und Textbausteine kann in [der Konfiguration](produktsicherheitsverordnung-gpsr.md#konfiguration) geändert werden.

## Konfiguration

![Plugin-Konfiguration](../../.gitbook/assets/module_gpsr_configuration.png)

| Option                                    | Beschreibung                                                                                                                                                                                     |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Aktiv                                     |                                                                                                                                                                                                  |
| Informationen in Tabs anzeigen            | Legt fest, ob die GPSR-Informationen auf der Produktdetailseite in Tabs angezeigt werden. Falls deaktiviert, werden sie in Blöcken unter dem Langtext angezeigt.                                 |
| Produkt-Tabs                              | Legt die Tabs auf der Produktdetailseite fest, in denen die Informationen zur Produktsicherheit angezeigt werden.                                                                                |
| Vor Tab x einfügen                        | Legt den Namen des Tabs fest, vor den die GPSR-Tabs eingefügt werden sollen. Leer lassen, um sie anzuhängen.                                                                                     |
| Hersteller vor Textbausteinen anzeigen    | Legt fest, ob die Herstellerinformationen vor den Textbausteinen angezeigt werden.                                                                                                               |
| Hintergrundfarbe Herstellerinformationen  | Legt die Hintergrundfarbe der Hinweis-Box fest, in der die Herstellerinformationen angezeigt werden. Leer lassen, wenn der Hersteller nicht in einer Hinweis-Box angezeigt werden soll.          |
| Nur den ersten Hersteller berücksichtigen | Legt fest, ob nur die Informationen des ersten dem Produkt zugeordneten Herstellers angezeigt werden sollen. Wenn deaktiviert, werden die Informationen aller zugeordneten Hersteller angezeigt. |

## Import

GPSR-Daten lassen sich zusammen mit dem regulären Hersteller- oder Produktimport übernehmen. Ergänzen Sie die Datenquelle dazu um die folgenden technischen Spalten und verwenden Sie deren Namen exakt. Fehlt eine Spalte, bleiben die zugehörigen GPSR-Daten unverändert. Hersteller und Produkte müssen weiterhin über die im Importprofil festgelegten Schlüsselfelder eindeutig zugeordnet werden.

### Herstellerdaten importieren

| Spalte                  | Erwarteter Wert | Verwendung                                                                                                          |
| ----------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `Gpsr.ManufacturerInfo` | Text oder HTML  | Angaben zum Hersteller, zum Beispiel Name, Postanschrift und elektronische Adresse.                                 |
| `Gpsr.Responsibility`   | Text oder HTML  | Angaben zur verantwortlichen Person in der EU, insbesondere wenn der Hersteller nicht in der EU niedergelassen ist. |

**Übersetzungen sind optional.** Die Spalte ohne Sprachcode enthält den allgemeinen Text. Für jede gewünschte Übersetzung legen Sie in der Importdatei eine zusätzliche Spalte an. In deren Zellen steht der übersetzte Text.

Ergänzen Sie den Namen der Ausgangsspalte um einen Sprachcode in eckigen Klammern, zum Beispiel `Gpsr.ManufacturerInfo[de-DE]` oder `Gpsr.ManufacturerInfo[de]`. Für `Gpsr.Responsibility` gilt dasselbe. Verwenden Sie pro Sprache entweder den kulturellen Sprachraum, zum Beispiel `de-DE`, oder den eindeutigen SEO-Code, zum Beispiel `de`.

Beide Codes finden Sie im Backend unter **Konfiguration > Regionale Einstellungen > Sprachen**. Öffnen Sie dort die gewünschte Sprache und verwenden Sie den Code aus dem Feld **Gebietsschema** oder **SEO-Code**. Übernehmen Sie nur den Code, nicht die zusätzlich im Backend angezeigte Bezeichnung.

**Werte löschen:** Ein leeres Feld wird ignoriert und löscht keinen vorhandenen Wert. Verwenden Sie `[NULL]`, um einen vorhandenen Wert oder eine Übersetzung gezielt zu entfernen.

### Textbausteine mit Produkten importieren

| Spalte               | Erwarteter Wert                                                                                         | Verwendung                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `Gpsr.TextBlockBody` | Text oder HTML                                                                                          | Verwendet einen Textbaustein mit gleichem Inhalt oder legt einen neuen Textbaustein an und weist ihn dem Produkt zu. |
| `Gpsr.TextBlockIds`  | Eine oder mehrere IDs vorhandener Textbausteine im Zielshop, getrennt durch `\|`, zum Beispiel `12\|37` | Synchronisiert die Zuordnung des Produkts zu den angegebenen Textbausteinen.                                         |

In `Gpsr.TextBlockIds` tragen Sie die IDs bereits vorhandener Textbausteine aus dem Zielshop ein. Öffnen Sie dazu den gewünschten Textbaustein unter **CMS > Textbausteine**. Seine ID wird oben auf der Bearbeitungsseite angezeigt. IDs aus einem anderen Shop dürfen nicht übernommen werden.

### Welche Spalte passt zum Anwendungsfall?

Nur `Gpsr.TextBlockBody`: Diese Variante eignet sich, wenn Warn- und Sicherheitshinweise direkt aus einer Warenwirtschaft, einer Lieferantendatei oder einem anderen Shop übernommen werden sollen. Die Textbausteine müssen im Zielshop nicht vorab angelegt werden.

Nur `Gpsr.TextBlockIds`: Verwenden Sie diese Variante, wenn die Textbausteine im Zielshop bereits vorhanden sind und zentral gepflegt werden. Die IDs sind nur im jeweiligen Shop eindeutig.

**Beide Spalten:** Die Zuordnung besteht aus den angegebenen IDs und dem über `Gpsr.TextBlockBody` gefundenen oder neu angelegten Textbaustein. So lassen sich vorhandene Standardhinweise mit einem produktspezifischen Text kombinieren.

**Wichtig:** Die Zuordnungen werden synchronisiert. Textbausteine, die weder über `Gpsr.TextBlockIds` noch über `Gpsr.TextBlockBody` angegeben sind, werden vom Produkt entfernt. Mit `[NULL]` in `Gpsr.TextBlockIds` können Sie alle Textbaustein-Zuordnungen dieses Produkts entfernen, sofern kein Text über `Gpsr.TextBlockBody` angegeben ist.

### Übersetzungen für Textbausteine importieren

Übersetzungen sind optional. Für jede Sprache legen Sie eine zusätzliche Spalte an, zum Beispiel `Gpsr.TextBlockBody[de-DE]` oder `Gpsr.TextBlockBody[de]`. Die Zellen dieser Spalte enthalten den übersetzten Text. Den passenden Sprachcode finden Sie unter **Konfiguration > Regionale Einstellungen > Sprachen**.

In derselben Importzeile muss auch die Spalte `Gpsr.TextBlockBody` den allgemeinen Text enthalten. Über diesen Text ermittelt das Plugin den Textbaustein, dem die Übersetzungen zugeordnet werden.

Ein leeres Sprachfeld wird ignoriert. Mit `[NULL]` entfernen Sie die betreffende Übersetzung. Importiert werden ausschließlich Übersetzungen des Textinhalts, nicht des Titels.

Vor dem Anlegen eines Textbausteins prüft das Plugin, ob im Zielshop bereits ein Textbaustein mit demselben Text vorhanden ist. In diesem Fall wird kein Duplikat angelegt.

{% hint style="info" %}
Auch wenn im Importprofil die Option **Nur aktualisieren** aktiviert ist, können für bereits vorhandene Produkte neue Textbausteine angelegt werden. Dies geschieht jedoch nur, wenn `Gpsr.TextBlockBody` einen Text enthält, zu dem im Zielshop noch kein Textbaustein vorhanden ist.
{% endhint %}

### Grenzen des Imports

Der GPSR-Import ersetzt keinen eigenständigen Importer für Textbausteine. Er übernimmt ausschließlich den Textinhalt, dessen Übersetzungen und die Produktzuordnungen.

Neue Textbausteine erhalten automatisch einen aus dem Inhalt abgeleiteten Titel mit standardmäßig höchstens 40 Zeichen. Bei neu angelegten Textbausteinen ist die Anzeige des Titels deaktiviert. Weitere Eigenschaften können Sie bei Bedarf anschließend im Backend bearbeiten.

Ändert sich der Inhalt, wird ein neuer Textbaustein angelegt und dem Produkt zugeordnet. Der bisherige Textbaustein wird nicht gelöscht und kann ohne weitere Zuordnung bestehen bleiben.

{% include "../../.gitbook/includes/consultation_request_plugin.md" %}
