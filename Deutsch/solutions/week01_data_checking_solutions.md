# Lösungen: Woche 1: Die Daten prüfen

Daten: `as_collected/clinical_wide_by_session.csv`, `as_collected/tapping_wide_by_condition.csv`, `phenotype/phq9.tsv` und dieselben zwei Tabellen in `cleaned/`. Codebooks: die `.json`-Dateien neben den Daten.

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

## Die Frage

1. > Gibt es in den Daten, so wie sie eingegeben wurden, unmögliche oder unplausible Werte, und würden sie irgendeine Schlussfolgerung verändern?

   Ja. Bei sechs Personen gibt es in den Daten, so wie sie erhoben wurden, ein Problem (Tabelle unter "Was du dir ansehen sollst", Aufgabe 7). Vier sind unmögliche Werte (Alter 7, 25 Stunden Schlaf, UPDRS 233, ein PHQ-9-Item mit 4), eines ist eine unplausible Kombination (TMT-B schneller als TMT-A bei sub-053) und eines ist eine fehlende Aufgabe (sub-006 hat in der Musiksitzung nicht im Takt getappt).

   Würden sie eine Schlussfolgerung verändern? Nicht alle, und es hängt von der Analyse ab. Die meisten verschieben einen Mittelwert kaum (PHQ-9, TMT). Einige verschieben einen Mittelwert deutlich (UPDRS beim Follow-up 33,94 auf 31,14, Tappen bei 90 bpm nach Musik 24,5 auf 22,6 ms). Andere verändern kaum einen Mittelwert, aber eine Streuung oder einen Zusammenhang (Alter und TMT-B). Die Einzelheiten stehen unter Diskussion.

## Bevor du anfängst

1. > Öffne ein paar der `.json`-Codebooks. Schreibe für drei Messgrößen deiner Wahl den kleinsten und den größten Wert auf, der tatsächlich möglich ist.

   Beliebige drei Messgrößen sind in Ordnung. Musterantworten aus den Codebooks:

   | Messgröße | Kleinster Wert | Größter Wert | Wo |
   |---|---|---|---|
   | Schlafstunden in der Nacht vor der Testung | 0 | 24 | `sub-*_sessions.json` (ein Tag hat 24 Stunden) |
   | Motorischer Score MDS-UPDRS Teil III | 0 | 132 | `updrs3.json` |
   | Einzelnes PHQ-9-Item | 0 | 3 | `phq9.json` (der Gesamtwert reicht von 0 bis 27) |

   Weitere Messgrößen, die Studierende wählen können: MoCA 0 bis 30 (`moca.json`), Hoehn und Yahr 1 bis 5 (`participants.json`), TMT-B 0 bis 300 s (`tmt.json`), GAD-7-Gesamtwert 0 bis 21 und MDBF-Skalen 8 bis 40 (`data_dictionary.csv`). Manche Codebooks nennen nur ein Minimum (TMT-A mindestens 0 s, Krankheitsdauer mindestens 0 Jahre, Levodopa mindestens 0 mg/Tag), und für das Alter gibt es gar keinen Bereich. Dort müssen die Studierenden ihren gesunden Menschenverstand nutzen: Eine erwachsene Person mit Parkinson-Erkrankung ist nicht 7 Jahre alt.

   Weise auf den Unterschied zwischen möglich (Bereich im Codebook) und plausibel (typisch für diese Personengruppe) hin. Diese Woche suchen wir vor allem nach unmöglichen Werten.

## Was du dir ansehen sollst

