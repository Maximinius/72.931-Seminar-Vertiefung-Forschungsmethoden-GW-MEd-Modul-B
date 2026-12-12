# Lösungen: Woche 3: Korrelation

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

Daten: `cleaned/clinical_wide_by_session.csv` (Hauptteil) und `cleaned/tapping_wide_by_session.csv` (Erweiterung). Alle Korrelationen verwenden paarweisen Fallausschluss, wie in JASP.

## Die Frage

1. > Schlafen Personen mit mehr nichtmotorischen Symptomen weniger?

   Ja, ein wenig. Alle Korrelationen der einzelnen Nächte sind negativ (-,17 bis -,39), und der zuverlässigere Mittelwert der ersten drei Nächte ergibt *r* = -,30 (*p* = ,007, *n* = 79), einen mittleren Zusammenhang. Einzelne Nächte sind verrauscht, daher unterschätzen sie den Zusammenhang und schwanken von Nacht zu Nacht. Das ist eine Korrelation. Sie zeigt, dass beides zusammen auftritt, nicht dass das eine das andere verursacht.

## Bevor du anfängst

1. > Der Schlaf wurde bei jedem Besuch erfragt: „Wie viele Stunden hast du letzte Nacht geschlafen?“ Wie gut, glaubst du, zeigt eine einzelne Nacht, wie jemand üblicherweise schläft? Denk an deine eigene letzte Woche.

   Nicht sehr gut. Der Schlaf schwankt von Nacht zu Nacht (ein später Abend, eine laute Nacht, eine schlechte Nacht vor einem Termin), daher ist eine Nacht eine verrauschte Stichprobe des üblichen Schlafs einer Person. Die meisten Studierenden werden feststellen, dass ihre eigene Woche um eine Stunde oder mehr schwankt. Sieben Nächte würden viel mehr aussagen als eine. Das führt zur Idee der Reliabilität: Ein Maß, das überwiegend aus Rauschen besteht, kann mit nichts stark korrelieren.

## In JASP öffnen

1. > Schlage `nmsquest_total` und die vier `sleep_`-Spalten in `data_dictionary.csv` nach.

   - `nmsquest_total`: Gesamtzahl der nichtmotorischen Symptome im NMS-Quest zu Baseline (höher = mehr Symptome).
   - `sleep_baseline`, `sleep_period1`, `sleep_period2`, `sleep_followup`: geschlafene Stunden in der Nacht vor jedem der vier Besuche.

## Was du dir ansehen sollst

1. > Korreliert `nmsquest_total` mit dem Schlaf? Korreliere es mit jeder der vier Schlafnächte einzeln. Sieh dir die Streudiagramme mit Regressionsgerade und Konfidenzband an, nicht nur die Zahlen.

   Die Korrelationen sind alle negativ (mehr Symptome, weniger Schlaf), aber nur eine Nacht ist eindeutig signifikant:

   | Schlafnacht | Pearson *r* | *p* | *n* | Spearman-Rho |
   |---|---|---|---|---|
   | Baseline-Nacht | -,17 | ,14 | 80 | -,12 |
   | Nacht von Periode 1 | -,17 | ,14 | 79 | -,16 |
   | Nacht von Periode 2 | -,39 | < ,001 | 80 | -,35 |
   | Follow-up-Nacht | -,17 | ,15 | 72 | -,15 |

   Die Streudiagramme sollten für Baseline, Periode 1 und Follow-up eine schwache, abfallende Gerade zeigen, mit einem breiten Konfidenzband, das auch eine waagerechte Linie noch enthalten könnte. Periode 2 zeigt eine deutlichere abfallende Gerade mit einem schmaleren Band. Die Zahlen allein verbergen, wie stark die Punkte streuen.

