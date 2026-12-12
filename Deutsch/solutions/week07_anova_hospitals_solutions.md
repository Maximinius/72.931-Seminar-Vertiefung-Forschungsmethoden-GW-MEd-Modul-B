# Lösungen: Woche 7: Kliniken vergleichen (einfaktorielle ANOVA)

Datei: `pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv` (80 Personen, sechs Kliniken).

Die Analyse folgt fünf Schritten: die Gruppen beschreiben, den Gesamtunterschied testen, die Voraussetzungen prüfen, nachtesten, welche Gruppen sich unterscheiden, und untersuchen, warum. Die Schritte 2 bis 4 laufen alle innerhalb einer einzigen ANOVA in JASP, du richtest sie also nur einmal ein. Die Menünamen stehen auf Englisch, in Klammern findest du die deutsche Bezeichnung, falls JASP bei dir auf Deutsch läuft.

## Schritt 1: Beschreiben

**1. Wie groß sind Mittelwert und Standardabweichung von `updrs3_baseline` in jeder Klinik?**

So geht es in JASP:

1. Öffne die Datendatei.
2. Klicke im Menüband auf *Descriptives* (Deskriptive Statistik) und wähle *Descriptive Statistics* (Deskriptive Statistiken).
3. Verschiebe `updrs3_baseline` in *Variables* (Variablen).
4. Verschiebe `hospital` in *Split* (Aufteilung).
5. Prüfe unter *Statistics* (Statistiken), dass *Valid* (Gültig), *Mean* (Mittelwert) und *Std. deviation* (Std.-Abweichung) angehakt sind.

**Tabelle 1**

*MDS-UPDRS Teil III zu Baseline nach Klinik*

| Klinik | *n* | *M* | *SD* | 95% CI |
|---|---|---|---|---|
| Charite | 14 | 27,6 | 7,3 | [23,4; 31,8] |
| Beelitz | 14 | 30,4 | 8,0 | [25,8; 35,1] |
| UKE | 14 | 27,9 | 8,8 | [22,8; 33,0] |
| Leipzig | 14 | 33,4 | 13,7 | [25,5; 41,3] |
| Naumburg | 12 | 33,3 | 7,8 | [28,4; 38,3] |
| Haukeland | 12 | 40,6 | 13,2 | [32,2; 49,0] |

*Anmerkung.* CI = Konfidenzintervall des Mittelwerts.

Haukeland hat den höchsten Mittelwert, etwa 13 Punkte über Charite und UKE. Leipzig und Haukeland haben auch die größte Streuung.

**2. Zeichne den Mittelwert von `updrs3_baseline` jeder Klinik mit 95%-Konfidenzintervallen.**

So geht es in JASP:

1. Klicke im Menüband auf *ANOVA* und wähle unter *Classical* (Klassisch) die Option *ANOVA*.
2. Verschiebe `updrs3_baseline` in *Dependent Variable* (Abhängige Variable).
3. Verschiebe `hospital` in *Fixed Factors* (Feste Faktoren).
4. Öffne den Abschnitt *Descriptives Plots* (Deskriptive Diagramme).
5. Verschiebe `hospital` in *Horizontal Axis* (Horizontale Achse).
6. Setze ein Häkchen bei *Display error bars* und wähle *Confidence interval* (Konfidenzintervall) mit *Interval* (Intervall) 95%.

Lass diese Analyse geöffnet. Die Aufgaben 3 bis 12 fügen ihr alle weitere Optionen hinzu.

**Abbildung 1**

*Mittlerer MDS-UPDRS-Teil-III-Wert zu Baseline nach Klinik*

![Mittelwerte und 95%-Konfidenzintervalle der motorischen Werte zu Baseline für die sechs Kliniken, einzelne Personen als graue Punkte](figures/week07_fig1_updrs_by_hospital.png)

*Anmerkung.* Schwarze Punkte zeigen Mittelwerte, Fehlerbalken zeigen 95%-Konfidenzintervalle und graue Punkte zeigen einzelne Personen.

Haukeland liegt am höchsten.

## Schritt 2: Testen

**3. Teste mit einer einfaktoriellen ANOVA, ob sich die Kliniken in `updrs3_baseline` unterscheiden.**

So geht es in JASP:

1. Die ANOVA-Tabelle erscheint, sobald die abhängige Variable und der feste Faktor eingetragen sind (Aufgabe 2).
2. Lies in der Zeile `hospital` ab: *F*, die beiden Freiheitsgrade (aus der Zeile `hospital` und der Zeile `Residuals`) und *p*.

Die Kliniken unterscheiden sich, *F*(5, 74) = 2,88, *p* = ,020.

**4. Berechne die mittleren Quadrate aus den Quadratsummen und Freiheitsgraden in der ANOVA-Tabelle.**

So geht es:

1. Nimm aus der ANOVA-Tabelle die *Sum of Squares* (Quadratsumme) und *df* jeder Zeile.
2. Teile die Quadratsumme durch ihre Freiheitsgrade.

**Tabelle 2**

*Einfaktorielle ANOVA des MDS-UPDRS-Teil-III-Werts zu Baseline nach Klinik*

| Quelle | *SS* | *df* | *MS* | *F* | *p* |
|---|---|---|---|---|---|
| Klinik | 1472,3 | 5 | 1472,3 / 5 = 294,5 | 2,88 | ,020 |
| Residuen | 7554,6 | 74 | 7554,6 / 74 = 102,1 | | |

*Anmerkung.* *SS* = Quadratsumme; *MS* = mittleres Quadrat.

**5. Berechne den F-Wert aus deinen mittleren Quadraten.**

So geht es:

1. Teile das mittlere Quadrat für `hospital` durch das mittlere Quadrat der Residuen.

*F* = 294,5 / 102,1 = 2,88.

F vergleicht die Variation zwischen den Klinikmittelwerten mit der Variation zwischen den Personen innerhalb einer Klinik. Würden sich die Kliniken nicht unterscheiden, würden beide dasselbe schätzen, und F läge nahe bei 1.

**6. Wie kommen die Freiheitsgrade von `hospital` zustande?**

Es gibt 6 Kliniken, also *df* = 6 − 1 = 5. Sobald der Gesamtmittelwert und fünf Klinikmittelwerte bekannt sind, ist der sechste Mittelwert festgelegt. Die Freiheitsgrade der Residuen ergeben sich aus der Zahl der Personen minus der Zahl der Gruppen, 80 − 6 = 74.

**7. Wie groß ist der Unterschied zwischen den Kliniken?**

So geht es in JASP:

1. Setze in derselben ANOVA unter *Display* (Zeige) ein Häkchen bei *Estimates of effect size* (Schätzer der Effektstärke).
2. Setze ein Häkchen bei *η²* und *ω²*.

η² = ,16, also liegen 16% der Varianz der motorischen Werte zu Baseline zwischen den Kliniken. Du kannst es von Hand nachrechnen: 1472,3 / (1472,3 + 7554,6) = ,16. ω² = ,11 ist die weniger verzerrte Schätzung für die Population. In Rohpunkten ist die größte Differenz Haukeland minus Charite, 13,0 Punkte.

## Schritt 3: Prüfen

**8. Was sind die Voraussetzungen einer einfaktoriellen ANOVA?**

- **Unabhängigkeit.** Jede Person gehört zu einer Klinik und liefert einen Wert.
- **Normalverteilung.** Die Residuen (jeder Wert minus der Mittelwert seiner Klinik) sind ungefähr normalverteilt.
- **Gleiche Varianzen.** Die Streuung ist in jeder Klinik ähnlich.

**9. Prüfe, ob jede Voraussetzung in deinen Daten erfüllt ist.**

So geht es in JASP:

1. Unabhängigkeit lässt sich nicht testen. Denke über das Design nach: Kommt jede Person nur einmal vor, in einer Klinik?
2. Öffne in derselben ANOVA *Assumption Checks* (Annahmeprüfungen).
3. Setze ein Häkchen bei *Homogeneity tests* (Tests auf Homogenität) für den Levene-Test auf gleiche Varianzen.
4. Setze ein Häkchen bei *Q-Q plot of residuals* (Q-Q-Diagramm der Residuen) für die Normalverteilung.
5. Für einen Test auf Normalverteilung innerhalb jeder Klinik gehst du zurück zu deiner Analyse *Descriptive Statistics* (Deskriptive Statistiken) aus Aufgabe 1 und setzt unter *Distribution* (Verteilung) ein Häkchen bei *Shapiro-Wilk test* (Shapiro-Wilk-Test).

