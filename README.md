# Fiches LaTeX — Enseignement scientifique, Terminale

Fiche élève et fiche enseignant pour le thème « Santé » du programme
d'enseignement scientifique de terminale :

> Le dérèglement climatique entraîne des risques sanitaires ou environnementaux
> qui peuvent être évalués, anticipés et réduits.

## Contenu

- `risques-climatiques-terminale.tex` : document complet (fiche élève :
  3 activités + synthèse ; fiche enseignant : déroulement, corrigés, points de
  vigilance ; bibliographie des sources).
- Deux figures produites directement par le document (pgfplots, aucune image
  externe requise) :
  - histogramme des vagues de chaleur en France (Doc. 2, données Météo-France) ;
  - schéma de la « courbe en ciseaux » atténuation/adaptation (Doc. 11,
    d'après la figure SPM.5 du GIEC).

## Compilation

```bash
pdflatex risques-climatiques-terminale.tex
pdflatex risques-climatiques-terminale.tex   # 2e passe pour les références
```

Distribution TeX Live ou MiKTeX standard, aucun package à installer
(`babel`, `geometry`, `pgfplots`, `hyperref`, etc. inclus d'origine).
