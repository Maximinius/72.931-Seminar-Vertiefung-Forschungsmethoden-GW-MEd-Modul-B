# Lösungen: Erster Blick auf die Daten

Daten: `as_collected/clinical_wide_by_session.csv` und `as_collected/clinical_long.csv` (was du öffnest), dazu die rohen BIDS-Dateien. Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft. Wo sich eine Zahl zwischen den Tabellen unterscheidet, werden beide angegeben: Die bereinigte Tabelle hat 79 gültige Altersangaben (der Tippfehler bei sub-001 ist auf fehlend gesetzt), die as_collected-Tabelle hat 80 (sub-001 hat das Alter 7).

## Ein Überblick über die Daten

1. > Sehen wir uns jetzt die Daten selbst an. Bevor du sie in JASP öffnest, sieh dir das Studiendesign an. Welches Datenformat erwartest du am Ende einer solchen Studie, wenn du sie selbst organisieren würdest?

   Sinnvolle Ideen, jede davon ist in Ordnung:
   - Eine Zeile pro Person und Besuch (Langformat): 80 Personen × 4 Besuche = höchstens 320 Zeilen, mit Spalten für Person, Besuch, Bedingung und jede Messung. Das ist das natürliche Format für ein Design mit Messwiederholung.
   - Oder eine Zeile pro Person (Breitformat), mit einer Spalte pro Messung und Besuch, etwa `updrs3_baseline`, `updrs3_period1`. Das ist leicht zu lesen, wird aber sehr breit (11 Messungen × 4 Besuche).
   - Merkmale der Personen, die sich nie ändern (Alter, Geschlecht, Klinik, Reihenfolge), gehören in eine eigene Tabelle, einmal pro Person.
   - Die Tapping-Aufgabe hat viele Taktschläge pro Besuch, braucht also eine eigene Tabelle oder Datei (eine Zeile pro Taktschlag oder eine Zusammenfassungszeile pro Tempo).
   - Ein Codebook, das sagt, was jede Spalte bedeutet, in welcher Einheit sie gemessen wird und wie fehlende Werte kodiert sind.
   - Der echte Datensatz macht genau das: eine Teilnehmendentabelle, eine Tapping-Datei pro Besuch, eine Sitzungstabelle pro Person und eine `.json`-Codebook-Datei neben jeder Tabelle. Daraus werden die JASP-fertigen Lang- und Breitversionen abgeleitet.

## Was du dir ansehen sollst

1. > In `participants.tsv`: Wie viele Personen sind es, aus welchen Kliniken, in welcher Reihenfolge? Ist die Reihenfolge innerhalb jeder Klinik ausgewogen? Nutze `participants.json`, um herauszufinden, was jede Spalte bedeutet.

   - 80 Personen, 51 Männer und 29 Frauen.
   - Sechs Kliniken: Charite, Beelitz, UKE und Leipzig haben je 14 Personen, Naumburg und Haukeland je 12.
   - Reihenfolge: 40 `music_first` und 40 `audiobook_first`.
   - Ja, sie ist in jeder Klinik ausgewogen: 7 und 7 in den Kliniken mit 14 Personen, 6 und 6 in den Kliniken mit 12 Personen. Das ist eine Blockrandomisierung innerhalb der Klinik.
   - Spalten (aus `participants.json`): `participant_id`, `age`, `sex`, `hospital`, `sequence`, `disease_duration_years`, `hoehn_yahr`, `levodopa_mg_day`.
   - Ausgangsmerkmale (bereinigte Werte): Alter 67,5 (*SD* 8,0, Spannweite 51 bis 85, *n* = 79), Krankheitsdauer 6,7 Jahre (*SD* 4,4, Spannweite 0,9 bis 25), Hoehn und Yahr 2,2 (Spannweite 1 bis 4), Levodopa 556 mg/Tag (*SD* 214). MoCA 26,1 (*SD* 2,1) und NMS-Quest 12,4 (*SD* 4,4) stehen in den klinischen Tabellen, nicht in `participants.tsv`.
   - Das Alter in der as_collected-Tabelle liegt bei 66,8 (*SD* 10,4, Spannweite 7 bis 85), wegen des Tippfehlers bei sub-001, dem du in Woche 1 begegnest.

2. > In der Tapping-Datei: Was beschreibt eine einzelne Zeile? Wie viele Zeilen hat eine Sitzung, und warum genau so viele? Was bedeutet eine negative Asynchronie? Die Antwort steht in `task-tapping_beh.json`.

   - Eine Zeile ist ein Taktschlag des Metronoms: Block, Tempo, Nummer des Taktschlags, Beginn des Taktschlags, Beginn des Taps und Asynchronie (Tap minus Taktschlag, in ms). Es ist keine Person.
   - 120 Zeilen pro Sitzung: 3 Blöcke (einer pro Tempo: 60, 90 und 120 bpm) mit je 40 Taktschlägen.
   - Eine negative Asynchronie bedeutet, dass der Tap vor dem Taktschlag kam.
   - `n/a` bei Beginn des Taps und Asynchronie bedeutet einen verpassten Tap (sub-001 hat bei der Baseline zwei).
   - Die Taktschläge 1 bis 5 gehören zur Synchronisationsphase und werden in den Derivaten weggelassen (`derivatives/jasp-ready/README.md`).

