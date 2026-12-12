# Woche 2: Umgang mit fehlenden Daten

Letzte Woche haben wir nach Werten gesucht, die nicht da sein sollten. Diese Woche ist es umgekehrt: Es geht um Werte, die da sein sollten, aber fehlen.

## Die Frage

Wer ist nicht zum Follow-up-Besuch wiedergekommen, und können wir den Follow-up-Daten trotzdem vertrauen?

## Bevor du anfängst

Acht Wochen nach der letzten Hörphase wurden alle zu einem Follow-up-Besuch eingeladen. Welche Gründe könnte ein Mensch mit Parkinson haben, nicht wiederzukommen? Hätte einer dieser Gründe etwas damit zu tun, wie es der Person ging?

## In JASP öffnen

`pd-music-crossover/derivatives/jasp-ready/cleaned/clinical_wide_by_session.csv`

## Was du dir ansehen sollst

- Wie viele Werte fehlen für jede Variable bei jedem Besuch? Bei welchem Besuch fehlen die meisten Werte?
- Wer ist nicht wiedergekommen (`completed_followup`)? Aus welchen Kliniken und aus welcher Sequenz kommen diese Personen?
- Vergleiche die Personen, die wiedergekommen sind, mit denen, die nicht wiedergekommen sind, bei Baseline: `phq9_baseline`, `gad7_baseline`, `mdbf_gs_baseline` und `updrs3_baseline`. Zeichne die Baseline-Mittelwerte beider Gruppen mit Fehlerbalken.
- Angenommen, du analysierst nur Personen mit vollständigen Daten. Wie hoch ist der PHQ-9-Mittelwert bei Baseline für die Personen, die wiedergekommen sind? Und für alle? Unterscheiden sich die beiden?
- Sieh dir den PHQ-9-Mittelwert beim Follow-up an. Welche Personen beschreibt dieser Mittelwert?

## Diskussion

- Was bedeuten "völlig zufällig fehlend" (MCAR), "zufällig fehlend" (MAR) und "nicht zufällig fehlend" (MNAR)? Welche Form beschreibt den Dropout beim Follow-up? Welche Hinweise hast du, und was kannst du nie überprüfen?
- Wenn sich die Personen, die nicht wiedergekommen sind, von denen unterscheiden, die wiedergekommen sind, in welche Richtung würde das die Follow-up-Mittelwerte verschieben? Was würde das für eine Schlussfolgerung zum Follow-up bedeuten?
- Wäre es eine gute Idee, einfach alle Personen mit einem fehlenden Wert zu löschen? Was ginge dabei verloren?
- Was würdest du im Abschnitt zu den Limitationen über das Follow-up schreiben?

## Wenn du früher fertig bist

Sind alle fehlenden Werte in dieser Tabelle Dropouts? Suche nach fehlenden Werten bei den anderen Besuchen. Woher stammen sie?