2. > Korrelieren die vier Schlafnächte miteinander? Wie stark?

   Ja, mittelstark. Alle sechs Paare sind positiv und signifikant (*n* = 71 bis 80):

   | Paar | Pearson *r* | *n* |
   |---|---|---|
   | Baseline mit Periode 1 | ,34 | 79 |
   | Baseline mit Periode 2 | ,39 | 80 |
   | Baseline mit Follow-up | ,51 | 72 |
   | Periode 1 mit Periode 2 | ,51 | 79 |
   | Periode 1 mit Follow-up | ,43 | 71 |
   | Periode 2 mit Follow-up | ,59 | 72 |

   Der Mittelwert der sechs Korrelationen liegt bei etwa ,46. Eine Nacht teilt daher nur etwa 20 Prozent ihrer Varianz mit einer anderen Nacht (,46 zum Quadrat ist etwa ,21).

3. > Berechne, wenn du kannst, für jede Person den Mittelwert der ersten drei Nächte. Korreliert er mit `nmsquest_total`? Warum nur die ersten drei Nächte?

   - Korrelation: ja. Mittelwert der ersten drei Nächte mit `nmsquest_total`: *r* = -,30, *p* = ,007, *n* = 79, Spearman-Rho = -,26. Das ist stärker als zwei der drei einzelnen Nächte, aus denen er besteht (-,17 und -,17), und schwächer als die zufällig günstige Nacht von Periode 2 (-,39).
   - Warum nur drei Nächte: In der Follow-up-Nacht fehlen die meisten Werte. Personen mit einem Schlafwert pro Nacht (von 80): Baseline 80, Periode 1 79, Periode 2 80, Follow-up 72, also fehlt Follow-up bei 8 Personen. Ein Mittelwert über alle vier Nächte, geschrieben als `(a + b + c + d) / 4`, fehlt immer dann, wenn irgendeine Nacht fehlt, und sinkt daher auf *n* = 71 Personen (*r* = -,27, *p* = ,02, Rho = -,25). Die ersten drei Nächte behalten *n* = 79, wir verlieren also nur eine Person, und die Stichprobe bleibt fast dieselbe wie bei den einzelnen Nächten.

4. > Korrelieren `phq9_baseline`, `gad7_baseline` und `nmsquest_total` miteinander?

   | Paar | Pearson *r* | *p* | *n* |
   |---|---|---|---|
   | PHQ-9 mit GAD-7 | ,56 | < ,001 | 79 |
   | NMS-Quest mit PHQ-9 | ,42 | < ,001 | 79 |
   | NMS-Quest mit GAD-7 | ,12 | ,29 | 80 |

   Eine Person (sub-041) hat in `cleaned` keinen PHQ-9-Wert, daher haben die PHQ-9-Paare *n* = 79.

5. > Vergleiche Pearsons *r*, Spearmans Rho und Kendalls Tau. Unterscheiden sie sich?

   Sie erzählen dieselbe Geschichte, aber die Größen unterscheiden sich. Pearsons *r* ist am größten, dann Spearmans Rho, dann Kendalls Tau (im Betrag per Konstruktion kleiner). Die Schlussfolgerungen (welche Korrelationen signifikant sind) ändern sich nicht.

   | Paar | Pearson *r* | Spearman-Rho | Kendall-Tau |
   |---|---|---|---|
   | NMS-Quest und Schlaf, Baseline-Nacht | -,17 | -,12 | -,09 |
   | NMS-Quest und Schlaf, Nacht von Periode 1 | -,17 | -,16 | -,11 |
   | NMS-Quest und Schlaf, Nacht von Periode 2 | -,39 | -,35 | -,26 |
   | NMS-Quest und Schlaf, Follow-up-Nacht | -,17 | -,15 | -,10 |
   | NMS-Quest und Mittelwert der ersten drei Nächte | -,30 | -,26 | -,18 |
   | PHQ-9 und GAD-7 | ,56 | ,57 | ,42 |
   | NMS-Quest und PHQ-9 | ,42 | ,42 | ,30 |
   | NMS-Quest und GAD-7 | ,12 | ,10 | ,07 |

   Beachte, dass die Schlafkorrelationen für Baseline, Periode 1 und Follow-up mit keinem der drei Koeffizienten signifikant sind. Die Fragebogenkorrelationen sind für *r* und Rho fast identisch.