Ergebnisse:

- **Unabhängigkeit: erfüllt** durch das Design.
- **Normalverteilung: ungefähr erfüllt.** Das Q-Q-Diagramm (Abbildung 2) folgt der Linie bis auf die drei höchsten Werte, die nach oben abknicken. Die Residuen sind leicht rechtsschief. Innerhalb jeder Klinik findet der Shapiro-Wilk-Test keine Abweichung von der Normalverteilung (alle *p* > ,05).
- **Gleiche Varianzen: laut Test erfüllt.** Levene-Test, *F*(5, 74) = 1,10, *p* = ,37. Die Standardabweichungen reichen trotzdem von 7,3 bis 13,7.

**Abbildung 2**

*Q-Q-Diagramm der ANOVA-Residuen*

![Standardisierte Residuen gegen theoretische Normalquantile, nahe an der Diagonalen bis auf die drei höchsten Punkte](figures/week07_fig2_qq_residuals.png)

*Anmerkung.* Punkte auf der Diagonalen würden perfekt normalverteilte Residuen bedeuten.

**10. Was könntest du tun, wenn eine Voraussetzung nicht erfüllt ist?**

- Ungleiche Varianzen: eine Welch- oder Brown-Forsythe-ANOVA, die keine gleichen Varianzen voraussetzen.
- Nicht normalverteilte Residuen: der rangbasierte Kruskal-Wallis-Test oder eine Transformation der Zielvariable (zum Beispiel der Logarithmus).

**11. Führe die alternative Analyse durch, die du gewählt hast.**

So geht es in JASP:

- **Welch oder Brown-Forsythe:** Setze in derselben ANOVA unter *Assumption Checks* (Annahmeprüfungen) ein Häkchen bei *Welch* oder *Brown-Forsythe* unter *Homogeneity corrections* (Homogenitätskorrekturen). JASP fügt der ANOVA-Tabelle für jede der beiden eine Zeile hinzu.
- **Kruskal-Wallis:** Öffne in derselben ANOVA *Nonparametrics* (Nichtparametrische Tests) und verschiebe `hospital` nach rechts.
- **Log-Transformation:**
  1. Klicke oben rechts in der Datenansicht auf das *+*, um *Create Computed Column* (Berechnete Spalte anlegen) zu öffnen.
  2. Gib bei *Name* einen Namen ein, zum Beispiel `log_updrs3_baseline`, wähle *Define column through R code* (Spalte per R-Code definieren), setze den Typ auf *Scale* (Metrisch) und klicke auf *Create Column* (Spalte anlegen).
  3. Gib `log(updrs3_baseline)` in das Feld für den R-Code ein und klicke auf *Compute column* (Spalte berechnen). Die neue Spalte enthält den natürlichen Logarithmus jedes Werts.
  4. Klicke im Menüband auf *ANOVA* und wähle unter *Classical* (Klassisch) die Option *ANOVA*. Verschiebe die neue Spalte in *Dependent Variable* (Abhängige Variable) und `hospital` in *Fixed Factors* (Feste Faktoren).
  5. Lies in der Zeile `hospital` *F*, die Freiheitsgrade und *p* ab.

**Tabelle 3**

*Robustheit des Klinikunterschieds*

| Analyse | Ergebnis |
|---|---|
| Standard-ANOVA | *F*(5, 74) = 2,88, *p* = ,020 |
| Welch | *F*(5; 33,9) = 2,34, *p* = ,063 |
| Brown-Forsythe | *F*(5; 55,7) = 2,86, *p* = ,023 |
| Kruskal-Wallis | *H*(5) = 11,28, *p* = ,046 |
| ANOVA des logarithmierten Werts | *F*(5, 74) = 2,62, *p* = ,031 |

*Anmerkung.* *H* = Kruskal-Wallis-Statistik.

Vier von fünf Analysen ergeben *p* < ,05, und Welch ergibt *p* = ,063. Das Muster ist stabil, aber der Befund ist grenzwertig, deshalb sollte der *p*-Wert allein die Schlussfolgerung nicht tragen.

## Schritt 4: Nachtesten

**12. Welche Kliniken unterscheiden sich voneinander?**

So geht es in JASP:

