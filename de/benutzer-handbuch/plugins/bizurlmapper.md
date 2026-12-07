# BizUrlMapper

> Alte SmartStore.biz-Adressen bereitstellen

Das Plugin **BizUrlMapper** leitet alte, statische Adressen einer **SmartStore.biz**-Installation auf die passenden Seiten im neuen Smartstore-Shop weiter. Es ist für den Umstieg von SmartStore.biz auf Smartstore vorgesehen.

{% hint style="info" %}
Prüfen Sie bei der Migration, ob bisherige Shop-Adressen nach dem Umstieg weiterleiten. Ohne passende Weiterleitungen können Links aus Suchmaschinen, Lesezeichen und anderen Websites ins Leere führen und das Ranking in Suchmaschinen dadurch einbrechen.
{% endhint %}

## Welche Adressen werden weitergeleitet?

Das Plugin berücksichtigt alte Adressen mit der Endung `.html` oder `.htm`. Für individuelle Produkt-, Warengruppen- und andere Inhaltsadressen müssen die entsprechenden Zuordnungen bei der Migration übernommen worden sein. Ruft jemand eine solche alte Adresse auf, leitet das Plugin dauerhaft zur hinterlegten neuen Adresse weiter.

Zusätzlich erkennt das Plugin einige häufige alte Seitenadressen auch ohne individuelle Zuordnung:

| Alte Seite | Ziel im neuen Shop |
| --- | --- |
| `/suche.html` | Startseite |
| Adressen mit `/hersteller` | Herstellerübersicht |
| `agb.html`, `impressum.html`, `datenschutz.html` | Entsprechende Informationsseite |
| `zahlarten.html` | Zahlungsinformationen |
| `kundeninfo.html`, `versandarten.html` | Versandinformationen |
| `kontakt.html`, `ueber-uns.html` | Entsprechende Informationsseite |

Die festen Weiterleitungen setzen voraus, dass die jeweilige Zielseite im neuen Shop erreichbar ist. Prüfen Sie nach der Migration besonders die Informationsseiten.

## Weiterleitungen prüfen

1. Rufen Sie einige wichtige alte Produkt-, Warengruppen- und Inhaltsadressen auf.
2. Kontrollieren Sie, ob die erwartete Seite im neuen Shop erscheint.
3. Testen Sie auch die alten Adressen für AGB, Impressum, Datenschutz und Kontakt.
4. Falls Sie mehrere Shops betreiben, prüfen Sie die Weiterleitungen in jedem Shop.

Eine erfolgreiche Weiterleitung liefert den HTTP-Status **301 (dauerhaft verschoben)**. Wenn eine Adresse nicht weitergeleitet wird, prüfen Sie zuerst, ob eine Zuordnung für diese alte Adresse übernommen wurde und ob die Zielseite erreichbar ist. Für Adressen ohne passende Zuordnung oder festes Ziel erzeugt das Plugin keine Weiterleitung.

Die Zuordnungen werden bis zu **30 Tage zwischengespeichert**. Wenn Änderungen nicht sofort sichtbar sind, [leeren Sie den Anwendungscache](../system-wartung/cache-bereinigen.md) und testen Sie erneut.

## Verwandte Themen

- [Plugins installieren](plugins-installieren.md)
- [SEO](../allgemeine-konzepte/seo.md)
- [SEO-Namen verwalten](../system-wartung/seo-namen-verwalten.md)
- [LegacyUrlRewriter](legacyurlrewriter.md) für die Übernahme älterer Produkt- und Warengruppenadressen
- [UrlRewriter](urlrewriter.md) für individuell festgelegte Weiterleitungsregeln
