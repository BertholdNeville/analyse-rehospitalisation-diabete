Journal de décisions

Chaque décision qui modifie les données ou l'analyse est décrite ici, dans l'ordre où elle a été prise. Les éléments Jira renvoient au backlog v5.1 (découpage vertical).

Chaque décision suit la même structure :

Date, notebook et élément Jira concernés ;
Constat : ce que nous avons observé dans les données ;
Décision : ce que nous avons choisi de faire ;
Justification : pourquoi, et quelles alternatives ont été écartées ;
Effet sur les données : dimensions avant et après, ou « aucun » ;
Répercussions : ce que la décision change pour la suite ;


Décision 1 · Lire « ? » comme valeur manquante et conserver « None »
Date, notebook et élément Jira : 14 novembre 2026 · notebook 00 · E1-02 (bug)
Constat : dans diabetic_data.csv, les valeurs manquantes sont codées « ? ». Les colonnes A1Cresult et max_glu_serum contiennent la valeur « None », qui signifie « test non réalisé ». Par défaut, pandas lit « None » comme une valeur manquante : 84 748 hospitalisations perdraient leur information sur le test HbA1c.
Décision : lire le fichier avec na_values=["?"] et keep_default_na=False.
Justification : « test non réalisé » est une information en soi, et c'est même la catégorie centrale de l'article de référence (Strack et al., 2014), qui compare les patients dont l'HbA1c a été mesurée ou non. Alternative écartée : laisser pandas convertir « None » en valeur manquante, ce qui aurait confondu un test non réalisé avec une donnée absente.
Effet sur les données : 101 766 × 50 avant et après ; A1Cresult : None 84 748, >8 8 216, Norm 4 990, >7 3 812, aucune valeur manquante.
Répercussions : tous les notebooks lisent le fichier avec ces mêmes paramètres. Les analyses de l'HbA1c (notebook 09, E5-03 et E5-04) peuvent distinguer « non mesurée » des autres résultats.


