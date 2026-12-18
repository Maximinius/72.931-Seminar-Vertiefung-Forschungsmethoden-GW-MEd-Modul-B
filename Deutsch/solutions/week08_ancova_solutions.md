# Lösungen: Woche 8: Stimmung nach der ersten Periode (ANCOVA)

Datei: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv` (80 Teilnehmende in der Datei; 79 nach dem Entfernen der Person mit einem fehlenden Wert, 40 music_first und 39 audiobook_first).

Die Analyse folgt vier Schritten: die Daten, die Gruppen und die Kovariaten beschreiben, den Gruppenunterschied mit und ohne Kovariaten testen, die Voraussetzungen prüfen und untersuchen, was jede Kovariate bewirkt. Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft. Die Aufgaben 4 bis 14 verwenden eine ANOVA und eine ANCOVA, richte also jede einmal ein und füge nach und nach Optionen hinzu.

## Schritt 1: Beschreiben

**1. Hat jede teilnehmende Person einen Wert bei jeder Variablen, die du brauchst?**

So geht es in JASP:

1. Öffne die Datendatei.
2. Klicke im Menüband auf *Descriptives* (Deskriptive Statistik) und wähle *Descriptive Statistics* (Deskriptive Statistiken).
3. Verschiebe `mdbf_gs_period1`, `sequence`, `phq9_baseline` und `gad7_baseline` in *Variables* (Variablen).
4. Lies die Zeilen *Valid* (Gültig) und *Missing* (Fehlend) der Tabelle ab.
5. Um die Person zu finden, gehe in die Datenansicht und scrolle in der Spalte `phq9_baseline` nach unten, bis du die leere Zelle erreichst.

Nein. `mdbf_gs_period1`, `sequence` und `gad7_baseline` haben jeweils 80 gültige Werte, `phq9_baseline` dagegen 79 gültige Werte und 1 fehlenden. Die leere Zelle steht in Zeile 41: sub-041, eine Person der Gruppe audiobook_first.

**2. Entferne die Teilnehmenden mit einem fehlenden Wert aus den Daten.**

So geht es in JASP:

1. Klicke in der Datenansicht mit der rechten Maustaste links auf die Zeilennummer 41 (sub-041).
2. Wähle *Delete row* (Zeile löschen).
3. Prüfe die Tabelle *Descriptive Statistics* (Deskriptive Statistiken) aus Aufgabe 1: Jede Variable hat jetzt 79 gültige Werte und 0 fehlende.

Wir entfernen sub-041 aus jeder Analyse, statt JASP die Person nur dort auslassen zu lassen, wo `phq9_baseline` verwendet wird, damit alle Modelle an denselben 79 Personen angepasst werden und direkt verglichen werden können.

**3. Wie groß sind Mittelwert und Standardabweichung von `mdbf_gs_period1` in jeder `sequence`-Gruppe?**

So geht es in JASP:

1. Klicke im Menüband auf *Descriptives* (Deskriptive Statistik) und wähle *Descriptive Statistics* (Deskriptive Statistiken).
2. Verschiebe `mdbf_gs_period1` in *Variables* (Variablen).
3. Verschiebe `sequence` in *Split* (Aufteilung).
4. Prüfe unter *Statistics* (Statistiken), dass *Valid* (Gültig), *Mean* (Mittelwert) und *Std. deviation* (Std.-Abweichung) angehakt sind, und hake *Confidence interval for the arithmetic mean* an.

**Tabelle 1**

*MDBF-Stimmung nach Periode 1, getrennt nach Sequenzgruppe*

| Gruppe | *n* | *M* | *SD* | 95% CI |
|---|---|---|---|---|
| audiobook_first | 39 | 30,38 | 4,76 | [28,84; 31,93] |
| music_first | 40 | 33,02 | 3,91 | [31,78; 34,27] |

*Anmerkung.* MDBF = Mehrdimensionaler Befindlichkeitsfragebogen, Skala gute versus schlechte Stimmung (8 bis 40, höher bedeutet bessere Stimmung). CI = Konfidenzintervall des Mittelwerts.

Die Teilnehmenden, die gerade vier Wochen Musik hatten, berichten eine bessere Stimmung, und zwar um 2,64 Punkte.

**4. Zeichne ein Diagramm des Mittelwerts von `mdbf_gs_period1` in jeder `sequence`-Gruppe mit 95%-Konfidenzintervallen.**

So geht es in JASP:

1. Klicke im Menüband auf *ANOVA* und wähle *ANOVA* unter *Classical* (Klassisch).
2. Verschiebe `mdbf_gs_period1` in *Dependent Variable* (Abhängige Variable).
3. Verschiebe `sequence` in *Fixed Factors* (Feste Faktoren).
4. Öffne den Abschnitt *Descriptives Plots* (Deskriptive Diagramme).
5. Verschiebe `sequence` in *Horizontal Axis* (Horizontale Achse).
6. Prüfe, dass *Error bars* (Fehlerbalken) angehakt ist, mit *Confidence interval* (Konfidenzintervall) bei 95%.

Lass diese Analyse für die Aufgaben 7, 8, 11 und 14 geöffnet.

**Abbildung 1**

*Mittlere MDBF-Stimmung nach Periode 1 nach Sequenzgruppe*

![Mittelwerte und 95%-Konfidenzintervalle der Stimmung nach Periode 1 für die beiden Sequenzgruppen, music_first höher, mit einzelnen Teilnehmenden als graue Punkte](figures/week08_fig1_mood_by_group.png)

*Anmerkung.* Schwarze Punkte zeigen Mittelwerte, Fehlerbalken zeigen 95%-Konfidenzintervalle und graue Punkte zeigen einzelne Teilnehmende.

Die Gruppe music_first liegt höher, und die Intervalle überlappen nur wenig, aber die Einzelwerte der beiden Gruppen überlappen stark.

**5. Sind `phq9_baseline` und `gad7_baseline` mit `mdbf_gs_period1` korreliert?**

So geht es in JASP:

1. Klicke im Menüband auf *Regression* und wähle *Correlation* (Korrelation) unter *Classical* (Klassisch).
2. Verschiebe `mdbf_gs_period1`, `phq9_baseline` und `gad7_baseline` in *Variables* (Variablen).
3. Prüfe, dass *Pearson's r* (Pearsons r) und *Report significance* (Signifikanz melden) angehakt sind.
4. Hake unter *Additional Options* (Weitere Optionen) *Confidence intervals* (Konfidenzintervalle) und *Sample size* (Stichprobenumfang) an.
5. Hake unter *Plots* (Diagramme) *Scatter plots* (Streudiagramme) an, um jeden Zusammenhang zu sehen.

**Tabelle 2**

*Korrelationen von Depression und Angst zu Baseline mit der Stimmung nach Periode 1*

| Paar | *r* | 95% CI | *p* |
|---|---|---|---|
| PHQ-9 und MDBF | −,33 | [−,51; −,12] | ,003 |
| GAD-7 und MDBF | −,37 | [−,54; −,16] | < ,001 |
| PHQ-9 und GAD-7 | ,56 | [,39; ,69] | < ,001 |

*Anmerkung.* *N* = 79. PHQ-9 = Patient Health Questionnaire (Depression); GAD-7 = Generalized Anxiety Disorder Scale (Angst). CI = Konfidenzintervall.

Ja. Teilnehmende, die zu Baseline depressiver oder ängstlicher waren, berichten nach Periode 1 eine schlechtere Stimmung. Die beiden Kovariaten korrelieren außerdem stark miteinander.

**6. Vergleiche die beiden `sequence`-Gruppen in `phq9_baseline` und `gad7_baseline`.**

So geht es in JASP:

1. Klicke im Menüband auf *T-Tests* und wähle *Independent Samples T-Test* (T-Test für unabhängige Stichproben) unter *Classical* (Klassisch).
2. Verschiebe `phq9_baseline` und `gad7_baseline` in *Dependent Variables* (Abhängige Variablen).
3. Verschiebe `sequence` in *Grouping Variable* (Gruppen).
4. Hake unter *Additional Statistics* (Weitere Statistiken) *Descriptives* (Deskriptive Statistik) und *Effect size* (Effektstärke) an.

**Tabelle 3**

*Depression und Angst zu Baseline nach Sequenzgruppe*

| Variable | audiobook_first *M* (*SD*) | music_first *M* (*SD*) | *t* | *p* | *d* |
|---|---|---|---|---|---|
| PHQ-9 | 6,77 (3,72) | 7,00 (3,35) | *t*(77) = −0,29 | ,77 | −0,07 |
| GAD-7 | 7,15 (3,56) | 6,12 (2,95) | *t*(77) = 1,40 | ,17 | 0,31 |

*Anmerkung.* *d* = Cohens *d*.

Die Gruppen sind bei der Depression ähnlich. Die Gruppe music_first ist etwa einen Punkt weniger ängstlich, was nicht signifikant ist, aber ein kleiner Effekt (*d* = 0,31).

## Schritt 2: Testen

**7. Teste mit einer einfaktoriellen ANOVA, ob sich die `sequence`-Gruppen in `mdbf_gs_period1` unterscheiden.**

So geht es in JASP:

1. Die ANOVA-Tabelle erscheint, sobald die abhängige Variable und der feste Faktor eingetragen sind (Aufgabe 4).
2. Lies die Zeile `sequence` ab: *F*, ihre beiden Freiheitsgrade (die Zeile `sequence` und die Zeile `Residuals`) und *p*.

Die Gruppen unterscheiden sich, *F*(1, 77) = 7,28, *p* = ,009.

**8. Zerlege die Gesamtquadratsumme in den Prozentanteil, der durch `sequence` erklärt wird, und den Prozentanteil, der unerklärt bleibt.**

So geht es:

1. Addiere die *Sum of Squares* (Quadratsumme) der Zeile `sequence` und der Zeile `Residuals`, um die Gesamtsumme zu erhalten.
2. Teile jede Quadratsumme durch die Gesamtsumme.

**Tabelle 4**

*Einfaktorielle ANOVA der MDBF-Stimmung nach Periode 1 mit der Sequenzgruppe als Faktor*

| Quelle | *SS* | *df* | *MS* | *F* | *p* | Anteil an der gesamten *SS* |
|---|---|---|---|---|---|---|
| Sequenz | 137,7 | 1 | 137,7 | 7,28 | ,009 | 137,7 / 1593,9 = 8,6% |
| Residuen | 1456,2 | 77 | 18,9 | | | 1456,2 / 1593,9 = 91,4% |
| Gesamt | 1593,9 | 78 | | | | 100% |

*Anmerkung.* *SS* = Quadratsumme; *MS* = mittleres Quadrat.

Die Gruppe erklärt 8,6% der Varianz der Stimmung. Die übrigen 91,4% bleiben unerklärt: Teilnehmende derselben Gruppe unterscheiden sich stark.

**9. Führe die Analyse noch einmal als ANCOVA durch, mit `phq9_baseline` und `gad7_baseline` als Kovariaten.**

So geht es in JASP:

1. Klicke im Menüband auf *ANOVA* und wähle *ANCOVA* unter *Classical* (Klassisch).
2. Verschiebe `mdbf_gs_period1` in *Dependent Variable* (Abhängige Variable).
3. Verschiebe `sequence` in *Fixed Factors* (Feste Faktoren).
4. Verschiebe `phq9_baseline` und `gad7_baseline` in *Covariates* (Kovariaten).
5. Lass *Sum of squares* (Quadratsumme) auf *Type III* (die Voreinstellung, unter *Model* (Modell)).

Lass diese Analyse für die Aufgaben 10 bis 16 geöffnet.

**Tabelle 5**

*ANCOVA der MDBF-Stimmung nach Periode 1 mit Depression und Angst als Kovariaten*

| Quelle | *SS* | *df* | *MS* | *F* | *p* | η²<sub>p</sub> |
|---|---|---|---|---|---|---|
| Sequenz | 111,2 | 1 | 111,2 | 6,77 | ,011 | ,083 |
| PHQ-9 zu Baseline | 55,7 | 1 | 55,7 | 3,39 | ,070 | ,043 |
| GAD-7 zu Baseline | 40,4 | 1 | 40,4 | 2,46 | ,121 | ,032 |
| Residuen | 1232,5 | 75 | 16,4 | | | |

*Anmerkung.* Quadratsummen vom Typ III. η²<sub>p</sub> = partielles Eta-Quadrat (Aufgabe 14).

Die Gruppen unterscheiden sich weiterhin, *F*(1, 75) = 6,77, *p* = ,011.

**10. Zerlege die Gesamtquadratsumme in den Prozentanteil, den jeder Term erklärt, und den Prozentanteil, der unerklärt bleibt.**

So geht es:

1. Nimm die Gesamtsumme aus der ANOVA-Tabelle in Aufgabe 8: 1593,9. Beide Analysen verwenden dieselben 79 Teilnehmenden, die Gesamtsumme ist also dieselbe.
2. Addiere die *Sum of Squares* (Quadratsumme) aller vier Zeilen der ANCOVA, mit den ungerundeten Werten aus JASP: 1439,9. Die Lücke, 1593,9 − 1439,9 = 154,0, gehört zu keiner Zeile.
3. Teile jede Quadratsumme durch 1593,9.

**Tabelle 6**

*Aufteilung der Gesamtquadratsumme in der ANCOVA*

| Quelle | *SS* | Anteil an der gesamten *SS* |
|---|---|---|
| Sequenz | 111,2 | 7,0% |
| PHQ-9 zu Baseline | 55,7 | 3,5% |
| GAD-7 zu Baseline | 40,4 | 2,5% |
| Von den Termen gemeinsam erklärt (in keiner Zeile) | 154,0 | 9,7% |
| Residuen | 1232,5 | 77,3% |
| Gesamt | 1593,9 | 100% |

*Anmerkung.* Quadratsummen vom Typ III.

Zusammen erklärt das Modell 22,7% der Varianz der Stimmung, gegenüber 8,6% bei der ANOVA. Jede Zeile enthält nur den Teil der Varianz, den dieser Term allein erklärt; die 9,7%, die die Terme gemeinsam erklären, stehen in keiner Zeile.

**11. Vergleiche das mittlere Quadrat der Residuen der ANCOVA mit dem der ANOVA.**

So geht es:

1. Lies das *Mean Square* (Mittlere Quadratsumme) der Zeile `Residuals` (Residuen) in beiden Tabellen ab, oder teile die Residuen-Quadratsumme durch ihre *df*.

ANOVA: 1456,2 / 77 = 18,9. ANCOVA: 1232,5 / 75 = 16,4. Die nicht erklärte Varianz pro Freiheitsgrad ist mit den Kovariaten um 13% kleiner.

**12. Wie lauten die adjustierten Gruppenmittelwerte?**

So geht es in JASP:

1. Öffne in derselben ANCOVA *Marginal Means* (Randmittelwerte).
2. Verschiebe `sequence` nach rechts.
3. Um die rohen Mittelwerte daneben zu sehen, hake unter *Display* (Zeige) *Descriptive statistics* (Deskriptive Statistiken) an.

**Tabelle 7**

*Rohe und adjustierte MDBF-Stimmung nach Periode 1*

| Gruppe | Roher *M* | Adjustierter *M* | 95% CI des adjustierten *M* |
|---|---|---|---|
| audiobook_first | 30,38 | 30,49 | [29,18; 31,80] |
| music_first | 33,02 | 32,92 | [31,63; 34,21] |

*Anmerkung.* Adjustierte Mittelwerte sind die Vorhersage des Modells für jede Gruppe beim mittleren PHQ-9 (6,89) und mittleren GAD-7 (6,63) der 79 Teilnehmenden. CI = Konfidenzintervall.

Die adjustierte Differenz beträgt 2,43 Punkte, etwas weniger als die rohen 2,64.

**13. Zeichne ein Diagramm der adjustierten Gruppenmittelwerte mit 95%-Konfidenzintervallen.**

So geht es in JASP:

1. Der Abschnitt *Descriptives Plots* (Deskriptive Diagramme) der ANCOVA zeigt die rohen Mittelwerte, verwende also stattdessen eine Regression mit denselben Variablen.
2. Klicke im Menüband auf *Regression* und wähle *Linear Regression* (Lineare Regression).
3. Verschiebe `mdbf_gs_period1` in *Dependent Variable* (Abhängige Variable), `phq9_baseline` und `gad7_baseline` in *Covariates* (Kovariaten) und `sequence` in *Factors* (Faktoren).
4. Öffne *Plots* (Diagramme) und hake unter *Other Plots* (Andere Diagramme) *Marginal effects plots* (Diagramme Marginaler Effekte) an, mit *Confidence intervals* (Konfidenzintervalle) bei 95%.
5. Das Diagramm für `sequence` zeigt die adjustierten Mittelwerte mit denselben Intervallen wie die Tabelle *Marginal Means* (Randmittelwerte) aus Aufgabe 12 (Abbildung 2B).

**Abbildung 2**

*Rohe und adjustierte MDBF-Stimmung nach Periode 1*

![Zwei Felder: rohe Mittelwerte aus der ANOVA, 30,4 und 33,0, und adjustierte Mittelwerte aus der ANCOVA, 30,5 und 32,9, mit sich leicht überlappenden 95%-Konfidenzintervallen in beiden Feldern](figures/week08_fig2_raw_vs_adjusted.png)

*Anmerkung.* Punkte zeigen Mittelwerte, Fehlerbalken zeigen 95%-Konfidenzintervalle. A = rohe Mittelwerte aus der einfaktoriellen ANOVA; B = adjustierte Mittelwerte aus der ANCOVA mit beiden Kovariaten.

Die adjustierten Mittelwerte liegen etwas näher beieinander als die rohen.

**14. Vergleiche *F*, *p*-Wert und Effektstärke von `sequence` in der ANCOVA mit denen in der ANOVA.**

So geht es in JASP:

1. Hake in der ANOVA und in der ANCOVA unter *Display* (Zeige) *Estimates of effect size* (Schätzer der Effektstärke) an.
2. Hake *partial η²* (partielles η²) an.

ANOVA: *F*(1, 77) = 7,28, *p* = ,009, η²<sub>p</sub> = ,086. ANCOVA: *F*(1, 75) = 6,77, *p* = ,011, η²<sub>p</sub> = ,083.

Mit den Kovariaten sinkt *F* ein wenig, *p* steigt ein wenig, und die Effektstärke ändert sich kaum. Die Kovariaten verkleinern das mittlere Quadrat der Residuen, aber sie verkleinern auch den Gruppenunterschied (2,64 auf 2,43 Punkte).

## Schritt 3: Prüfen

**15. Welche Voraussetzungen hat eine ANCOVA?**

- **Unabhängigkeit.** Jede Person gehört zu einer Gruppe und liefert einen Wert.
- **Normalverteilung.** Die Residuen sind ungefähr normalverteilt.
- **Gleiche Varianzen.** Die Residuen streuen in beiden Gruppen gleich stark.
- **Linearität.** Jede Kovariate hängt linear mit der abhängigen Variable zusammen.
- **Homogenität der Regressionssteigungen.** Diese Gerade hat in beiden Gruppen dieselbe Steigung (keine Interaktion Gruppe × Kovariate).
- **Kovariaten unabhängig vom Faktor.** Die Gruppe kann die Kovariaten nicht verändert haben.

**16. Prüfe, ob jede Voraussetzung in deinen Daten erfüllt ist.**

So geht es in JASP:

1. Unabhängigkeit lässt sich nicht testen. Denke an das Design: Kommt jede Person genau einmal vor, in einer Gruppe?
2. Öffne in derselben ANCOVA *Assumption Checks* (Annahmeprüfungen). Hake *Q-Q plot residuals* (Q-Q-Diagramm Residuen) für die Normalverteilung und *Homogeneity tests* (Tests auf Homogenität) für den Levene-Test an.
3. Für einen Test auf Normalverteilung öffne *Export* (Exportieren), hake *Append residuals to data* (Residuen zu Daten hinzufügen) an und gib der Spalte einen Namen. Führe dann *Descriptive Statistics* (Deskriptive Statistiken) für diese Spalte aus und hake unter *Distribution* (Verteilung) *Shapiro-Wilk test* (Shapiro-Wilk-Test) an.
4. Für Linearität und Steigungen öffne *Descriptives Plots* (Deskriptive Diagramme). JASP listet unter *Factors* (Faktoren) auch die Kovariaten. Verschiebe `phq9_baseline` in *Horizontal Axis* (Horizontale Achse) und `sequence` in *Separate Lines* (Verschiedene Linien) und lass *Error bars* (Fehlerbalken) mit 95% angehakt. Weil eine Kovariate auf der horizontalen Achse liegt, zeichnet JASP statt Mittelwerten ein Streudiagramm mit einer Regressionsgeraden und einem Konfidenzband pro Gruppe. Wiederhole das mit `gad7_baseline`.
5. Um die Steigungen zu testen, öffne *Model* (Modell). Markiere in *Components* `sequence` und `phq9_baseline` zusammen (Strg-Klick, am Mac Cmd-Klick) und verschiebe sie in *Model Terms* (Modellterme), wodurch die Interaktion `sequence ✻ phq9_baseline` neben den bereits vorhandenen Haupteffekten hinzukommt. Tu dasselbe mit `gad7_baseline`, sodass beide Interaktionsterme gleichzeitig im Modell sind. Lies das *p* der beiden Interaktionszeilen in der ANCOVA-Tabelle ab und entferne dann beide wieder.
6. Für die Unabhängigkeit der Kovariaten schaue nach, wann sie gemessen wurden, und sieh dir deine t-Tests aus Aufgabe 6 an.

Ergebnisse:

- **Unabhängigkeit: erfüllt** durch das Design. Jede Person liefert genau einen Stimmungswert nach Periode 1.
- **Normalverteilung: erfüllt.** Das Q-Q-Diagramm folgt der Linie, und der Shapiro-Wilk-Test der Residuen findet keine Abweichung, *W* = ,99, *p* = ,83.
- **Gleiche Varianzen: erfüllt.** Levene-Test, *F*(1, 77) = 1,34, *p* = ,25.
- **Linearität: erfüllt.** Die Punktwolken in Abbildung 3 zeigen keine Krümmung.
- **Homogenität der Regressionssteigungen: laut Test erfüllt.** Gruppe × PHQ-9, *p* = ,90; Gruppe × GAD-7, *p* = ,21. Die GAD-7-Steigung ist in der Gruppe music_first flacher (Abbildung 3B), aber die Konfidenzbänder überlappen weit.
- **Kovariaten unabhängig vom Faktor: erfüllt.** Beide wurden zu Baseline gemessen, vor jedem Hören, und die Gruppen unterscheiden sich darin nicht signifikant (Aufgabe 6).

**Abbildung 3**

*MDBF-Stimmung nach Periode 1 in Abhängigkeit von Depression und Angst zu Baseline, nach Sequenzgruppe*

![Zwei Streudiagramme der Stimmung gegen PHQ-9 und GAD-7 mit einer fallenden Regressionsgeraden pro Gruppe; die Gerade der Gruppe music_first liegt über der Geraden der Gruppe audiobook_first und ist flacher, besonders bei GAD-7](figures/week08_fig3_slopes_by_group.png)

*Anmerkung.* Linien zeigen die Regression der Stimmung auf die Kovariate innerhalb jeder Gruppe, schattierte Bänder zeigen ihre 95%-Konfidenzintervalle. Gefüllte Kreise und durchgezogene Linie = music_first; offene Quadrate und gestrichelte Linie = audiobook_first. A = PHQ-9; B = GAD-7. Die Punkte sind leicht gestreut (Jitter).

## Schritt 4: Untersuchen

**17. Führe die ANCOVA nur mit `phq9_baseline` als Kovariate durch.**

So geht es in JASP:

1. Dupliziere die ANCOVA (klicke in der Ausgabe auf den Pfeil neben ihrem Titel und wähle *Duplicate* (Duplizieren)) oder starte eine neue wie in Aufgabe 9.
2. Verschiebe `gad7_baseline` aus *Covariates* (Kovariaten) heraus, sodass nur `phq9_baseline` übrig bleibt.
3. Stelle unter *Display* (Zeige) sicher, dass *Estimates of effect size* (Schätzer der Effektstärke) und *partial η²* (partielles η²) angehakt sind.

Sequenz, *F*(1, 76) = 8,85, *p* = ,004, η²<sub>p</sub> = ,104. PHQ-9, *F*(1, 76) = 10,94, *p* = ,001. Mittleres Quadrat der Residuen 16,7.

**18. Führe die ANCOVA nur mit `gad7_baseline` als Kovariate durch.**

So geht es in JASP:

1. Dupliziere die ANCOVA noch einmal und lass nur `gad7_baseline` in *Covariates* (Kovariaten).
2. Stelle unter *Display* (Zeige) sicher, dass *Estimates of effect size* (Schätzer der Effektstärke) und *partial η²* (partielles η²) angehakt sind, wie in Aufgabe 17.

Sequenz, *F*(1, 76) = 5,38, *p* = ,023, η²<sub>p</sub> = ,066. GAD-7, *F*(1, 76) = 9,91, *p* = ,002. Mittleres Quadrat der Residuen 17,0.

**19. Vergleiche *F*, *p*-Wert und Effektstärke von `sequence` in diesen beiden ANCOVAs mit deinen früheren Ergebnissen.**

So geht es:

1. Stelle die Zeile `sequence` aller vier Analysen in einer Tabelle zusammen.
2. Um die Größe der Differenz in Punkten zu erhalten, öffne in jeder ANCOVA *Marginal Means* (Randmittelwerte) und bilde die Differenz der beiden adjustierten Mittelwerte.

**Tabelle 8**

*Der Effekt von `sequence` mit verschiedenen Kovariaten*

| Kovariaten | *F* | *p* | η²<sub>p</sub> | *MS* der Residuen | Differenz |
|---|---|---|---|---|---|
| Keine (ANOVA) | *F*(1, 77) = 7,28 | ,009 | ,086 | 18,9 | 2,64 |
| Nur PHQ-9 | *F*(1, 76) = 8,85 | ,004 | ,104 | 16,7 | 2,74 |
| Nur GAD-7 | *F*(1, 76) = 5,38 | ,023 | ,066 | 17,0 | 2,18 |
| PHQ-9 und GAD-7 | *F*(1, 75) = 6,77 | ,011 | ,083 | 16,4 | 2,43 |

*Anmerkung.* Alle vier Analysen verwenden dieselben 79 Teilnehmenden. *MS* = mittleres Quadrat. Differenz = music_first minus audiobook_first in MDBF-Punkten (in den ANCOVAs adjustierte Mittelwerte).

**Abbildung 4**

*Differenz der MDBF-Stimmung zwischen den Sequenzgruppen mit verschiedenen Kovariaten*

![Vier Schätzungen der Differenz music_first minus audiobook_first mit 95%-Konfidenzintervallen: 2,64 ohne Kovariaten, 2,74 mit PHQ-9, 2,18 mit GAD-7 und 2,43 mit beiden, alle Intervalle über null](figures/week08_fig4_difference_by_model.png)

*Anmerkung.* Punkte zeigen die Differenz der (adjustierten) Gruppenmittelwerte, Fehlerbalken zeigen 95%-Konfidenzintervalle. Die gestrichelte Linie markiert keine Differenz.

PHQ-9 allein macht den Test von `sequence` stärker: Es verkleinert das mittlere Quadrat der Residuen und lässt die Differenz fast unverändert. GAD-7 allein verkleinert das mittlere Quadrat der Residuen fast genauso stark, macht den Test aber schwächer, weil es die Differenz von 2,64 auf 2,18 herunterzieht: Die Gruppe music_first war zu Beginn etwas weniger ängstlich.

**20. Vergleiche das *F* jeder Kovariate in ihrer ANCOVA mit nur einer Kovariate mit ihrem *F* in der ANCOVA mit beiden Kovariaten.**

So geht es:

1. Lies die Kovariatenzeilen der drei ANCOVAs ab.

**Tabelle 9**

*Jede Kovariate allein und zusammen*

| Kovariate | Allein | Mit der anderen Kovariate |
|---|---|---|
| PHQ-9 | *SS* = 183,3, *F*(1, 76) = 10,94, *p* = ,001 | *SS* = 55,7, *F*(1, 75) = 3,39, *p* = ,070 |
| GAD-7 | *SS* = 167,9, *F*(1, 76) = 9,91, *p* = ,002 | *SS* = 40,4, *F*(1, 75) = 2,46, *p* = ,121 |

*Anmerkung.* *SS* = Quadratsumme vom Typ III.

Jede Kovariate ist allein ein starker Prädiktor der Stimmung und verliert den größten Teil ihrer Quadratsumme und ihrer Signifikanz, wenn die andere im Modell ist.

## Diskussion

**1. Wie interpretierst du deine Ergebnisse?**

Nach Periode 1 berichten Teilnehmende, die gerade Musik hatten, eine bessere Stimmung als Teilnehmende, die gerade Hörbücher hatten, und zwar um 2,64 Punkte (*F*(1, 77) = 7,28, *p* = ,009). Depression und Angst erklären einen guten Teil der Unterschiede zwischen den Personen, aber der Gruppenunterschied bleibt (adjustiert 2,43 Punkte, *F*(1, 75) = 6,77, *p* = ,011). Der Test wird mit beiden Kovariaten nicht stärker, weil die Gruppe music_first zufällig etwas weniger ängstlich war und die Kovariaten deshalb nicht nur das mittlere Quadrat der Residuen, sondern auch den Gruppenunterschied verkleinern.

**2. Kannst du das Testergebnis für `sequence` in deinem Diagramm der adjustierten Gruppenmittelwerte erkennen?**

Nur grob. In Abbildung 2B überlappen die beiden Intervalle ein wenig (31,63 bis 31,80), und doch ist der Test signifikant, *p* = ,011. Wie letzte Woche ist das Diagramm ein Anhaltspunkt, kein Test: Zwei Intervalle können sich leicht überlappen, während der Unterschied zwischen den Mittelwerten signifikant ist. Das Intervall der Differenz selbst, 0,57 bis 4,29 Punkte (Abbildung 4), enthält null nicht.

**3. Warum macht ein kleineres mittleres Quadrat der Residuen den Test von `sequence` trennschärfer?**

*F* ist das mittlere Quadrat von `sequence` geteilt durch das mittlere Quadrat der Residuen. Erklären die Kovariaten einen Teil der Unterschiede zwischen den Personen, wird der Nenner kleiner, sodass derselbe Gruppenunterschied ein größeres *F* und ein kleineres *p* ergibt. In deinem Output hat PHQ-9 allein das mittlere Quadrat der Residuen von 18,9 auf 16,7 gesenkt, und *F* stieg von 7,28 auf 8,85.

**4. Wofür sind die adjustierten Gruppenmittelwerte adjustiert?**

Für die Kovariaten, Depression und Angst. Es sind die mittleren Stimmungswerte, die das Modell für jede Gruppe vorhersagt, wenn beide Gruppen dieselben Depressions- und Angstwerte hätten, nämlich den Durchschnitt der 79 Teilnehmenden (PHQ-9 6,89, GAD-7 6,63). Weil die Gruppe music_first etwas weniger ängstlich war, rutscht ihr adjustierter Mittelwert nach unten (33,02 auf 32,92), und der der Gruppe audiobook_first rutscht nach oben (30,38 auf 30,49).

**5. Was misst die Quadratsumme jeder Kovariate in der ANCOVA mit beiden Kovariaten?**

Den Teil der Varianz der Stimmung, den diese Kovariate allein erklärt, über `sequence` und die andere Kovariate hinaus (Typ III). PHQ-9 und GAD-7 korrelieren zu ,56, also erklären sie vieles gemeinsam. Dieser gemeinsame Teil taucht zusammen mit dem, was mit `sequence` überlappt, in keiner Zeile auf: Es sind die 154,0, die in Aufgabe 10 fehlten. Deshalb wirkt jede Kovariate im gemeinsamen Modell schwach, allein aber stark (Aufgabe 20).

**6. Warum verwendet man Depression und Angst von Baseline und nicht aus Periode 1?**

Eine Kovariate darf nicht vom Faktor verändert worden sein. Baseline wurde vor jedem Hören gemessen, die Gruppen können also keine Unterschiede darin verursacht haben. Depression nach Periode 1 ist selbst ein Ergebnis des Hörens (die Gruppe music_first hatte nach Periode 1 einen niedrigeren PHQ-9, 4,78 gegenüber 7,46). Als Kovariate würde sie einen Teil des Musikeffekts entfernen, den du testen willst.

**7. Wann hilft eine zusätzliche Kovariate nicht?**

- Wenn sie nicht mit der abhängigen Variable zusammenhängt. Sie erklärt nichts, kostet aber trotzdem einen Freiheitsgrad der Residuen, sodass das mittlere Quadrat der Residuen gleich bleibt oder steigt.
- Wenn sie eine Kovariate wiederholt, die schon im Modell ist. GAD-7 zu PHQ-9 hinzuzufügen senkte das mittlere Quadrat der Residuen nur von 16,7 auf 16,4.
- Wenn sich die Gruppen darin unterscheiden. Ein Teil des Gruppenunterschieds wird dann der Kovariate zugeschrieben, wie bei GAD-7 allein, wo *F* von 7,28 auf 5,38 fiel.
- Wenn der Faktor sie verändert hat (Diskussionsfrage 6).
