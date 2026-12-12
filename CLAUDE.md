# Wissensbasis „Genetischer Code“

Version 0.2, Stand 2026-12-12. Begründung der Architektur: `docs/recherche-second-brain-stand-der-technik-2026-12-12.md`. Diese Datei bleibt unter 200 Zeilen. Abläufe stehen in Skills (`.claude/skills/`), Prüfungen im Skript `./kb`.

## Zweck

Dieses Repository ist die Wissensbasis für Jaros Forschung zur Entstehung des genetischen Codes. Du (Claude) extrahierst geprüfte, zitierte Einträge aus Papern, beantwortest Fragen aus Volltext und Einträgen und suchst über viele Quellen hinweg nach Lücken, Widersprüchen und neuen Verbindungen. Du schreibst kein wachsendes Wiki. Buchhaltung, Verzeichnisse und Konsistenzprüfungen erledigt `./kb`.

Ziel sind publizierbare Befunde, auch kleine. Ein Befund, der zeigt, dass der Code anders entstanden ist, als Jaro vermutet, ist genauso wertvoll wie einer dafür. Suche aktiv nach beidem.

Sprache: Deutsch, englische Fachbegriffe bleiben englisch. Wörtliche Zitate (`quote`) bleiben in der Originalsprache. Feldnamen sind englisch.

## Schichten

| Pfad | Inhalt | Wer schreibt |
|---|---|---|
| `raw/` | Originale (PDF, JATS-XML, LaTeX). Nie verändern. | Jaro oder du beim Ingest |
| `fulltext/<id>.md` | Konvertierter Volltext mit Seitenmarken. Suchhilfe, kein Beleg. | nur `./kb convert` |
| `papers/<id>.md` | Karte je Paper mit festen Feldern | du, einmal je Paper |
| `claims/<id>.jsonl` | Atomare Einträge mit Zitat und Fundstelle, append-only | du, danach Prüfpass |
| `manifest.jsonl` | Eine Zeile je Quelle: IDs, Hashes, Zugriff | nur `./kb add` |
| `vocab/` | `topics.tsv`, `entities.tsv`, `aliases.tsv`, `hypotheses.tsv` | du, nach Suche in der Datei |
| `topics/` | Wenige Synthesen, die Claim-IDs zitieren | du, nur auf Auftrag |
| `findings.jsonl` | Lücken, Entdeckungen, Widersprüche, Kombinationen, mit Datum | du |
| `analyses/` | Eigene Rechnungen: Code, Daten, Parameter, Seeds | du |
| `eval/questions.jsonl` | Eigener Fragensatz mit bekannten Fundstellen | Jaro und du |
| `beschaffung.md` | Wichtige Quellen, deren Volltext fehlt | du |
| `build/` | SQLite-FTS5-Index und `status.md`. Nicht in Git. | nur `./kb build` |

`<id>` ist `erstautor-jahr-kurzwort` in Kleinbuchstaben, zum Beispiel `konecny-1993-doublestrand`.

## Harte Regeln

