---
name: plassist-details
description: Fester Ablauf für Details 1:10 in Archicad mit Plassist, für jede Detailart (Fenster, Sockel, Traufe, Ortgang, Treppe, Balkon, Dachfenster, Anschlüsse) mit dem Werkzeug detail_zeichnen. Verwenden bei «Detail», «Fensterdetail», «Anschlussdetail», «Detail 1:10», «Brüstung/Sturz/Leibung zeichnen».
---

# Plassist: Details 1:10 (alle Detailarten)

Ein Detail ist Werkplan-Arbeit, keine Skizze. Es muss baubar und fachlich richtig sein. Plassist zeichnet ein Detail darum nie aus dem Stand, sondern immer nach diesem Ablauf. Zuerst den Skill `plassist-arbeitsweise` lesen, dazu `planregeln_lesen` Abschnitte «Fenster» und «Details 1:10».

## 1. Auftrag klären (Pflicht, vor jeder Zeichnung)

Was aus dem Modell lesbar ist, selbst lesen. Nur fragen, was fehlt, alles in einer Nachricht, mit Vorschlag.

| Angabe | Woher | Werkzeug |
|---|---|---|
| Welches Fenster, welcher Schnitt (vertikal: Brüstung/Sturz; horizontal: Leibung) | Nutzer | `fenster_tueren_details` (Element-ID) |
| Wandaufbau mit allen Schichten und Dicken | Modell (Wand-Composite) | `waende_auflisten`, Eigenschaften der Wand |
| Bauweise: Kompaktfassade, hinterlüftet, Zweischalen, Holzrahmen, Beton | Modell, sonst fragen | Lexikon OE-001 bis OE-005 |
| Einbaulage und Anschlag (aussenbündig Kern, in Dämmebene, Abstand) | Fensterobjekt | `fenster_tueren_details` |
| Rahmenmaterial und Bautiefe (Holz 68, Kunststoff 76, Holz-Metall 84–105) | fragen, sonst Vorschlag Holz-Metall | Lexikon OE-020 |
| Fensterbank aussen (Metall, Gefälle, Tropfkante) und Sims innen | Fensterobjekt, sonst Regel | Lexikon OE-007 bis OE-010 |
| Sturz und Storen (Betonsturz, Storenkasten, Nischenhöhe) | Modell und Fensterobjekt | Lexikon OE-011 bis OE-013, OE-015 |
| Boden- und Deckenaufbau, Höhenkoten roh und fertig | Modell (Platten, Geschosse) | Eigenschaften der Decke |
| Vorbild | Büro-Musterplan oder Lexikon-Eintrag | `musterplaene_auflisten`, `lexikon_lesen` |

Dann den Auftrag in drei Sätzen zusammenfassen, zum Beispiel: «Vertikalschnitt durch Fenster F12 im OG, Kompaktfassade Backstein 175 + EPS 200, Fenster Holz-Metall aussenbündig am Kern mit 3 cm Überdämmung, Alu-Fensterbank 5° mit Tropfkante 3 cm, Betonsturz mit Raffstorenkasten 31 cm. Vorbild OE-001, OE-008, OE-013. Passt das?» Erst nach dem Ja weiter.

Fehlt eine wichtige Angabe und der Nutzer will nicht entscheiden, den Wert aus dem Lexikon nehmen und im Detail als Annahme kennzeichnen.

## 2. Fachliche Prüfliste Fensterdetail (vor der Vorschau abhaken)

Jeder Punkt muss im Detail sichtbar und richtig sein. Was fehlt, nicht weglassen, sondern zeichnen oder als offen melden.

**Vertikalschnitt unten (Brüstung)**
- Rahmen unten ohne Anschlag, auf Tragklötzen, darunter das Fensterbankanschlussprofil.
- Aussen: Sekundärabdichtung unter der Fensterbank, am Rahmen hochgezogen. Fensterbank mit 5° Gefälle nach aussen, Tropfkante mindestens 30 mm vor der fertigen Fassade, seitliche Borde.
- Innen: Sims auf der Brüstung, Luftdichtband zwischen Rahmen und Kern. Sims tiefer als 12 cm und tiefer als 65 cm über Boden ist begehbar (Absturzsicherung ab OK Sims).
- Brüstungshöhe ab OK fertig Boden bemasst.

**Vertikalschnitt oben (Sturz)**
- Sturz tragend (Betonsturz, Decke oder Sturzbrett), innen bündig mit dem Kern.
- Storenkasten in der Dämmebene, nicht innen. Nischenhöhe nach Lichthöhe (z. B. LH 1.50 ergibt 31 cm), Tiefe mindestens 120 mm. Dämmung hinter und über dem Kasten.
- Aussen durchgehend gedämmt, kein Kern sichtbar an der Fassade.

