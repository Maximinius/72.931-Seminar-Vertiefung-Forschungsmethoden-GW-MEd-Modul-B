# Lösungen: Woche 5: Regression

Daten: `cleaned/clinical_wide_by_session.csv` (*n* = 79) und `as_collected/clinical_wide_by_session.csv` (*n* = 80), beide in `pd-music-crossover/derivatives/jasp-ready/`.

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

## Die Frage

1. > Verändert sich die TMT-B-Zeit mit dem Alter, wenn man Personen mit demselben Wert im kognitiven Screening (MoCA) vergleicht? Wenn ja, um wie viel pro Jahr?

   Ja. Bei gleichem MoCA-Wert geht jedes zusätzliche Lebensjahr mit etwa 1,5 s mehr bei TMT-B einher (*b* = 1,46, 95%-Konfidenzintervall 0,51 bis 2,41, *p* = ,003, Daten `cleaned`). Das ist weniger als die 2,5 s pro Jahr ohne MoCA, weil ein Teil des Alterseffekts über niedrigere MoCA-Werte bei älteren Personen läuft. In den Daten `as_collected` drückt ein falsches Alter (sub-001, Alter 7) die Steigung auf 0,94, deshalb ist die Datenprüfung wichtig.

## Bevor du anfängst

1. > Der TMT-B ist ein Zeittest: Die Teilnehmenden verbinden abwechselnd Zahlen und Buchstaben, und die Zeit in Sekunden wird erfasst. Wie sieht die Verteilung einer solchen Zeit deiner Erwartung nach aus?

   Rechtsschief. Eine Zeit kann nicht unter null liegen, und es gibt eine Untergrenze dessen, was für Menschen möglich ist (hier etwa 50 s), aber einige langsame Personen können deutlich länger brauchen, sodass ein langer Schwanz nach rechts entsteht. In den `cleaned`-Daten liegt der Mittelwert bei 110,7 s, das Minimum bei 51,7 s und das Maximum bei 217,8 s. Eine Normalverteilung wäre symmetrisch und nach beiden Seiten unbegrenzt, daher beschreibt sie eine Zeit schlecht.

## Was du dir ansehen sollst

1. > Ist `tmt_b_baseline` normalverteilt? Wie kannst du das prüfen?

   Nein, die Verteilung ist rechtsschief (`cleaned`, *n* = 79).
   - Histogramm: ein langer Schwanz nach rechts.
   - Q-Q-Diagramm: Die Punkte biegen am oberen Ende nach oben von der Linie weg.
   - *Descriptives* (Deskriptive Statistik): Schiefe 0,69.
   - Shapiro-Wilk: *W* = ,95, *p* = ,006, die Normalverteilung wird also verworfen.
   - Nach einer Log-Transformation beträgt die Schiefe -0,05 und der Shapiro-Wilk-*p*-Wert ,32 (siehe Aufgabe 8).

2. > Korreliere `age` mit `tmt_b_baseline`. Rechne dann eine einfache lineare Regression von `tmt_b_baseline` auf `age`. Notiere die Steigung und *R*². Plotte TMT-B gegen das Alter, mit der Regressionsgeraden und ihrem Konfidenzband.

   - Korrelation: *r* = ,52 (*p* < ,001).
   - Einfache Regression (`cleaned`): TMT-B = -59,6 + 2,52 x Alter. Die Alterssteigung beträgt 2,52 s pro Jahr, 95%-Konfidenzintervall 1,58 bis 3,47, *p* < ,001. *R*² = ,27. Der Achsenabschnitt (-59,6, 95%-Konfidenzintervall -123,8 bis 4,6) hat keine echte Bedeutung, weil niemand 0 Jahre alt ist.
   - Diagramm: eine positive, ziemlich lockere Punktwolke mit ansteigender Linie. Das Konfidenzband ist beim mittleren Alter am schmalsten (etwa 67,5 Jahre, vorhergesagt 110,6 s, Band 103,2 bis 118,1) und wird zu den Rändern hin breiter (Alter 55: 79,1 s, Band 65,1 bis 93,1; Alter 80: 142,2 s, Band 128,2 bis 156,1). Das Band gilt für die Linie (die durchschnittliche Person dieses Alters), nicht für einzelne Personen, daher liegen die meisten Punkte außerhalb.

3. > Nimm dann `moca_total` hinzu. Was passiert mit der Alterssteigung?

   Die Alterssteigung sinkt von 2,52 auf 1,46 s pro Jahr (etwa 42% kleiner), bleibt aber signifikant (*p* = ,003). *R*² steigt von ,27 auf ,43.

