---
name: lint
description: Prüft die Wissensbasis auf Fehler und meldet Befunde, ohne etwas umzuschreiben. Verwenden bei "/lint" oder "prüfe die Wissensbasis".
---

# Lint

1. `./kb validate` über alles. Fehler und Warnungen berichten.
2. `./kb status`: nicht ausgewertete Quellen, veraltete Themenseiten, Rohdateien ohne Manifest.
3. Semantische Prüfung nur auf Kandidaten: `./kb cross tension --limit 30`. Lies bei jedem Paar beide Stellen im Volltext. Echte Widersprüche: Vorschlag für `stance` im jüngeren Claim. Scheinwidersprüche (andere Zeitebene, anderes Maß): kurz notieren.
4. Stichprobe: zehn zufällige Claims gegen die PDF-Seite lesen (Aussage enger oder gleich dem Paper? Zahl richtig?). Trefferquote berichten.
5. `./kb eval`, wenn `eval/questions.jsonl` Fragen enthält.

Nur Befunde melden. Korrekturen erst nach Jaros Zustimmung und immer als neue Zeile mit `supersedes`.