1. Öffne in derselben ANOVA *Post Hoc Tests* (Post-hoc-Tests).
2. Verschiebe `hospital` nach rechts.
3. Prüfe, dass *Tukey* unter *Correction* (Korrektur) angehakt ist.
4. Setze ein Häkchen bei *Confidence intervals* (Konfidenzintervalle), um zu sehen, wie genau jede Differenz ist.

Haukeland liegt höher als Charite (+13,0, 95%-Konfidenzintervall [1,4; 24,6], *p*<sub>Tukey</sub> = ,019) und UKE (+12,7, 95%-Konfidenzintervall [1,0; 24,3], *p*<sub>Tukey</sub> = ,025). Haukeland unterscheidet sich nicht signifikant von Beelitz (*p* = ,12), Leipzig (*p* = ,46) oder Naumburg (*p* = ,50). Kein anderes Paar unterscheidet sich.

## Schritt 5: Untersuchen

**13. Welche Variablen in `data_dictionary.csv` würden zeigen, ob die Personen in einer Klinik mit hohen motorischen Werten wirklich kränker sind?**

Gute Kandidaten messen den Schweregrad, ohne vom Urteil derselben untersuchenden Person abzuhängen:

- Medikamentendosis (`levodopa_mg_day`): kränkere Personen brauchen meist mehr
- Krankheitsstadium (`hoehn_yahr`)
- Krankheitsdauer (`disease_duration_years`)
- Kognition (`moca_total`)
- ein Zeittest (`tmt_a_baseline`), den eine Stoppuhr misst und bei dem eine bewertende Person das Ergebnis nicht beeinflussen kann

**14. Vergleiche die Kliniken in jeder Variable, die du ausgewählt hast.**

So geht es in JASP:

1. Starte eine neue ANOVA (oder dupliziere die erste) mit einer deiner Variablen als *Dependent Variable* (Abhängige Variable) und `hospital` als *Fixed Factor*.
2. Füge einen *Descriptives Plot* (Deskriptive Diagramme) mit 95%-Konfidenzintervallen hinzu, wie in Aufgabe 2.
3. Wiederhole das für jede Variable.
4. Für die Mittelwerte der Kliniken klickst du im Menüband auf *Descriptives* (Deskriptive Statistik) und wählst *Descriptive Statistics* (Deskriptive Statistiken).
5. Verschiebe alle Variablen, die du ausgewählt hast, in *Variables* (Variablen) und `hospital` in *Split* (Aufteilung).
6. Prüfe unter *Statistics* (Statistiken), dass *Mean* (Mittelwert) angehakt ist. Lies für jede Variable den Mittelwert jeder Klinik ab.
7. Fülle Tabelle 4 aus. Nimm *F* und *p* aus der Zeile `hospital` der jeweiligen ANOVA. *M* für Haukeland ist der Mittelwert von Haukeland. Der Bereich der anderen fünf reicht vom niedrigsten bis zum höchsten Mittelwert der übrigen fünf Kliniken.

**Tabelle 4**

*Maße für den Schweregrad nach Klinik*

| Variable | *F*(5, 74) | *p* | Haukeland *M* | Bereich der anderen fünf *M* |
|---|---|---|---|---|
| Levodopa (mg/Tag) | 0,20 | ,962 | 529 | 532 bis 593 |
| Hoehn-und-Yahr-Stadium | 1,04 | ,402 | 2,2 | 2,0 bis 2,6 |
| Krankheitsdauer (Jahre) | 1,09 | ,375 | 6,4 | 5,2 bis 8,7 |
| MoCA-Gesamtwert | 0,85 | ,521 | 26,6 | 25,4 bis 26,7 |
| TMT-A zu Baseline (s) | 3,29 | ,010 | 42,2 | 34,3 bis 49,8 |

*Anmerkung.* *M* = Mittelwert. TMT-A = Trail Making Test A.

**Abbildung 3**

*Maße für den Schweregrad nach Klinik*

![Fünf Teilabbildungen mit Mittelwerten und 95%-Konfidenzintervallen je Klinik für Levodopa-Dosis, Hoehn-und-Yahr-Stadium, Krankheitsdauer, MoCA und TMT-A; Haukeland liegt in jeder Teilabbildung im Bereich der anderen Kliniken, außer bei Levodopa, wo es knapp darunter liegt](figures/week07_fig3_detective.png)

