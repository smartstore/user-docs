# Icons in der Shop-Navigation

Ein T-Shirt neben „Bekleidung“ oder ein Briefumschlag neben „Kontakt“ hilft Ihren Kunden, einen Menüpunkt auf den ersten Blick zu erkennen. Seit **Smartstore 7** wählen Sie solche Symbole mit dem **Icon Kit** aus. Standardmäßig verwendet Smartstore **HugeIcons Free (Stroke Rounded)**. Auch **Bootstrap Icons** und **Font Awesome Free** sind bereits enthalten. Sie können die Bibliotheken direkt in der Administration durchsuchen und die Motive vergleichen.

**Welches Symbol zu einem Eintrag gehört**, legen Sie am Menüeintrag oder an der Warengruppe fest. **Wo und in welcher Größe es erscheint**, bestimmen Sie für jeden Menübereich. So können Sie Ihre Warengruppen im mobilen Menü mit Icons kennzeichnen und die obere Menüleiste als reine Textnavigation gestalten.

## Wo Kunden die Icons sehen

| Menübereich             | Wo die Icons erscheinen                                                                                                                                                                                                                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hauptmenü**           | Neben den Einträgen in der oberen Navigationsleiste, zum Beispiel neben „Angebote“.                                                                                                                                                                                                                                        |
| **Hauptmenü-Dropdowns** | Neben den Links im aufgeklappten Untermenü. Die Anzeige lässt sich unabhängig von der oberen Menüleiste einstellen.                                                                                                                                                                                                        |
| **Offcanvas-Menü**      | In der seitlich eingeblendeten Navigation, die Kunden vor allem auf dem Smartphone verwenden. Die Einstellung gilt auch für die Untermenüs.                                                                                                                                                                                |
| **Kategoriemenü**       | Neben den Warengruppen in der Seitenleiste des Shops.                                                                                                                                                                                                                                                                      |
| **Mein Konto**          | Neben den Einträgen der Kontonavigation, etwa „Bestellungen“. Dieser Bereich zeigt seine eigenen Icons immer an. Ihre Größe ist einstellbar.                                                                                                                                                                               |
| **Mega-Menü**           | Im kostenpflichtigen Enterprise-Plugin [Mega Menu](../../benutzer-handbuch/plugins/mega-menu.md) können Sie die Icons für Gruppenüberschriften und untergeordnete Links getrennt einstellen. Bei den untergeordneten Links erscheinen Icons in vertikalen Listen. Nebeneinander angeordnete Links bleiben reine Textlinks. |

## Ein Icon zuweisen

**Menüeintrag.** Öffnen Sie **CMS → Menüs** und wählen Sie das gewünschte Menü. Bearbeiten Sie den einzelnen Eintrag, etwa „Kontakt“. Im Reiter **Allgemein** finden Sie das Feld **Icon**. Wählen Sie dort das Motiv aus und speichern Sie den Menüeintrag.

**Warengruppe.** Seit Smartstore 7 lässt sich für jede Warengruppe ein eigenes Icon hinterlegen. Öffnen Sie **Katalog → Warengruppen**, bearbeiten Sie die gewünschte Warengruppe und wählen Sie unter **Allgemein → Icon** ein Motiv aus. Speichern Sie anschließend die Warengruppe.

Das lohnt sich besonders, wenn Ihr Shop die Navigation aus dem Katalog aufbaut. Hinterlegen Sie etwa bei „Bekleidung“ ein T-Shirt, steht dieses Motiv auch im Hauptmenü, in der mobilen Navigation und im Kategoriemenü zur Verfügung, sobald die Warengruppe dort angezeigt wird und Icons für den Bereich eingeschaltet sind. Sie pflegen das Motiv einmal an der Warengruppe. Auch im Warengruppenbaum der Administration sehen Sie das gewählte Symbol.

## Den Icon-Browser verwenden

Im Feld **Icon** wählen Sie links die Quelle aus. Öffnen Sie anschließend rechts die Motivauswahl. Dort können Sie nach einem Symbol suchen oder durch die Vorschau blättern. Mit der **Vorschaugröße** im Dropdown vergrößern Sie die Motive, um Details zu vergleichen. Die Größe im Shop stellen Sie separat ein.

| Quelle         | Wann ist sie sinnvoll?                                                                                                                                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kit**        | Ein Kit ist eine für den Shop zusammengestellte Auswahl. Beginnen Sie hier, wenn Sie ein gängiges Motiv wie einen Warenkorb oder einen Briefumschlag suchen.                                                              |
| **Bibliothek** | Hier durchsuchen Sie den Bestand eines bestimmten Anbieters wie HugeIcons, Bootstrap Icons oder Font Awesome. Diese Auswahl eignet sich, wenn ein Motiv im Kit fehlt oder Sie eine bestimmte Zeichnung verwenden möchten. |

![Quellenauswahl im Icon-Browser: Unter „Kits“ und „Libraries“ wählen Sie die Sammlung für die anschließende Motivsuche.](../../.gitbook/assets/icon-browser-bibliotheksauswahl-v3.jpg)