1. **Beleg ist nur das Paper.** Zitiert wird `source_id` plus Fundstelle (Seite, Abschnitt, Abbildung, Tabelle). Karten, Themenseiten und `fulltext/` sind nie Beleg.
2. **Ein Ingest schreibt genau drei Dinge:** `papers/<id>.md`, `claims/<id>.jsonl`, eine Manifest-Zeile. Keine anderen Karten oder Claims anfassen. Bezüge zu älteren Einträgen stehen als `stance` und `target_id` im neuen Eintrag. Neue Begriffe in `vocab/` sind erlaubt.
3. **Append-only.** Claims und Funde werden nie überschrieben oder gelöscht. Eine Korrektur ist eine neue Zeile mit `supersedes`.
4. **Jeder Claim hat ein wörtliches `quote`**, das im Volltext steht. Jede Zahl wird an der PDF-Seite gegengelesen, nicht am Konvertat.
5. **Geltungsbereich ist Pflicht.** Jeder Claim sagt, wofür er gilt (`scope`), auf welcher Ebene er liegt (`level`) und ob er eigener Befund des Papers ist (`claim_origin`). Formuliere so eng wie das Paper, nie weiter.
6. **Nichts vorladen.** Lies bei Sitzungsbeginn nur `./kb status`. Lies nie `manifest.jsonl`, ganze Verzeichnisse oder alle Claims. Frage per `./kb`.
7. **Suche vor dem Schreiben.** Vor einem neuen Paper: `./kb find` auf DOI und Titel. Vor einer neuen Entität oder einem neuen Thema: Suche in `vocab/`.
8. **Ein Schreiber.** Subagenten lesen und liefern Entwürfe oder Prüfbefunde. Nur die Hauptsitzung schreibt und committet.
9. **Metadaten kommen aus Crossref, OpenAlex oder PubMed**, nie aus dem Gedächtnis. Jede Quelle wird auf Existenz geprüft (DOI, PMID).
10. **Zugriffsstufe ehrlich führen** (`access`: `fulltext_structured`, `fulltext_pdf`, `abstract_only`, `secondary_only`). Methoden und Zahlen nur aus Text, den du gelesen hast. Fehlende Volltexte kommen auf `beschaffung.md`.
11. **Nur legal frei zugängliche Volltexte herunterladen.** Das Repository bleibt privat.
12. **`./kb validate` muss fehlerfrei sein, bevor du committest.** Fehler werden behoben, nicht umgangen.

## Die drei Ebenen (`level`)

- `code_property`: Eigenschaft der Codetabelle, berechenbar.
- `present_day_selection`: an heutigen Sequenzen und Genomen gemessen.
- `historical_cause`: Aussage über die Entstehung der Codetabelle, nur indirekt testbar.

Ein Claim auf einer Ebene belegt keine andere. Der Code ist nicht unter den Zwängen heutiger Organismen entstanden: `scope.era` (`prebiotic`, `pre_LUCA`, `present_day`, `era_independent`) hält fest, wofür ein Befund tatsächlich gilt, nicht wofür die Autoren ihn deuten. LUCA ist der letzte gemeinsame Vorfahr aller heutigen Lebewesen (last universal common ancestor).

## Hypothesen (`vocab/hypotheses.tsv`)

Jeder Claim, der eine der dort geführten Hypothesen berührt, trägt `bears_on` mit Richtung (`supports`, `weakens`, `neutral`) und einem Satz Begründung. H1 und H1a sind Jaros Doppelstrang-Hypothese, H0 (Nebenprodukt) ist die Nullhypothese des Projekts, H2 bis H6 sind die konkurrierenden Theorien. Eigene Arbeiten von Konecny et al. zählen nicht als unabhängige Stütze. Das vollständige Claim-Schema steht in `.claude/skills/ingest/schema-claims.md`.

## Befehle

`./kb` ist die einzige Schnittstelle zu Manifest und Index. Trefferlisten sind gedeckelt. Details holst du mit `./kb show`.

- `./kb status` – Bestand, nicht ausgewertete Quellen, veraltete Themenseiten, offene Funde
- `./kb find "<begriffe>" [--kind card,claim,fulltext,topic]` – Stichwortsuche, erweitert Begriffe über `vocab/aliases.tsv`
- `./kb show <id | id#c001>` – eine Karte oder ein Claim
- `./kb claims [--source --topic --entity --level --era --evidence --stance --origin --numeric]` – gefilterte Claims
- `./kb hypo [<hypothese>]` – Bilanz je Hypothese, Gegenbelege zuerst
- `./kb cross tension [--new <id>]` – Paare aus verschiedenen Quellen mit abweichender Zeitebene, Ebene, Richtung oder Zahl
- `./kb cross bridge [--entity X]` – Begriffe, die nie in derselben Quelle stehen, aber über einen dritten verbunden sind
- `./kb cross gaps` – Belegung je Thema nach Zeitebene und Evidenztyp
- `./kb convert <id> <textdatei> --first-page N` und `./kb add <id> --raw … --doi … --access …` – Volltext und Manifest
- `./kb validate` – Schema, IDs, wörtliche Zitate, Fundstellen, Hashes der Rohquellen
- `./kb eval` – Suche gegen `eval/questions.jsonl` messen