1. > Welche deskriptiven Statistiken würden dir zeigen, ob ein Wert unmöglich ist? Prüfe jede Variable.

   Das Minimum und das Maximum, verglichen mit dem Bereich im Codebook. Auch der Mittelwert, die SD und die Anzahl gültiger und fehlender Fälle helfen: Eine auffällige SD weist auf ein Problem hin (zum Beispiel eine SD von 26,6 für den UPDRS beim Follow-up, gegenüber etwa 11 bis 12 in den anderen Sitzungen). Vier Variablen verletzen in den Daten, so wie sie erhoben wurden, ihren Bereich:

   | Variable | Statistik | Wert | Möglicher Bereich |
   |---|---|---|---|
   | `age` | Minimum | 7 | erwachsene Personen (die Krankheitsdauer dieser Person beträgt 7,6 Jahre) |
   | `sleep_period1` | Maximum | 25 h | 0 bis 24 h |
   | `updrs3_followup` | Maximum | 233 | 0 bis 132 |
   | `phq9_04` in `phq9.tsv` | Maximum | 4 | 0 bis 3 |

   Alle anderen klinischen Variablen bleiben in ihrem Bereich (zum Beispiel `updrs3_baseline` 10 bis 69, `moca_total` 21 bis 30, `hoehn_yahr` 1 bis 4, alle `tmt_b_*`-Werte 40,0 bis 248,3 s, unter der Obergrenze von 300 s). Die Tappingtabelle prüfst du in Aufgabe 5. Deskriptive Statistiken können sub-053 nicht erkennen (Aufgabe 3), denn beide TMT-Werte dieser Person sind möglich, wenn man jede Variable für sich betrachtet.

2. > Welche Diagramme würden dir Werte zeigen, die weit von allen anderen entfernt liegen? Erstelle sie für jede Variable.

   Boxplots, bei denen die Ausreißer nach Teilnehmenden beschriftet sind (in JASP: *Descriptives* (Deskriptive Statistik), *Plots* (Diagramme), *Boxplots*, *Label outliers* (Ausreißer beschriften)), und optional Histogramme. Nach der Regel des 1,5-fachen Interquartilsabstands (IQR) sind die deutlichsten Punkte in den Daten, so wie sie erhoben wurden:

   - `age`: sub-001 (7).
   - `sleep_period1`: sub-040 (25 h), weit entfernt von allen anderen Werten (3,5 bis 9,5).
   - `updrs3_followup`: sub-036 (233) und sub-045 (82).
   - `tmt_a_period2`: sub-053 (72,8), sub-052 (66,4) und sub-045 (65,1).
   - Die `_music`-Tappingspalten: sub-006 (224,9, 177,7 und 111,7 ms bei 60, 90 und 120 bpm) und die zugehörigen SD-Spalten (263,5, 207,2 und 132,3 ms).
   - Viele andere markierte Punkte gehören zu echten Personen (siehe die Ausreißerfrage unter Diskussion). JASP berechnet Quartile etwas anders als andere Programme, daher kann ein Grenzfall markiert sein oder nicht.

   Ein Boxplot zeigt, dass ein Punkt ungewöhnlich ist. Er zeigt nicht, dass er falsch ist. Dafür brauchst du das Codebook oder die übrigen Daten der Person.

3. > Recherchiere, was TMT-A und TMT-B messen. Welchen Zusammenhang erwartest du zwischen beiden? Plotte TMT-A gegen TMT-B in jeder Sitzung, mit einer Regressionsgeraden und ihrem Konfidenzband. Passt jede Person zu deiner Erwartung?

   - Was sie messen: Teil A verlangt, Zahlen der Reihe nach zu verbinden (visuelle Suche und Verarbeitungsgeschwindigkeit). Teil B wechselt zwischen Zahlen und Buchstaben und verlangt daher zusätzlich geistige Flexibilität (Aufgabenwechsel). B ist die schwerere Version.
   - Erwarteter Zusammenhang: Personen, die bei A langsam sind, sind tendenziell auch bei B langsam (positiver Zusammenhang), und B dauert bei allen deutlich länger als A. In diesen Daten ist B im Durchschnitt etwa 2,7-mal so lang wie A, und das kleinste Verhältnis beträgt 1,27 (ohne sub-053).
   - Die Diagramme: In jeder Sitzung eine positive Steigung. In den Daten, so wie sie erhoben wurden, ist *r* = ,45 (Baseline, *n* = 80), ,37 (period1, *n* = 80), ,36 (period2, *n* = 80) und ,36 (Follow-up, *n* = 72). Die Steigungen betragen 1,60, 1,41, 1,30 und 1,56 s B pro Sekunde A.
   - Passt jede Person? Nein. In period2 liegt ein Punkt auf der falschen Seite der Diagonalen: sub-053 hat A = 72,8 s und B = 46,8 s, also ist B schneller als A (Verhältnis 0,64). Es ist der einzige solche Fall im Datensatz. Dieselbe Person ist in den anderen Sitzungen unauffällig (zum Beispiel A = 49,9 s und B = 116,9 s bei Baseline). Die Werte sehen nach vertauschten Spalten aus. Ohne sub-053 ist der Zusammenhang in period2 *r* = ,45, die Steigung 1,75 (*n* = 79).

