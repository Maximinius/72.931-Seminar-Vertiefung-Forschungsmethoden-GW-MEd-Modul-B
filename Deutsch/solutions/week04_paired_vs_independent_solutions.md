# Lösungen: Woche 4: Gepaarter und unabhängiger t-Test

Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

Dateien: `clinical_wide_by_condition.csv` und `clinical_wide_by_session.csv` (beide in `pd-music-crossover/derivatives/jasp-ready/cleaned/`).

## Die Frage

1. > Verbessert das Hören von Musik die motorischen Symptome (MDS-UPDRS Teil III) stärker als das Hören von Hörbüchern?

   Ja, in der gepaarten Analyse: Der UPDRS-III-Wert ist nach Musik um 2,19 Punkte niedriger als nach Hörbüchern (95%-Konfidenzintervall -3,30 bis -1,08, *t*(79) = -3,91, *p* < ,001, *d*z = -0,44), ein kleiner bis mittlerer Effekt. Eine Zweigruppenanalyse nur der Periode 1 hätte ihn verfehlt (Differenz +0,15, *p* = ,95), weil Unterschiede zwischen den Personen einen Effekt von 2 Punkten überdecken. Das Cross-over-Design, das jede Person mit sich selbst vergleicht, macht den Effekt sichtbar. Musik ist nicht bei allem besser: Die Angst (GAD-7) ist nach Musik höher als nach Hörbüchern.

## Bevor du anfängst

1. > Stell dir zwei Möglichkeiten vor, diese Studie durchzuführen. Beim ersten Design bekommt jede teilnehmende Person sowohl Musik als auch Hörbücher. Beim zweiten Design bekommt die Hälfte der Personen nur Musik und die andere Hälfte nur Hörbücher. Welchem Design würdest du bei 80 Personen mehr vertrauen, und warum?

   Dem ersten Design (alle bekommen beides), weil jede Person ihre eigene Kontrolle ist.
   - Die Personen unterscheiden sich in ihren motorischen Symptomen stark voneinander (UPDRS-SD etwa 11,7), weit mehr, als Musik einen Wert verändern könnte (etwa 2 Punkte). Beim zweiten Design steckt dieses Rauschen zwischen den Personen im Vergleich. Beim ersten Design hebt es sich auf, weil wir jede Person mit sich selbst vergleichen.
   - Das erste Design hat also bei denselben 80 Personen viel mehr Power. Das zweite Design bräuchte für dieselbe Power deutlich mehr Personen.
   - Das erste Design verlangt Sorgfalt: Reihenfolge und Übertragungseffekt (Carryover) könnten eine Rolle spielen. Deshalb beginnt die Hälfte der Personen mit Musik und die Hälfte mit Hörbüchern (die Sequenz ist ausbalanciert). Das zweite Design verlässt sich auf die zufällige Zuteilung, damit die Gruppen vergleichbar sind.

## Was du dir ansehen sollst

1. > Vergleiche `updrs3_music` mit `updrs3_audiobook` innerhalb derselben Personen (gepaarter t-Test). Wie groß ist die Differenz, und wie groß ist der Effekt? Plotte die Mittelwerte beider Bedingungen mit Fehlerbalken.

   - Differenz (Musik minus Hörbuch): -2,19 Punkte (Musik 29,35, Hörbuch 31,54). 95%-Konfidenzintervall der Differenz: -3,30 bis -1,08.
   - Test: *t*(79) = -3,91, *p* < ,001 (*p* = ,0002).
   - Effektstärke: *d*z = -0,44 (mittlere Differenz geteilt durch die SD der Differenzen, 5,00), ein kleiner bis mittlerer Effekt.
   - Diagramm: zwei Mittelwerte, 29,35 für Musik und 31,54 für Hörbuch. Die Fehlerbalken (Standardfehler etwa 1,30 und 1,32 oder SD etwa 11,7 und 11,8) überlappen fast vollständig, weil sie die Streuung zwischen den Personen zeigen. Der gepaarte Test ist trotzdem signifikant, weil er die Differenzen innerhalb der Personen betrachtet (Standardfehler der Differenz nur 0,56). Um das ehrlich zu zeigen, aktivierst du in JASP die *Descriptives Plots* (Deskriptive Diagramme) mit dem Konfidenzintervall der Differenz oder plottest die Differenzen.

