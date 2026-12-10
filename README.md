Analyse des facteurs associés à la réhospitalisation des patients diabétiques

Projet Analyse de données (IFM30518)  Automne 2026 Équipe : Larissa, Moïse, Berthold

La question

Quels facteurs sont associés à la réhospitalisation à moins de 30 jours des patients diabétiques?

La question, les huit hypothèses (H1 à H8) et les règles de décision ont été fixées au Sprint 0 dans la note de cadrage (docs/gestion_projet/Note_de_cadrage.docx), avant toute analyse. Le projet a été mené selon Scrum, en huit sprints, avec un backlog en découpage vertical suivi dans Jira.

Les données

Diabetes 130-US Hospitals for Years 1999-2008, UCI Machine Learning Repository (id 296), licence CC BY 4.0 : 101 766 hospitalisations de patients diabétiques, décrites par 50 variables. L'article de référence est Strack et al. (2014).

Après préparation, le jeu d'analyse compte 69 970 patients (une hospitalisation par patient, sans décès ni soins palliatifs), avec un taux de réhospitalisation à moins de 30 jours de 8,97 %.

Les principaux résultats
Les deux facteurs les plus associés à la réhospitalisation sont la destination de sortie (22,4 % de réhospitalisation après une sortie en réadaptation, soins de longue durée ou psychiatrie, contre 7,0 % après un retour à domicile) et les hospitalisations de l'année précédente (21,5 % après deux hospitalisations ou plus, contre 8,1 % sans antécédent).
L'âge, l'intensité du séjour et le traitement du diabète sont faiblement associés ; le sexe et l'origine ne le sont pas. La mesure de l'HbA1c est associée à moins de réhospitalisations chez les patients hospitalisés pour leur diabète.
Une régression logistique repère les patients à risque mieux que le hasard (AUC = 0,647), mais à peine mieux qu'une règle simple fondée sur les deux facteurs principaux.
Six hypothèses sur huit sont confirmées, en totalité ou en partie (H1, H2, H3, H6, H7, H8) ; H4 et H5 ne le sont pas.

Le détail se trouve dans le rapport final (reports/Rapport_rehospitalisation_patients_diabetiques.docx) et dans le notebook 11.

Structure du dépôt
data/
  raw/                  fichiers d'origine UCI 
  processed/            fichiers produits par les notebooks (non partagés, régénérés)
notebooks/              un notebook par étape, numérotés de 00 à 11
reports/
  figures/              graphiques exportés pour le rapport et Power BI
  rendus/       rendus destinés aux parties prenantes (Sprints 3 à 7)
  Rapport_rehospitalisation_patients_diabetiques.docx   rapport final
powerbi/
  tableau_de_bord.pbix  tableau de bord
docs/
  journal_decisions.md  toutes les décisions sur les données, justifiées
  dictionnaire_donnees_v2.xlsx
  gestion_projet/       note de cadrage
environment.yml         environnement Python du projet

Installation
Créer l'environnement : conda env create -f environment.yml Si l'environnement existe déjà : conda env update -f environment.yml
L'activer : conda activate rhd
Lancer Jupyter : jupyter lab
Exécuter notebooks/00_chargement.ipynb : il doit afficher « Environnement validé ».
Ordre d'exécution des notebooks

Les notebooks doivent être exécutés dans l'ordre, de 00 à 11. À partir du notebook 05, chacun relit le fichier produit par le précédent et l'enrichit (Décision 6 du journal). Relancer un notebook sans relancer les suivants laisse un fichier incomplet.

Le récit suit quatre actes, qui partent de la note de cadrage du Sprint 0.

Acte 1 · Poser le problème (Sprint 1)

00_chargement : lecture des données et vérification de l'environnement.
01_taux_reference : premier taux brut de réhospitalisation (11,2 %), provisoire.

Acte 2 · Pouvoir faire confiance aux chiffres (Sprint 2)

02_dictionnaire : dictionnaire des variables, valeurs manquantes et test de leurs mécanismes (MCAR, MAR, MNAR).
03_qualite_doublons_extremes : doublons, patients répétés, fins de vie, valeurs extrêmes, codes de diagnostic.
04_unite_analyse : spike sur l'unité d'analyse (une hospitalisation par patient).
05_jeu_socle : application des décisions → data/processed/socle.csv et taux de référence corrigé (8,97 %).

Acte 3 · Comprendre qui revient (Sprints 3 à 5)

06_profil : profil sociodémographique (âge, sexe, origine, payeur), H1 et H8 → crée socle_pbi.csv.
07_parcours : antécédents, admission, sortie, durée et intensité du séjour, H2 à H4.
08_profils_prise_en_charge : ACP et clustering (k-means) des indicateurs de prise en charge.
09_diabete : HbA1c, diagnostic principal et traitements, H5 et H6.

Acte 4 · Prévoir et conclure (Sprints 6 et 7)

10_modelisation : régression logistique, évaluation, seuil d'alerte et rapports de cotes, H7 → pbi_rapports_cotes.csv, pbi_scores_test.csv.
11_synthese : verdict des huit hypothèses, réponse à la question, limites.

Les fichiers de data/processed/ ne sont pas versionnés : pour les obtenir, exécuter les notebooks 00 à 10.

Tableau de bord Power BI

Le fichier powerbi/tableau_de_bord.pbix lit data/processed/socle_pbi.csv, pbi_rapports_cotes.csv et pbi_scores_test.csv. Après avoir exécuté les notebooks, ouvrir le fichier et cliquer sur Actualiser. Si le chemin du dossier diffère d'un poste à l'autre, le corriger dans Transformer les données → Paramètres de la source de données.