3. > In `sub-001/sub-001_sessions.tsv`: Was geschah bei jedem Besuch?

   Vier Besuche sind möglich, mit Datum, der Bedingung in den vier Wochen vor dem Besuch (`none`, `music`, `audiobook`) und dem Schlaf in der Nacht davor. sub-001 ist `audiobook_first`: Baseline (`none`, 6,5 h Schlaf), Periode 1 (`audiobook`, 5,25 h), Periode 2 (`music`, 7,25 h). sub-001 hat nur drei Besuche und kein Follow-up: ein Studienabbruch (siehe Woche 2).

4. > Vergleiche `clinical_wide_by_session.csv` und `clinical_long.csv`. Wie viele Zeilen hat jede der beiden Dateien? Entspricht das deiner Erwartung bei 80 Personen und 4 Besuchen?

   - `clinical_wide_by_session.csv`: 80 Zeilen, eine pro Person. Das ist erwartbar, denn jeder Besuch ist eine Gruppe von Spalten.
   - `clinical_long.csv`: 312 Zeilen, nicht die erwarteten 320 (80 × 4), weil 8 Personen keinen Follow-up-Besuch haben. In der Breittabelle haben diese 8 einfach leere Follow-up-Zellen.
   - `condition` ist in der Langtabelle bei Baseline und Follow-up jeweils `none`.

5. > Suche eine Variable in `derivatives/jasp-ready/data_dictionary.csv` und verfolge sie zurück zu der Rohdatei in `phenotype/`, aus der sie stammt.

   Zum Beispiel ist `phq9` in `clinical_long.csv` die Summe von `phq9_01` bis `phq9_09` in `phenotype/phq9.tsv` und fehlt, wenn ein Item fehlt (`derivatives/jasp-ready/README.md`, Schritt 1). Weitere Beispiele: `moca_total` stammt aus `phenotype/moca.tsv`, `nmsquest_total` zählt die Ja-Antworten in `phenotype/nmsquest.tsv`.

6. > Zeichne ein Diagramm der mittleren Krankheitsdauer je Klinik, mit Fehlerbalken.

   Balken- oder Punktdiagramm mit sechs Mittelwerten. Mittelwerte (*SD*, *n*) aus den Daten:

   | Klinik | *n* | Mittelwert (Jahre) | *SD* | Halbe Breite des 95%-Konfidenzintervalls |
   |---|---|---|---|---|
   | Beelitz | 14 | 5,2 | 2,8 | 1,6 |
   | Charite | 14 | 6,1 | 2,6 | 1,5 |
   | UKE | 14 | 6,2 | 3,3 | 1,9 |
   | Haukeland | 12 | 6,4 | 5,4 | 3,4 |
   | Naumburg | 12 | 7,8 | 4,5 | 2,9 |
   | Leipzig | 14 | 8,7 | 6,7 | 3,9 |

   Leipzig liegt am höchsten und Beelitz am niedrigsten, aber die Fehlerbalken überlappen stark, und Haukeland und Leipzig haben sehr breite Balken (große Standardabweichungen, einige lange Krankheitsdauern). Die Standardfehler sind die *SD* geteilt durch die Wurzel aus *n* (0,7 bis 1,8). Punkt für die Diskussion: Fehlerbalken können *SD*, Standardfehler oder 95%-Konfidenzintervall zeigen, und die Wahl verändert die Botschaft, deshalb muss im Diagramm stehen, welches davon es ist.

7. > Entscheide für jede Variable in `participants.tsv` und in `clinical_wide_by_session.csv`, ob sie nominal, ordinal, intervallskaliert oder verhältnisskaliert ist. JASP bezeichnet jede Spalte als nominal, ordinal oder Skala (scale). Stimmt JASP mit dir überein?

   Einige sind Ansichtssache, und genau das ist diskussionswürdig.

   | Variable | Skalenniveau | Hinweis |
   |---|---|---|
   | `participant_id`, `sex`, `hospital`, `sequence`, `completed_followup` | nominal | Kategorien ohne Reihenfolge |
   | `hoehn_yahr` | ordinal | geordnet, aber die Abstände sind nicht gleich (1, 1,5, ... 4) |
   | `age`, `disease_duration_years`, `levodopa_mg_day`, `sleep_*`, `tmt_a_*`, `tmt_b_*` | verhältnisskaliert | echter Nullpunkt, Verhältnisse sind sinnvoll |
   | `nmsquest_total` | verhältnisskaliert | eine Anzahl von Symptomen, echter Nullpunkt |
   | `updrs3_*`, `moca_total`, `phq9_*`, `gad7_*`, `mdbf_*` | intervallskaliert (per Konvention) | streng genommen ordinale Summen ordinaler Items, meist als intervallskaliert behandelt |
   | `tap_abs_*` (Tappen, absolut, in ms) | verhältnisskaliert | echter Nullpunkt |

   In den Tapping- und Langtabellen ist `mean_signed_async_ms` intervallskaliert (null bedeutet „genau auf dem Taktschlag“, es gibt negative Werte), `session` ist ordinal, `week` ist verhältnisskaliert und `condition` ist nominal.

   JASP unterscheidet nur nominal, ordinal und Skala (scale, Intervall- und Verhältnisskala zusammen). Es rät anhand des Inhalts, daher starten numerische Spalten wie `hoehn_yahr` als Skala und sollten auf ordinal gesetzt werden. Textspalten wie `sex` und `hospital` werden als nominal gelesen. JASP kann Intervall- und Verhältnisskala nicht unterscheiden, das müssen wir selbst wissen.