2. > Tu jetzt so, als hättest du eine gewöhnliche Studie mit zwei Gruppen durchgeführt und nach der ersten Periode aufgehört. Vergleiche in `clinical_wide_by_session.csv` `updrs3_period1` zwischen den beiden `sequence`-Gruppen (t-Test für unabhängige Stichproben).

   | Analyse | Tabelle | Differenz (Musik minus Hörbuch) | Test | *p* |
   |---|---|---|---|---|
   | t-Test für unabhängige Stichproben, `updrs3_period1` nach `sequence` | `clinical_wide_by_session.csv` | +0,15 (music_first 31,10, audiobook_first 30,95), je Gruppe *n* = 40 | *t*(78) = 0,06, *d* = 0,01 | ,95 |

   JASP führt `audiobook_first` zuerst auf. Prüfe also das Vorzeichen der Differenz in der Ausgabe (audiobook_first minus music_first wäre -0,15).

3. > Stimmen die beiden Analysen überein? Vergleiche die geschätzte Differenz, ihren Standardfehler und den *p*-Wert.

   | | Gepaart (alle 80, beide Perioden) | Unabhängig (nur Periode 1) |
   |---|---|---|
   | Geschätzte Differenz | -2,19 | +0,15 |
   | Standardfehler | 0,56 | 2,53 |
   | *p* | < ,001 | ,95 |

   - Sie stimmen nicht überein. Die gepaarte Analyse findet einen klaren Effekt in der erwarteten Richtung. Die unabhängige Analyse findet nichts, und ihr Punktschätzer liegt sogar auf der falschen Seite von null.
   - Der Standardfehler des Tests für unabhängige Stichproben ist mehr als viermal so groß. Bei einem Standardfehler von etwa 2,5 Punkten kann ein wahrer Effekt von 2,2 Punkten leicht untergehen.

4. > Korrelieren `updrs3_music` und `updrs3_audiobook`? Wie stark?

   Ja, sehr stark: *r* = ,91. Personen mit hohen UPDRS-Werten nach Musik haben auch hohe Werte nach Hörbüchern. Der größte Teil der Variation im UPDRS liegt zwischen den Personen, und der gepaarte Test entfernt sie.

5. > Wiederhole den gepaarten Test für `mdbf_gs` (gute Stimmung), `phq9` (Depression) und `gad7` (Angst). In welche Richtung geht jeder Effekt?

   Gepaart, jeweils *n* = 80.

   | Zielgröße | Mittelwert Musik | Mittelwert Hörbuch | Differenz | Standardfehler der Differenz | *d*z | *p* | Richtung |
   |---|---|---|---|---|---|---|---|
   | MDBF gute Stimmung (`mdbf_gs`, höher = besser) | 33,0 | 31,0 | +2,00 | 0,47 | 0,47 | < ,001 | Musik besser |
   | PHQ-9 (Depression, niedriger = besser) | 5,39 | 6,31 | -0,93 | 0,34 | -0,30 | ,008 | Musik besser |
   | GAD-7 (Angst, niedriger = besser) | 5,71 | 4,34 | +1,38 | 0,31 | 0,50 | < ,001 | Hörbuch besser |

   Stimmung und Depression sprechen für Musik. Die Angst geht in die andere Richtung: Sie ist nach Musik höher als nach Hörbüchern.

