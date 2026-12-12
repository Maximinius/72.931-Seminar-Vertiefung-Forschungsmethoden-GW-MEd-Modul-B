# Woche 5: Regression

Diese Woche versuchen wir vorherzusagen, wie lange die Teilnehmenden für den Trail Making Test brauchen.

## Die Frage

Verändert sich die TMT-B-Zeit mit dem Alter, wenn man Personen mit demselben Wert im kognitiven Screening (MoCA) vergleicht? Wenn ja, um wie viel pro Jahr?

## Bevor du anfängst

Der TMT-B ist ein Zeittest: Die Teilnehmenden verbinden abwechselnd Zahlen und Buchstaben, und die Zeit in Sekunden wird erfasst. Wie sieht die Verteilung einer solchen Zeit deiner Erwartung nach aus?

## In JASP öffnen

- `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`
- später: `pd-music-crossover/derivatives/jasp-ready/as_collected/clinical_wide_by_session.csv`

## Was du dir ansehen sollst

- Ist `tmt_b_baseline` normalverteilt? Wie kannst du das prüfen?
- Korreliere `age` mit `tmt_b_baseline`. Rechne dann eine einfache lineare Regression von `tmt_b_baseline` auf `age`. Notiere die Steigung und *R*². Plotte TMT-B gegen das Alter, mit der Regressionsgeraden und ihrem Konfidenzband.
- Nimm dann `moca_total` hinzu. Was passiert mit der Alterssteigung?
- Sieh dir die Koeffizienten mit ihren Konfidenzintervallen, die standardisierten Koeffizienten und *R*² an.
- Schreibe die Regressionsgleichung des Modells mit Alter und MoCA auf. Berechne damit die vorhergesagte TMT-B-Zeit für eine 60-jährige und für eine 80-jährige Person, jeweils mit einem MoCA von 26.
- Passt das Modell für alle Personen gleich gut? Hat eine einzelne Person einen großen Einfluss auf das Ergebnis? Woran erkennst du das?
- Rechne nun dasselbe Modell mit zwei Prädiktoren mit der Version `as_collected` der Tabelle. Vergleiche die Alterssteigung, ihren *p*-Wert und *R*².
- Wenn `tmt_b_baseline` nicht normalverteilt ist: Was könntest du dagegen tun? Probiere es aus und rechne das Modell mit zwei Prädiktoren erneut. Was verändert sich?

## Diskussion

- Was sagt dir die Korrelation zwischen Alter und TMT-B, und was sagt dir die Regression? Mit welcher kannst du den Wert einer Person vorhersagen?
- Was bedeutet die Alterssteigung im Modell mit MoCA in einfachen Worten? Wie unterscheidet sie sich von der Steigung ohne MoCA?
- Was bedeutet *R*² in einfachen Worten?
- Welcher Prädiktor ist stärker, Alter oder MoCA? Wie kannst du sie vergleichen, wenn sie in unterschiedlichen Einheiten gemessen werden?
- Was hast du mit der Verteilung von TMT-B gemacht, warum hilft das, und wie verändert es die Bedeutung der Alterssteigung?
- Vergleiche *R*² und die Alterssteigung zwischen `cleaned` und `as_collected`. Was hat sich verändert? Wie interpretierst du das?
- Falls du eine einflussreiche Person gefunden hast: Wäre sie dir allein an den Regressionsergebnissen aufgefallen? Wodurch hätte man sie sonst entdecken können?

## Wenn du früher fertig bist

Was ist Regression zur Mitte? Wo könnte sie in einer Studie mit Baseline-Messungen auftreten?