4. > Sind alle Item-Rohwerte in `phenotype/phq9.tsv` möglich?

   Nein. Jedes der 9 Items wird von 0 bis 3 bewertet. Von den 2808 Item-Werten (312 Sitzungszeilen mal 9 Items) liegt genau einer außerhalb des Bereichs: sub-041, `ses-baseline`, `phq9_04` = 4. Studierende finden ihn, indem sie die deskriptiven Statistiken jedes Items ansehen und das Maximum prüfen (3 bei jedem anderen Item, 4 bei `phq9_04`). In dieser Datei fehlt kein Wert. Die 8 Drop-outs haben schlicht keine Follow-up-Zeile.

5. > Sehen die Tappwerte für alle Personen plausibel aus?

   Fast. Die Werte sind mittlere absolute Asynchronien in ms, die bei schnelleren Tempi kleiner sind. Typische Werte bei 60, 90 und 120 bpm liegen bei etwa 46, 32 und 25 ms bei Baseline, 42, 28 und 23 ms nach dem Hörbuch und 41, 27 und 22 ms beim Follow-up. Die Ausnahme ist sub-006 in der Musiksitzung, deren drei Werte um ein Mehrfaches größer sind als die aller anderen:

   | sub-006 | 60 bpm | 90 bpm | 120 bpm |
   |---|---|---|---|
   | Baseline | 39,4 | 20,1 | 18,6 |
   | Musik | 224,9 | 177,7 | 111,7 |
   | Hörbuch | 36,1 | 32,2 | 18,3 |
   | Follow-up | 45,4 | 22,6 | 14,9 |

   Nach dem Entfernen von sub-006 sind die größten Musikwerte 77,1, 38,7 und 50,4 ms. Die SD-Spalten zeigen dasselbe Muster (263,5, 207,2 und 132,3 ms). Das ist kein einzelner Tippfehler: Alle drei Tempi einer ganzen Sitzung sind auffällig, während dieselbe Person in jeder anderen Sitzung unauffällig ist. Es sieht so aus, als sei die Aufgabe nicht wie angewiesen ausgeführt worden, und nicht so, als tappe die Person wirklich nur in einer Sitzung so schlecht.

6. > Fehlende Werte: Wem fehlt was?

   Wie erhoben: Die einzigen fehlenden Werte sind die Follow-up-Werte der 8 Drop-outs (`completed_followup` = `no`): sub-001, sub-015, sub-016, sub-022, sub-063, sub-066, sub-072 und sub-080. Bei jeder dieser Personen fehlt jede Follow-up-Variable (Schlaf, UPDRS, TMT-A, TMT-B, PHQ-9, GAD-7 und die drei MDBF-Skalen, es bleiben also 72 von 80 Fällen), und in der Tappingtabelle die drei Follow-up-Tappingspalten. Bei niemandem sonst fehlt ein Wert. Es fehlen ganze Sitzungen (Drop-out), nicht einzelne Werte, und das ist für die Analyse wichtig (Woche 2).

   In `cleaned/` sind die Problemzellen ebenfalls auf fehlend gesetzt (siehe das Bereinigungsprotokoll unten): je eine Zelle für `age` (sub-001), `sleep_period1` (sub-040), `updrs3_followup` (sub-036) und `phq9_baseline` (sub-041), zwei Zellen für sub-053 (`tmt_a_period2`, `tmt_b_period2`) und alle sechs Tappingspalten für Musik bei sub-006 (drei absolute Asynchronien und drei SDs). Beachte, dass sub-001 sowohl ein Drop-out als auch ein Datenfehler ist.

