## Überblick über das Semester

Zunächst einmal: Willkommen im Seminar, in dem wir uns mit Forschungsmethoden beschäftigen. Das ist ein intensiver Kurs, und wir haben viel vor. Der Kurs ist so aufgebaut, dass wir gemeinsam eine Reihe von Arbeitsblättern lösen, die sich alle um einen fiktiven Datensatz drehen. Jedes Arbeitsblatt behandelt einen anderen Aspekt der Forschungsmethoden, und wir beginnen ganz mit den Grundlagen und steigen sehr schnell in spannende Dinge mit Zahlen ein. Den geplanten Kursablauf (natürlich vorbehaltlich Änderungen) siehst du in der Tabelle unten.

| Methode | Die Frage, die sie beantwortet | Beispiel aus dieser Studie | Woche |
|---|---|---|---|
| Deskriptive Statistik und Diagramme | Wie sehen die Daten aus, und sind sie plausibel? | Sind alle Werte plausibel? | 1 |
| Umgang mit fehlenden Daten | Wer fehlt, und spielt das eine Rolle? | Die Personen, die das Follow-up ausgelassen haben | 2 |
| Korrelation | Hängen zwei Messwerte zusammen? | Nichtmotorische Symptome und Schlaf | 3 |
| Gepaarter t-Test | Erzielt dieselbe Person in zwei Bedingungen unterschiedliche Werte? | Musik vs. Hörbuch bei jeder Person | 4 |
| Unabhängiger t-Test | Unterscheiden sich zwei Gruppen verschiedener Personen? | music_first vs. audiobook_first nach Periode 1 | 4 |
| Multiple Regression | Wie verändert sich ein Ergebnis mit einem Prädiktor, wenn die anderen konstant gehalten werden? | TMT-B nach Alter, MoCA konstant gehalten | 5, 6 |
| Logistische Regression | Was sagt ein Ja-Nein-Ergebnis vorher? | Wer zum Follow-up zurückkommt | 6 |
| Einfaktorielle ANOVA | Unterscheiden sich mehrere Gruppen? | Motorische Werte nach Klinik | 7 |
| ANCOVA | Unterscheiden sich Gruppen, wenn eine Kovariate (etwa die Baseline) berücksichtigt wird? | Stimmung nach Periode 1, adjustiert für Depression und Angst | 8 |
| ANOVA mit Messwiederholung | Verändert sich ein Ergebnis über mehrere Bedingungen hinweg bei denselben Personen? | Tappen nach Tempo und Bedingung | 9 |
| Lineares gemischtes Modell | Wie oben, aber mit fehlenden Besuchen, mehreren Ebenen (Personen in Kliniken) und Kovariaten | Motorische Werte nach Bedingung, Personen und Kliniken | 10 |
| Cross-over-Analyse (gemischtes Modell) | Spielt die Reihenfolge der Behandlungen eine Rolle, und hat eine Behandlung in die nächste hineingewirkt? | Spielt es eine Rolle, ob Musik oder Hörbuch zuerst kam? | 11 |


# Erster Blick auf die Daten

Dein Datensatz für das ganze Semester ist nach BIDS organisiert, einem Standard für Ordnerstrukturen mit reinen Texttabellen und einer kleinen Codebook-Datei neben jeder Tabelle. Ich habe eine ganz neue, völlig fiktive Studie über Personen mit Parkinson-Krankheit erfunden, die an einer Musiktherapie-Intervention teilnehmen. Mit diesem Mammut von Datensatz erkunden wir all die verschiedenen Forschungsmethoden, die uns in den Gesundheitswissenschaften begegnen. Wir arbeiten jede Woche ein Arbeitsblatt durch, machen jede Woche eine andere Analyse und besprechen jeweils andere Punkte, die du aus den Daten lernen kannst. Da ich die Daten mit Code erzeugt habe, findest du darin vielleicht ein paar merkwürdige Dinge, und es gibt möglicherweise viel mehr zu besprechen, als irgendjemand von uns im Moment ahnt. Wir lernen, mit den Daten zu sprechen und zu deuten, welche Wahrheiten sie uns verraten.

## Aus welcher „Studie“ stammen die Daten?

Achtzig Personen mit Parkinson-Krankheit aus sechs Kliniken nahmen an einer randomisierten Cross-over-Studie teil. Alle hörten vier Wochen lang täglich Musik und vier Wochen lang täglich Hörbücher, in zufälliger Reihenfolge und mit zwei Wochen Pause dazwischen. Die eine Hälfte begann mit Musik (`music_first`), die andere mit Hörbüchern (`audiobook_first`).

## Ein Überblick über die Daten

Sehen wir uns jetzt die Daten selbst an. Bevor du sie in JASP öffnest, sieh dir das Studiendesign an. Welches Datenformat erwartest du am Ende einer solchen Studie, wenn du sie selbst organisieren würdest?