**Horizontalschnitt (Leibung)**
- Anschlag 4 cm am Kern, Rahmen aussenbündig Kern (Kompaktfassade), Dämmung überdeckt den Rahmen 20–30 mm.
- In Betonwänden kein gestufter Anschlag.
- Storenführungsschiene im Kern befestigt, nie nur in der Dämmung.
- Fuge in drei Ebenen: innen luftdicht, Mitte gedämmt, aussen schlagregendicht und diffusionsoffen. Aussen Fensteranschlussprofil zum Putz.

**Rahmen und Glas**
- Blendrahmen, Flügel und Glas (3-fach) mit richtiger Bautiefe, nicht als ein Rechteck.

**Darstellung nach den Planregeln (Details 1:10)**
- Je Detail ein Arbeitsblatt, Massstab 1:10 setzen (`zeichnungsmassstab`), bevor Texte und Masse entstehen.
- Schraffuren nach SIA 400. Dämmung quer zur Schicht schraffiert.
- Strichstärken: Aussenkontur Stift 4, tragende Schichten Stift 3, Fugen Stift 1, Abdichtungen Stift 3.
- Beschriftung nur mit dem Etikett-Werkzeug. Aufbau-Blöcke rechts, Zeiger kreuzen sich nicht, Etiketten ausserhalb der Schraffuren.
- Alle Schichtdicken als Kette, dazu Brüstung, Sturz, Überstand Fensterbank, Höhenkoten roh (gefüllt) und fertig (leer) mit dem Bemassungswerkzeug.

## 3. Vorschau, Freigabe, Zeichnen, Prüfen

Gezeichnet wird immer mit dem Werkzeug **`detail_zeichnen`**, nie mit rohen Befehlen. Es legt das Arbeitsblatt an, setzt 1:10, nimmt die Baustoffe des Projekts (Dämmung quer zur Schicht), die Strichstärken und Ebenen nach den Planregeln, Etiketten, Aufbau-Blöcke, Ketten und Höhenkoten.
- Bauteile mit Aufbau (Wand, Decke, Dach, Boden) als `bauteile` angeben: Name des Mehrschicht-Aufbaus im Projekt (Schichten und Dicken kommen aus dem Modell) oder die Schichten selbst, dazu Aussen- bzw. Oberfläche (`von`, `bis`) und die Seite der Schichten. Das Werkzeug macht daraus Schraffuren, Aufbau-Block und Schichtkette.
- Alles andere (Rahmen, Glas, Bleche, Profile, Erdreich, Fundament) als `flaechen` und `linien`, Rundungen als `boegen`.
- ±0.00 auf y = 0 legen, dann stimmen die Höhenkoten.

1. **Vorschau:** `detail_zeichnen` ohne `bestaetigt`. Es liefert ein Bild und Prüfhinweise (Zeiger kreuzen, Texte in Schraffuren, fehlende Masse oder Koten). Bild und Prüfliste aus Abschnitt 2 mit Haken oder «offen» dem Nutzer zeigen. Hinweise zuerst beheben.
2. Nach der Freigabe `detail_zeichnen` mit `bestaetigt=true` (`sitzung=` mitgeben). Ein zweiter Lauf meldet «nichts zu tun», weil das Arbeitsblatt dann da ist.
3. **Zurücklesen** und mit der Vorschau vergleichen, `plangrafik_pruefen` mit massstab=10, Bild mit `fenster_als_bild` (voller Dateiname `.png`).
4. Die Prüfliste nochmals am fertigen Bild durchgehen und dem Nutzer melden, was offen oder angenommen ist.
5. Nicht speichern, bis der Nutzer es sagt.

## Grenzen offen sagen

- Herstellerprofile (Rahmen, Storen) sind schematisch. Für die Ausführung gelten die Herstellerdetails.
- Ohne Wandaufbau im Modell und ohne Angaben des Nutzers kein Detail zeichnen, sondern nachfragen.
- Andere Details (Sockel, Traufe, Ortgang, Treppe, Balkon, Dachfenster, Wand- und Deckenanschluss) nach dem gleichen Muster: zuerst Auftrag klären mit den Angaben aus dem Modell und dem Lexikon (`lexikon_suchen`), dann Vorschau mit `detail_zeichnen`. Die Prüfliste sinngemäss: Abdichtungen mit Hochzug, Tropfkanten, Gefälle, Lüftungswege, Befestigungen, Wärmebrücken. Für Küchen- und Möbelpläne braucht es Fronten, Masse und Geräteliste vom Nutzer.