7. > Schreibe ein kurzes Bereinigungsprotokoll: Teilnehmende, Variable, Wert, warum es ein Problem ist, was du tun würdest. Öffne dann dieselbe Tabelle in `cleaned/` statt in `as_collected/`. Stimmen deine Befunde damit überein?

   Musterprotokoll (sechs Probleme):

   | Teilnehmende | Variable und wo man sie sieht | `as_collected` | Warum es ein Problem ist | `cleaned` | Was sich verändert |
   |---|---|---|---|---|---|
   | sub-001 | `age`, Minimum in den deskriptiven Statistiken | 7 | unmöglich für eine erwachsene Person mit 7,6 Jahren Krankheitsdauer | fehlend (wahrer Wert 70) | Mittelwert Alter 66,78 auf 67,53; SD 10,43 auf 7,98; Alterssteigung auf TMT-B bei Baseline 1,55 auf 2,52 s/Jahr |
   | sub-040 | `sleep_period1`, Maximum | 25 h | mehr als 24 h an einem Tag | fehlend (gemeint war 2,5) | Mittelwert 6,75 auf 6,52 h; SD 2,39 auf 1,21 |
   | sub-053 | Streudiagramm `tmt_a_period2` gegen `tmt_b_period2` | A = 72,8 s, B = 46,8 s | B (schwerer) schneller als A, der einzige solche Fall; sieht nach vertauschten Spalten aus | beide fehlend | TMT-A period2 Maximum 72,8 auf 66,4 |
   | sub-041 | `phenotype/phq9.tsv`, Maximum von `phq9_04` | Item = 4 (Bereich 0 bis 3) | außerhalb des Bereichs | Item und Gesamtwert fehlend | Gesamtwert ist 9, das sieht normal aus; in den abgeleiteten Dateien unsichtbar |
   | sub-036 | `updrs3_followup`, Maximum | 233 (Skalenmaximum 132) | über dem Skalenmaximum; dieselbe Person hat in früheren Sitzungen 31, 44, 37 | fehlend (wahrer Wert 33) | Mittelwert Follow-up 33,94 auf 31,14; SD 26,64 auf 12,07 |
   | sub-006 | `as_collected/tapping_wide_by_condition.csv`, Maxima der `_music`-Spalten | 224,9, 177,7, 111,7 ms bei 60, 90, 120 bpm | ein Mehrfaches der Gruppenwerte, in allen anderen Sitzungen normal; Aufgabe nicht ausgeführt | alle drei fehlend | Maximum bei 90 bpm 177,7 auf 38,7; der gesamte Tappingeffekt der Musik (Woche 9) |

   Stimmen die Befunde überein? Ja. Die `cleaned/`-Tabellen unterscheiden sich von `as_collected/` nur in diesen Zellen, und in jedem Fall wurde der Wert auf fehlend gesetzt, nicht korrigiert. Selbst bei den wahrscheinlichen Tippfehlern (Alter 7 statt 70, Schlaf 25 statt 2,5, UPDRS 233 statt 33) raten die bereinigten Daten keinen Wert. Studierende, die auch andere Extremwerte protokolliert haben (zum Beispiel sub-045), sollten bemerken, dass diese weiterhin in `cleaned/` stehen, weil es mögliche Werte einer echten Person sind.

   sub-006 hatte Musik in period2 (audiobook_first, UKE). Die Tappingtabelle ist der einzige Ort, an dem eine ganze Sitzung entfernt wird statt eines einzelnen Werts.

## Diskussion

