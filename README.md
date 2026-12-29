# Ernährungsplaner

Eigenständiger, browserbasierter Prototyp zum gemeinsamen Planen von Mahlzeiten, Rezepten und Einkauf.

## Lokal testen

`index.html` im Browser öffnen. Die Daten werden derzeit ausschließlich lokal im Browser gespeichert (`localStorage`). Es gibt noch keine geräteübergreifende Synchronisierung.

## Veröffentlichung mit GitHub Pages

In den Repository-Einstellungen unter **Settings → Pages** als Build and deployment **Deploy from a branch** auswählen, Branch **main** und Ordner **/(root)** einstellen und speichern. Danach ist die App üblicherweise unter `https://maxdietrich7.github.io/ernaehrungsplaner/` erreichbar; die tatsächliche Veröffentlichung muss nach dem Pages-Deploy geprüft werden.

## Hinweise zum Prototyp

- Rezeptdaten und Nährwerte müssen aktuell manuell eingetragen und geprüft werden.
- Der URL-Rezeptimport ist wegen CORS/Website-Schutz nicht zuverlässig; Einfügen von Rezepttext ist der Fallback.
- Die Zutatenprüfung auf Nüsse/Erdnüsse, Koriander und Aubergine ist nur eine einfache Stichwortprüfung und keine Allergie-/Spuren-Sicherheitsgarantie. Produktetiketten und mögliche Kreuzkontamination immer prüfen.
- Bitte vor dem Testen ein Backup exportieren. Browserdaten können lokal verloren gehen.