## Diskussion

1. > Wie interpretierst du die vier Korrelationen der einzelnen Nächte? Sind sie in jeder Nacht gleich?

   - Richtung: Alle vier sind negativ, Personen mit mehr nichtmotorischen Symptomen berichten also tendenziell weniger Schlaf.
   - Größe: Nicht in jeder Nacht gleich. Baseline, Periode 1 und Follow-up sind klein (etwa -,17) und nicht signifikant. Periode 2 ist mittelgroß (-,39) und signifikant.
   - Interpretation: Der wahre Zusammenhang ist in jeder Nacht derselbe, die Unterschiede sind also überwiegend Rauschen. Jede Nacht ist eine verrauschte Stichprobe des gewöhnlichen Schlafs, und Periode 2 war zufällig in die günstige Richtung verrauscht. Wer nur diese Nacht betrachtet, würde ein signifikantes Ergebnis berichten und übersehen, dass die anderen Nächte es nicht sind. Das ist ein Forking Path (eine Gabelung im Analyseweg).

2. > Was sagen die Korrelationen zwischen den Schlafnächten darüber aus, wie gut eine einzelne Nacht den üblichen Schlaf einer Person misst?

   Die Nächte korrelieren nur mit etwa ,34 bis ,59 (Mittelwert etwa ,46). Wäre eine Nacht ein gutes Maß für den üblichen Schlaf, würden die Nächte nahe 1 korrelieren. Eine einzelne Nacht ist also ein eher wenig reliables Maß für den üblichen Schlaf: Etwa die Hälfte dessen, was sie misst, ist Rauschen von Nacht zu Nacht. Das ist die Reliabilität einer einzelnen Nacht.

3. > Wie interpretierst du das Ergebnis für den Mittelwert mehrerer Nächte im Vergleich zu den einzelnen Nächten?

   Der Mittelwert aus drei Nächten (*r* = -,30, *p* = ,007) ist stärker als die typische einzelne Nacht (-,17) und hängt nicht von einer einzigen günstigen Nacht ab. Das Mitteln hebt einen Teil des zufälligen Rauschens auf, daher ist der Mittelwert reliabler und zeigt mehr vom wahren Zusammenhang. Er ist außerdem weniger extrem als die beste einzelne Nacht (-,39), die zum Teil Zufall war. Also: ein reliableres Maß und eine ehrlichere Schätzung.

4. > Wie interpretierst du das Korrelationsmuster zwischen Depression, Angst und nichtmotorischen Symptomen?

   Nichtmotorische Symptome gehen mit Depression einher (*r* = ,42), aber nicht eindeutig mit Angst (*r* = ,12, *p* = ,29). Depression und Angst korrelieren miteinander (*r* = ,56). Ein Teil des Zusammenhangs zwischen NMS und Depression ist gemeinsamer Inhalt (Erschöpfung, Schlaf und Antriebslosigkeit kommen in beiden Fragebögen vor). PHQ-9 und GAD-7 korrelieren, weil sie einen gemeinsamen Faktor allgemeiner Belastung teilen. Eine Korrelationsmatrix zeigt nur den Zusammenhang, nicht den Grund dafür.

5. > Wann würdest du Spearmans Rho oder Kendalls Tau statt Pearsons *r* wählen? Welche Art von Variablen braucht jedes dieser Maße?

   - Pearsons *r* braucht metrische Variablen (intervall- oder verhältnisskaliert) und einen ungefähr linearen Zusammenhang. Es reagiert empfindlich auf Ausreißer und schiefe Daten.
   - Spearmans Rho und Kendalls Tau verwenden Ränge. Wähle sie bei ordinalen Variablen, schiefen Verteilungen, Ausreißern oder einem monotonen, aber nicht linearen Zusammenhang.
   - Kendalls Tau kommt besser mit kleinen Stichproben und vielen Bindungen (gleichen Werten) zurecht, wie bei Fragebogenwerten. Seine Werte sind immer kleiner als Rho. Das ist eine Eigenschaft der Berechnung und kein schwächerer Zusammenhang, daher lassen sich Tau und Rho nicht direkt vergleichen.

