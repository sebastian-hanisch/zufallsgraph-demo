# Zufallsgraph – Phasenübergang der Riesenkomponente – Streamlit-Demo

<!-- TODO nach dem Deploy: direkt hierher den Live-Link setzen (Leerzeile davor und danach):
**[→ Demo live ausprobieren](https://sebastianhanisch-zufallsgraph-demo.streamlit.app/)** -->

Erstes Stück der **Netzmodelle-Linie** (Graphentheorie) in der „Konzepte“-Reihe für die Website „Sebastian Hanisch – Operations Research und Machine Learning“. Es ist die Wurzel der Linie; Vorgänger gibt es nicht. Die Linie
erzeugt Netze aus Zufallsmodellen und prüft sie gegen die Theorie und gegen reale Netze, während die Linie „Netzwerkanalyse“ ein gegebenes Netz vermisst. Verwandt sind
[bfs-dfs-demo](https://github.com/sebastian-hanisch/bfs-dfs-demo) (zufällig gesperrte Kanten als Bond-Perkolation) und [robustheit-demo](https://github.com/sebastian-hanisch/robustheit-demo) (zufällig entfernte Knoten als Site-Perkolation):
dort wird ein vorhandenes Netz ausgedünnt, hier wird das Netz selbst erzeugt, und die Frage ist, ab wann es zusammenhängt.

Die Demo zieht Zufallsgraphen G(n, p), zählt die Komponenten mit einem eigenen **Union-Find**, vergleicht die **Riesenkomponente** mit der Theorie (der Lösung von S = 1 − exp(−c·S)), zeigt die Verschmierung der Schwelle bei endlicher Größe und prüft die Schwelle des Zusammenhangs bei c = ln n.
Ein kleines Netz mit 60 Knoten lässt sich Kante für Kante wachsen. `networkx` und `scipy` kommen nur als Gegenproben in die Tests.

## Warum dieses Problem

Ein Zufallsnetz ist das einfachste Modell eines Netzes ohne Struktur. Trotzdem hat es einen **Phasenübergang**: Unterhalb eines mittleren Grades von 1 bleiben nur kleine Inseln, darüber enthält eine Riesenkomponente einen festen Anteil aller Knoten.
Die Frage der Demo: **Wo genau liegt die Schwelle, wie weit reicht die Theorie für endlich große Netze, und was bedeutet „zusammenhängend“?**

## Modell

G(n, p): jede der n·(n−1)/2 möglichen Kanten kommt unabhängig mit Wahrscheinlichkeit p vor; in der App ist p = c / (n − 1), also c der erwartete mittlere Grad. Die Zahl der Kanten ist binomialverteilt, die Kanten selbst sind gleichverteilt (Kern: `gnp_edges`, `sample_edges`).
Die Theorie (Grenzwert n → ∞, Belege unter „Quellen“): Riesenkomponente S mit S = 1 − exp(−c·S) für c > 1 und S = 0 sonst; mittlere Größe der kleineren Komponenten 1 / (1 − c(1 − S)); Wahrscheinlichkeit für „zusammenhängend“ exp(−exp(−x)) bei c = ln n + x; größte Komponente am kritischen Punkt c = 1 von der Größenordnung n^(2/3). Die gemessene mittlere Größe lässt die größte Komponente weg; unterhalb der Schwelle liegt die Messung deshalb und wegen der Endlichkeit unter der Theorie (c = 0,8: 3,8 gegen 5,0; c = 0,9: 5,3 gegen 10; n = 2 000, Median über 400 Pläne mit den Seeds 100000 bis 100399).
Formeln und Lesehilfe stehen im 📐-Expander der App.

## Methodik

- **Kern** (`zgr_algorithm.py`): Kanten als gleichverteilte Teilmenge aller Paare (Index-Umkehrung, vektorisiert, an den Gleitkommagrenzen korrigiert), Union-Find mit Pfadhalbierung und Vereinigung nach Größe, Komponentengrößen, die Kurve der größten Komponente Kante für Kante, die Theorie (Bisektion für den Fixpunkt).
- **Auswertung** (`zgr_evaluation.py`): Riesenkomponente gegen die Theorie über den mittleren Grad (Median über fünf feste Zufalls-Seeds), drei Messreihen mit festem Programm (Verschmierung, Zusammenhang, kritischer Punkt), Zustand des wachsenden Netzes, alle Verdikte als reine Funktionen.
- **Oberfläche** (`app.py`): Ergebnis, Kernfrage, Kante für Kante, Kurve gegen die Theorie, Messreihen auf Klick, Annahmen und Formeln.

## Befunde (gemessen, keine Behauptungen)

Zahlen der Messreihen mit festen Zufalls-Seeds (`SWEEP_SEEDS` 100000 bis 100004, bei Zusammenhang und kritischem Punkt 100000 aufwärts): Mediane über 5 bzw. 20 Pläne, Anteile über 150; die Presets sind Einzelnetze mit Zufalls-Seed 35. **Die festen Pläne sind klein**: Wo die Messgröße von Netz zu Netz stark streut (dicht an der Schwelle), sind die Mediane aus 5 Plänen nicht stabil; die Befunde nennen dort die Streuung. **Die Zufallszahlen eines `numpy`-Generators sind nicht über Versionen stabil**: die Tests prüfen deshalb Bänder um diese Zahlen.

| Frage | Befund | Test |
|---|---|---|
| Stimmt der Kern? | Komponentengrößen = `scipy` auf 40 Zufallsgraphen und = `networkx` auf 25; exakte Aufzählung aller **1 024** Graphen mit 5 Knoten (p = 0,4): die gezogenen Graphen liegen mit Zusammenhangswahrscheinlichkeit und mittlerer größter Komponente innerhalb von vier Standardfehlern; die 45 möglichen Paare von zwei Kanten bei fünf Knoten kommen gleich oft vor. | `tests/test_oracle_zufallsgraph.py` |
| Welche Werte hat die Theorie? | Riesenkomponente bei c = 1,5: **58,3 %**, bei c = 2: **79,7 %**, bei c = 3: **94,0 %**; mittlere Größe der kleineren Komponenten bei c = 0,5: **2,0**; Fixpunktgleichung gegen `scipy.optimize.brentq` auf acht Werten von c = 1,001 bis 8. | `tests/test_algorithm.py`, `test_claims.py::test_theory_values` |
| Gilt die Theorie für n = 2 000? | Median über 5 Pläne: c = 1,4: **49,6 %** (Theorie 51,1 %), c = 2: **79,0 %** (79,7 %), c = 3: **93,6 %** (94,0 %), c = 4: **98,0 %**. Ab c = 1,4 weicht die Messung um höchstens **1,9 Prozentpunkte** ab. | `test_claims.py::test_the_curve_follows_the_theory_away_from_the_threshold` |
| Wie verhält sie sich an der Schwelle? | Bei c = 1,0 liegt die Messung (n = 2 000, Median der festen Pläne) noch bei **6,9 %** statt 0 (über 400 Pläne mit den Seeds 100000 bis 100399: 6,05 %; bei c = 0,9 3,1 %): die Verschmierung unterhalb der Schwelle ist klar zu sehen. Bei c = 1,1 ergeben die fünf festen Pläne **8,9 %** statt der 17,6 % der Theorie, aber das ist ein Ergebnis dieser fünf Pläne: vier liegen bei 8,7 bis 10,5 %, einer bei 17,1 %, und die Mediane der 80 Fünfergruppen aus 400 Plänen liegen zwischen 7,8 % und 26,0 % (Standardabweichung eines Einzelnetzes 7 Prozentpunkte); über alle 400 Pläne ist der Median 15,5 %, also rund 2 Prozentpunkte unter der Theorie. Die mittlere Größe der kleineren Komponenten steigt von 1,22 (c = 0,2) auf **7,3** (c = 1,0) und auf **11,6** (c = 1,1, fünf Pläne; über 400 Pläne Median 8,8, Mittel 10,1, Theorie 10,7) und fällt dann auf 1,06 (c = 4). | `test_claims.py::test_the_threshold_is_blurred_at_finite_size`, `::test_the_figures_over_400_plans` |
| Wie scharf ist der Übergang bei kleinem n? | Bei c = 0,8 hat die größte Komponente **4,3 %** (n = 300), **1,2 %** (n = 3 000) und **0,3 %** (n = 30 000) der Knoten; bei c = 1,4 sind es **45,0 %**, **50,5 %** und **50,9 %** gegen 51,1 % in der Theorie (Mediane der fünf festen Pläne; mit 200 Plänen (Seeds ab 100000; nicht im Test) liegt n = 300 bei 6,0 % und 49,8 %, n = 3 000 bei 1,3 % und 50,8 %, n = 30 000 bei 0,30 % (60 Pläne) und 51,1 %: das Muster bleibt, die Werte aus fünf Plänen liegen für n = 300 darunter). | `test_claims.py::test_finite_size_smears_the_threshold` |
| Wann ist das Netz zusammenhängend? | Bei c = ln n + x: der Anteil zusammenhängender Netze liegt für n = 100, 400 und 1 600 und x = −2 bis +2 in allen 15 Zellen höchstens **8 Prozentpunkte** neben exp(−exp(−x)) (Zufallsfehler bis 4 bei 150 Zufalls-Seeds je Zelle); x = +1: **70,7 %** (n = 1 600) gegen 69,2 %, x = −2: **0,0 %**. | `test_claims.py::test_connectivity_follows_the_double_exponential` |
| Was passiert am kritischen Punkt? | Bei c = 1 hat die größte Komponente im Median **64,5** (n = 500), **122,5** (n = 2 000), **317,5** (n = 8 000) und **721** Knoten (n = 32 000), geteilt durch n^(2/3) etwa **0,7 bis 1,0** (20 Pläne je Größe; die Konstante ist unscharf: mit 100 Plänen, bei n = 32 000 mit 40, Seeds ab 100000, nicht im Test, liegt das Verhältnis zwischen 0,71 und 0,83); ihr Anteil an n fällt von **12,9 %** auf **2,3 %**. | `test_claims.py::test_the_critical_component_grows_like_n_to_the_two_thirds` |
| Presets | Standardfall (n = 2 000, c = 1,5): 59,4 % gegen 58,3 % Theorie; Unterkritisch (c = 0,5): größte Komponente **13** Knoten (0,7 %); Am kritischen Punkt: **6,2 %** bei einer zweitgrößten Komponente von 84 Knoten; Kleines Netz (n = 300, c = 1,2): die Riesenkomponente streut über die fünf Pläne von **10,7 % bis 42,0 %**; Nahe am Zusammenhang (c = ln n + 1): bis auf wenige einzelne Knoten ein Netz (über **99 %** in der größten Komponente). | `test_claims.py::test_presets_hold_what_their_help_texts_say` |

## Ehrliche Grenzen

- **Nur das einfachste Modell.** Alle Paare sind gleich wahrscheinlich, Hubs, Communities und Nachbarschaft kommen nicht vor; ein Zufallsnetz ist als Modell eines Straßennetzes ungeeignet (Folgestück „Netze im Raum“).
- **Die Theorie gilt für n → ∞.** Bei endlicher Größe liegen die Messungen dicht an der Schwelle neben der Theorie: unterhalb noch klar über 0, knapp darüber etwas darunter (bei c = 1,1 im Median über 400 Pläne rund 2 Prozentpunkte). Die Messreihe zeigt, wie stark, und sie ist mit fünf Plänen je Zelle klein: dicht an der Schwelle streuen die Mediane von je fünf Netzen sehr stark (Band Minimum bis Maximum in der Kurve).
- **Zusammenhang ist schon bei n = 100 gut getroffen.** Ein Verschmierungseffekt wie bei der Riesenkomponente ist dort bei 150 Zufalls-Seeds je Zelle nicht zu erkennen (mit 1 500 Seeds ab 100000, `test_claims.py::test_the_figures_over_1500_seeds_at_n_100`, zeigt sich bei n = 100 eine Verschiebung von gut 5 Prozentpunkten nach oben: 42,1 % statt 36,8 % bei x = 0 und 74,5 % statt 69,2 % bei x = 1): bei n = 100 weicht der Anteil um höchstens **5** Prozentpunkte von der Theorie ab, bei den größeren Netzen um höchstens **8**; beides liegt im Bereich des doppelten Zufallsfehlers (4 Prozentpunkte bei 150 Zufalls-Seeds je Zelle).
- **Der kritische Punkt streut stark.** Zwischen Minimum und Maximum der größten Komponente liegt bei 20 Plänen je Größe ein Faktor von **7 bis 9** (Median 64,5 bei Minimum 21 und Maximum 166 für n = 500; bei 100 Plänen, n = 500 bis 8 000, ein Faktor von 8,7 bis 12,4); das Verhältnis zu n^(2/3) ist deshalb nur eine Größenordnung, kein Gesetz mit scharfen Konstanten.
- **Kein Wegelängen-Maß.** Die Demo misst Komponentengrößen, nicht die Länge der Wege; das steht in der Linie „Graphen und Netzwerke“ (`strukturkennzahlen-demo`).

## Befunde und Korrekturen gegenüber dem Plan

- **Verschmierung bei c = 1,1:** die Vormessung im Plan (`netzmodelle-planung/PLAN.md`) fand bei n = 5 000 0,116 gegen 0,176; die Demo misst bei n = 2 000 mit den festen Plänen **0,089**. Beide Zahlen sind Stichprobenrauschen: bei c = 1,1 streuen die Mediane der 80 Fünfergruppen aus 400 Netzen mit n = 2 000 zwischen 7,8 % und 26,0 % (Standardabweichung eines Einzelnetzes 7 Prozentpunkte); der Median über 400 Netze liegt bei 15,5 %, rund 2 Prozentpunkte unter der Theorie. Deutlich zu sehen ist die Verschmierung unterhalb der Schwelle (c = 1,0: 6,05 % statt 0 über 400 Pläne).
- **Zusammenhang:** die Vormessung nannte „ab n = 400 alle Zellen innerhalb 0,05“; mit 150 Zufalls-Seeds je Zelle und den festen Plänen der Demo liegt der größte Abstand bei **0,079** (n = 400, x = 0). Der Zufallsfehler von 0,04 erklärt das; die Aussage „innerhalb 0,05“ wurde nicht übernommen.
- **Kritischer Punkt:** die Vormessung fand Verhältnisse von 0,77 bis 1,47 zu n^(2/3); die Demo findet mit 20 festen Plänen 0,72 bis 1,02. Beide Bereiche sind breit.
- **Port:** 9155 statt 9154 (9154 vergab eine parallele Sitzung inzwischen an `approximation-grenzen-demo`).

## Verifikation

- **Kern:** Kantenindex gegen die Aufzählung (auch an den Gleitkommagrenzen), Ziehen ohne Doppelungen und deterministisch, Union-Find von Hand an einer Mini-Instanz (Weg, Dreieck, Einzelknoten), die Kurve der größten Komponente gegen die Neuberechnung jedes Präfixes, Theorie an bekannten Werten und an der Fixpunktgleichung.
- **Orakel:** `scipy` und `networkx` für die Komponenten, exakte Aufzählung aller Graphen mit 5 Knoten, Chi-Quadrat der Kantenziehung, `brentq` für den Fixpunkt, große Zufallsgraphen gegen die Theorie.
- **Verdikte:** reine Funktionen, jede Zahl im Text an handgesetzten Werten (`tests/test_verdicts.py`).
- **Presets, Layout, Oberfläche:** wie in allen Demos (Presets vollständig und im Regelbereich, Schnellstart oben, aktives Preset hervorgehoben, AppTest jeder Button und jeder Regler an den Rändern).

## Quellen

- P. Erdős, A. Rényi: *On the evolution of random graphs*, Publ. Math. Inst. Hung. Acad. Sci. 5 (1960), 17–61 (gelesen: Einleitung und Satz 9b; Modell mit fester Kantenzahl): Bei rund n/2 Kanten, also mittlerem Grad 1, springt die Größenordnung der größten Komponente von log n über n^(2/3) auf n.
- R. van der Hofstad: *Random Graphs and Complex Networks*, Band 1, frei auf der Seite des Autors (gelesen: die Aussagen der Sätze 3.1, 3.5, 4.8, 4.15, 5.1 und 5.11; Modell G(n, p) mit p = c / n): Riesenkomponente als Überlebenswahrscheinlichkeit eines Verzweigungsprozesses, die Komponenten daneben, n^(2/3) im kritischen Fenster, Zusammenhang bei c = ln n + x mit Wahrscheinlichkeit exp(−exp(−x)).
- R. Cohen, K. Erez, D. ben-Avraham, S. Havlin: *Resilience of the Internet to random breakdowns*, arXiv cond-mat/0007048, Gleichung (2) (vorgegebene Grade: die Schwelle liegt bei ⟨k²⟩ / ⟨k⟩ = 2, wenn Schleifen vernachlässigt werden können).

## Dateistruktur

| Datei | Zweck |
|---|---|
| `.github/workflows/tests.yml` | CI: Push, Pull Request, wöchentlicher Canary |
| `.gitignore` | venv, Caches, Streamlit-Secrets |
| `.streamlit/config.toml` | Streamlit-Einstellungen (keine Nutzungsstatistik) |
| `app.py` | Streamlit-App |
| `requirements-dev.txt` | Laufzeit plus pytest, scipy und networkx (nur Gegenproben) |
| `requirements.txt` | Laufzeit-Bibliotheken (ungepinnt) |
| `zgr_algorithm.py` | Kern: Kantenziehung, Union-Find, Kurve der größten Komponente, Theorie |
| `zgr_constants.py` | Regler-Grenzen, feste Pläne der Messreihen, Farben, Presets |
| `zgr_evaluation.py` | Kennzahlen, Messreihen, Zustand des wachsenden Netzes, Verdikte |
| `zgr_layout.py` | Fester Kopf (Stylesheet) |
| `zgr_presets.py` | Permalink, Presets (Schnellstart in der Seitenleiste, aktives Preset hervorgehoben), Zufalls-Seed-Button |
| `zgr_scenario.py` | Zufallsgraphen und das wachsende Netz |
| `zgr_visualization.py` | Plotly-Abbildungen (Achsen gesperrt) |
| `tests/` | Mini-Instanz, Kern, Orakel, Verdikte, Randfälle, Presets, Abbildungen, Layout, AppTest, Footer, Laufzeit-Importe, Claims |

## Bewusst nicht umgesetzt

- **Konfigurationsmodell, Wachstumsmodelle, Netze im Raum:** eigene Folgestücke der Linie (Grade vorgeben, Hubs erklären, Nachbarschaft).
- **Gerichtete oder gewichtete Zufallsgraphen:** andere Schwellen (starke Zusammenhangskomponenten), nicht Teil dieser Demo.
- **Schwellen anderer Eigenschaften** (Dreiecke, Cliquen, Hamilton-Kreis): nicht gebaut; die Schwelle des Zusammenhangs steht hier nur als Grenzwert nach der Theorie.

## Lokal ausführen

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
streamlit run app.py
```

## Tests ausführen

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

Gebaut mit Streamlit, Plotly und NumPy.

---

Diese Demo ist Teil des Portfolios von [Sebastian Hanisch](https://sebastianhanisch.net) – Operations Research und Machine Learning ([Über mich](https://sebastianhanisch.net/ueber-mich.html)). Mehr zu den Demos: [Interaktive Demos](https://sebastianhanisch.net/demos.html).
