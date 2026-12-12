# Woche 3: Korrelation

Unsere erste richtige Analyse: eine Korrelation.

## Die Frage

Schlafen Personen mit mehr nichtmotorischen Symptomen weniger?

## Bevor du anfängst

Der Schlaf wurde bei jedem Besuch erfragt: „Wie viele Stunden hast du letzte Nacht geschlafen?“ Wie gut, glaubst du, zeigt eine einzelne Nacht, wie jemand üblicherweise schläft? Denk an deine eigene letzte Woche.

## In JASP öffnen

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

Schlage `nmsquest_total` und die vier `sleep_`-Spalten in `data_dictionary.csv` nach.

## Was du dir ansehen sollst

- Korreliert `nmsquest_total` mit dem Schlaf? Korreliere es mit jeder der vier Schlafnächte einzeln. Sieh dir die Streudiagramme mit Regressionsgerade und Konfidenzband an, nicht nur die Zahlen.
- Korrelieren die vier Schlafnächte miteinander? Wie stark?
- Berechne, wenn du kannst, für jede Person den Mittelwert der ersten drei Nächte. Korreliert er mit `nmsquest_total`? Warum nur die ersten drei Nächte?
- Korrelieren `phq9_baseline`, `gad7_baseline` und `nmsquest_total` miteinander?
- Vergleiche Pearsons *r*, Spearmans Rho und Kendalls Tau. Unterscheiden sie sich?

## Diskussion

- Wie interpretierst du die vier Korrelationen der einzelnen Nächte? Sind sie in jeder Nacht gleich?
- Was sagen die Korrelationen zwischen den Schlafnächten darüber aus, wie gut eine einzelne Nacht den üblichen Schlaf einer Person misst?
- Wie interpretierst du das Ergebnis für den Mittelwert mehrerer Nächte im Vergleich zu den einzelnen Nächten?
- Wie interpretierst du das Korrelationsmuster zwischen Depression, Angst und nichtmotorischen Symptomen?
- Wann würdest du Spearmans Rho oder Kendalls Tau statt Pearsons *r* wählen? Welche Art von Variablen braucht jedes dieser Maße?
- Wird die Frage dieser Woche mit einem korrelativen oder einem experimentellen Design beantwortet? Was kannst du über Ursache und Wirkung schließen, und was nicht?

## Wenn du früher fertig bist

Eine Kollegin oder ein Kollege hat nur die Baseline-Nacht benutzt, um die Frage dieser Woche zu beantworten. Was würdest du ihr oder ihm sagen?

Öffne dann `pd-music-crossover/derivatives/jasp-ready/cleaned/tapping_wide_by_session.csv`. Korreliert `updrs3_baseline` mit `tap_sd_90bpm_baseline` (beide stehen in `data_dictionary.csv`)? Wie sieht es mit `disease_duration_years` und `moca_total` aus? Wie stark sind diese Korrelationen im Vergleich zu den Schlafkorrelationen, und wie interpretierst du den Unterschied?
