# Studienabbruch vorhersagen

Portfolio-Projekt: Lässt sich anhand von Daten zu Studienbeginn und den ersten beiden Semestern vorhersagen, ob Studierende ihr Studium **abbrechen**, **abschließen** oder **noch eingeschrieben** sind?

> **Status:** in Arbeit – bisher Datenimport und erste explorative Analyse.

## Fragestellung

Hochschulen möchten gefährdete Studierende früh erkennen, um sie gezielt zu unterstützen. Das Projekt untersucht,

- welche Merkmale (Vorbildung, soziale und finanzielle Situation, Studienleistungen) mit einem Studienabbruch zusammenhängen und
- wie gut ein Klassifikationsmodell die drei Ausgänge vorhersagen kann.

## Daten

Datensatz: **Predict Students' Dropout and Academic Success** (UCI Machine Learning Repository), Realinho, V., Vieira Martins, M., Machado, J. & Baptista, L. (2021). DOI: [10.24432/C5MC89](https://doi.org/10.24432/C5MC89), Lizenz CC BY 4.0.

- 4.424 Studierende einer portugiesischen Hochschule, 36 Merkmale plus Zielvariable
- Merkmale: demografische Angaben, Bildungsweg der Eltern, Zulassungsnote, Studiengebühren und Stipendium, belegte und bestandene Kurse im 1. und 2. Semester, volkswirtschaftliche Kennzahlen (Arbeitslosenquote, Inflation, BIP)
- Zielvariable `Target`:

| Klasse | Anzahl | Anteil |
|---|---:|---:|
| Graduate (Abschluss) | 2.209 | 50 % |
| Dropout (Abbruch) | 1.421 | 32 % |
| Enrolled (noch eingeschrieben) | 794 | 18 % |

Die Klassen sind ungleich verteilt. Deshalb werden neben der Accuracy auch Precision, Recall und F1-Score je Klasse ausgewertet.

## Vorgehen

1. **Explorative Datenanalyse** – Datentypen, Verteilungen, Auffälligkeiten (begonnen)
2. **Datenaufbereitung** – kategoriale Merkmale kodieren, skalieren, Train-/Test-Split
3. **Modellierung** – Vergleich mehrerer Klassifikatoren mit scikit-learn
4. **Evaluation** – Classification Report, Konfusionsmatrix, Accuracy, Precision, Recall, F1
5. **Interpretation** – wichtigste Einflussfaktoren und Grenzen des Modells

## Ergebnisse

*Folgen, sobald die Modellierung abgeschlossen ist.*

## Projektstruktur

```
.
├── students.ipynb   # Analyse-Notebook
├── data/            # Datensatz (nicht im Repository, siehe unten)
├── pyproject.toml   # Abhängigkeiten
└── uv.lock          # fixierte Paketversionen
```

## Ausführen

Voraussetzungen: Python 3.12 und [uv](https://docs.astral.sh/uv/).

1. Repository klonen:
   ```bash
   git clone https://github.com/xdog-git/students.git
   cd students
   ```
2. Datensatz von der [UCI-Seite](https://doi.org/10.24432/C5MC89) herunterladen und als `data/data.csv` ablegen (Trennzeichen `;`).
3. Umgebung installieren und Jupyter starten:
   ```bash
   uv sync
   uv run jupyter lab
   ```
4. `students.ipynb` öffnen und ausführen.

## Werkzeuge

Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn · Jupyter