6. > Wird die Frage dieser Woche mit einem korrelativen oder einem experimentellen Design beantwortet? Was kannst du über Ursache und Wirkung schließen, und was nicht?

   Korrelativ: Nichts wurde manipuliert, wir haben nur beide Variablen gemessen. Wir können schließen, dass nichtmotorische Symptome und Schlaf zusammenhängen (mehr Symptome, weniger berichteter Schlaf). Wir können nicht schließen, dass nichtmotorische Symptome kürzeren Schlaf verursachen, dass kurzer Schlaf mehr Symptome verursacht oder dass eine dritte Variable wie die Krankheitsschwere beides antreibt.

## Wenn du früher fertig bist

1. > Eine Kollegin oder ein Kollege hat nur die Baseline-Nacht benutzt, um die Frage dieser Woche zu beantworten. Was würdest du ihr oder ihm sagen?

   Eine Nacht ist ein schwaches Maß für den gewöhnlichen Schlaf: In dieser Stichprobe korrelieren die Nächte nur mit ,34 bis ,59 miteinander. Die Baseline-Nacht ergibt *r* = -,17, *p* = ,14, was nach „kein Zusammenhang“ aussieht. Dieses Nullergebnis kann durch die Unreliabilität abgeschwächt sein und muss nicht bedeuten, dass es keinen Zusammenhang gibt. Ich würde ihr oder ihm raten, mehrere Nächte zu mitteln oder eine korrigierte Schätzung zu berichten, bevor sie oder er schließt, dass es keinen Zusammenhang gibt. Das Ergebnis hängt außerdem davon ab, welche Nacht gewählt wurde: Mit der Nacht von Periode 2 hätte sie oder er *r* = -,39 gefunden und es signifikant genannt.

2. > Öffne dann `pd-music-crossover/derivatives/jasp-ready/cleaned/tapping_wide_by_session.csv`. Korreliert `updrs3_baseline` mit `tap_sd_90bpm_baseline` (beide stehen in `data_dictionary.csv`)? Wie sieht es mit `disease_duration_years` und `moca_total` aus? Wie stark sind diese Korrelationen im Vergleich zu den Schlafkorrelationen, und wie interpretierst du den Unterschied?

   | Korrelation mit `tap_sd_90bpm_baseline` | Pearson *r* | *p* | *n* | Spearman-Rho | Kendall-Tau |
   |---|---|---|---|---|---|
   | `updrs3_baseline` | ,71 | < ,001 | 80 | ,61 | ,45 |
   | `disease_duration_years` | ,65 | < ,001 | 80 | ,57 | ,41 |
   | `moca_total` | -,16 | ,16 | 80 | -,03 | -,03 |

   - Ja, `updrs3_baseline` korreliert stark mit der Tappingvariabilität (*r* = ,71), ebenso die Krankheitsdauer (*r* = ,65). MoCA nicht (*r* = -,16, *p* = ,16).
   - Im Vergleich zum Schlaf: viel stärker (,65 bis ,71 gegenüber etwa -,17 bis -,39).
   - Interpretation: Tappingvariabilität und UPDRS-III sind beide über viele Beobachtungen gemittelt (35 Taps pro Block, viele UPDRS-Items), daher ist jedes von beiden weit reliabler als eine einzelne Nacht selbstberichteten Schlafs. Beide spiegeln außerdem dieselbe zugrunde liegende motorische Schwere wider. Reliable Maße lassen einen starken Zusammenhang sichtbar werden. Pearson ist höher als Spearman, weil einige stark betroffene Personen bei beiden Variablen weit außen liegen, was das Streudiagramm zeigt. Die Kognition (MoCA) hängt hier nicht mit der Tappingvariabilität zusammen.