*Anmerkung.* Punkte zeigen Mittelwerte und Fehlerbalken zeigen 95%-Konfidenzintervalle. Haukeland ist schwarz dargestellt. A = Levodopa-Dosis; B = Hoehn-und-Yahr-Stadium; C = Krankheitsdauer; D = Montreal Cognitive Assessment; E = Trail Making Test A.

Medikation, Stadium, Dauer und Kognition unterscheiden sich nicht zwischen den Kliniken, und Haukeland liegt bei allen im Bereich der anderen, bei Levodopa knapp darunter. Beim TMT-A gibt es zwar einen Unterschied, aber er kommt daher, dass UKE schnell und Naumburg langsam ist. Haukeland liegt in der Mitte. Keine Variable spricht dafür, dass die Personen in Haukeland kränker sind.

**15. Vergleiche die Kliniken in `updrs3_period1` und `updrs3_period2`.**

So geht es in JASP:

1. Führe dieselbe ANOVA und dasselbe Diagramm der Mittelwerte wie in den Aufgaben 2 und 3 aus, einmal mit `updrs3_period1` und einmal mit `updrs3_period2` als abhängiger Variable.
2. Öffne deine Analyse *Descriptive Statistics* (Deskriptive Statistiken) aus Aufgabe 1 und verschiebe zusätzlich `updrs3_period1` und `updrs3_period2` in *Variables* (Variablen). `hospital` bleibt in *Split* (Aufteilung). Lies den *Mean* (Mittelwert) jeder Klinik ab.
3. Fülle Tabelle 5 aus. *M* für Haukeland ist der Mittelwert von Haukeland. Der Bereich der anderen fünf reicht vom niedrigsten bis zum höchsten Mittelwert der übrigen fünf Kliniken.
4. Für den Abstand zwischen Haukeland und den anderen Kliniken addierst du die Mittelwerte der fünf Kliniken außer Haukeland und teilst durch 5. Für `updrs3_period1`: (26,1 + 30,7 + 26,5 + 30,9 + 32,2) / 5 = 29,3.
5. Ziehe diesen Durchschnitt vom Mittelwert von Haukeland ab: 41,2 − 29,3 = 11,9. Rechne dasselbe für `updrs3_period2` (40,1 − 28,1 = 12,0) und für `updrs3_baseline` mit den Mittelwerten aus Tabelle 1 (40,6 − 30,5 = 10,1).

**Tabelle 5**

*MDS-UPDRS Teil III nach Klinik, nach Periode 1 und nach Periode 2*

| Variable | *F*(5, 74) | *p* | Haukeland *M* | Bereich der anderen fünf *M* |
|---|---|---|---|---|
| `updrs3_period1` | 3,47 | ,007 | 41,2 | 26,1 bis 32,2 |
| `updrs3_period2` | 2,84 | ,021 | 40,1 | 24,3 bis 30,7 |

*Anmerkung.* *M* = Mittelwert.

**Abbildung 4**

*Mittlerer MDS-UPDRS-Teil-III-Wert nach Klinik zu drei Visiten*

![Drei Teilabbildungen für Baseline, Periode 1 und Periode 2, in jeder liegt Haukeland am höchsten](figures/week07_fig4_updrs_visits.png)

*Anmerkung.* Punkte zeigen Mittelwerte und Fehlerbalken zeigen 95%-Konfidenzintervalle. Haukeland ist schwarz dargestellt.

Haukeland liegt bei jeder Visite am höchsten, und der Abstand zum Durchschnitt der anderen Kliniken beträgt jedes Mal 10 bis 12 Punkte.

## Diskussion

**1. Wie interpretierst du deine Ergebnisse?**

Die motorischen Werte unterscheiden sich zwischen den Kliniken, und der Unterschied geht von Haukeland aus. Haukeland hat bei jeder Visite hohe Werte, doch die Personen dort sind bei Medikation, Stadium, Dauer, Kognition und einem Zeittest unauffällig. Nur der von Fachpersonen bewertete Wert fällt auf, was auf die Person hindeutet, die die Bewertung vornimmt, und nicht auf kränkere Teilnehmende.

**2. Siehst du die Ergebnisse der Post-hoc-Tests in deinem Diagramm?**

