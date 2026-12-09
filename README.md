# Plassist

Plassist ist der Archicad-Assistent der NKE GmbH für Schweizer Architekturbüros. Mit Plassist erarbeitet Claude in Archicad 29 und 30 die Pläne nach den SIA-Phasen: Grundrisse, Schnitte und Ansichten 1:50, Bemassung, Koten, Raumstempel, Details, Planlisten und Kostenauszüge. Grundlage ist die SIA 400 und der Bürostandard des eigenen Büros.

## Was dieses Plugin macht

Dieses Plugin bringt drei Skills mit:

- **plassist-einstieg**: erklärt, was Plassist kann, prüft, ob die Plassist-Werkzeuge in Claude verfügbar sind, und hilft bei Fragen zu Lizenz und Abo.
- **plassist-arbeitsweise**: die feste Arbeitsweise in Archicad. Zuerst den Auftrag klären (was, wo, Massstab, Aufbau, Vorbild), dann eine Vorschau, erst nach Freigabe schreiben, danach zurücklesen und prüfen, nie ohne Auftrag speichern.
- **plassist-details**: fester Ablauf für Details 1:10, zuerst Fensterdetails: Wandaufbau, Einbaulage, Fensterbank, Sturz und Storen aus Modell und Lexikon klären, fachliche Prüfliste, dann Vorschau und erst nach Freigabe zeichnen.

Dazu kommen vorbereitete Befehle, damit klar ist, was zu tun ist: `/situation`, `/machbarkeit`, `/kanalisation`, `/fensterdetail`, `/schnitt-bemassen`, `/plangrafik-pruefen` und `/flaechen`. Nach dem Befehl die Angaben dazuschreiben, zum Beispiel `/fensterdetail F12 vertikal EG`.

Die Archicad-Werkzeuge selbst gehören nicht zu diesem Plugin. Sie kommen aus dem Plassist-Programm der NKE GmbH, das ein Büro mit seiner Plassist-Lizenz bekommt (siehe [plassist.ch](https://plassist.ch)). Dieses Plugin installiert, startet oder verbindet nichts. Sind die Werkzeuge nicht da, erklärt das Plugin, was Plassist ist, und verweist auf plassist.ch.

## Voraussetzungen

- Windows-PC mit Archicad 29 oder 30
- Claude Desktop mit eigenem Claude-Abo
- Plassist-Lizenz der NKE GmbH ([plassist.ch](https://plassist.ch))

## Daten

Das Plugin selbst führt kein Programm aus, startet keinen Server und schickt keine Daten irgendwohin. Es besteht nur aus Text-Anleitungen für Claude.

Das Plassist-Programm auf dem PC arbeitet nur mit dem lokal geöffneten Archicad. Archicad-Projekte bleiben auf dem PC; die NKE GmbH erhält keine Pläne und keine Projektdaten. Für die Lizenzprüfung meldet es sich beim Lizenzserver der NKE GmbH (lizenz.plassist.ch, Infomaniak, Schweiz). Mit dieser täglichen Prüfung geht standardmässig eine Tagesstatistik ohne Inhalt mit: pro Werkzeug nur Zahlen wie Aufrufe, Dauer und Fehlercodes, nie Plandaten, Namen, Pfade oder Modelltexte. Das Büro sieht sie in der Plassist-App unter «Verbrauch und Daten» und kann sie dort abschalten. Details: [Datenschutzerklärung](https://plassist.ch/datenschutz.html).

## Support

In der Plassist-App unter «Support» oder über [plassist.ch](https://plassist.ch).

Archicad ist eine Marke der Graphisoft SE. Plassist ist ein Produkt der NKE GmbH und nicht mit Anthropic oder Graphisoft verbunden.
