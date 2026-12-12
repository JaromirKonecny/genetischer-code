---
name: frage
description: Beantwortet eine Fachfrage aus der Wissensbasis mit Fundstellen. Verwenden bei inhaltlichen Fragen zum genetischen Code, zu Papern im Bestand oder bei "/frage".
---

# Frage beantworten

1. `./kb find "<Begriffe>"` (englisch und deutsch versuchen) und `./kb claims` mit passenden Filtern (`--topic`, `--entity`, `--era`, `--level`, `--stance`, `--numeric`).
2. Bei Fragen über mehrere Paper: zerlege die Frage in Teilfragen und suche jede einzeln.
3. Lies die Fundstellen im Volltext nach (`fulltext/<id>.md`, um die Seitenmarke herum). Claims zeigen, wo etwas steht. Geantwortet wird aus dem Text.
4. Antworte mit dem Ergebnis zuerst. Jede Aussage trägt `source_id` und Fundstelle. Kennzeichne: [QUELLE] steht im Paper, [ABLEITUNG] folgt aus mehreren Papern, [IDEE] eigene Vermutung.
5. Nenne immer, wofür ein Befund gilt (Zeitebene, System, Ebene). Sag ausdrücklich, wenn er nur heutige Sequenzen betrifft.
6. Nenne Gegenbelege von dir aus, auch gegen Jaros Hypothese: `./kb hypo <id>` zeigt sie zuerst.
7. Steht etwas nicht im Bestand, sag es und sag, wo du gesucht hast. Schlage vor, welche Quelle fehlt. Eine Websuche ist erlaubt, ihr Ergebnis ist aber erst nach `/ingest` Teil der Wissensbasis.
8. Fachbegriffe und Abkürzungen beim ersten Auftreten erklären beziehungsweise ausschreiben.