6. > Was sind die Voraussetzungen des gepaarten t-Tests? Sind sie erfüllt? Was tust du, wenn sie verletzt sind?

   - Voraussetzungen:
     - Die Paare sind voneinander unabhängig (ein Paar pro Person, die Personen beeinflussen sich nicht).
     - Die Differenzen (Musik minus Hörbuch) sind annähernd normalverteilt. Es geht um die Differenzen, nicht um die Rohwerte.
     - Die Werte haben Intervallskalenniveau (das Outcome wird auf einer numerischen Skala gemessen).
   - So prüfst du es: Shapiro-Wilk-Test und Q-Q-Diagramm der Differenzen (in JASP beim gepaarten t-Test unter *Assumption Checks* (Annahmeprüfungen) ankreuzen).
   - Sind sie erfüllt?
     - Unabhängigkeit: ja, jede Person liefert ein Paar und wurde einzeln untersucht.
     - Normalverteilung der Differenzen (Shapiro-Wilk): UPDRS *p* = ,44, PHQ-9 *p* = ,46, GAD-7 *p* = ,08, also kein Hinweis auf ein Problem. Gute Stimmung *p* = ,03 (leichte Rechtsschiefe, 0,6). In den Q-Q-Diagrammen liegen die Punkte bei UPDRS, PHQ-9 und GAD-7 eng an der Linie, bei der guten Stimmung gibt es eine leichte Krümmung im oberen Bereich.
     - Bei *n* = 80 ist der t-Test gegenüber solchen leichten Abweichungen robust.
   - Bei Verletzung: Nimm den Wilcoxon-Vorzeichen-Rang-Test (in JASP ankreuzen: *Wilcoxon signed-rank* (Wilcoxon-Vorzeichen-Rang)). Er stimmt hier bei jeder Zielgröße mit dem t-Test überein: UPDRS *p* < ,001, alle *p* < ,01.

7. > Was sind die Voraussetzungen des t-Tests für unabhängige Stichproben, und wie prüfst du sie? Was tust du, wenn eine verletzt ist?

   - Voraussetzungen:
     - Die Beobachtungen sind unabhängig, innerhalb und zwischen den Gruppen (jede Person kommt nur einmal und nur in einer Gruppe vor).
     - Das Outcome ist innerhalb jeder Gruppe annähernd normalverteilt.
     - Die beiden Gruppen haben gleiche Varianzen (für den Student-t-Test).
   - So prüfst du es: Die Unabhängigkeit ergibt sich aus dem Design. Normalverteilung: Shapiro-Wilk-Test und Q-Q-Diagramm je Gruppe. Gleiche Varianzen: Levene-Test (und Vergleich der SDs).
   - Sind sie erfüllt (UPDRS Periode 1, music_first gegenüber audiobook_first, je *n* = 40)?
     - Unabhängigkeit: ja, in Periode 1 steht jede Person nur in einer Gruppe.
     - Normalverteilung: Shapiro-Wilk *p* = ,03 für audiobook_first und *p* = ,07 für music_first. Einer der Werte ist knapp signifikant, aber bei 40 pro Gruppe verträgt der t-Test das, und die Q-Q-Diagramme zeigen nur leichte Abweichungen.
     - Gleiche Varianzen: Levene-Test *p* = ,14 (SDs 12,6 und 9,8). Kein klarer Hinweis auf ungleiche Varianzen, auch wenn sich die SDs etwas unterscheiden.
   - Bei Verletzung:
     - Ungleiche Varianzen: Nimm den Welch-Test. Hier ergibt Welch *t*(73,7) = 0,06, *p* = ,95, dieselbe Schlussfolgerung.
     - Keine Normalverteilung: Nimm den Mann-Whitney-U-Test. Hier ist *p* = ,82, dieselbe Schlussfolgerung.
     - Nicht unabhängige Beobachtungen: Keiner der beiden Tests ist gültig, es braucht ein anderes Modell (zum Beispiel den gepaarten Test oder ein gemischtes Modell).

## Diskussion