1. > Zu jedem Problem, das du gefunden hast: Wie interpretierst du es? Könnte es eine echte, aber ungewöhnliche Person sein? Woran erkennst du das?

   | Teilnehmende | Interpretation | Echt, aber ungewöhnlich? |
   |---|---|---|
   | sub-001, Alter 7 | Tippfehler (70 mit fehlender Ziffer) | Nein. Alter 7 ist unmöglich, und die Person hat seit 7,6 Jahren die Diagnose. |
   | sub-040, Schlaf 25 h | Tippfehler (2,5 mit einer überzähligen Ziffer) | Nein. Mehr als 24 h kann niemand schlafen. In den anderen Sitzungen sind es 6,25, 7,5 und 6,75 h. |
   | sub-036, UPDRS 233 | Tippfehler mit einer zusätzlichen Ziffer (33) | Nein. Über dem Skalenmaximum von 132, und dieselbe Person hatte zuvor 31, 44 und 37. |
   | sub-041, PHQ-9-Item 4 | Item außerhalb des Bereichs, wahrer Wert unbekannt | Nein. Das Item kann 3 nicht überschreiten. Wir können nicht sagen, was es sein sollte. |
   | sub-053, A 72,8 s und B 46,8 s | vertauschte Spalten oder falsche Eingabe | Unwahrscheinlich. Jeder Wert ist für sich möglich, aber B schneller als A ist ungewöhnlich, und dieselbe Person ist in allen anderen Sitzungen unauffällig. |
   | sub-006, Tapping bei Musik | Aufgabe nicht wie angewiesen ausgeführt | Unwahrscheinlich. Drei Tempi in einer Sitzung, und in allen anderen Sitzungen normal. |

   Woran du es erkennst: (1) Vergleiche mit dem Bereich im Codebook, (2) vergleiche mit den anderen Sitzungen der Person, (3) vergleiche mit verwandten Variablen derselben Person und (4) suche nach einer einfachen Erklärung für den Fehler (zusätzliche Ziffer, vertauschte Spalten). Eine echte, aber ungewöhnliche Person hat Werte, die über Sitzungen und Variablen hinweg stimmig sind (siehe sub-045 bei der Ausreißerfrage). Nur die erste Gruppe (Tippfehler) lässt sich mit einiger Sicherheit "korrigieren", und selbst dann haben die bereinigten Daten sie auf fehlend gesetzt, statt zu raten. Vertauschte Spalten, ein Item außerhalb des Bereichs und eine nicht ausgeführte Aufgabe lassen sich aus den Daten nicht reparieren.

2. > Wer sollte entscheiden, was entfernt wird, und wann sollte diese Entscheidung getroffen werden?

   Die Entscheidung sollte das Forschungsteam treffen (am besten mit den Personen, die die Originalbögen oder die Aufnahmen prüfen können), verblindet gegenüber den Ergebnissen, vor der Hauptanalyse, und sie sollte schriftlich festgehalten werden (ein Bereinigungsprotokoll oder ein präregistrierter Plan zur Datenprüfung). Die Regeln sollten von der Datenqualität abhängen (unmögliche Werte, nicht ausgeführte Aufgabe) und nie davon, ob das Entfernen einer Person ein Ergebnis signifikant macht. Woche 9 zeigt, warum: Das Entfernen von sub-006 macht den Tappingeffekt erst signifikant.

3. > Vergleiche die Mittelwerte in `as_collected/` und `cleaned/`. Unterscheiden sie sich? Wie stark fällt jedes Problem ins Gewicht, und woran würdest du das beurteilen?

   Ja, sie unterscheiden sich, aber um sehr unterschiedliche Beträge:

   | Variable | Mittelwert `as_collected` | Mittelwert `cleaned` | SD `as_collected` | SD `cleaned` |
   |---|---|---|---|---|
   | `age` (sub-001) | 66,78 | 67,53 | 10,43 | 7,98 |
   | `sleep_period1` (sub-040) | 6,75 | 6,52 | 2,39 | 1,21 |
   | `updrs3_followup` (sub-036) | 33,94 | 31,14 | 26,64 | 12,07 |
   | `tmt_a_period2` (sub-053) | 37,75 | 37,31 | 10,57 | 9,86 |
   | `tmt_b_period2` (sub-053) | 96,51 | 97,14 | 38,52 | 38,35 |
   | `phq9_baseline` (sub-041) | 6,91 | 6,89 | 3,50 | 3,52 |
   | Tapping 60 bpm Musik (sub-006) | 41,9 | 39,6 | 24,0 | 12,2 |
   | Tapping 90 bpm Musik (sub-006) | 24,5 | 22,6 | 18,6 | 6,8 |
   | Tapping 120 bpm Musik (sub-006) | 21,4 | 20,3 | 12,7 | 7,6 |

   Woran du es beurteilst: Schau dir die Größe der Veränderung im Verhältnis zur SD und im Verhältnis zum Effekt an, den du schätzen willst (der Musikeffekt beim Tappen beträgt zum Beispiel wenige ms, eine Verschiebung von etwa 2 ms durch eine einzige Person fällt also ins Gewicht). Frage außerdem, welche Analyse die Variable verwendet und ob das Problem nicht nur den Mittelwert, sondern eine Streuung oder einen Zusammenhang verändert. Ein Problem kann wichtig sein, ohne einen Mittelwert zu verschieben: sub-001 verschiebt das mittlere Alter um weniger als ein Jahr, verändert aber die Alterssteigung auf TMT-B bei Baseline von 1,55 auf 2,52 s/Jahr (die Korrelation von *r* = ,42 auf ,52). sub-006 verändert die Musikmittelwerte kaum, aber die SD der Musikwerte bei 90 bpm ist mit dem Fehler 2,7-mal so groß wie ohne ihn. Die PHQ-9- und TMT-Probleme verändern die Mittelwerte kaum, wären aber trotzdem Fehler in den Daten.