4. > Sieh dir die Koeffizienten mit ihren Konfidenzintervallen, die standardisierten Koeffizienten und *R*² an.

   `cleaned`, *n* = 79:

   | Modell | *b* Alter (s/Jahr) [95% CI] | *p* | *b* MoCA (s/Punkt) [95% CI] | *p* | *R*² |
   |---|---|---|---|---|---|
   | `tmt_b_baseline ~ age` | 2,52 [1,58; 3,47] | < ,001 | | | ,27 |
   | `tmt_b_baseline ~ age + moca_total` | 1,46 [0,51; 2,41] | ,003 | -8,67 [-12,33; -5,01] | < ,001 | ,43 (korr. ,42) |

   *Anmerkung.* CI = Konfidenzintervall.

   - Gesamtmodell: *F*(2, 76) = 29,2, *p* < ,001. Konstante 239,1 (95%-Konfidenzintervall 100,8 bis 377,4).
   - Standardisierte Koeffizienten: Alter ,30, MoCA -,46.
   - Korrelationen: Alter mit TMT-B ,52, MoCA mit TMT-B -,60, Alter mit MoCA -,47. Ältere Personen haben tendenziell niedrigere MoCA-Werte, deshalb schrumpft die Alterssteigung, wenn MoCA hinzukommt.

5. > Schreibe die Regressionsgleichung des Modells mit Alter und MoCA auf. Berechne damit die vorhergesagte TMT-B-Zeit für eine 60-jährige und für eine 80-jährige Person, jeweils mit einem MoCA von 26.

   - Gleichung: TMT-B = 239,1 + 1,46 x Alter - 8,67 x MoCA.
   - Alter 60, MoCA 26: 239,1 + 1,46 x 60 - 8,67 x 26 = etwa 101 s.
   - Alter 80, MoCA 26: etwa 130 s.
   - Zwanzig Jahre Alter bringen bei gleichem MoCA etwa 29 s mehr.