1. > Formuliere die Nullhypothese (H0) für den gepaarten Test. Was sagt der *p*-Wert über H0 aus, und was sagt er nicht aus?

   - H0: Die mittlere Differenz innerhalb der Personen zwischen dem UPDRS nach Musik und nach Hörbuch ist null (Mittelwert von Musik minus Hörbuch = 0).
   - *p* (< ,001) ist die Wahrscheinlichkeit einer mindestens so großen Differenz (oder einer größeren), wenn H0 gelten würde.
   - Es ist nicht die Wahrscheinlichkeit, dass H0 stimmt. Der *p*-Wert sagt auch nichts über die Größe oder Bedeutung des Effekts aus und nichts darüber, ob sich der Effekt replizieren lässt.

2. > Wie interpretierst du den Unterschied zwischen der gepaarten und der unabhängigen Analyse? Wie passt die Korrelation, die du gefunden hast, dazu?

   - Dieselben Personen, derselbe Effekt, aber die eine Analyse vergleicht jede Person mit sich selbst und die andere vergleicht verschiedene Personen. Die Unterschiede im UPDRS zwischen den Personen (etwa 11 Punkte SD) übertreffen den Musikeffekt von 2,2 Punkten bei Weitem.
   - Die Korrelation von *r* = ,91 ist das Bindeglied. Die SD der Differenzen innerhalb der Personen beträgt 5,00 und ist damit viel kleiner als die SD der Werte (etwa 11,7), weil sich die Werte nach Musik und nach Hörbuch innerhalb einer Person so ähnlich sind. Der gepaarte Test teilt durch die kleine SD der Differenzen, der Test für unabhängige Stichproben durch die große SD der Werte. Je höher die Korrelation, desto größer der Gewinn durch das Paaren.
   - Dieselbe Logik gilt für die gute Stimmung. Dort ist die Korrelation niedriger (*r* = ,52), das Paaren hilft also weniger: Auch der Test für unabhängige Stichproben in Periode 1 ist signifikant (Differenz 2,90, *d* = 0,65, *p* = ,005). Der UPDRS ist das klarste Beispiel, weil die Variation zwischen den Personen riesig ist (*r* = ,91).

3. > Was bedeutet Cohens *d* beim gepaarten Test? Ist der Effekt klein, mittel oder groß? Ist *d* dasselbe wie beim Test für unabhängige Stichproben?

   - Beim gepaarten Test ist *d*z die mittlere Differenz geteilt durch die SD der Differenzen: *d*z = -0,44, das heißt, die durchschnittliche Person hat nach Musik einen um 0,44 SDs der Differenzen niedrigeren Wert. Nach den üblichen Richtwerten (0,2 klein, 0,5 mittel, 0,8 groß) ist das ein kleiner bis mittlerer Effekt.
   - Nein, es ist nicht dasselbe wie beim Test für unabhängige Stichproben (*d* = 0,01). *d*z hängt von der Korrelation zwischen den Bedingungen ab und ist nicht mit *d* aus einem Test für unabhängige Stichproben vergleichbar, der durch die gepoolte SD der Werte teilt. Gib an, welches Maß du verwendet hast.

4. > Was ist statistische Power? Welche deiner beiden Analysen hatte mehr Power, und warum? Was würde mit der Power beider Analysen passieren, wenn es 20 statt 80 Personen wären?

   - Power ist die Wahrscheinlichkeit, einen signifikanten Effekt zu finden, wenn es einen echten Effekt gibt (1 minus die Rate des Fehlers 2. Art).
   - Die gepaarte Analyse hatte weit mehr Power: Dieselben 2,2 Punkte werden mit der kleinen SD der Differenzen verglichen und nicht mit der großen SD zwischen den Personen. Das gepaarte Design entfernt die Varianz zwischen den Personen.
   - Beim beobachteten Effekt hat der gepaarte Test eine Power von etwa ,97 bei 80 Personen und ,46 bei 20. Der Vergleich derselben 2,2 Punkte mit unabhängigen Gruppen (*d* etwa 0,19) hat eine Power von etwa ,14 bei 40 pro Gruppe und ,07 bei 10 pro Gruppe.
   - Die Power steigt mit Stichprobengröße und Effektstärke und sinkt mit der Varianz. Beide Analysen verlieren mit weniger Personen an Power, aber die unabhängige startet so niedrig, dass ihr fast nichts mehr bleibt.

