# Woche 8: Stimmung nach der ersten Periode (ANCOVA)

Nach der ersten Periode hatte die eine Hälfte unserer Teilnehmenden vier Wochen Musik hinter sich und die andere Hälfte vier Wochen Hörbücher. Letzte Woche hat die ANOVA Gruppen verglichen, diese Woche kommen Kovariaten dazu.

## Die Frage

Unterscheidet sich die Stimmung nach der ersten Periode zwischen den beiden Gruppen, und ändert sich das, wenn Depression und Angst berücksichtigt werden?

## In JASP öffnen

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## Was du dir ansehen sollst

### Beschreiben

1. Hat jede teilnehmende Person einen Wert bei jeder Variablen, die du brauchst?
2. Entferne die Teilnehmenden mit einem fehlenden Wert aus den Daten.
3. Wie groß sind Mittelwert und Standardabweichung von `mdbf_gs_period1` in jeder `sequence`-Gruppe?
4. Zeichne ein Diagramm des Mittelwerts von `mdbf_gs_period1` in jeder `sequence`-Gruppe mit 95%-Konfidenzintervallen.
5. Sind `phq9_baseline` und `gad7_baseline` mit `mdbf_gs_period1` korreliert?
6. Vergleiche die beiden `sequence`-Gruppen in `phq9_baseline` und `gad7_baseline`.

### Testen

7. Teste mit einer einfaktoriellen ANOVA, ob sich die `sequence`-Gruppen in `mdbf_gs_period1` unterscheiden.
8. Zerlege die Gesamtquadratsumme in den Prozentanteil, der durch `sequence` erklärt wird, und den Prozentanteil, der unerklärt bleibt.
9. Führe die Analyse noch einmal als ANCOVA durch, mit `phq9_baseline` und `gad7_baseline` als Kovariaten.
10. Zerlege die Gesamtquadratsumme in den Prozentanteil, den jeder Term erklärt, und den Prozentanteil, der unerklärt bleibt.
11. Vergleiche das mittlere Quadrat der Residuen der ANCOVA mit dem der ANOVA.
12. Wie lauten die adjustierten Gruppenmittelwerte?
13. Zeichne ein Diagramm der adjustierten Gruppenmittelwerte mit 95%-Konfidenzintervallen.
14. Vergleiche *F*, *p*-Wert und Effektstärke von `sequence` in der ANCOVA mit denen in der ANOVA.

### Prüfen

15. Welche Voraussetzungen hat eine ANCOVA?
16. Prüfe, ob jede Voraussetzung in deinen Daten erfüllt ist.

### Untersuchen

17. Führe die ANCOVA nur mit `phq9_baseline` als Kovariate durch.
18. Führe die ANCOVA nur mit `gad7_baseline` als Kovariate durch.
19. Vergleiche *F*, *p*-Wert und Effektstärke von `sequence` in diesen beiden ANCOVAs mit deinen früheren Ergebnissen.
20. Vergleiche das *F* jeder Kovariate in ihrer ANCOVA mit nur einer Kovariate mit ihrem *F* in der ANCOVA mit beiden Kovariaten.

## Diskussion

1. Wie interpretierst du deine Ergebnisse?
2. Kannst du das Testergebnis für `sequence` in deinem Diagramm der adjustierten Gruppenmittelwerte erkennen?
3. Warum macht ein kleineres mittleres Quadrat der Residuen den Test von `sequence` trennschärfer?
4. Wofür sind die adjustierten Gruppenmittelwerte adjustiert?
5. Was misst die Quadratsumme jeder Kovariate in der ANCOVA mit beiden Kovariaten?
6. Warum verwendet man Depression und Angst von Baseline und nicht aus Periode 1?
7. Wann hilft eine zusätzliche Kovariate nicht?

## Wenn du früher fertig bist

1. Wiederhole die Aufgaben 7 bis 14 mit `updrs3_period1` als abhängiger Variable.