Größtenteils. In Abbildung 1 sind die beiden Paare, die sich in den Post-hoc-Tests unterscheiden, diejenigen, bei denen sich die Intervalle kaum überlappen (Haukeland und UKE) oder gar nicht überlappen (Haukeland und Charite). Wo sich die Intervalle deutlich überlappen, wie bei Haukeland mit Leipzig und Naumburg, finden die Post-hoc-Tests keinen Unterschied.

Das Diagramm ist ein Anhaltspunkt, kein Test. Zwei Mittelwerte können sich signifikant unterscheiden, auch wenn sich ihre 95%-Intervalle etwas überlappen, und die Tukey-Korrektur macht jeden Vergleich strenger, als das Diagramm vermuten lässt.

**3. Was sagt ein signifikantes F aus?**

Dass sich mindestens ein Klinikmittelwert von den anderen unterscheidet. Es sagt nicht, welche Kliniken sich unterscheiden, in welche Richtung oder warum. Welche, beantworten die Post-hoc-Tests.

**4. Wie viele t-Tests bräuchtest du, um jedes Paar von Kliniken zu vergleichen?**

So geht es:

1. Kombiniere jede Klinik mit jeder der anderen Kliniken: 6 Kliniken × 5 Partner = 30.
2. Jedes Paar ist doppelt gezählt (Charite mit UKE und UKE mit Charite), also teile durch 2.

6 × 5 / 2 = 15.

**5. Wenn jeder t-Test mit einer Wahrscheinlichkeit von 5% ein falsch positives Ergebnis liefert, wie groß ist dann die Wahrscheinlichkeit für mindestens ein falsch positives Ergebnis über alle Tests hinweg?**

So geht es:

1. Ein t-Test hat eine Wahrscheinlichkeit von 5% für ein falsch positives Ergebnis, also ist die Wahrscheinlichkeit für kein falsch positives Ergebnis 1 − ,05 = ,95.
2. Damit alle *k* Tests kein falsch positives Ergebnis liefern, multiplizierst du die Wahrscheinlichkeiten: ,95<sup>*k*</sup>. Für *k* = 15 Tests ist ,95<sup>15</sup> = ,463.
3. Die Wahrscheinlichkeit für mindestens ein falsch positives Ergebnis ist 1 minus diesen Wert: 1 − ,95<sup>*k*</sup> = 1 − ,463 = ,537, gerundet ,54.

1 − ,95<sup>15</sup> = ,54. Das ist die familienweise Fehlerrate. Eine ANOVA mit anschließenden korrigierten Post-hoc-Tests hält sie bei ,05.

**Abbildung 5**

*Wahrscheinlichkeit für mindestens ein falsch positives Ergebnis nach Anzahl der Tests*

![Kurve, die von ,05 bei einem Test auf etwa ,79 bei 30 Tests ansteigt, mit 15 Tests bei ,54 markiert](figures/week07_fig5_familywise_error.png)

*Anmerkung.* Jeder Test verwendet α = ,05, und die Tests werden als unabhängig angenommen. Die gestrichelte Linie markiert ,05.

**6. Was für ein Forschungsdesign ist ein Vergleich zwischen Kliniken?**

Quasiexperimentell (beobachtend). Die Kliniken sind bestehende Gruppen, und die Personen wurden ihnen nicht zufällig zugeteilt.

**7. Was kann dieses Design darüber aussagen, warum sich die Kliniken unterscheiden?**

Für sich genommen nichts. Ohne Randomisierung kann ein Unterschied von den Personen, von der Behandlung oder von der Messung kommen. Das Design zeigt, dass sich die Werte unterscheiden, und nur zusätzliche Hinweise wie die Vergleiche in Schritt 5 können eingrenzen, warum.

**8. Könnte ein Unterschied zwischen den Kliniken den Vergleich von Musik und Hörbuch gefährden?**

Kaum. Jede Person hört sowohl Musik als auch Hörbücher, also wird jede Person mit sich selbst verglichen. Eine bewertende Person, die alle um 10 Punkte zu hoch einstuft, tut das in beiden Bedingungen, und der Versatz hebt sich auf. Die Reihenfolge ist außerdem in jeder Klinik ausbalanciert. Ein Klinikunterschied würde bei einem Vergleich zwischen verschiedenen Personen eine Rolle spielen, oder wenn eine Klinik mitten in der Studie die bewertende Person wechselt.
