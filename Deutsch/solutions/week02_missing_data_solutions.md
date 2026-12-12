# Lösungen: Woche 2: Umgang mit fehlenden Daten

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

Datei: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## Die Frage

1. > Wer ist nicht zum Follow-up-Besuch wiedergekommen, und können wir den Follow-up-Daten trotzdem vertrauen?

   Acht der 80 Personen (10%) sind nicht wiedergekommen. Sie verteilten sich auf mehrere Kliniken und beide Sequenzen, waren aber bei Baseline stärker depressiv (PHQ-9 10,0 gegenüber 6,54), etwas ängstlicher und in schlechterer Stimmung. Wir können den Follow-up-Daten also nur teilweise vertrauen: Die 72 Personen, die wiedergekommen sind, sind eine gesündere Gruppe als die 80, die gestartet sind, und der PHQ-9-Mittelwert beim Follow-up (6,46) ist wahrscheinlich zu optimistisch. Das sollten wir offen berichten und Methoden verwenden, die alle Personen behalten (etwa gemischte Modelle), statt sie auszuschließen.

## Bevor du anfängst

1. > Acht Wochen nach der letzten Hörphase wurden alle zu einem Follow-up-Besuch eingeladen. Welche Gründe könnte ein Mensch mit Parkinson haben, nicht wiederzukommen? Hätte einer dieser Gründe etwas damit zu tun, wie es der Person ging?

   - Mögliche Gründe: sich zu unwohl oder zu müde für die Anreise fühlen, schlechtere motorische Symptome (Gehen, Tremor), gedrückte Stimmung oder wenig Motivation, Krankenhausaufenthalt, Umzug, ein weiter Weg, kein Transportmittel oder keine Begleitperson, ein voller Alltag, nachlassendes Interesse an der Studie, Erkrankung oder Tod unabhängig von der Studie.
   - Ja, mehrere Gründe hängen damit zusammen, wie es der Person ging. Wer sich schlechter fühlt (stärker depressiv, ängstlicher, mehr motorische Probleme), macht sich seltener auf den Weg. Andere Gründe (Umzug, ein Terminkonflikt) haben nichts mit der Gesundheit zu tun. Ein Teil der Dropouts kann also harmlos sein und ein anderer Teil nicht.

## Was du dir ansehen sollst

1. > Wie viele Werte fehlen für jede Variable bei jedem Besuch? Bei welchem Besuch fehlen die meisten Werte?

   - Baseline: 1 (`phq9_baseline`, sub-041, ein unmöglicher Wert wurde bei der Bereinigung entfernt).
   - Periode 1: 1 (`sleep_period1`, sub-040).
   - Periode 2: 2 (`tmt_a_period2` und `tmt_b_period2`, sub-053).
   - Follow-up: 8 pro Variable (9 bei `updrs3_followup`, wo der unmögliche Wert von sub-036 entfernt wurde).
   - Außerdem fehlt `age` bei sub-001 (keinem Besuch zugeordnet).
   - Beim Follow-up-Besuch fehlen mit Abstand die meisten Werte. Das sind die Dropouts. Alles andere stammt aus der Bereinigung (Woche 1).

2. > Wer ist nicht wiedergekommen (`completed_followup`)? Aus welchen Kliniken und aus welcher Sequenz kommen diese Personen?

   8 von 80 Personen haben kein Follow-up (`completed_followup` = `no`): sub-001 (Charite), sub-015 (Naumburg), sub-016 (Haukeland), sub-022 (Naumburg), sub-063 (UKE), sub-066 (Beelitz), sub-072 (Haukeland), sub-080 (Charite).

   | | Nicht wiedergekommen | Wiedergekommen |
   |---|---|---|
   | Beelitz | 1 | 13 |
   | Charite | 2 | 12 |
   | Haukeland | 2 | 10 |
   | Leipzig | 0 | 14 |
   | Naumburg | 2 | 10 |
   | UKE | 1 | 13 |
   | audiobook_first | 5 | 35 |
   | music_first | 3 | 37 |

   Nichts fällt auf. Die Dropouts verteilen sich auf fünf der sechs Kliniken (in Leipzig gibt es keine, aber bei nur 8 Dropouts ist das leicht Zufall) und auf beide Sequenzen.

