# Lösungen: Woche 6: Confounding und logistische Regression

Datei: `cleaned/clinical_wide_by_session.csv` (*n* = 80 Personen; das logistische Modell nutzt *n* = 79, weil bei einer Person ein Baseline-Wert fehlt).

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

## Teil 1: Confounding

### Die Frage

1. > Haben Personen mit einer höheren Levodopa-Dosis schlechtere motorische Symptome, und wenn ja, ist Levodopa schuld?

   Ja, in dieser Stichprobe gehen höhere Dosen mit schlechteren Symptomen einher (+2,2 UPDRS-Punkte pro 100 mg, *p* < ,001). Aber Levodopa ist nicht schuld: Kränkere Personen bekommen mehr Levodopa, und sobald Krankheitsdauer und Hoehn und Yahr im Modell sind, kippt die Steigung auf -0,7 Punkte pro 100 mg und ist nicht mehr signifikant (*p* = ,18). Der rohe Zusammenhang spiegelt Confounding durch Indikation wider, und dieser Datensatz kann uns nicht sagen, was Levodopa selbst bewirkt.

### Bevor du anfängst

1. > Überlege, wie Neurologinnen und Neurologen entscheiden, wie viel Levodopa eine Person bekommt. Bei welchen Personen würdest du eine hohe Dosis erwarten?

   Neurologinnen und Neurologen erhöhen die Dosis, wenn sich die Symptome verschlechtern, daher sind die Personen mit hoher Dosis die kränkeren: längere Krankheitsdauer, höheres Hoehn-und-Yahr-Stadium, schwerere motorische Symptome. Der Schweregrad bestimmt also die Dosis (Confounding durch Indikation).

### Was du dir ansehen sollst

1. > Ein Streudiagramm (mit Regressionsgerade und ihrem Konfidenzband) und eine einfache Regression von `updrs3_baseline` auf `levodopa_mg_day`. Was sagt die Steigung, wenn man sie für bare Münze nimmt?

   - Diagramm: Die Punkte steigen von links nach rechts. Die Gerade steigt an und das Band ist recht schmal.
   - Einfache Regression: *b* = +0,022 UPDRS-Punkte pro mg (95%-Konfidenzintervall 0,012 bis 0,033), *p* < ,001, *R*² = ,20. Pro 100 mg sind das +2,2 Punkte.
   - Für bare Münze genommen: Mehr Levodopa geht mit schlechteren motorischen Symptomen einher, als würde Levodopa die Personen kränker machen.

2. > Korrelationen zwischen `levodopa_mg_day`, `disease_duration_years`, `hoehn_yahr` und `updrs3_baseline`.

   | | Levodopa | Dauer | H&Y | UPDRS Baseline |
   |---|---|---|---|---|
   | Levodopa | | ,68 | ,54 | ,45 |
   | Krankheitsdauer | | | ,56 | ,64 |
   | Hoehn und Yahr | | | | ,73 |

   Levodopa korreliert mit beiden Schweregradmaßen, und beide Schweregradmaße korrelieren mit dem UPDRS. Das ist das Muster eines Confounders.

3. > Berücksichtige nun den Schweregrad der Erkrankung: Sage `updrs3_baseline` zuerst allein aus Levodopa vorher und dann aus Levodopa zusammen mit `disease_duration_years` und `hoehn_yahr` (hierarchische Regression). Wie viel mehr erklärt das zweite Modell? Was passiert mit dem Levodopa-Koeffizienten und seinem Konfidenzintervall?

   | Modell | *b* Levodopa (pro mg) | 95%-Konfidenzintervall | *p* | β | *R*² |
   |---|---|---|---|---|---|
   | 1: Levodopa | +0,022 | 0,012 bis 0,033 | < ,001 | ,45 | ,20 |
   | 2: + Dauer + H&Y | -0,007 | -0,017 bis 0,003 | ,18 | -,14 | ,61 |

   - Wie viel mehr: *R*² steigt von ,20 auf ,61, die *R*²-Änderung beträgt also ,41 (*p* < ,001).
   - Levodopa-Koeffizient: Er ändert sich von +0,022 auf -0,007, das Vorzeichen kippt also. Pro 100 mg sagt Modell 1 +2,2 UPDRS-Punkte und Modell 2 -0,7.
   - Konfidenzintervall: Es schließt jetzt die 0 ein (-0,017 bis 0,003).
   - Modell 2 zeigt außerdem: Krankheitsdauer *b* = 0,98 Punkte pro Jahr (*p* < ,001), Hoehn und Yahr *b* = 8,36 Punkte pro Stadium (*p* < ,001).