4. > Was ist ein Ausreißer? Welche der Werte, die du gefunden hast, sind Ausreißer und welche sind Fehler? Wie könnte ein einzelner Ausreißer einen Mittelwert, eine Standardabweichung oder eine Korrelation verändern?

   - Was ein Ausreißer ist: ein Wert, der weit vom Rest der Daten entfernt liegt (ein statistischer Begriff). Ein Fehler ist ein Wert, der falsch ist (ein inhaltlicher Begriff). Beides überschneidet sich, ist aber nicht dasselbe.
   - Ausreißer, die Fehler sind: das Alter von 7 bei sub-001, die 25 Stunden Schlaf bei sub-040, der UPDRS von 233 bei sub-036 und die Tappingwerte bei Musik von sub-006.
   - Fehler, die keine eindeutigen Ausreißer sind: das Item mit 4 bei sub-041 (der nächsthöhere Item-Wert ist 3, und der Gesamtwert von 9 liegt nahe am Mittelwert von 6,9) und das TMT-Paar von sub-053 (B = 46,8 s ist ein normaler B-Wert, und A = 72,8 s ist bei A nur ein mäßiger Ausreißer). Man findet sie über den Bereich im Codebook oder über das Streudiagramm, nicht über den Boxplot.
   - Ausreißer, die echt sind: sub-045 (Leipzig) ist bei fast allem ungewöhnlich und in jeder Sitzung durchgehend so (25 Jahre Krankheitsdauer, 1200 mg Levodopa, Hoehn und Yahr 4, MoCA 21, UPDRS 69, 69, 76, 82, langsamste TMT-Zeiten). sub-059 hat beim Follow-up ein TMT-B von 248,3 s, immer noch unter der Obergrenze von 300 s. sub-016 und sub-073 haben hohe UPDRS-Werte (59 bis 67) und hohe Levodopa-Dosen (1050 mg). Nur Fehler sollten korrigiert oder entfernt werden. Echte Ausreißer bleiben drin, aber ihr Einfluss sollte geprüft werden.
   - Wirkung eines einzelnen Werts: Er zieht den Mittelwert (UPDRS beim Follow-up 33,94 statt 31,14 mit dem Wert 233 von sub-036) und bläht die SD auf (26,64 statt 12,07). Er kann auch eine Korrelation oder eine Regressionssteigung verändern (Alter und TMT-B bei Baseline: *r* = ,42 und Steigung 1,55 s/Jahr mit dem Alter 7 von sub-001, *r* = ,52 und Steigung 2,52 s/Jahr ohne es).

## Wenn du früher fertig bist

1. > Hast du in den Rohdaten der Items ein Problem gefunden, das du in den Gesamtwerten nicht sehen konntest? Was bedeutet das für die Arbeit mit Gesamtwerten?

   Ja: das Baseline-Item `phq9_04` = 4 bei sub-041. Der PHQ-9-Gesamtwert bei Baseline ist 9 (1 + 1 + 0 + 4 + 0 + 1 + 1 + 1 + 0), das liegt nahe am Gruppenmittelwert von 6,9 und innerhalb des Bereichs von 0 bis 27, also sieht weder in den Gesamtwerten noch in einer abgeleiteten Datei etwas falsch aus. Was das bedeutet: Ein Gesamtwert verbirgt Fehler in seinen Items. Ein fehlerhaftes Item verändert den Gesamtwert um einen unbekannten Betrag (mit dem Item bei 3 wäre der Gesamtwert 8, mit einem Item von 0 wäre er 5). Prüfe also die Roh-Items, bevor du summierst, und denk daran, dass ein sauber aussehender Gesamtwert nicht beweist, dass die Items sauber sind. In `cleaned/` sind sowohl das Item als auch der Gesamtwert auf fehlend gesetzt.