3. > Vergleiche die Personen, die wiedergekommen sind, mit denen, die nicht wiedergekommen sind, bei Baseline: `phq9_baseline`, `gad7_baseline`, `mdbf_gs_baseline` und `updrs3_baseline`. Zeichne die Baseline-Mittelwerte beider Gruppen mit Fehlerbalken.

   | Maß | Nicht wiedergekommen (n = 8) Mittelwert [95% CI] | Wiedergekommen Mittelwert [95% CI] |
   |---|---|---|
   | PHQ-9 | 10,0 [6,5; 13,5] | 6,54 [5,8; 7,3] (n = 71) |
   | GAD-7 | 8,4 [4,9; 11,8] | 6,4 [5,7; 7,2] (n = 72) |
   | Gute Stimmung (MDBF GS) | 26,5 [22,8; 30,2] | 30,3 [29,3; 31,3] (n = 72) |
   | UPDRS-III | 31,0 [16,7; 45,3] | 32,1 [29,7; 34,4] (n = 72) |

   - Das Diagramm (ein Feld pro Maß, Gruppen auf der x-Achse, 95%-Konfidenzintervall als Fehlerbalken): Der Mittelwert der Gruppe "Nicht wiedergekommen" liegt bei PHQ-9 und GAD-7 höher und bei der guten Stimmung niedriger. Bei UPDRS-III sind die beiden Mittelwerte fast gleich.
   - Die Fehlerbalken der Dropouts sind viel breiter als die der Personen, die wiedergekommen sind, weil es nur 8 Dropouts gibt. Der UPDRS-III-Balken der Dropouts ist sehr breit (*SD* 17,1 gegenüber 9,9).
   - Die Personen, die nicht wiedergekommen sind, waren bei Baseline stärker depressiv, etwas ängstlicher und in schlechterer Stimmung. Die motorischen Symptome unterscheiden sich nicht. Bei 8 Personen überlappen sich die Intervalle für GAD-7, Stimmung und UPDRS-III, sodass nur der PHQ-9-Unterschied deutlich aussieht. (Formale Tests kommen in Woche 4.)

4. > Angenommen, du analysierst nur Personen mit vollständigen Daten. Wie hoch ist der PHQ-9-Mittelwert bei Baseline für die Personen, die wiedergekommen sind? Und für alle? Unterscheiden sich die beiden?

   - Personen, die wiedergekommen sind: 6,54 (n = 71).
   - Alle: 6,89 (n = 79).
   - Sie unterscheiden sich um etwa 0,35 Punkte. Eine Analyse "nur vollständige Fälle" verliert unbemerkt die stärker depressiven Personen, sodass die Stichprobe gesünder aussieht als die Personen, die gestartet sind.

5. > Sieh dir den PHQ-9-Mittelwert beim Follow-up an. Welche Personen beschreibt dieser Mittelwert?

   Der PHQ-9-Mittelwert beim Follow-up (6,46) beschreibt nur die 72 Personen, die wiedergekommen sind, nicht die 80, die gestartet sind. Über die 8, die nicht wiedergekommen sind, wissen wir nichts.

## Diskussion

