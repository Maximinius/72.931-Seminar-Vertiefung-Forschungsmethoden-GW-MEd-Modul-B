# Woche 1: Die Daten prüfen

Bevor wir irgendetwas analysieren, müssen wir wissen, ob wir den Zahlen trauen können.

## Die Frage

Gibt es in den Daten, so wie sie eingegeben wurden, unmögliche oder unplausible Werte, und würden sie irgendeine Schlussfolgerung verändern?

## Bevor du anfängst

Öffne ein paar der `.json`-Codebooks. Schreibe für drei Messgrößen deiner Wahl den kleinsten und den größten Wert auf, der tatsächlich möglich ist.

## In JASP öffnen

- `pd-music-crossover/derivatives/jasp-ready/as_collected/clinical_wide_by_session.csv`
- `pd-music-crossover/derivatives/jasp-ready/as_collected/tapping_wide_by_condition.csv`
- `pd-music-crossover/phenotype/phq9.tsv` (Rohwerte der Items)

## Was du dir ansehen sollst

- Welche deskriptiven Statistiken würden dir zeigen, ob ein Wert unmöglich ist? Prüfe jede Variable.
- Welche Diagramme würden dir Werte zeigen, die weit von allen anderen entfernt liegen? Erstelle sie für jede Variable.
- Recherchiere, was TMT-A und TMT-B messen. Welchen Zusammenhang erwartest du zwischen beiden? Plotte TMT-A gegen TMT-B in jeder Sitzung, mit einer Regressionsgeraden und ihrem Konfidenzband. Passt jede Person zu deiner Erwartung?
- Sind alle Item-Rohwerte in `phenotype/phq9.tsv` möglich?
- Sehen die Tappwerte für alle Personen plausibel aus?
- Fehlende Werte: Wem fehlt was?

Schreibe ein kurzes Bereinigungsprotokoll: Teilnehmende, Variable, Wert, warum es ein Problem ist, was du tun würdest. Öffne dann dieselbe Tabelle in `cleaned/` statt in `as_collected/`. Stimmen deine Befunde damit überein?

## Diskussion

- Zu jedem Problem, das du gefunden hast: Wie interpretierst du es? Könnte es eine echte, aber ungewöhnliche Person sein? Woran erkennst du das?
- Wer sollte entscheiden, was entfernt wird, und wann sollte diese Entscheidung getroffen werden?
- Vergleiche die Mittelwerte in `as_collected/` und `cleaned/`. Unterscheiden sie sich? Wie stark fällt jedes Problem ins Gewicht, und woran würdest du das beurteilen?
- Was ist ein Ausreißer? Welche der Werte, die du gefunden hast, sind Ausreißer und welche sind Fehler? Wie könnte ein einzelner Ausreißer einen Mittelwert, eine Standardabweichung oder eine Korrelation verändern?

## Wenn du früher fertig bist

Hast du in den Rohdaten der Items ein Problem gefunden, das du in den Gesamtwerten nicht sehen konntest? Was bedeutet das für die Arbeit mit Gesamtwerten?