8. > Welche Messungen wurden wiederholt über die Zeit erhoben, und welche nur einmal?

   Bei allen vier Besuchen erhoben: UPDRS-III, TMT-A und TMT-B, PHQ-9, GAD-7, MDBF, Tappen zum Taktschlag und Schlaf. Einmal erhoben (Baseline): MoCA, NMS-Quest, Hoehn und Yahr, Levodopa-Dosis und die demografischen Angaben.

## Diskussion

1. > Warum hat jede `.tsv`-Datei eine `.json`-Datei neben sich? Was würdest du ohne sie verlieren?

   Die `.json`-Begleitdatei ist das Codebook: Einheiten, Stufen, Wertebereiche, was `n/a` bedeutet. Ohne sie sind `hoehn_yahr = 2.5` oder `condition = none` mehrdeutig, und niemand (auch du selbst in einem Jahr nicht) weiß, ob ein höherer TMT-Wert besser oder schlechter ist.

2. > Warum werden die Rohdateien nie verändert, und warum wird alles Verarbeitete in `derivatives/` aufbewahrt?

   Rohdaten werden nie verändert, damit sich jeder Verarbeitungsschritt wiederholen und prüfen lässt und damit Fehler bei der Bereinigung rückgängig gemacht werden können. Derivate lassen sich jederzeit aus den Rohdaten neu erzeugen. Das bereitet Woche 1 vor.

3. > Welche Tabelle bräuchtest du für eine Frage zur Veränderung über die Zeit? Welche für eine Frage, die Musik mit Hörbüchern vergleicht?

   Veränderung über die Zeit: `clinical_wide_by_session.csv` oder `clinical_long.csv`. Musik gegen Hörbuch: `clinical_wide_by_condition.csv`, in der die Spalten `_music` und `_audiobook` heißen, unabhängig davon, in welcher Periode die Bedingung stattfand.

4. > Sieh dir die Methodentabelle an. Welche Methoden vergleichen dieselben Personen mit sich selbst, und welche vergleichen verschiedene Personen? Warum könnte das wichtig sein?

   Der gepaarte t-Test, die ANOVA mit Messwiederholung, gemischte Modelle und die Cross-over-Analyse vergleichen Personen mit sich selbst. Der unabhängige t-Test, die einfaktorielle ANOVA nach Klinik und die ANCOVA für Periode 1 vergleichen verschiedene Personen. Vergleiche innerhalb von Personen entfernen stabile Unterschiede zwischen den Personen (manche Personen haben einfach schlechtere motorische Symptome), weshalb sie deutlich weniger Personen brauchen. Dieser Gedanke kehrt in den Wochen 3, 8, 10 und 11 wieder.

5. > Was für ein Forschungsdesign hat diese Studie: experimentell, quasiexperimentell, korrelativ oder längsschnittlich? Kann eine Studie mehr als eines davon sein?

   Der Vergleich von Musik und Hörbuch ist experimentell (randomisiertes Cross-over). Die vier Besuche über 18 Wochen machen die Studie längsschnittlich. Fragen zu Levodopa oder zu nichtmotorischen Symptomen und Schlaf sind korrelativ: Es wurde nichts manipuliert. Vergleiche zwischen Kliniken oder zwischen Abbrechenden und Teilnehmenden, die bis zum Ende dabei waren, sind quasiexperimentell: natürlich vorhandene Gruppen, die nicht randomisiert wurden. Ja, eine Studie kann je nach Frage all das zugleich sein.

6. > Die Studie ging von der Erwartung aus, dass Musik hilft, und hat dann Daten erhoben, um das zu testen. Ist das ein induktives oder ein deduktives Vorgehen? Wie sähe das jeweils andere Vorgehen mit diesem Datensatz aus?

   Von einer Hypothese auszugehen (Musik hilft) und sie an Daten zu prüfen, ist deduktiv (hypothetisch-deduktiv). Das induktive Vorgehen würde die Daten nach Mustern durchsuchen und daraus Ideen entwickeln, wie in Woche 1 oder beim Erkunden von Korrelationen (zum Beispiel „Welche Variablen hängen zusammen?“ ohne vorherige Vorhersage). Befunde aus induktivem Erkunden brauchen einen neuen, deduktiven Test an frischen Daten.