1. > Was bedeuten "völlig zufällig fehlend" (MCAR), "zufällig fehlend" (MAR) und "nicht zufällig fehlend" (MNAR)? Welche Form beschreibt den Dropout beim Follow-up? Welche Hinweise hast du, und was kannst du nie überprüfen?

   - Völlig zufällig fehlend (MCAR): Ob ein Wert fehlt, hat mit nichts zu tun, weder mit Beobachtetem noch mit Unbeobachtetem. Beispiel: Im Labor fällt ein Probenröhrchen herunter. Die Personen mit Daten sind dann eine Zufallsauswahl.
   - Zufällig fehlend (MAR): Ob ein Wert fehlt, hängt nur von Dingen ab, die wir gemessen haben (zum Beispiel die Depression bei Baseline), nicht vom fehlenden Wert selbst, sobald wir diese berücksichtigen. Beispiel: Stärker depressive Personen lassen den Besuch ausfallen, und ihre Depression bei Baseline kennen wir.
   - Nicht zufällig fehlend (MNAR): Ob ein Wert fehlt, hängt vom fehlenden Wert selbst ab. Beispiel: Personen, deren Depression nach der Studie schlimmer wurde, sind deswegen nicht wiedergekommen.
   - Welche Form hier vorliegt: MAR beschreibt es am besten. Die Dropouts hatten einen höheren PHQ-9 bei Baseline (10,0 gegenüber 6,54), das Fehlen hängt also mit etwas zusammen, das wir gemessen haben. Es ist nicht MCAR.
   - Hinweise: der Baseline-Vergleich oben (Dropouts stärker depressiv, ängstlicher, in schlechterer Stimmung).
   - Was wir nie überprüfen können: ob der Dropout auch von den nicht gesehenen Follow-up-Werten selbst abhing (MNAR), zum Beispiel bei Personen, deren Depression sich nach Studienende verschlechterte. Diese Werte fehlen, die Daten können es uns also nicht sagen.

2. > Wenn sich die Personen, die nicht wiedergekommen sind, von denen unterscheiden, die wiedergekommen sind, in welche Richtung würde das die Follow-up-Mittelwerte verschieben? Was würde das für eine Schlussfolgerung zum Follow-up bedeuten?

   Wenn die am stärksten depressiven Personen ausgeschieden sind, ist der PHQ-9-Mittelwert der Verbliebenen beim Follow-up zu niedrig (zu gesund). Jede Schlussfolgerung, die Depression sei beim Follow-up niedrig geblieben, wäre zu optimistisch.

3. > Wäre es eine gute Idee, einfach alle Personen mit einem fehlenden Wert zu löschen? Was ginge dabei verloren?

   Nein. Wer jede Person mit irgendeinem fehlenden Wert löscht (listenweiser Ausschluss), wirft ihre Baseline- und Periodendaten weg, die vollständig und nützlich sind. Das senkt die Power und verzerrt unter MAR die Ergebnisse. Methoden, die alle verfügbaren Daten nutzen (gemischte Modelle, Woche 10), sind besser.

4. > Was würdest du im Abschnitt zu den Limitationen über das Follow-up schreiben?

   Zum Beispiel: "Acht Personen (10%) nahmen nicht am Follow-up teil. Sie hatten höhere Depressionswerte bei Baseline (3,5 Punkte auf dem PHQ-9). Die Follow-up-Ergebnisse könnten deshalb zu optimistisch sein, und wir können nicht ausschließen, dass der Dropout mit nicht beobachteten Veränderungen nach der Studie zusammenhing."

## Wenn du früher fertig bist

1. > Sind alle fehlenden Werte in dieser Tabelle Dropouts? Suche nach fehlenden Werten bei den anderen Besuchen. Woher stammen sie?

   Nein. Mehrere fehlende Werte stammen aus der Bereinigung (Woche 1): Der PHQ-9 von sub-041 bei Baseline, der Schlaf von sub-040 in Periode 1, der TMT von sub-053 in Periode 2 (A und B) und das Alter von sub-001 wurden auf fehlend gesetzt, weil der Wert unmöglich war. Sie fehlen, weil der Wert falsch war, nicht weil die Person nicht anwesend war. Der Follow-up-UPDRS-III von sub-036 ist von derselben Art: ein zusätzlicher fehlender Wert zu den 8 Dropouts.