| Besuch | Woche | Vor dem Besuch |
|---|---|---|
| baseline | 0 | nichts |
| period1 | 4 | erste Hörphase |
| period2 | 10 | zwei Wochen Pause, dann zweite Hörphase |
| followup | 18 | acht Wochen ohne Hören |

| Messung | Was sie erfasst | Erhoben bei |
|---|---|---|
| MDS-UPDRS Teil III (`updrs3`) | motorische Symptome, klinisch beurteilt (höher = schlechter) | jedem Besuch |
| Trail-Making-Test A und B (`tmt_a`, `tmt_b`) | Verarbeitungsgeschwindigkeit und geistige Flexibilität, in Sekunden (höher = langsamer) | jedem Besuch |
| PHQ-9 (`phq9`), GAD-7 (`gad7`) | Depression und Angst (höher = schlechter) | jedem Besuch |
| MDBF (`mdbf_gs`, `mdbf_wm`, `mdbf_ru`) | gute Stimmung, Wachheit, Ruhe (höher = besser) | jedem Besuch |
| Tappen zum Taktschlag bei 60, 90, 120 bpm | wie weit die Taps vom Taktschlag entfernt liegen, in ms (höher = schlechter) | jedem Besuch |
| Schlaf (`sleep`) | Stunden Schlaf in der Nacht davor | jedem Besuch |
| MoCA, NMS-Quest | kognitives Screening, Anzahl nichtmotorischer Symptome | nur zur Baseline |



## In JASP öffnen

- `pd-music-crossover/participants.tsv` (rohe BIDS-Daten)
- `pd-music-crossover/sub-001/ses-baseline/beh/sub-001_ses-baseline_task-tapping_beh.tsv` (rohe BIDS-Daten)
- `pd-music-crossover/derivatives/jasp-ready/as_collected/clinical_wide_by_session.csv`
- `pd-music-crossover/derivatives/jasp-ready/as_collected/clinical_long.csv`

Lies zuerst `pd-music-crossover/README.md`. Öffne die `.json`-Dateien in einem beliebigen Texteditor.

## Was du dir ansehen sollst

- In `participants.tsv`: Wie viele Personen sind es, aus welchen Kliniken, in welcher Reihenfolge? Ist die Reihenfolge innerhalb jeder Klinik ausgewogen? Nutze `participants.json`, um herauszufinden, was jede Spalte bedeutet.
- In der Tapping-Datei: Was beschreibt eine einzelne Zeile? Wie viele Zeilen hat eine Sitzung, und warum genau so viele? Was bedeutet eine negative Asynchronie? Die Antwort steht in `task-tapping_beh.json`.
- In `sub-001/sub-001_sessions.tsv`: Was geschah bei jedem Besuch?
- Vergleiche `clinical_wide_by_session.csv` und `clinical_long.csv`. Wie viele Zeilen hat jede der beiden Dateien? Entspricht das deiner Erwartung bei 80 Personen und 4 Besuchen?
- Suche eine Variable in `derivatives/jasp-ready/data_dictionary.csv` und verfolge sie zurück zu der Rohdatei in `phenotype/`, aus der sie stammt.
- Zeichne ein Diagramm der mittleren Krankheitsdauer je Klinik, mit Fehlerbalken.
- Entscheide für jede Variable in `participants.tsv` und in `clinical_wide_by_session.csv`, ob sie nominal, ordinal, intervallskaliert oder verhältnisskaliert ist. JASP bezeichnet jede Spalte als nominal, ordinal oder Skala (scale). Stimmt JASP mit dir überein?
- Welche Messungen wurden wiederholt über die Zeit erhoben, und welche nur einmal?

## Diskussion

- Warum hat jede `.tsv`-Datei eine `.json`-Datei neben sich? Was würdest du ohne sie verlieren?
- Warum werden die Rohdateien nie verändert, und warum wird alles Verarbeitete in `derivatives/` aufbewahrt?
- Welche Tabelle bräuchtest du für eine Frage zur Veränderung über die Zeit? Welche für eine Frage, die Musik mit Hörbüchern vergleicht?
- Sieh dir die Methodentabelle an. Welche Methoden vergleichen dieselben Personen mit sich selbst, und welche vergleichen verschiedene Personen? Warum könnte das wichtig sein?
- Was für ein Forschungsdesign hat diese Studie: experimentell, quasiexperimentell, korrelativ oder längsschnittlich? Kann eine Studie mehr als eines davon sein?
- Die Studie ging von der Erwartung aus, dass Musik hilft, und hat dann Daten erhoben, um das zu testen. Ist das ein induktives oder ein deduktives Vorgehen? Wie sähe das jeweils andere Vorgehen mit diesem Datensatz aus?
