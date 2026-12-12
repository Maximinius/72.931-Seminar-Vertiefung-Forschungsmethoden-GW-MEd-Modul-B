# Woche 4: Gepaarter und unabhängiger t-Test

Jetzt kommen wir endlich zu der Frage, für die die ganze Studie angelegt wurde: Bewirkt Musik überhaupt etwas?

## Die Frage

Verbessert das Hören von Musik die motorischen Symptome (MDS-UPDRS Teil III) stärker als das Hören von Hörbüchern?

## Bevor du anfängst

Stell dir zwei Möglichkeiten vor, diese Studie durchzuführen. Beim ersten Design bekommt jede teilnehmende Person sowohl Musik als auch Hörbücher. Beim zweiten Design bekommt die Hälfte der Personen nur Musik und die andere Hälfte nur Hörbücher. Welchem Design würdest du bei 80 Personen mehr vertrauen, und warum?

## In JASP öffnen

- `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_condition.csv`
- `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

In `clinical_wide_by_condition.csv` ist `updrs3_music` der Wert nach der Musikphase, unabhängig davon, in welcher Periode diese Phase für die jeweilige Person lag.

## Was du dir ansehen sollst

- Vergleiche `updrs3_music` mit `updrs3_audiobook` innerhalb derselben Personen (gepaarter t-Test). Wie groß ist die Differenz, und wie groß ist der Effekt? Plotte die Mittelwerte beider Bedingungen mit Fehlerbalken.
- Tu jetzt so, als hättest du eine gewöhnliche Studie mit zwei Gruppen durchgeführt und nach der ersten Periode aufgehört. Vergleiche in `clinical_wide_by_session.csv` `updrs3_period1` zwischen den beiden `sequence`-Gruppen (t-Test für unabhängige Stichproben).
- Stimmen die beiden Analysen überein? Vergleiche die geschätzte Differenz, ihren Standardfehler und den *p*-Wert.
- Korrelieren `updrs3_music` und `updrs3_audiobook`? Wie stark?
- Wiederhole den gepaarten Test für `mdbf_gs` (gute Stimmung), `phq9` (Depression) und `gad7` (Angst). In welche Richtung geht jeder Effekt?
- Was sind die Voraussetzungen des gepaarten t-Tests? Sind sie erfüllt? Was tust du, wenn sie verletzt sind?
- Was sind die Voraussetzungen des t-Tests für unabhängige Stichproben, und wie prüfst du sie? Was tust du, wenn eine verletzt ist?

## Diskussion

- Formuliere die Nullhypothese (H0) für den gepaarten Test. Was sagt der *p*-Wert über H0 aus, und was sagt er nicht aus?
- Wie interpretierst du den Unterschied zwischen der gepaarten und der unabhängigen Analyse? Wie passt die Korrelation, die du gefunden hast, dazu?
- Was bedeutet Cohens *d* beim gepaarten Test? Ist der Effekt klein, mittel oder groß? Ist *d* dasselbe wie beim Test für unabhängige Stichproben?
- Was ist statistische Power? Welche deiner beiden Analysen hatte mehr Power, und warum? Was würde mit der Power beider Analysen passieren, wenn es 20 statt 80 Personen wären?
- Was wäre in dieser Studie ein Fehler 1. Art? Und ein Fehler 2. Art?
- Sprechen alle Zielgrößen für die Musik? Wie interpretierst du Zielgrößen, bei denen das nicht der Fall ist?

## Wenn du früher fertig bist

Zurück zu Woche 2. Vergleiche `phq9_baseline` zwischen den Personen, die zur Follow-up-Untersuchung gekommen sind, und denen, die nicht gekommen sind (`completed_followup`, t-Test für unabhängige Stichproben). Wie viele Personen sind in jeder Gruppe? Sind die Voraussetzungen erfüllt? Wenn nicht, was tust du?
