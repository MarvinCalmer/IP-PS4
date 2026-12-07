# Integrated Photonics – Problem Set 4

TE modes of the asymmetric slab waveguide (KIT, WS 2026/27).

## Struktur

| Pfad | Inhalt |
|------|--------|
| `PS04.ipynb` | Python-Notebook: Solver für Gl. (4), Feldplots, SOI-Slab, dotierter Silica-Slab, Dispersion |
| `task/PS_04_IP_TE.pdf` | Aufgabenblatt |
| `report/PS04_report.tex` | LaTeX-Quelle des Berichts (Teile c–f) |
| `report/PS04_report.pdf` | Kompilierter Bericht |
| `figures/` | Vom Notebook erzeugte Abbildungen (PDF), vom Bericht über `../figures/` eingebunden |

## Bericht bauen

```bash
cd report
latexmk -pdf PS04_report.tex
```