6. > Passt das Modell für alle Personen gleich gut? Hat eine einzelne Person einen großen Einfluss auf das Ergebnis? Woran erkennst du das?

   `cleaned`, Modell mit zwei Prädiktoren:
   - Passung über die Personen: nicht ganz gleich. Die Residuen sind ungefähr normalverteilt (Shapiro-Wilk *p* = ,24), aber ihre Streuung wächst mit dem vorhergesagten Wert: Langsamere Personen werden weniger genau vorhergesagt als schnellere (Residuen-*SD* etwa 27 s in der schnelleren Hälfte der Vorhersagen, 31 s in der langsameren Hälfte; Breusch-Pagan *p* = ,011). Im Diagramm der Residuen gegen die vorhergesagten Werte siehst du eine leichte Trichterform. Bei zwei Personen liegen die studentisierten Residuen über 2: sub-012 (2,39, TMT-B 167 s) und sub-045 (2,28, TMT-B 218 s). Beide waren viel langsamer, als das Modell vorhersagt.
   - Einfluss: nein. Die größte Cook-Distanz beträgt 0,21 (sub-045, Alter 68, MoCA 21, TMT-B 217,8 s). Sechs Personen liegen über der groben Grenze 4/*n* = ,05, aber alle weit unter 1. Der größte Hebelwert (Leverage) beträgt ,11, also hat niemand eine ungewöhnliche Kombination aus Alter und MoCA.
   - Woran du es erkennst: Streudiagramm und Diagramm der Residuen gegen die vorhergesagten Werte (Form und Ausreißer), studentisierte Residuen (große Überraschungen beim Ergebnis), Hebelwert (ungewöhnliche Werte der Prädiktoren) und Cook-Distanz (verbindet beides: wie stark sich die Koeffizienten ändern, wenn die Person entfernt wird).

7. > Rechne nun dasselbe Modell mit zwei Prädiktoren mit der Version `as_collected` der Tabelle. Vergleiche die Alterssteigung, ihren *p*-Wert und *R*².

   `as_collected`, *n* = 80:

   | Modell | *b* Alter [95% CI] | *p* | *b* MoCA [95% CI] | *p* | *R*² |
   |---|---|---|---|---|---|
   | `tmt_b_baseline ~ age` | 1,55 [0,80; 2,31] | < ,001 | | | ,18 |
   | `tmt_b_baseline ~ age + moca_total` | 0,94 [0,27; 1,62] | ,007 | -9,72 [-13,14; -6,30] | < ,001 | ,42 (korr. ,40) |

   *Anmerkung.* CI = Konfidenzintervall.

   `cleaned` im Vergleich zu `as_collected`:

   | | `cleaned` (*n* = 79) | `as_collected` (*n* = 80) |
   |---|---|---|
   | Alterssteigung, einfaches Modell | 2,52 | 1,55 |
   | *R*², einfaches Modell | ,27 | ,18 |
   | Alterssteigung mit MoCA | 1,46 | 0,94 |
   | *p* der Alterssteigung mit MoCA | ,003 | ,007 |
   | *R*², Modell mit zwei Prädiktoren | ,43 | ,42 |
   | Korrelation Alter mit TMT-B | ,52 | ,42 |

   - Die Alterssteigung sinkt um etwa ein Drittel (1,46 auf 0,94), und ihr *p*-Wert wird größer, bleibt aber unter ,05.
   - *R*² fällt im einfachen Modell deutlich (,27 auf ,18), ändert sich im Modell mit zwei Prädiktoren aber kaum (,43 auf ,42).
   - Die Ursache ist sub-001 (Alter 7, MoCA 25, TMT-B 97 s). Die größte Cook-Distanz in `as_collected` beträgt 0,79 (sub-001) im Modell mit zwei Prädiktoren und 3,33 im einfachen Modell. In den `cleaned`-Daten ist die größte 0,21. Der größte Hebelwert beträgt ,51 (`cleaned`: ,11).

8. > Wenn `tmt_b_baseline` nicht normalverteilt ist: Was könntest du dagegen tun? Probiere es aus und rechne das Modell mit zwei Prädiktoren erneut. Was verändert sich?

   Transformieren, am häufigsten mit dem natürlichen Logarithmus (`log(tmt_b_baseline)`, in JASP eine berechnete Spalte). Weitere Möglichkeiten sind die Quadratwurzel, ein rangbasiertes Verfahren oder ein Modell, das keine Normalverteilung annimmt.
   - Verteilung nach Log-Transformation (`cleaned`): Schiefe -0,05, Shapiro-Wilk *p* = ,32. Das Histogramm ist nun ungefähr symmetrisch.
   - Modell `log(TMT-B) ~ age + MoCA` (`cleaned`): *b* (Alter) = 0,014 (95%-Konfidenzintervall 0,006 bis 0,023, *p* = ,001), *b* (MoCA) = -0,075 (95%-Konfidenzintervall -0,108 bis -0,043, *p* < ,001), Konstante 5,65, *R*² = ,44 (korrigiert ,43).
   - Was sich verändert: Die Steigungen liegen jetzt auf der Log-Skala. Die *p*-Werte und *R*² bewegen sich kaum. Der Breusch-Pagan-Test zeigt keine ungleiche Streuung mehr an (*p* = ,78 gegenüber ,011 beim Modell mit den Rohwerten).
   - Die Residuen des Modells mit den Rohwerten waren für die Normalverteilung schon akzeptabel (Shapiro-Wilk *p* = ,24), die Schlussfolgerungen ändern sich also nicht. Die Transformation sorgt vor allem dafür, dass sich die Variable selbst und die Streuung der Residuen besser verhalten.

## Diskussion

1. > Was sagt dir die Korrelation zwischen Alter und TMT-B, und was sagt dir die Regression? Mit welcher kannst du den Wert einer Person vorhersagen?

   *r* = ,52 zwischen Alter und TMT-B. Die Korrelation ist symmetrisch und einheitenfrei: Sie sagt, wie stark die beiden zusammengehen. Die Regression hat eine Richtung (das Alter sagt TMT-B vorher) und liefert eine Steigung in Sekunden pro Jahr. Die Regression erlaubt es, den Wert einer Person vorherzusagen, mit der Gleichung TMT-B = -59,6 + 2,52 x Alter.

2. > Was bedeutet die Alterssteigung im Modell mit MoCA in einfachen Worten? Wie unterscheidet sie sich von der Steigung ohne MoCA?

   Mit MoCA im Modell: Zwei Personen mit demselben MoCA-Wert, die sich um ein Lebensjahr im Alter unterscheiden, unterscheiden sich bei TMT-B im Mittel um 1,5 s. Ohne MoCA enthält die Alterssteigung (2,5 s) auch den Teil des Alterseffekts, der über niedrigere MoCA-Werte bei älteren Personen läuft (Alter und MoCA korrelieren mit -,47).

3. > Was bedeutet *R*² in einfachen Worten?

   Der Anteil der Unterschiede zwischen den Personen bei TMT-B, den das Modell erklärt. *R*² = ,43 bedeutet, dass Alter und MoCA zusammen 43% der Unterschiede bei TMT-B erklären. Die anderen 57% gehen auf Dinge zurück, die nicht im Modell stehen (Bildung, Medikation, Motivation, Tagesform und so weiter). Es sagt nicht, dass die Prädiktoren die Unterschiede verursachen, und es heißt nicht, dass jede einzelne Vorhersage zu 43% genau ist. Nur mit Alter: ,27 (27%).

4. > Welcher Prädiktor ist stärker, Alter oder MoCA? Wie kannst du sie vergleichen, wenn sie in unterschiedlichen Einheiten gemessen werden?

   MoCA ist stärker. Standardisierte Koeffizienten: Alter ,30, MoCA -,46. Die rohen Koeffizienten lassen sich nicht vergleichen, weil ein Jahr und ein MoCA-Punkt unterschiedliche Einheiten sind. Das Standardisieren bringt beide auf Standardabweichungen: Eine *SD* mehr MoCA geht mit 0,46 *SD* weniger TMT-B-Zeit einher, eine *SD* mehr Alter mit 0,30 *SD* mehr.

5. > Was hast du mit der Verteilung von TMT-B gemacht, warum hilft das, und wie verändert es die Bedeutung der Alterssteigung?

   Ich habe sie log-transformiert (`cleaned`-Daten). Das hilft, weil TMT-B rechtsschief ist und Zeiten sich multiplikativ verhalten (eine langsame Person ist um einen Prozentsatz langsam, nicht um eine feste Zahl von Sekunden). Der Logarithmus macht die Variable symmetrisch und die Streuung der Residuen gleichmäßiger. Die Alterssteigung bedeutet jetzt eine prozentuale Veränderung statt Sekunden: *b* (Alter) = 0,014 heißt etwa 1,4% langsamer pro Jahr (95%-Konfidenzintervall etwa 0,6% bis 2,3%). *b* (MoCA) = -0,075 heißt etwa 7% schneller pro MoCA-Punkt (95%-Konfidenzintervall etwa 4% bis 10%). *R*² = ,44.

6. > Vergleiche *R*² und die Alterssteigung zwischen `cleaned` und `as_collected`. Was hat sich verändert? Wie interpretierst du das?

   Siehe die Vergleichstabelle in Aufgabe 7 unter "Was du dir ansehen sollst". Die Alterssteigung mit MoCA fällt von 1,46 auf 0,94 (etwa um ein Drittel). *R*² fällt im einfachen Modell (,27 auf ,18) und bleibt im Modell mit zwei Prädiktoren fast unverändert (,43 gegenüber ,42).
   Ein einzelner Fall kann eine Gerade drehen, ohne die insgesamt erklärte Varianz zu verändern: sub-001 liegt bei einem extremen Wert des Prädiktors (hoher Hebelwert) mit einem gewöhnlichen Ergebnis und zieht die Steigung deshalb Richtung flach. Die Schlussfolgerung "Das Alter spielt eine Rolle" würde bestehen bleiben, aber die Größe des Effekts würde unterschätzt.

7. > Falls du eine einflussreiche Person gefunden hast: Wäre sie dir allein an den Regressionsergebnissen aufgefallen? Wodurch hätte man sie sonst entdecken können?

   Nein. Die Ausgabe für `as_collected` sieht weiterhin unauffällig aus: signifikante Steigungen (Alter *p* = ,007), *R*² = ,42. Das Residuum von sub-001 ist nicht einmal besonders groß (das größte studentisierte Residuum in `as_collected` beträgt 2,2), daher würde auch eine Residuenprüfung allein sie nicht entdecken. Was sie entdeckt: Cook-Distanz und Hebelwert, ein Streudiagramm von TMT-B gegen das Alter und vor allem das Minimum in *Descriptives* aus Woche 1 (ein Alter von 7 in einer klinischen Stichprobe ist unmöglich).

## Wenn du früher fertig bist

1. > Was ist Regression zur Mitte? Wo könnte sie in einer Studie mit Baseline-Messungen auftreten?

   Wenn eine Messung etwas Zufall enthält (Messfehler, ein guter oder schlechter Tag), erreichen Personen, die wegen eines extremen Werts ausgewählt wurden, bei einer erneuten Messung im Mittel weniger extreme Werte, auch wenn sich real nichts verändert hat. Eine Person mit einer sehr langsamen TMT-B-Zeit zu Baseline war wahrscheinlich zum Teil durch Pech an diesem Tag langsam, deshalb wird sie beim Follow-up tendenziell schneller sein. In einer Studie zeigt sich das, wenn Personen wegen eines hohen (schlechten) Baseline-Werts aufgenommen oder eingeteilt werden oder wenn die Veränderung gegenüber Baseline analysiert wird: Die Verbesserung sieht dann wie ein Behandlungseffekt aus, aber ein Teil davon ist nur Regression zur Mitte. Eine Kontrollgruppe, Randomisierung und die Adjustierung für den Baseline-Wert (als Kovariate) schützen davor.
