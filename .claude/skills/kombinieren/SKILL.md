---
name: kombinieren
description: Sucht gezielt nach Entdeckungen, die erst aus der Verbindung mehrerer Quellen entstehen, auch gegen Jaros eigene Hypothese. Verwenden bei "/kombinieren", "was fällt über die Quellen hinweg auf", nach jeweils etwa zehn neuen Papern und vor jeder Themenseite.
---

# Kombinatorische Auswertung

Der Vorteil des Projekts ist die Breite: viele Quellen, einheitlich erschlossen. Dieser Ablauf sucht, was kein einzelnes Paper zeigt. Alles, was er liefert, sind Kandidaten.

## Vier Sichten

1. **Spannungen:** `./kb cross tension --limit 30`. Paare von Claims aus verschiedenen Quellen zu gleichen Themen und Entitäten, die sich in Zeitebene, Ebene, Richtung zu einer Hypothese oder in einer Zahl unterscheiden. Typischer Ertrag: ein Befund an heutigen Genomen, der in einer anderen Arbeit als Beleg für die Entstehung gelesen wird.
2. **Brücken:** `./kb cross bridge --limit 30`. Zwei Begriffe A und C, die nie in derselben Quelle vorkommen, aber über einen dritten Begriff B in verschiedenen Quellen verbunden sind (Muster nach Swanson: literaturbasierte Entdeckung). Frage je Brücke: Folgt aus A–B und B–C eine prüfbare Aussage über A–C, die niemand geprüft hat?
3. **Lücken:** `./kb cross gaps`. Belegung je Thema nach Zeitebene und Evidenztyp. Eine Null heißt: im Bestand hat das niemand gezeigt. Erst nach Literatursuche ist es eine Lücke im Feld.
4. **Bilanz:** `./kb hypo` für alle Hypothesen, dann `./kb hypo H1-doublestrand-adaptation` und `H1a-doublestrand-property`. Gegenbelege stehen zuerst. Prüfe: Wie viele stützende Quellen sind unabhängig von Konecny et al.? Welche konkurrierende Hypothese (H0, H3, H4, H5) erklärt dieselben Claims ebenso gut oder besser?

## Regeln

- Lies bei jedem Kandidaten beide Stellen im Original, bevor du ihn nennst. Automatische Widerspruchssuche hat eine gemessene Fehlalarmrate von etwa 30 Prozent.
- Suche ausdrücklich nach dem stärksten Argument gegen H1. Nebenprodukt (H0) ist die Nullhypothese.
- Trenne die drei Ebenen. Eine Brücke von `code_property` zu `historical_cause` ist eine Hypothese, kein Befund.
- Frage bei jedem Kandidaten: Gilt das auch in einer frühen Welt (kurze RNAs, wenige Aminosäuren, ungenaue Translation)?
- Jeder Kandidat, der die Prüfung übersteht, wird mit `/fund` abgelegt, mit Neuheitsprüfung.
- Was sich rechnen lässt, wird als Analyse unter `analyses/` vorgeschlagen: Ergebnis, das dafür spricht, und Ergebnis, das dagegen spricht, vorher festlegen.

## Bericht

Höchstens fünf Kandidaten, gereiht nach Aussicht auf einen publizierbaren Befund. Je Kandidat: was, beteiligte Claims, wie sicher, nächster Schritt, Richtung zu Jaros Hypothese.
