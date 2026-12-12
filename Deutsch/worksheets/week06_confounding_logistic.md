# Woche 6: Confounding und logistische Regression

Im ersten Teil fragen wir mit einer multiplen Regression, was die Medikation einer Person mit ihren Symptomen zu tun hat. Im zweiten Teil lernen wir eine Regression für Ergebnisse kennen, die nur ja oder nein sein können.

## Teil 1: Confounding

In dieser Studie wurde die Levodopa-Dosis jeder Person von ihrer behandelnden Neurologin oder ihrem behandelnden Neurologen festgelegt.

### Die Frage

Haben Personen mit einer höheren Levodopa-Dosis schlechtere motorische Symptome, und wenn ja, ist Levodopa schuld?

### Bevor du anfängst

Überlege, wie Neurologinnen und Neurologen entscheiden, wie viel Levodopa eine Person bekommt. Bei welchen Personen würdest du eine hohe Dosis erwarten?

### In JASP öffnen

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

### Was du dir ansehen sollst

- Ein Streudiagramm (mit Regressionsgerade und ihrem Konfidenzband) und eine einfache Regression von `updrs3_baseline` auf `levodopa_mg_day`. Was sagt die Steigung, wenn man sie für bare Münze nimmt?
- Korrelationen zwischen `levodopa_mg_day`, `disease_duration_years`, `hoehn_yahr` und `updrs3_baseline`.
- Berücksichtige nun den Schweregrad der Erkrankung: Sage `updrs3_baseline` zuerst allein aus Levodopa vorher und dann aus Levodopa zusammen mit `disease_duration_years` und `hoehn_yahr` (hierarchische Regression). Wie viel mehr erklärt das zweite Modell? Was passiert mit dem Levodopa-Koeffizienten und seinem Konfidenzintervall?
- Hängen die Prädiktoren im zweiten Modell so eng zusammen, dass sich ihre Effekte kaum trennen lassen? Wie kannst du das prüfen, und welche Werte würden dir Sorgen machen?

### Diskussion

- Was ist mit der Levodopa-Steigung passiert? Wie interpretierst du das?
- Ist die adjustierte Steigung signifikant? Was sagt dir das darüber, was Levodopa bei motorischen Symptomen bewirkt, und was sagt es dir nicht?
- Wird die Levodopa-Frage mit einem experimentellen oder einem korrelativen Design beantwortet? Was bedeutet das für deine Schlussfolgerung?
- Nenne eine Variable, die nicht in diesem Datensatz enthalten ist und die Levodopa-Schätzung dennoch konfundieren könnte.
- Wie würdest du eine Studie planen, um herauszufinden, was Levodopa wirklich mit den UPDRS-Werten macht? Ist dieser Datensatz diese Studie? Es ist schließlich eine randomisierte Studie.

## Teil 2: Ein Ja-Nein-Ergebnis

In Woche 2 haben wir gesehen, dass nicht alle zum Follow-up-Termin zurückgekommen sind.

### Die Frage

Können die Baseline-Werte einer Person vorhersagen, ob sie zum Follow-up wiederkommt?

### Was du dir ansehen sollst

- Sage `completed_followup` aus `phq9_baseline`, `gad7_baseline` und `updrs3_baseline` vorher (logistische Regression). Welche Prädiktoren hängen damit zusammen, ob jemand wiederkommt, und in welche Richtung?
- Zeichne die vorhergesagte Wahrscheinlichkeit der Rückkehr gegen den PHQ-9-Wert zu Baseline, mit ihrem Konfidenzband.

### Diskussion

- Warum funktioniert eine gewöhnliche lineare Regression bei einem Ja-Nein-Ergebnis nicht?
- Was bedeutet ein Odds Ratio unter 1 oder über 1? Welche Ergebniskategorie sagt JASP vorher, und woran erkennst du das?
- Wie viele Personen sind nicht wiedergekommen? Was bedeutet das dafür, wie sehr du diesen Schätzungen trauen kannst?
- Wie passt das zu dem, was du in Woche 2 gefunden hast?

## Wenn du früher fertig bist

Zurück zu Teil 1: Nimm nur `hoehn_yahr` oder nur `disease_duration_years` ins Modell auf. Was passiert jeweils mit der Levodopa-Steigung?