5. > Was wäre in dieser Studie ein Fehler 1. Art? Und ein Fehler 2. Art?

   - Fehler 1. Art: zu schließen, dass Musik die motorischen Symptome verbessert, obwohl sie es nicht tut (falsch positiv).
   - Fehler 2. Art: einen echten Effekt zu verpassen (falsch negativ), wie es der Test für unabhängige Stichproben in Periode 1 hier tut.

6. > Sprechen alle Zielgrößen für die Musik? Wie interpretierst du Zielgrößen, bei denen das nicht der Fall ist?

   Nein. Die Angst (GAD-7) ist nach Musik (5,71) höher als nach Hörbüchern (4,34), Differenz +1,38, *d*z = 0,50, *p* < ,001.
   - Das ist ein Befund und kein Misserfolg: Die "Kontrollbedingung" ist selbst eine aktive Intervention. Hörbücher senken die Angst (Hörbuch gegenüber Baseline -2,29, *d*z = -0,80, *p* < ,001), Musik deutlich weniger (-0,91).
   - Die Wahl der Vergleichsbedingung bestimmt, was "der Effekt von Musik" bedeutet. Musik ist beim UPDRS, bei der Stimmung und bei der Depression besser als Hörbücher, bei der Angst schlechter.

## Wenn du früher fertig bist

1. > Zurück zu Woche 2. Vergleiche `phq9_baseline` zwischen den Personen, die zur Follow-up-Untersuchung gekommen sind, und denen, die nicht gekommen sind (`completed_followup`, t-Test für unabhängige Stichproben). Wie viele Personen sind in jeder Gruppe? Sind die Voraussetzungen erfüllt? Wenn nicht, was tust du?

   - Gruppen: 8 Personen, die ausgeschieden sind (`no`), und 71, die die Studie abgeschlossen haben (`yes`), jeweils mit einem PHQ-9-Baseline-Wert. JASP führt `no` zuerst auf, die Differenzen sind also Ausgeschiedene minus Abschließende.
   - Ergebnis: Ausgeschiedene 10,0, Abschließende 6,54, Student *t*(77) = 2,75, *p* = ,007, Cohens *d* = 1,03.
   - Voraussetzungen:
     - Unabhängigkeit: ja, jede Person steht in einer Gruppe.
     - Normalverteilung je Gruppe: Shapiro-Wilk *p* = ,88 (Ausgeschiedene) und *p* = ,29 (Abschließende). In Ordnung, auch wenn der Test bei 8 Personen kaum Power hat, etwas zu entdecken.
     - Gleiche Varianzen: SDs 4,1 (Ausgeschiedene) und 3,3 (Abschließende). Der Levene-Test (*p* = ,43) schlägt nicht an, hat aber bei 8 Personen wenig Power. Die Gruppengrößen sind sehr ungleich (8 gegenüber 71), wodurch ungleiche Varianzen mehr ins Gewicht fallen.
   - Was tun: Nimm den Welch-Test, der keine gleichen Varianzen voraussetzt. Er ergibt *p* = ,05 (Grenzfall). Mann-Whitney ergibt *p* = ,02. Die Schlussfolgerung lautet, dass die Ausgeschiedenen zu Beginn depressiver waren, aber acht Ausgeschiedene sind eine dünne Grundlage, und das Ergebnis ist unsicherer, als das *p* = ,007 des Student-Tests vermuten lässt.