4. > Hängen die Prädiktoren im zweiten Modell so eng zusammen, dass sich ihre Effekte kaum trennen lassen? Wie kannst du das prüfen, und welche Werte würden dir Sorgen machen?

   - So prüfst du das: Fordere in den Optionen der Regression den Varianzinflationsfaktor (VIF) für jeden Prädiktor an (Kollinearitätsdiagnose).
   - Werte: Levodopa 1,99, Krankheitsdauer 2,06, Hoehn und Yahr 1,56.
   - Was dir Sorgen machen würde: Faustregeln warnen bei einem VIF über 5 (oder über 10). Keiner unserer Werte liegt in der Nähe, Multikollinearität ist also nicht der Grund dafür, dass die adjustierte Levodopa-Steigung ungenau ist. Die Prädiktoren sind korreliert, aber nicht redundant.

### Diskussion

1. > Was ist mit der Levodopa-Steigung passiert? Wie interpretierst du das?

   Die Steigung ist von deutlich positiv zu leicht negativ geworden. Der Schweregrad verursacht sowohl eine höhere Levodopa-Dosis (die Entscheidung der Neurologin oder des Neurologen) als auch einen höheren UPDRS-Wert. Ohne Adjustierung dominiert dieser Pfad über den Schweregrad und lässt Levodopa schädlich aussehen. Sobald der Schweregrad konstant gehalten wird, verschwindet der positive Zusammenhang und das Vorzeichen kippt. Das ist Confounding durch Indikation.

2. > Ist die adjustierte Steigung signifikant? Was sagt dir das darüber, was Levodopa bei motorischen Symptomen bewirkt, und was sagt es dir nicht?

   Nein (*p* = ,18, Konfidenzintervall -0,017 bis 0,003). Levodopa und Schweregrad korrelieren, daher bleibt wenig unabhängige Variation in Levodopa, aus der sich der Effekt schätzen lässt. Nicht signifikant heißt nicht kein Effekt (Woche 5): Das Konfidenzintervall lässt sowohl einen hilfreichen Effekt als auch keinen Effekt zu. Außerdem kann es nicht zeigen, dass die adjustierte Steigung der kausale Effekt ist, denn die Adjustierung entfernt nur die Confounder, die wir gemessen haben.

3. > Wird die Levodopa-Frage mit einem experimentellen oder einem korrelativen Design beantwortet? Was bedeutet das für deine Schlussfolgerung?

   Korrelativ (beobachtend). Jede Neurologin und jeder Neurologe hat die Dosis selbst gewählt, niemand hat sie zufällig zugewiesen. Der Musikvergleich innerhalb derselben Studie ist experimentell, die Levodopa-Frage dagegen nicht. Jeder Levodopa-Effekt kann durch die Indikation konfundiert sein, deshalb können wir Zusammenhänge beschreiben, aber keine Aussage darüber treffen, was Levodopa bewirkt.

4. > Nenne eine Variable, die nicht in diesem Datensatz enthalten ist und die Levodopa-Schätzung dennoch konfundieren könnte.

   Beispiele: motorische Fluktuationen, Dyskinesie, andere Parkinson-Medikamente (Dopaminagonisten, MAO-B-Hemmer), Körpergewicht, Zeit seit der letzten Einnahme vor der Untersuchung (On- versus Off-Zustand). Jede davon ist in Ordnung, wenn begründet wird, wie sie sowohl die Dosis als auch den UPDRS-Wert beeinflusst.

5. > Wie würdest du eine Studie planen, um herauszufinden, was Levodopa wirklich mit den UPDRS-Werten macht? Ist dieser Datensatz diese Studie? Es ist schließlich eine randomisierte Studie.

   Personen zufällig verschiedenen Levodopa-Dosen zuweisen (am besten verblindet, mit einem Placebo- oder Festdosis-Arm) und den UPDRS zwischen den Gruppen vergleichen, sodass der Schweregrad per Design gleichmäßig auf die Dosen verteilt ist. Dieser Datensatz ist nicht diese Studie: Randomisiert wurde die Hörbedingung (die Musik), nicht Levodopa. Levodopa ist eine Beobachtungsvariable innerhalb eines Experiments.

## Teil 2: Ein Ja-Nein-Ergebnis

### Die Frage

1. > Können die Baseline-Werte einer Person vorhersagen, ob sie zum Follow-up wiederkommt?

   Teilweise. Der PHQ-9 zu Baseline sagt es vorher: Jeder zusätzliche Punkt multipliziert die Odds der Rückkehr mit 0,72 (*p* = ,03), stärker depressive Personen sind also seltener wiedergekommen. GAD-7 und UPDRS-III tragen nichts bei. Bei nur 8 Dropouts sind die Schätzungen ungenau.

### Was du dir ansehen sollst

