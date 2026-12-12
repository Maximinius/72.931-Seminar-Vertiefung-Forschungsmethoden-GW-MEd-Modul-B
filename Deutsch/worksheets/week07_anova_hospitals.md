# Woche 7: Kliniken vergleichen (einfaktorielle ANOVA)

Unsere Teilnehmenden kommen aus sechs Kliniken. Ein t-Test vergleicht zwei Gruppen, aber was machst du bei sechs?

## Die Frage

Unterscheiden sich die motorischen Symptome zwischen den Kliniken, und warum?

## In JASP öffnen

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## Was du dir ansehen sollst

### Beschreiben

1. Wie groß sind Mittelwert und Standardabweichung von `updrs3_baseline` in jeder Klinik?
2. Zeichne den Mittelwert von `updrs3_baseline` jeder Klinik mit 95%-Konfidenzintervallen.

### Testen

3. Teste mit einer einfaktoriellen ANOVA, ob sich die Kliniken in `updrs3_baseline` unterscheiden.
4. Berechne die mittleren Quadrate aus den Quadratsummen und Freiheitsgraden in der ANOVA-Tabelle.
5. Berechne den F-Wert aus deinen mittleren Quadraten.
6. Wie kommen die Freiheitsgrade von `hospital` zustande?
7. Wie groß ist der Unterschied zwischen den Kliniken?

### Prüfen

8. Was sind die Voraussetzungen einer einfaktoriellen ANOVA?
9. Prüfe, ob jede Voraussetzung in deinen Daten erfüllt ist.
10. Was könntest du tun, wenn eine Voraussetzung nicht erfüllt ist?
11. Führe die alternative Analyse durch, die du gewählt hast.

### Nachtesten

12. Welche Kliniken unterscheiden sich voneinander?

### Untersuchen

13. Welche Variablen in `data_dictionary.csv` würden zeigen, ob die Personen in einer Klinik mit hohen motorischen Werten wirklich kränker sind?
14. Vergleiche die Kliniken in jeder Variable, die du ausgewählt hast.
15. Vergleiche die Kliniken in `updrs3_period1` und `updrs3_period2`.

## Diskussion

1. Wie interpretierst du deine Ergebnisse?
2. Siehst du die Ergebnisse der Post-hoc-Tests in deinem Diagramm?
3. Was sagt ein signifikantes F aus?
4. Wie viele t-Tests bräuchtest du, um jedes Paar von Kliniken zu vergleichen?
5. Wenn jeder t-Test mit einer Wahrscheinlichkeit von 5% ein falsch positives Ergebnis liefert, wie groß ist dann die Wahrscheinlichkeit für mindestens ein falsch positives Ergebnis über alle Tests hinweg?
6. Was für ein Forschungsdesign ist ein Vergleich zwischen Kliniken?
7. Was kann dieses Design darüber aussagen, warum sich die Kliniken unterscheiden?
8. Könnte ein Unterschied zwischen den Kliniken den Vergleich von Musik und Hörbuch gefährden?

## Wenn du früher fertig bist

1. Schreibe einen Satz für den Methodenteil eines künftigen Protokolls, der den Vergleich der Kliniken erleichtern würde.
