# Arbeitsblätter zum Praxisseminar: PD-MUSIC

Alle Arbeitsblätter verwenden einen Datensatz, `pd-music-crossover/`: 80 Personen mit Parkinson-Erkrankung aus sechs Kliniken, die vier Wochen lang Musik und vier Wochen lang Hörbücher gehört haben, in zufälliger Reihenfolge. Der Datensatz ist simuliert. Seine Ergebnisse dürfen nicht als Beleg zitiert werden.

Jede Sitzung stellt eine Forschungsfrage und nennt die Tabelle, die du in JASP öffnen sollst. Die Arbeitsblätter sagen dir, worauf du achten sollst, nicht, wo du klicken musst. Du brauchst nie einen Filter: Jede Tabelle ist bereits passend für die Analyse aufbereitet.

Alle JASP-fertigen Tabellen liegen in `pd-music-crossover/derivatives/jasp-ready/`, in zwei Versionen:

- `as_collected/`: die Daten so, wie sie eingegeben wurden
- `cleaned/`: dieselben Daten nach der Prüfung

Verwende `cleaned/`, sofern das Arbeitsblatt nichts anderes sagt.

| Sitzung | Datum | Frage | Tabelle | Methode |
|---|---|---|---|---|
| Intro | 19. Okt. | Was wurde gemessen, bei wem und wann? | `as_collected/clinical_long.csv`, `as_collected/clinical_wide_by_session.csv` | Die Studie, BIDS, Codebücher, Long- vs. Wide-Format, Skalenniveaus, Forschungsdesigns |
| 1 | 26. Okt. | Gibt es unmögliche Werte, und spielen sie eine Rolle? | `as_collected/clinical_wide_by_session.csv` | Deskriptive Statistik, Diagramme, Datenprüfung, Ausreißer |
| 2 | 2. Nov. | Wer fehlt, und spielt das eine Rolle? | `cleaned/clinical_wide_by_session.csv` | Fehlende Daten |
| 3 | 9. Nov. | Schlafen Personen mit mehr nicht motorischen Symptomen weniger? | `cleaned/clinical_wide_by_session.csv` | Korrelation (Pearson, Spearman, Kendall), Reliabilität |
| 4 | 16. Nov. | Verbessert Musik die motorischen Symptome stärker als Hörbücher? | `cleaned/clinical_wide_by_condition.csv` | t-Tests für gepaarte vs. unabhängige Stichproben, *p*-Werte, Effektstärke, Power |
| 5 | 23. Nov. | Verändert sich die TMT-B-Zeit mit dem Alter? | `cleaned/` und `as_collected/clinical_wide_by_session.csv` | Korrelation vs. Regression, multiple Regression, Log-Transformation, einflussreiche Fälle |
| 6 | 30. Nov. | Verschlechtert Levodopa die motorischen Symptome? Wer kommt zum Follow-up wieder? | `cleaned/clinical_wide_by_session.csv` | Confounding, hierarchische Regression, VIF, logistische Regression |
| 7 | 7. Dez. | Unterscheiden sich die Kliniken, und warum? | `cleaned/clinical_wide_by_session.csv` | Einfaktorielle ANOVA, mittlere Quadrate und *F*, Mehrfachtestung, Post-hoc-Tests |
| 8 | 14. Dez. | Unterscheidet sich die Stimmung nach der ersten Hörphase zwischen den beiden Gruppen, und ändert sich das, wenn Depression und Angst berücksichtigt werden? | `cleaned/clinical_wide_by_session.csv` | ANCOVA, erklärte und nicht erklärte Varianz |

## Vor der ersten Sitzung

- Installiere JASP (jasp-stats.org). Aktiviere das Modul *Mixed Models* (Gemischte Modelle), das du später brauchst.
- JASP muss wissen, dass `n/a` einen fehlenden Wert bedeutet. Finde heraus, wo JASP seine Codes für fehlende Werte speichert, und prüfe, ob `n/a` dazugehört. Die rohen BIDS-Dateien verwenden `n/a`. Die JASP-fertigen Tabellen verwenden leere Zellen, die JASP ohnehin als fehlend liest.

Das nächste Arbeitsblatt erscheint am Freitag, 1. Januar um 08:00 Uhr.

Die Daten liegen eine Ebene höher, in `../pd-music-crossover/`.

## Die Materialien der jeweiligen Woche herunterladen

Neue Arbeitsblätter und Daten erscheinen hier einige Tage vor jeder Sitzung. Die Lösungen zu jedem Arbeitsblatt erscheinen im Ordner `solutions/`, eine Woche nach dem Arbeitsblatt. Du brauchst nie ein Terminal.

Das Repository enthält einen Ordner `English` und einen Ordner `Deutsch`. Nimm den Ordner in der Sprache, in der du arbeiten möchtest. Die Daten in `pd-music-crossover/` sind für beide Sprachen gemeinsam.

**Option A: GitHub Desktop (empfohlen, nach der Einrichtung ein Klick pro Woche)**

1. Installiere GitHub Desktop (desktop.github.com). Zum Herunterladen brauchst du kein GitHub-Konto.
2. Datei, Repository klonen (File, Clone repository), Reiter URL, die Adresse dieser Seite einfügen, einen Ordner wählen, auf Klonen (Clone) klicken.
3. Jede Woche: GitHub Desktop öffnen, auf **Fetch origin** klicken, dann auf **Pull origin**.

**Option B: ZIP-Datei herunterladen**

Klicke auf dieser Seite auf den grünen Button **Code**, dann auf **Download ZIP**, und entpacke die Datei. Wiederhole das jede Woche. Speichere deine eigenen Dateien an einem anderen Ort, sonst landen sie in einer alten Kopie.

**Wo du deine Arbeit speicherst**

Speichere deine JASP-Dateien in `my_work/`. Dieser Ordner wird nie überschrieben, deshalb ist das Herunterladen der nächsten Woche immer sicher. Bearbeite die Dateien in `pd-music-crossover/` nicht. Falls du eine Datei versehentlich änderst und GitHub Desktop beim Pull eine Fehlermeldung zeigt, klicke die Datei unter Änderungen (Changes) mit der rechten Maustaste an und wähle Änderungen verwerfen (Discard changes).