1. > Sage `completed_followup` aus `phq9_baseline`, `gad7_baseline` und `updrs3_baseline` vorher (logistische Regression). Welche Prädiktoren hängen damit zusammen, ob jemand wiederkommt, und in welche Richtung?

   `completed_followup ~ phq9_baseline + gad7_baseline + updrs3_baseline` (*n* = 79, 8 Dropouts), modelliert wird die Wahrscheinlichkeit der Rückkehr (`yes`):

   | Prädiktor | Schätzer (Log-Odds) | Odds Ratio | *p* |
   |---|---|---|---|
   | PHQ-9 Baseline | -0,33 | 0,72 | ,03 |
   | GAD-7 Baseline | 0,00 | 1,00 | ,98 |
   | UPDRS-III Baseline | 0,02 | 1,02 | ,58 |

   Nur der PHQ-9 hängt damit zusammen, ob jemand wiederkommt, und die Richtung ist negativ. Jeder zusätzliche PHQ-9-Punkt multipliziert die Odds der Rückkehr mit 0,72 (etwa 28% niedrigere Odds). Stärker depressive Personen sind seltener wiedergekommen. Angst und motorischer Schweregrad zeigen keinen Zusammenhang, sobald die Depression im Modell ist.

2. > Zeichne die vorhergesagte Wahrscheinlichkeit der Rückkehr gegen den PHQ-9-Wert zu Baseline, mit ihrem Konfidenzband.

   - Richtung: eine S-förmige Kurve, die mit steigendem PHQ-9 fällt.
   - Niedriger PHQ-9: Die vorhergesagte Wahrscheinlichkeit der Rückkehr liegt nahe bei 1 (etwa ,99 bei einem PHQ-9 von 0 und ,93 bei 7, mit den anderen Prädiktoren auf ihren Mittelwerten).
   - Hoher PHQ-9: Sie sinkt auf etwa ,41 bei einem PHQ-9 von 16 (der höchste Wert in den Daten).
   - Band: schmal dort, wo die meisten Personen liegen (niedrige bis mittlere Werte), und sehr breit bei hohem PHQ-9, wo es nur wenige Personen gibt. Bei einem Modell nur mit PHQ-9 reicht das 95%-Band bei 16 von etwa ,11 bis ,83.

### Diskussion

1. > Warum funktioniert eine gewöhnliche lineare Regression bei einem Ja-Nein-Ergebnis nicht?

   - Eine Gerade kann Wahrscheinlichkeiten unter 0 oder über 1 vorhersagen. In unseren Daten sagt ein lineares Modell für das Ja-Nein-Ergebnis bei 12 von 79 Personen Werte über 1 vorher (bis zu 1,09).
   - Die Residuen können pro Vorhersage nur zwei Werte annehmen, sie sind also nicht normalverteilt und ihre Streuung ist über die Prädiktorwerte hinweg nicht gleich (Voraussetzungen der linearen Regression sind verletzt).
   - Der Zusammenhang zwischen einem Prädiktor und der Wahrscheinlichkeit ist S-förmig: Er flacht nahe 0 und 1 ab. Die logistische Regression modelliert die Log-Odds als Gerade, was eine S-förmige Kurve für die Wahrscheinlichkeit ergibt, die zwischen 0 und 1 bleibt.

2. > Was bedeutet ein Odds Ratio unter 1 oder über 1? Welche Ergebniskategorie sagt JASP vorher, und woran erkennst du das?

   Ein Odds Ratio unter 1 bedeutet, dass die Odds der Ergebniskategorie mit jeder Einheit des Prädiktors sinken, über 1, dass sie steigen (1 bedeutet keinen Zusammenhang). JASP vermerkt unter der Koeffiziententabelle, welche Stufe als 1 codiert ist (hier `yes`, also Wiederkommen). Würde JASP stattdessen `no` (Dropout) modellieren, kehrten sich alle Vorzeichen um: Das Odds Ratio für den PHQ-9 würde 1,39.

3. > Wie viele Personen sind nicht wiedergekommen? Was bedeutet das dafür, wie sehr du diesen Schätzungen trauen kannst?

   8 Personen sind nicht wiedergekommen (von 80, 72 kamen). Bei nur 8 Dropouts sind die Schätzungen ungenau: Das Odds Ratio für den PHQ-9 hat ein 95%-Konfidenzintervall von etwa 0,53 bis 0,98, und die Konfidenzintervalle für GAD-7 und UPDRS sind breit. Interpretiere die Ergebnisse vorsichtig und als explorativ.

4. > Wie passt das zu dem, was du in Woche 2 gefunden hast?

   Es passt zu Woche 2: Die Personen, die nicht wiedergekommen sind, hatten höhere PHQ-9-Werte zu Baseline (Mittelwert 10,0 bei den Dropouts gegenüber 6,5 bei den Personen, die bis zum Ende dabei waren). Die logistische Regression zeigt, dass die Depression, nicht Angst oder motorischer Schweregrad, diesen Zusammenhang trägt.

## Wenn du früher fertig bist

1. > Zurück zu Teil 1: Nimm nur `hoehn_yahr` oder nur `disease_duration_years` ins Modell auf. Was passiert jeweils mit der Levodopa-Steigung?

   Levodopa + nur H&Y: *b* = +0,004 (*p* = ,39). Levodopa + nur Krankheitsdauer: *b* = +0,0015 (*p* = ,81). Jede der beiden Ergänzungen beseitigt den positiven Zusammenhang, aber beide werden gebraucht, damit das negative Vorzeichen sichtbar wird.