{% hint style="info" %}
**Was macht die Auswahl für Ihren Shop aus?** Smartstore bündelt die Icons eines Kits in einer gemeinsamen Bilddatei, einem sogenannten _Sprite_. Der Browser Ihrer Kunden kann diese Datei für mehrere Symbole wiederverwenden. Wählen Sie ein Icon direkt aus einer Bibliothek, speichern Sie für den Menüeintrag genau dieses Bibliotheksmotiv. Dadurch wird es dem Kit nicht automatisch hinzugefügt. Wenn Sie später die Standardbibliothek Ihres Shops wechseln, bleibt an diesem Eintrag das ausdrücklich gewählte Motiv erhalten.
{% endhint %}

![Icon-Browser mit ausgewähltem T-Shirt, geöffnetem Symbolraster und den drei Vorschaugrößen.](../../.gitbook/assets/icon-browser-t-shirt-v3.png)

### Das ausgewählte Icon gestalten

Nach der Auswahl können Sie das Motiv über die **Werkzeugleiste** anpassen. Welche Werkzeuge angeboten werden, hängt vom bearbeiteten Feld ab. Bei einem Menüeintrag steht die vollständige Auswahl zur Verfügung. Bei Warengruppen können Sie Farbe, Spiegelung, Rotation und Animation anpassen. Weitere Werkzeuge erreichen Sie je nach Ansicht über die Schaltfläche mit den drei Punkten.

| Werkzeug                              | Wirkung im Shop                                                                                                                                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Farbe**                             | Legt eine eigene Farbe für das Symbol fest, etwa eine Akzentfarbe für „Angebote“.                                                                                                                                |
| **Deckkraft**                         | Bestimmt, wie kräftig das Icon erscheint. Bei geringerer Deckkraft scheint der Hintergrund stärker durch.                                                                                                        |
| **Horizontal oder vertikal spiegeln** | Kehrt das Motiv seitlich oder von oben nach unten um. So kann beispielsweise ein Pfeil in die Gegenrichtung zeigen.                                                                                              |
| **Rotation**                          | Dreht das Motiv um den gewählten Winkel.                                                                                                                                                                         |
| **Größe**                             | Legt die Größe dieses einzelnen Icons im Shop fest. Sie hat Vorrang vor der Größe des Menübereichs.                                                                                                              |
| **Animation**                         | Versetzt das Symbol in Bewegung. Mit **Keine Animation** erscheint es wieder unbewegt.                                                                                                                           |
| **Strichstärke**                      | Bei den mitgelieferten **HugeIcons Free (Stroke Rounded)** können Sie die Linien des Symbols feiner oder kräftiger einstellen. **Bootstrap Icons** und **Font Awesome Free** unterstützen diese Anpassung nicht. |

## Die Anzeige pro Menübereich einstellen

Öffnen Sie **Konfiguration → Einstellungen → Icons**. Hier finden Sie eigene Einstellungen für **Hauptmenü**, **Hauptmenü-Dropdowns**, **Offcanvas-Menü** und **Kategoriemenü**. Sie können zum Beispiel die Icons im Hauptmenü ausschalten und in den dazugehörigen Dropdowns eingeschaltet lassen.

| Einstellung        | Bedeutung                                                                                                                                                                                                                              |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Icons anzeigen** | Der Schalter am jeweiligen Menübereich blendet die Symbole neben den Einträgen ein oder aus. Ihre zugewiesenen Motive bleiben gespeichert. Pfeile zum Öffnen von Untermenüs bleiben sichtbar.                                          |
| **Icon-Größe**     | Wählen Sie **16, 20 oder 24 Pixel** als gemeinsame Größe für den Bereich. So lässt sich etwa die obere Menüleiste mit 16 Pixeln kompakt halten, während die Symbole im Offcanvas-Menü mit 20 Pixeln deutlicher hervortreten.           |
| **Ersatzicon**     | Wählen Sie auf Wunsch ein gemeinsames Symbol für Einträge ohne eigenes Icon. Es ergänzt Lücken in einer Menügruppe, sobald dort mindestens ein Eintrag ein eigenes Icon hat. Eine Gruppe ganz ohne eigene Icons bleibt eine Textliste. |

Unter **Icon-Größe für Mein Konto** wählen Sie ebenfalls zwischen 16, 20 und 24 Pixeln. Für diesen Bereich gibt es ausschließlich die Größeneinstellung.

![Icon-Einstellungen für Hauptmenü-Dropdowns und Offcanvas-Menü mit jeweils einem Schalter für die Anzeige, der Icon-Größe und dem Ersatzicon.](../../.gitbook/assets/icon-einstellungen-hauptmenue-dropdowns-offcanvas.png)

**Welches Ersatzicon passt?** Ein schlichter Rechtspfeil oder eine nach rechts zeigende Winkelspitze (Chevron) eignet sich für eine Liste von Links. Beide vermitteln „Hier geht es weiter“, ohne dem Eintrag eine bestimmte Bedeutung zuzuschreiben. Hat zum Beispiel „Bekleidung“ bereits ein T-Shirt als Icon, können die übrigen Links derselben Gruppe einen dezenten Pfeil erhalten. Möchten Sie mit dem T-Shirt gezielt nur „Bekleidung“ hervorheben, lassen Sie das Feld **Ersatzicon** leer.