Décision 2 · Garder la première hospitalisation de chaque patient
Date, notebook et élément Jira : 15 novembre 2026 · notebook 04 · E2-01 (spike)
Constat : 71 518 patients pour 101 766 hospitalisations ; 16 773 patients ont plusieurs hospitalisations (jusqu'à 40), soit 47 021 lignes non indépendantes (notebook 03). Le taux de réhospitalisation à moins de 30 jours vaut 11,2 % sur toutes les hospitalisations, 8,8 % sur la première hospitalisation de chaque patient.
Décision : conserver uniquement la première hospitalisation de chaque patient (tri par encounter_id, puis une ligne par patient_nbr).
Justification : les patients souvent hospitalisés sont surreprésentés et gonflent le taux ; les tests statistiques et la régression logistique supposent des observations indépendantes ; c'est le choix de Strack et al. (2014). Alternatives écartées : garder toutes les hospitalisations (lignes dépendantes, taux surestimé) ; garder la dernière hospitalisation (aucune réhospitalisation ne peut être enregistrée après la fin de la période, ce qui biaise le taux vers le bas).
Effet sur les données : 101 766 → 71 518 lignes ; 50 colonnes inchangées.
Répercussions : appliquée dans le jeu d'analyse (notebook 05, E2-04) ; tous les taux sont recalculés sur ce jeu ; le taux de référence passe de 11,2 % à 8,8 % avant exclusion des fins de vie.
 


Décision 3 · Conserver payer_code avec une catégorie « Inconnu »
Date, notebook et élément Jira : 15 novembre 2026 · notebook 04 · E2-01 (complément du spike)
Constat : payer_code compte 39,6 % de manquants (43 % sur la première hospitalisation de chaque patient). Sur cette unité d'analyse, le taux de réhospitalisation à moins de 30 jours varie de 5,9 % (BC) à 9,1 % (MC) parmi les payeurs de plus de 1 000 patients ; les patients au payeur inconnu ont le taux le plus élevé (9,7 % contre 8,8 % en moyenne).
Décision : conserver la variable ; regrouper les manquants en « Inconnu » et les payeurs de moins de 1 000 patients en « Autre ».
Justification : la variable et son manque portent une information sur le risque de réhospitalisation, en accord partiel avec Rubin (2015). Le test des mécanismes de manque (Décision 20) a confirmé que ce manque n'est pas complètement aléatoire. Alternative écartée : supprimer la variable comme Strack et al. (2014), qui la jugeaient peu pertinente, ce que nos données contredisent.
Effet sur les données : aucune ligne supprimée ; 18 modalités ramenées à 10.
Répercussions : appliquée dans le jeu d'analyse (notebook 05, E2-04) ; l'effet de MC est contrôlé par l'âge au notebook 06 (Décision 8) puis dans le modèle (notebook 10). 


Décision 4 · Exclure les hospitalisations terminées par un décès ou en soins palliatifs
Date, notebook et élément Jira : 16 novembre 2026 · notebooks 03 et 05 · E2-03 (constat), E2-04 (application)
Constat : 2 423 hospitalisations se terminent par un décès (codes 11, 19, 20) ou une sortie en soins palliatifs (codes 13, 14) ; les décès sont tous classés « NO » ; 43 patients en soins palliatifs sont réhospitalisés à moins de 30 jours (notebook 03).
Décision : après avoir gardé la première hospitalisation de chaque patient, exclure les codes de sortie 11, 13, 14, 19, 20 et 21.
Justification : ces patients ne peuvent pas, ou ne sont pas censés, être réhospitalisés ; les conserver ferait baisser artificiellement le taux. C'est le choix de Strack et al. (2014), appliqué dans le même ordre. Alternative écartée : n'exclure que les décès, ce qui garderait des patients en fin de vie au parcours très particulier.
Effet sur les données : 71 518 → 69 973 lignes ; 43 réhospitalisations à moins de 30 jours perdues.
Répercussions : le résultat est très proche de celui de Strack (69 984 lignes, soit 11 d'écart), ce qui rend nos résultats comparables aux siens.


Décision 5 · Traiter les manquants transversaux
Date, notebook et élément Jira : 16 novembre 2026 · notebooks 02 et 05 · E2-02 (constat), E2-04 (application)
Constat : weight compte 96,9 % de manquants, medical_specialty 49,1 %, payer_code 39,6 %, race 2,2 % ; gender compte 3 valeurs « Unknown/Invalid » (notebook 02 et rapport de qualité).
Décision : supprimer weight ; supprimer les 3 lignes « Unknown/Invalid » de gender ; regrouper les manquants de race en « Inconnu » et de medical_specialty en « Missing » ; appliquer la Décision 3 à payer_code.
Justification : weight est trop incomplète pour être analysée, et son manque n'est pas lié à la réhospitalisation (Décision 20) ; une catégorie de 3 personnes ne peut pas être analysée ; pour les autres variables, une catégorie explicite conserve toutes les lignes et rend le manque visible. Alternative écartée : remplacer les manquants par la valeur la plus fréquente, ce qui inventerait des données et masquerait un manque qui porte de l'information.
Effet sur les données : 69 973 → 69 970 lignes ; 51 → 50 colonnes.
Répercussions : seuls restent des manquants dans les diagnostics (moins de 2 %), traités lors du regroupement en familles (notebook 09, Décision 15). 


Décision 6 · Un fichier unique et cumulatif pour Power BI (socle_pbi.csv)
Date, notebook et élément Jira : 26 novembre 2026 · notebook 06 · E3-05 (page Power BI « Profil des patients »)
Constat : chaque notebook d'analyse crée de nouvelles variables (groupes d'âge, destinations de sortie, profils…) dont le tableau de bord Power BI a besoin.
Décision : produire un fichier unique, data/processed/socle_pbi.csv, que chaque notebook relit, enrichit, puis réécrit. Le fichier socle.csv, sortie du notebook 05, n'est jamais modifié : il reste la base de départ, identique pour tous.
Justification : Power BI ne charge qu'une seule table et se met à jour par une simple actualisation. Alternative écartée : un fichier par notebook, qui aurait obligé à relier de nombreuses tables dans Power BI.
Effet sur les données : aucun sur socle.csv ; socle_pbi.csv passe de 53 colonnes (notebook 06) à 69 colonnes (notebook 09).
Répercussions : les notebooks doivent être exécutés dans l'ordre (05, puis 06, 07, 08, 09, 10). Relancer le notebook 06 après le 07 recréerait un fichier sans les variables du parcours. Cette règle est à inscrire dans le README.


Décision 7 · Regrouper les modalités de moins de 1 000 patients
Date, notebook et élément Jira : 26 novembre 2026 · notebook 06 · E3-01, E3-02
Constat : la règle de décision fixée au Sprint 0 exige au moins 1 000 patients par groupe pour qu'un taux soit interprété. Deux variables du profil ne la respectaient pas : les tranches d'âge 0-10 ans (153 patients) et 10-20 ans (534), et l'origine « Asian » (488).
Décision : réunir les trois plus jeunes tranches d'âge en « [0-30) » (1 808 patients) et joindre « Asian » à « Other » (1 637 patients), seule catégorie résiduelle. Les nouvelles variables (age_groupe, race_groupe) sont créées à côté des variables d'origine, qui restent intactes.
Justification : regrouper plutôt que supprimer conserve tous les patients dans l'analyse. Alternative écartée : supprimer les groupes trop petits, ce qui aurait retiré des patients de l'analyse.
Effet sur les données : aucune ligne supprimée ; deux colonnes ajoutées.
Répercussions : le même principe est appliqué à toutes les variables catégorielles analysées ensuite (Décisions 9 à 11).


Décision 8 · Contrôler l'effet de l'âge par stratification
Date, notebook et élément Jira : 26 novembre 2026 · notebook 06 · E3-04
Constat : le taux de réhospitalisation varie selon l'organisme payeur, mais le payeur MC (vraisemblablement Medicare) couvre surtout des personnes âgées, et le taux augmente avec l'âge : l'âge peut être une variable de confusion.
Décision : recalculer les taux par payeur à l'intérieur de trois grandes classes d'âge (moins de 60 ans, 60-79 ans, 80 ans et plus), et n'interpréter que les cases d'au moins 1 000 patients.
Justification : ce contrôle simple permet de savoir si l'écart du payeur vient de l'âge, avant le modèle multivarié. Il a montré que l'âge explique une partie des écarts sans les faire disparaître : le payeur inconnu a le taux le plus élevé dans les trois classes d'âge.
Effet sur les données : une colonne ajoutée (age_classe).
Répercussions : le payeur est conservé comme variable explicative dans le modèle (notebook 10), où son effet est confirmé à autres facteurs égaux.


Décision 9 · Regrouper les antécédents en classes plutôt que supprimer les valeurs extrêmes
Date, notebook et élément Jira : 27 novembre 2026 · notebook 07 · E4-01
Constat : les nombres d'hospitalisations, de passages aux urgences et de consultations externes de l'année précédente sont très asymétriques : 88 % des patients n'ont aucune hospitalisation antérieure, quelques-uns en ont plus de dix. La classe « 3 et plus » prévue par la note de cadrage pour H2 ne compte que 896 patients.
Décision : conformément au traitement des valeurs extrêmes décidé au Sprint 2, ne supprimer aucune valeur, et regrouper les trois variables en classes « 0 », « 1 » et « 2 et plus », dont chacune dépasse 1 000 patients.
Justification : le regroupement garde dans l'analyse les patients les plus fragiles, ceux qui reviennent souvent, et rend les taux comparables d'une classe à l'autre. La classe « 2 et plus » remplace la classe « 3 et plus » de la note de cadrage, qui n'atteignait pas le seuil de 1 000 patients. Alternative écartée : supprimer les valeurs extrêmes, qui aurait retiré précisément les patients les plus à risque.
Effet sur les données : aucune ligne supprimée ; trois colonnes ajoutées.
Répercussions : dans le modèle (notebook 10), les variables d'origine sont conservées sous forme numérique.


Décision 10 · Regrouper les destinations de sortie en sept groupes cliniques
Date, notebook et élément Jira : 27 novembre 2026 · notebook 07 · E4-02
Constat : la destination de sortie compte 21 codes dans le jeu d'analyse, dont plus de la moitié concernent moins de 100 patients, et deux codes signifient en réalité « inconnu » (NULL et Not Mapped).
Décision : remplacer les codes par leurs libellés à l'aide de IDS_mapping.csv, puis les regrouper selon leur sens clinique en sept groupes : domicile ; domicile avec soins ; établissement de soins infirmiers ; autre hôpital de courte durée ; réadaptation, longue durée, psychiatrie ; sortie contre avis médical ou autre ; inconnu.
Justification : des groupes cliniques ont un sens pour la planificatrice de congé et respectent le seuil de 1 000 patients. La sortie contre avis médical est gardée à part malgré ses 431 patients, parce qu'elle correspond à une situation particulière qu'il aurait été trompeur de fondre dans un autre groupe ; son taux est présenté à titre indicatif. Le regroupement est écrit sous forme de dictionnaire code → groupe dans le notebook, ce qui permet de retrouver le code d'origine de chaque patient.
Effet sur les données : aucune ligne supprimée ; colonnes sortie et sortie_groupe ajoutées.
Répercussions : la destination de sortie devient le facteur le plus marqué du projet (H3) et l'une des deux composantes de la règle simple du notebook 10.


Décision 11 · Regrouper le type d'admission et la provenance, manquants déguisés compris
Date, notebook et élément Jira : 27 novembre 2026 · notebook 07 · E4-02
Constat : le type d'admission et la provenance comptent de nombreux codes rares, et les codes « Not Available », « NULL » et « Not Mapped » sont des manquants déguisés repérés au notebook 02.
Décision : regrouper le type d'admission en « Urgence », « Programmée » et « Inconnu ou autre », et la provenance en « Service des urgences », « Adressé par un médecin ou une clinique », « Transfert d'un autre établissement » et « Inconnu ou autre ». Les manquants déguisés et les modalités trop rares (nouveau-nés, naissances, admissions par la police) rejoignent « Inconnu ou autre ».
Justification : la méthode est la même que pour la sortie (Décision 10) ; le manque reste visible au lieu d'être supprimé.
Effet sur les données : aucune ligne supprimée ; colonnes admission_groupe et provenance_groupe ajoutées.
Répercussions : ces deux variables se sont révélées non associées à la réhospitalisation (H3 non confirmée pour l'admission).


Décision 12 · Comparer les variables quantitatives par le test de Mann-Whitney et la taille d'effet r
Date, notebook et élément Jira : 27 novembre 2026 · notebook 07 · E4-03
Constat : pour la durée et l'intensité du séjour (H4), les variables sont des nombres et non des catégories : le khi-deux ne convient pas. Elles sont de plus asymétriques et ne suivent pas une loi normale.
Décision : utiliser le test de Mann-Whitney, présenter les médianes en plus des moyennes, et mesurer l'ampleur de l'écart avec la taille d'effet r (seuil de 0,1 fixé au Sprint 0).
Justification : le test de Mann-Whitney compare les rangs plutôt que les moyennes et ne suppose pas la normalité. La taille d'effet est indispensable car, avec 70 000 patients, presque toute différence devient significative. Alternative écartée : le test t de Student, qui suppose des distributions proches de la normale.
Effet sur les données : aucun.
Répercussions : la même mesure r est utilisée pour relier les axes de l'ACP à la réhospitalisation (notebook 08) et pour tester les mécanismes de manque (Décision 20).


Décision 13 · Réaliser l'ACP sur neuf indicateurs transformés et standardisés, et retenir quatre axes
Date, notebook et élément Jira : 27 novembre 2026 · notebook 08 · E4-07
Constat : le professeur a demandé une ACP sur les indicateurs de prise en charge (âge, visites, durée, médicaments, diagnostics, examens), qui correspondent à neuf colonnes du jeu de données. L'âge est fourni en tranches, et les trois variables de visites sont très asymétriques.
Décision : convertir l'âge au milieu de la tranche (75 pour « [70-80) ») ; transformer les trois variables de visites par log(1 + x) ; standardiser les neuf indicateurs ; retenir les axes de valeur propre supérieure à 1 (critère de Kaiser).
Justification : la conversion de l'âge conserve son ordre ; la transformation logarithmique empêche les quelques patients aux dizaines de visites de dominer l'analyse ; la standardisation évite qu'une variable pèse davantage du seul fait de son unité. Le diagramme des éboulis ne présentant pas de coude net, le critère de Kaiser a été préféré à la méthode du coude.
Effet sur les données : quatre colonnes ajoutées (coordonnées sur les axes 1 à 4).
Répercussions : quatre axes résument 61,5 % de l'information ; les deux premiers sont interprétés comme l'intensité du séjour et le recours antérieur à l'hôpital. Les axes servent de base au clustering (Décision 14).


Décision 14 · Regrouper les patients en trois profils par k-means
Date, notebook et élément Jira : 27 novembre 2026 · notebook 08 · E4-08
Constat : le professeur a demandé un regroupement des patients selon leur prise en charge.
Décision : appliquer les k-means sur les quatre axes de l'ACP, avec k = 3, choisi en testant k de 2 à 8.
Justification : les axes de l'ACP résument l'essentiel de l'information sans redondance entre variables corrélées. L'indice de silhouette, calculé sur un échantillon aléatoire de 10 000 patients, est le plus élevé pour k = 3 (0,269), alors que l'inertie ne présente pas de coude net. Une seconde exécution avec une autre initialisation classe 99,4 % des patients dans le même profil. Alternative écartée : la classification ascendante hiérarchique, trop coûteuse en mémoire pour 70 000 patients.
Effet sur les données : deux colonnes ajoutées (profil, profil_nom).
Répercussions : la silhouette de 0,27 indique une structure faible : les trois profils sont présentés comme un résumé utile de parcours qui varient de façon continue, et non comme des groupes nettement séparés. Comme l'ACP et les k-means ont été calculés sur tous les patients, les profils et les axes ne sont pas utilisés comme variables du modèle prédictif, pour éviter toute fuite d'information du jeu de test vers le jeu d'entraînement (Décision 17).


Décision 15 · Construire la variable de H5 et regrouper les diagnostics CIM-9 en neuf familles
Date, notebook et élément Jira : 27 novembre 2026 · notebook 09 · E5-01 (spike), E5-03
Constat : H5 porte à la fois sur la mesure de l'HbA1c et sur l'ajustement du traitement. Pour H6, le diagnostic principal compte plus de 700 codes CIM-9, dont certains ont perdu leur zéro initial (« 8 » pour « 008 »), et des codes V et E qui ne suivent pas la numérotation 001-999 (notebook 03).
Décision : pour H5, créer une variable à quatre situations : non mesurée ; mesurée et normale ; mesurée, élevée, traitement inchangé ; mesurée, élevée, traitement modifié. Pour H6, regrouper le diagnostic principal en neuf familles selon les plages de Strack et al. (2014) : appareils circulatoire, respiratoire, digestif, génito-urinaire et musculo-squelettique, diabète (250.xx), lésions et traumatismes, tumeurs, et autre. Les codes de symptômes 785 à 788 sont rattachés à l'appareil correspondant ; les codes V et E et les 10 diagnostics manquants sont placés dans « Autre ».
Justification : reprendre le regroupement de Strack rend nos résultats comparables aux siens. Les codes sont convertis en nombres avant d'être comparés aux plages, car une comparaison en texte aurait mal classé les codes ayant perdu leur zéro initial.
Effet sur les données : trois colonnes ajoutées (hba1c_groupe, hba1c_mesuree, diag1_famille).
Répercussions : H5 n'est pas confirmée ; H6 est confirmée, avec une association d'intensité négligeable à l'intérieur de chaque famille.


Décision 16 · Limiter l'analyse des médicaments aux variables informatives
Date, notebook et élément Jira : 27 novembre 2026 · notebook 09 · E5-05
Constat : sur les 23 colonnes de médicaments, 2 sont constantes (citoglipton, examide) et 13 quasi constantes, prescrites à moins de 1 % des patients (notebook 03).
Décision : analyser l'insuline, la metformine, la modification du traitement (change) et la prescription d'au moins un antidiabétique (diabetesMed).
Justification : les médicaments constants n'apportent aucune information. Alternative écartée : regrouper les médicaments quasi constants en une variable « autre antidiabétique », comme envisagé dans le rapport de qualité, parce que leur information est en grande partie déjà portée par change et diabetesMed et que leurs effectifs ne permettraient pas d'interprétation fiable.
Effet sur les données : aucun.
Répercussions : ce choix est signalé comme une limite. Le test de sensibilité du notebook 10 réintroduit les six antidiabétiques les plus prescrits après l'insuline et la metformine, sans gain de performance.


Décision 17 · Préparer le jeu de modélisation sans fuite de données
Date, notebook et élément Jira : 27 novembre 2026 · notebook 10 · E6-01
Constat : le modèle doit pouvoir servir au moment de la sortie du patient, et être évalué sur des patients qu'il n'a jamais vus.
Décision : retenir 20 variables connues au plus tard à la sortie (9 numériques et 11 catégorielles) ; exclure les identifiants, la variable readmitted, les profils et les axes de l'ACP ; répartir les patients entre un jeu d'entraînement (80 %) et un jeu de test (20 %) de façon stratifiée, avant tout traitement, avec un random_state fixé ; intégrer la standardisation et l'encodage dans un Pipeline, réappris sur chaque pli de la validation croisée à cinq plis ; utiliser class_weight="balanced".
Justification : le Pipeline garantit que la préparation est apprise sur les données d'entraînement seulement. Le paramètre class_weight="balanced" compense la rareté des réhospitalisations (9 %). Les profils et les axes de l'ACP, calculés sur tous les patients, créeraient une fuite de données (Décision 14).
Effet sur les données : 55 976 patients d'entraînement et 13 994 patients de test ; taux de 8,97 % dans les deux jeux.
Répercussions : un test de sensibilité vérifie que 11 variables supplémentaires n'améliorent pas la prédiction (AUC de 0,645 contre 0,647).


Décision 18 · Retenir la régression logistique plutôt que le gradient boosting
Date, notebook et élément Jira : 27 novembre 2026 · notebook 10 · E6-02, E6-03
Constat : entraînés dans les mêmes conditions, la régression logistique et le gradient boosting obtiennent des performances équivalentes : AUC de 0,644 et 0,650 en validation croisée ; 0,647 et 0,643 sur le test.
Décision : retenir la régression logistique.
Justification : à performance égale, la régression logistique est interprétable : ses rapports de cotes indiquent quels facteurs comptent et de combien, à autres facteurs égaux. Alternative écartée : le gradient boosting, plus difficile à expliquer aux parties prenantes, sans gain de performance.
Effet sur les données : aucun.
Répercussions : l'absence de gain d'un modèle plus complexe indique que la prédiction est limitée par l'information contenue dans les données plutôt que par la méthode ; c'est l'une des limites présentées dans le rapport.


Décision 19 · Proposer un seuil d'alerte fixé aux 20 % de patients les plus à risque
Date, notebook et élément Jira : 27 novembre 2026 · notebook 10 · E6-04
Constat : un score de risque ne devient utile qu'avec un seuil qui décide quels patients signaler. Plusieurs seuils ont été comparés (10 %, 20 %, 30 % et 43,4 % de patients signalés), ainsi qu'une règle simple tirée des analyses : « hospitalisé dans l'année ou sorti ailleurs qu'à domicile ».
Décision : proposer le seuil des 20 % de patients aux scores les plus élevés.
Justification : c'est un compromis entre le nombre de patients à suivre et la part des réhospitalisations repérées : 16,7 % des patients signalés sont réhospitalisés, et 37,2 % des réhospitalisations sont repérées. Alternatives : abaisser le seuil à 10 % lorsque les moyens de suivi sont limités, ou utiliser la règle simple lorsqu'un suivi plus large est possible.
Effet sur les données : aucun.
Répercussions : limite de méthode à corriger : le seuil a été calculé sur les scores du jeu de test ; il devrait l'être sur le jeu d'entraînement, puis seulement appliqué au test.


Décision 20 · Tester les mécanismes des valeurs manquantes
Date, notebook et élément Jira : 8 décembre 2026 · notebook 02 · E2-02
Constat : les Décisions 3 et 5 reposaient sur une hypothèse non vérifiée sur la nature des manquants. Le cours distingue trois mécanismes : MCAR (complètement au hasard), MAR (lié à d'autres variables observées) et MNAR (lié à la valeur manquante elle-même).
Décision : tester, pour weight, medical_specialty, payer_code et race, si le manque dépend de variables observées (période en déciles chronologiques d'encounter_id, âge, type d'admission, durée du séjour, nombre d'examens), puis s'il est lié à la réhospitalisation ; visualiser les manques avec missingno.
Justification : le traitement d'un manquant dépend de son mécanisme. Les résultats : payer_code est MAR (V = 0,698 avec la période, absent de toutes les premières hospitalisations), medical_specialty est MAR (V = 0,300), race est compatible avec MCAR, weight est plutôt MAR sans que MNAR puisse être exclu. Le manque de weight n'est pas lié à la réhospitalisation ; ceux de payer_code, medical_specialty et race le sont légèrement. Ces résultats confirment les Décisions 3 et 5. Limites : MNAR ne peut pas être testé avec les données ; encounter_id est supposé chronologique ; les tests portent sur des hospitalisations non indépendantes.
Effet sur les données : aucun (les colonnes de travail periode et readmit_30 du notebook 02 ne sont pas exportées).
Répercussions : la bibliothèque missingno est ajoutée à l'environnement (environment.yml) ; figure reports/figures/02_missingno_matrice.png.