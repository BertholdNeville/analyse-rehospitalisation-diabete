\# Analyse des facteurs associés à la réhospitalisation des patients diabétiques



Projet · Projet Analyse de données · Collège La Cité · Automne 2026



Données : Diabetes 130-US Hospitals for Years 1999-2008, UCI Machine Learning Repository (id 296), licence CC BY 4.0.



\## Structure



\- data/raw : fichiers d'origine UCI, NE JAMAIS MODIFIER

\- data/processed : fichiers produits par les notebooks (non partagés)

\- notebooks : un notebook par étape, numérotés 00\_, 01\_, 02\_...

\- reports/figures : graphiques exportés pour le rapport et Power BI

\- docs/journal\_decisions.md : toute décision sur les données, justifiée



\## Installation



1\. conda env create -f environment.yml

2\. conda activate rhd

3\. jupyter lab

4\. Exécuter notebooks/00\_chargement.ipynb : il doit afficher « Environnement validé »