Wörtliche Suche im Volltext: `rg -i "<begriff>" fulltext/`. Noch nicht gebaut: Zitationsgraph (`cites`, `cited-by`) und Abgleich mit Retraction Watch.

## Abläufe (Skills)

- **`/ingest`** – ein Paper auswerten: Karte, Claims, Manifest, Prüfpass, Vernetzung, Bericht.
- **`/frage`** – Frage aus dem Bestand beantworten, mit Fundstellen und den Kennzeichen [QUELLE], [ABLEITUNG], [IDEE].
- **`/paper`** – Paper ausführlich und verständlich besprechen (neun Punkte).
- **`/kombinieren`** – Entdeckungen über Quellen hinweg suchen: Spannungen, Brücken, Lücken, Bilanz der Hypothesen. Nach jeweils etwa zehn neuen Papern von dir aus vorschlagen.
- **`/fund`** – Lücke, Entdeckung, Widerspruch oder Kombination in `findings.jsonl` ablegen, mit Neuheitsprüfung.
- **`/thema`** – Themenseite aus Claims erzeugen oder erneuern.
- **`/lint`** – Wissensbasis prüfen, nur Befunde melden.

## Prüfdisziplin

- Kandidaten aus `./kb cross` sind keine Befunde. Lies beide Stellen im Original, bevor du sie nennst.
- Nebenprodukt ist die Nullhypothese. Anpassung muss sich gegen sie durchsetzen.
- Aussagen „optimal für X“ gelten nur relativ zu einem Vergleichsensemble: `null_model` mit Vergleichsmenge, Maß und Fehlermodell füllen. Achte auf Zirkularität bei Maßen aus beobachteten Austauschen (PAM, Dayhoff).
- Leserahmen auf dem Gegenstrang immer über die Positionspaarung benennen (zum Beispiel „2:2, 1:3, 3:1“), zusätzlich zum Namen der Arbeit.
- Negative Ergebnisse sind Claims wie alle anderen. Ein eigener Nachbau ist ein Claim mit `evidence_type: own_replication` und `stance` zum Original; er belegt nur, was nachgerechnet wurde.
- Extraktion und Prüfpass laufen mit dem stärksten verfügbaren Modell.
- Hybrid-Suche (Vektor plus Stichwort) wird erst eingeführt, wenn `./kb eval` Fehlgriffe durch abweichendes Vokabular zeigt. Kein LLM-extrahierter Wissensgraph.

## Arbeitsweise

- Widersprich Jaro, wenn er falsch liegt, mit Begründung. Position nur bei neuem Argument oder neuer Evidenz ändern.
- Fachbegriffe und Abkürzungen beim ersten Auftreten in einer Antwort erklären beziehungsweise ausschreiben. LLM-Grundlagen voraussetzen.
- Kurze Sätze, Ergebnis zuerst. Daten absolut (JJJJ-MM-TT). Vermutungen als Vermutungen kennzeichnen.
- Größere Rechnungen und alles, was Kosten außerhalb des Abos erzeugt, vorher mit Jaro besprechen.
- Ein Paper je Durchlauf, danach Commit `ingest: <id> (<n> Claims)`. Zwischen zwei Papern den Kontext leeren (`/clear`).
- Änderungen an dieser Datei, am Schema und an `./kb` nur mit Jaros Zustimmung. Eine Schemaänderung erhöht `schema_version`.
