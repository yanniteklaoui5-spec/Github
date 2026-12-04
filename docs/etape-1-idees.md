# Étape 1 : recherche et choix de l'idée

Rédigé le 4 décembre 2026. Statut : en attente du choix de l'associé.

## Méthode

Chaque idée est notée de 1 à 5 sur les six critères demandés. Le total est sur 30, sans pondération.

| Critère | Note 1 | Note 5 |
|---|---|---|
| Demande vérifiable | aucune preuve publique | obligation légale, chiffres officiels, concurrents qui affichent un prix |
| Potentiel de revenu mensuel | particuliers, petit panier, résiliation rapide | professionnels qui paient pour une obligation ou un gain chiffré |
| Part automatisable | du travail humain à chaque vente | logiciel en libre-service, accès et relances automatiques |
| Lien avec tes compétences | hors énergie | cœur du BUT EMÉ : électricité, suivi de consommations, réglementation de l'énergie |
| Coût de fonctionnement mensuel | plus de 300 €/mois (publicité obligatoire, API payantes) | moins de 80 €/mois |
| Difficulté à copier | un clone en une semaine | règles métier pointues, données propres, réputation dans une niche |

Deux limites à connaître avant de lire les notes.

1. Cet environnement n'a pas accès aux outils de volume de recherche (Google Keyword Planner, Semrush). La demande est donc mesurée avec des données publiques : obligations réglementaires, statistiques officielles, concurrents qui facturent déjà. Pour compléter, compare ces requêtes dans [Google Trends](https://trends.google.fr) (gratuit, sans compte), zone « France », période « 5 dernières années » : `décret tertiaire`, `déclaration OPERAT`, `note de calcul électrique`, `schéma unifilaire`, `habilitation électrique`, `QCM habilitation électrique`, `puissance souscrite`, `couleur tempo`.
2. Les chiffres viennent de résultats de recherche web. Le réseau de cet environnement bloque l'ouverture directe de consuel.com, ecologie.gouv.fr et service-public.gouv.fr : je n'ai donc pas pu relire ces pages en entier. Les chiffres concernés portent la mention « à vérifier » et le lien pour le faire.

Hypothèse de travail en attendant tes chiffres de budget et de temps : coût de fonctionnement inférieur à 100 €/mois au lancement, produit en français pour le marché français.

## Les 10 idées

### 1. Assistant décret tertiaire pour les petits assujettis

Logiciel qui guide un propriétaire ou un locataire de bâtiment tertiaire d'au moins 1 000 m² dans sa déclaration annuelle sur OPERAT, la plateforme de l'ADEME : test d'assujettissement, collecte des factures et des données de compteurs, choix de l'année de référence, calcul de la trajectoire 2030, export au format d'import CSV d'OPERAT, rappels avant le 30 septembre. Cible : SCI, hôtels indépendants, cliniques, écoles privées, commerces, PME qui n'ont ni responsable énergie ni budget de bureau d'études.

Preuves : environ 340 000 entités fonctionnelles assujetties (EFA) déclarées sur OPERAT fin janvier 2026 selon le bilan publié par le ministère (à vérifier) ; amende jusqu'à 7 500 € pour une personne morale ; bureaux d'études, courtiers et fabricants vendent déjà cet accompagnement.

Risque principal : la réglementation bouge (débats sur la simplification) et l'activité est saisonnière, avec un pic de juillet à septembre.

### 2. Dossier technique et de conformité pour électriciens

Application web utilisable sur chantier depuis un téléphone : relevé pièce par pièce, calculs (section de câble, chute de tension, protections), schéma unifilaire généré, note de calcul PDF, informations prêtes à reporter sur les dossiers Consuel (SC 143, SC 144 pour le photovoltaïque, IRVE), check-list d'autocontrôle, dossier remis au client, devis tiré de la liste de matériel.

Preuves : 866 363 attestations de conformité visées par le Consuel en 2025 (rapport annuel, à vérifier) ; environ 70 000 entreprises d'installation électrique en 2025 (estimation IBISWorld, cabinet privé) ; les électriciens paient déjà 19 à 32 € HT/mois pour des logiciels de devis (Tolteck, Obat) qui ne font aucun calcul électrique.

Risque principal : Legrand distribue gratuitement XLPro4 Calcul 400, un logiciel de bureau lié à son catalogue ; la responsabilité en cas d'erreur de calcul ; le texte de la NF C 15-100 est payant (AFNOR) et ne peut pas être recopié dans le produit.

### 3. Registre des habilitations et des vérifications électriques pour TPE/PME

Suivi des salariés habilités (symboles NF C 18-510, dates de recyclage, conseillé tous les 3 ans), génération du titre d'habilitation que l'employeur signe, QCM de révision avant recyclage, suivi des rapports de vérification périodique annuelle (article R4226-16 du Code du travail) et de la levée des observations, alertes par email.

Preuves : obligations du Code du travail pour tout employeur dont les salariés interviennent sur ou près d'installations électriques ; des logiciels de suivi d'habilitations facturent déjà (GContact à partir de 99 € HT/mois selon Capterra, SafeSkills).

Risque principal : des concurrents généralistes (toutes habilitations, CACES, SST) sont déjà installés ; l'urgence est faible tant qu'aucun contrôle n'a lieu.

### 4. Analyse de facture et de puissance souscrite pour TPE/PME

L'entreprise importe sa courbe de charge Linky (export CSV depuis l'espace client Enedis, puis l'API Enedis Data Connect plus tard). L'outil calcule la puissance souscrite optimale, repère les consommations nocturnes anormales, compare les options tarifaires et surveille l'échéance du contrat.

Preuves : fin de l'ARENH au 31 décembre 2025 et hausse annoncée des factures des professionnels ; les courtiers en énergie vivent de ce marché.

Risque principal : une fois la puissance optimisée, l'abonnement perd son intérêt ; Data Connect suppose un contrat avec Enedis et le consentement de chaque client.

### 5. Plateforme de révision de l'habilitation électrique

QCM par symbole (B0, H0, BR, BC, B1V, B2V, BE, BS), examens blancs, fiches, répétition espacée. Vente aux apprentis, étudiants et salariés avant recyclage, puis aux organismes de formation.

Preuves : formations de recyclage vendues de 120 à 500 € (AFPA, MaFormation, Formation Industries Lorraine) ; nombreux sites de QCM.

Risque principal : des QCM gratuits et sérieux existent déjà (Travail-Industrie, Éduscol, outil de l'OPPBTP) ; le besoin dure quelques semaines tous les 3 ans, donc peu de revenu récurrent.

### 6. Copilote Tempo et heures creuses pour particuliers

Couleur du jour, alertes, analyse de la courbe Linky pour savoir si Tempo est rentable, conseils pour décaler les usages.

Preuves : environ 900 000 abonnés Tempo selon UFC-Que Choisir ; la couleur du jour est très recherchée en hiver.

Risque principal : des dizaines d'applications et de sites gratuits ; un particulier paie peu et résilie vite.

### 7. Étude et devis photovoltaïque pour installateurs

Calepinage, productible, rentabilité, proposition commerciale.

Preuves : Archelios PRO affiché à partir de 990 € HT, Solteo et d'autres éditeurs vendent ce type d'outil.

Risque principal : le marché résidentiel recule (arrêté tarifaire de mars 2025, débat sur un moratoire ; près d'un quart des installateurs interrogés par Enerplan et Observ'ER envisagent des licenciements en 2026, selon Effy) ; OpenSolar est gratuit.

### 8. Dimensionnement de pompes à chaleur pour chauffagistes

Déperditions pièce par pièce selon la NF EN 12831, choix de la PAC et des émetteurs, note justificative.

Preuves : logiciels payants existants (Bati-Cube, ClimaWin, Calepin pièce par pièce).

Risque principal : outils gratuits des fabricants (Bosch Heat Box par exemple) ; sujet plus thermique qu'électrique.

### 9. Mise en relation pour les bornes de recharge en copropriété

Parcours « droit à la prise » pour le résident (devis, courrier au syndic, prime Advenir) et contacts vendus à des installateurs IRVE abonnés.

Preuves : cadre légal clair, prime Advenir revalorisée en avril 2026. Je n'ai trouvé aucun chiffre fiable sur le volume de demandes.

Risque principal : il faut recruter et contrôler des installateurs et garantir la qualité des contacts, donc peu d'automatisation ; les grands sites de génération de contacts sont déjà là.

### 10. Veille payante sur l'énergie pour les acheteurs de PME

Newsletter et alertes sur les prix de marché, les tarifs réglementés, l'accise, le TURPE, avec des modèles d'appels d'offres.

Preuves : le sujet intéresse les PME depuis la fin de l'ARENH, mais le contenu gratuit de qualité abonde (CRE, courtiers, fournisseurs).

Risque principal : il faut écrire chaque semaine, donc presque rien ne tourne seul.

## Tableau des notes

| # | Idée | Demande | Revenu | Automatisable | Compétences | Coût | Copie | Total /30 |
|---|---|---|---|---|---|---|---|---|
| 1 | Assistant décret tertiaire | 5 | 4 | 4 | 5 | 5 | 3 | 26 |
| 2 | Dossier conformité électriciens | 4 | 4 | 4 | 5 | 5 | 3 | 25 |
| 3 | Registre habilitations et vérifications | 3 | 3 | 5 | 5 | 5 | 2 | 23 |
| 4 | Puissance souscrite TPE/PME | 3 | 3 | 4 | 5 | 4 | 3 | 22 |
| 5 | Révision habilitation électrique | 4 | 2 | 5 | 5 | 5 | 1 | 22 |
| 8 | Dimensionnement PAC | 3 | 3 | 4 | 3 | 5 | 3 | 21 |
| 6 | Copilote Tempo | 4 | 1 | 5 | 4 | 4 | 1 | 19 |
| 7 | Étude photovoltaïque | 2 | 4 | 3 | 4 | 3 | 2 | 18 |
| 9 | Bornes en copropriété | 2 | 3 | 2 | 4 | 3 | 2 | 16 |
| 10 | Veille énergie PME | 2 | 2 | 1 | 4 | 5 | 2 | 16 |

Les idées 4 et 5 ne sont pas abandonnées : elles deviennent des options payantes des idées 1 et 3 (analyse de puissance souscrite pour l'une, QCM de révision pour l'autre).

## Les 3 meilleures idées en détail

Les estimations de revenus ci-dessous sont des scénarios construits sur des hypothèses que j'écris en clair, pas des prévisions. Personne ne connaît encore notre taux de conversion. Elles servent à comparer les idées entre elles.

### N°1 : assistant décret tertiaire (OPERAT)

Le problème. Depuis le décret n° 2019-771, les propriétaires et locataires de locaux tertiaires d'au moins 1 000 m² doivent baisser leur consommation d'énergie (-40 % en 2030, -50 % en 2040, -60 % en 2050 par rapport à une année de référence, ou atteindre une valeur absolue fixée par activité) et déclarer leurs consommations chaque année sur OPERAT avant le 30 septembre. Les grands propriétaires passent par Deepki, Advizeo ou un bureau d'études. Les petits assujettis font tout à la main, souvent en retard, avec une amende possible de 1 500 € (personne physique) ou 7 500 € (personne morale) et une publication de leur nom.

Ce que fait le produit.

- Test gratuit « suis-je concerné ? » (surface, activité, propriétaire ou locataire, cas des locaux partagés).
- Création guidée des entités fonctionnelles, import des factures et des exports CSV Enedis et GRDF.
- Choix automatique de l'année de référence la plus favorable entre 2010 et 2019, comparaison objectif relatif et objectif en valeur absolue.
- Génération des fichiers d'import CSV d'OPERAT (le guide utilisateur d'OPERAT documente l'import en masse des EFA et des consommations), check-list de dépôt, archivage de l'attestation.
- Plan d'actions chiffré pour tenir 2030 et aide au dossier de modulation.
- Rappels automatiques par email avant chaque échéance, tableau de bord multi-sites.
- Pages publiques générées automatiquement par activité (hôtel, clinique, commerce, bureau, enseignement...) à partir des données ouvertes de l'ADEME sur data.gouv.fr : c'est le blog optimisé pour Google demandé à l'étape 3.

Modèle de revenus (prix de départ, à tester à l'étape 4) :

| Source | Contenu | Prix |
|---|---|---|
| Gratuit | test d'assujettissement, simulateur d'objectif 2030 pour 1 bâtiment, rappels d'échéance | 0 € |
| Essai | toutes les fonctions de l'offre Essentiel | 14 jours |
| Essentiel | 1 EFA, imports, année de référence, export OPERAT, rappels | 19 €/mois ou 190 €/an |
| Multi-sites | jusqu'à 5 EFA, plusieurs utilisateurs, tableau de bord consolidé | 59 €/mois ou 590 €/an |
| Partenaires (offre pro) | bureaux d'études, administrateurs de biens, experts-comptables : accès multi-clients, tarif dégressif par EFA, marque blanche | sur devis, base 6 à 10 €/EFA/mois |
| Achats à l'unité | rapport « plan d'actions 2030 », aide au dossier de modulation, pack « déclaration en retard » | 79 à 149 € |
| Options | analyse de puissance souscrite (idée 4), suivi mensuel automatique des compteurs | 5 à 15 €/mois |
| Affiliation | audits énergétiques, installateurs de GTB (décret BACS), courtiers en énergie, relamping LED | commission par client apporté |

Scénario prudent. Hypothèse : 0,01 à 0,04 % des 340 000 EFA la première année, 0,05 à 0,15 % la deuxième, revenu moyen de 16 €/mois par EFA (mélange mensuel et annuel).

- À 12 mois : 35 à 135 EFA payantes, soit environ 560 à 2 200 € de revenu mensuel récurrent.
- À 24 mois : 170 à 510 EFA, soit environ 2 700 à 8 200 €/mois, sans compter les achats à l'unité.

Calendrier favorable : la prochaine échéance est le 30 septembre 2027 (consommations 2026). Un produit payant en ligne au printemps 2027 arrive au moment où les assujettis cherchent une solution.

Coût mensuel estimé : 50 à 70 € au lancement (voir « Coûts communs »).

Risques et parades. La réglementation peut changer : le produit garde les règles (seuils, objectifs, dates) dans des tables modifiables sans redéploiement. La saisonnalité : l'abonnement annuel et le suivi mensuel des consommations lissent les revenus. Les concurrents grands comptes : on vise volontairement les petits assujettis qu'ils ne servent pas.

### N°2 : dossier technique et de conformité pour électriciens

Le problème. Pour chaque installation neuve ou rénovée qui passe au Consuel, l'électricien s'engage sur le formulaire SC 143 à disposer des notes de calcul, et certains cas (photovoltaïque, IRVE, raccordements particuliers) demandent un dossier technique et un schéma. Les outils actuels sont soit gratuits mais liés à un fabricant et à installer sur PC (Legrand XLPro4), soit faits pour les bureaux d'études et chers (Caneco, Elec Calc : 1 200 à 2 800 € selon une page concurrente, prix non publiés par les éditeurs), soit limités aux devis (Tolteck, Obat).

Ce que fait le produit.

- Relevé de chantier pièce par pièce sur téléphone, avec l'équipement minimal attendu par pièce.
- Calculs de section, de chute de tension et de protections, avec les hypothèses affichées.
- Schéma unifilaire généré automatiquement et modifiable, note de calcul PDF.
- Fiche récapitulative des informations à reporter sur les formulaires Consuel, check-list d'autocontrôle avec photos.
- Dossier remis au client en fin de chantier, devis tiré de la liste de matériel.
- Calculateurs gratuits en accès libre (section de câble, chute de tension, nombre de circuits) pour attirer les visiteurs depuis Google.

Modèle de revenus :

| Source | Contenu | Prix |
|---|---|---|
| Gratuit | calculateurs unitaires, 1 chantier par mois avec filigrane | 0 € |
| Essai | toutes les fonctions de l'offre Artisan | 14 jours |
| Artisan | chantiers illimités, schéma, note de calcul, dossier client | 29 €/mois ou 290 €/an |
| Entreprise (offre pro) | 3 utilisateurs, logo, modules photovoltaïque et IRVE, bibliothèque de prix | 69 €/mois ou 690 €/an |
| Achats à l'unité | chantier ponctuel sans abonnement, pack dossier PV ou IRVE | 9 à 19 € |
| Options | signature électronique des devis, utilisateur supplémentaire | 5 à 10 €/mois |
| Licences éducation | lycées professionnels, CFA, IUT | sur devis |
| Affiliation | formations (qualification IRVE, habilitation), appareils de mesure | commission |

Scénario prudent. Hypothèse : 0,03 à 0,1 % des quelque 70 000 entreprises la première année, 0,15 à 0,4 % la deuxième, revenu moyen de 30 €/mois.

- À 12 mois : 20 à 70 abonnés, soit environ 600 à 2 100 €/mois.
- À 24 mois : 100 à 280 abonnés, soit environ 3 100 à 8 400 €/mois.

Coût mensuel estimé : 50 à 70 € au lancement.

Risques et parades. Responsabilité des calculs : le produit affiche toutes les hypothèses et laisse la validation à l'électricien (le texte des conditions d'utilisation relève de ta partie juridique). Norme payante : on code des règles de calcul issues des méthodes publiques et des guides, sans reproduire la norme. Concurrent gratuit Legrand : on se distingue par l'usage sur téléphone, l'indépendance vis-à-vis des marques et le dossier complet jusqu'au client. C'est l'idée la plus longue à développer des trois (éditeur de schéma).

### N°3 : registre des habilitations et des vérifications électriques

Le problème. L'employeur délivre les titres d'habilitation après formation (NF C 18-510), doit organiser les recyclages (tous les 3 ans conseillés) et faire vérifier ses installations électriques chaque année (article R4226-16 du Code du travail), puis lever les observations du rapport. Dans une TPE ou une PME, tout cela vit dans un tableau Excel et des PDF dispersés.

Ce que fait le produit.

- Registre des salariés habilités, assistant de choix des symboles selon les tâches, génération du titre d'habilitation à signer.
- Alertes 90, 30 et 7 jours avant chaque recyclage.
- QCM de révision par symbole avant le recyclage (idée 5 intégrée).
- Dépôt des rapports de vérification, liste des observations, attribution, preuve de levée par photo.
- Export prêt à présenter en cas de contrôle.

Modèle de revenus :

| Source | Contenu | Prix |
|---|---|---|
| Gratuit | jusqu'à 5 salariés habilités et 1 site | 0 € |
| Essai | toutes les fonctions de l'offre Pro | 14 jours |
| Pro | jusqu'à 50 salariés, 3 sites | 39 €/mois ou 390 €/an |
| Entreprise (offre pro) | salariés et sites illimités, plusieurs administrateurs | 99 €/mois ou 990 €/an |
| Achats à l'unité | pack de révision QCM par salarié | 9 € |
| Affiliation | organismes de formation à l'habilitation | commission par inscription |

Scénario prudent. Hypothèse : 10 à 40 entreprises clientes la première année, 50 à 150 la deuxième, revenu moyen de 40 €/mois.

- À 12 mois : environ 400 à 1 600 €/mois.
- À 24 mois : environ 2 000 à 6 000 €/mois.

Coût mensuel estimé : 50 à 70 € au lancement.

Risques et parades. Les concurrents généralistes existent déjà : on se spécialise sur l'électrique (choix des symboles, vérifications annuelles, observations), là où ils restent superficiels. Faible urgence : l'acquisition passera par les organismes de formation et les bureaux de contrôle plutôt que par la publicité.

## Coûts communs de fonctionnement

Pour les trois idées, la base technique sera proche (détail et justification à l'étape 2).

| Poste | Pendant le développement | Au lancement commercial |
|---|---|---|
| Hébergement Vercel | 0 € (offre Hobby) | offre Pro obligatoire, car l'offre Hobby est réservée à l'usage personnel non commercial ; environ 20 $/mois, tarif à confirmer à l'étape 2 |
| Base de données Supabase | 0 € (offre gratuite, mise en pause après 1 semaine d'inactivité) | offre Pro, 25 $/mois |
| Emails (Resend ou Brevo) | 0 € (offres gratuites) | 0 à 20 €/mois selon le volume |
| Suivi des erreurs (Sentry) | 0 € | 0 € au début (offre gratuite) |
| Statistiques de visite (Plausible) | 0 € (essai) | environ 9 €/mois, à confirmer |
| Nom de domaine | environ 10 à 15 €/an | idem |
| Stripe | 0 € | commission sur chaque paiement, pas d'abonnement fixe |

Total estimé : 0 à 5 €/mois pendant le développement, 50 à 70 €/mois une fois en vente, hors publicité.

## Ma recommandation : l'idée n°1

1. La demande est forcée par la loi, avec une date limite chaque année et une sanction. C'est la meilleure situation pour vendre un abonnement : le client a un problème daté qu'il doit régler.
2. C'est exactement ton parcours : management de l'énergie, suivi et analyse de consommations, réglementation des bâtiments. Tu peux parler à un client avec une vraie légitimité.
3. L'automatisation est forte : imports de fichiers, calculs, génération des fichiers OPERAT, rappels. Aucun travail humain n'est nécessaire à chaque vente.
4. Le développement est plus sûr que celui de l'idée 2 (pas d'éditeur de schéma, pas de calcul de sécurité électrique engageant).
5. Les données publiques de l'ADEME permettent de générer des centaines de pages utiles par activité, ce qui alimente le référencement Google sans budget publicitaire.
6. Les idées 4 et 3 se branchent ensuite comme options ou comme second produit pour les mêmes clients.

Ce qui pourrait me faire changer d'avis : une modification du décret tertiaire annoncée dans les prochaines semaines, ou des recherches Google Trends nettement plus fortes pour les requêtes des électriciens.

## Sources

Les liens marqués « à vérifier » n'ont pas pu être ouverts depuis cet environnement ; leur contenu provient du résumé du moteur de recherche.

Idée 1, décret tertiaire

- Service-public, réduction de la consommation dans les bâtiments tertiaires (obligations, échéance, sanctions, mandataire), à vérifier : https://entreprendre.service-public.gouv.fr/vosdroits/F38065
- Ministère de la Transition écologique, bilan OPERAT (environ 340 000 EFA, 1,145 million de déclarations), à vérifier : https://www.ecologie.gouv.fr/presse/communique-presse-economies-denergie-baisse-26-secteur-tertiaire
- Guide utilisateur OPERAT v1.1 (import CSV des EFA et des consommations, parcours prestataire) : https://www.occitanie.developpement-durable.gouv.fr/IMG/pdf/guide_utilisateur_operat_-_v1_1.pdf
- Données ouvertes ADEME, consommation des bâtiments tertiaires par activité : https://www.data.gouv.fr/datasets/consommation-energetique-des-batiments-tertiaires-par-activite
- Offre d'accompagnement Opéra Énergie : https://opera-energie.com/optimisation-et-pilotage/accompagnement-decret-tertiaire/
- Pack décret tertiaire Legrand : https://www.legrand.fr/pro/services-pro/services-etudes-assistance-et-maintenance/service-pack-decret-tertiaire
- Plaquette décret tertiaire Advizeo : https://www.advizeo.io/wp-content/uploads/2023/01/Plaquette_Decret_tertiaire_2023-web-1.pdf
- Maire-info, débat sur la simplification : https://www.maire-info.com/decret-sur-les-performances-energetiques-des-b%C3%A2timents-tertiaires-vous-avez-dit-simplification--article2-30392
- Banque des Territoires, report du décret BACS à 2030 : https://www.banquedesterritoires.fr/batiments-tertiaires-le-calendrier-de-mise-en-oeuvre-des-systemes-dautomatisation-et-de-controle

Idée 2, électriciens

- Rapport annuel Consuel 2025 (866 363 attestations visées), à vérifier : https://www.consuel.com/wp-content/uploads/2026/04/RA-2025-version-MEP-WEB.pdf
- Rapport annuel Consuel 2024 (944 002 attestations), à vérifier : https://www.consuel.com/wp-content/uploads/2025/04/RA-CONSUEL-2024-18032025.pdf
- Formulaire Consuel SC 143 (dossier technique, engagement sur les notes de calcul) : https://www.consuel.com/wp-content/uploads/2021/10/SC143_4.pdf
- Formulaire Consuel SC 144A (photovoltaïque) : https://www.consuel.com/wp-content/uploads/2025/07/SC-144A_5.pdf
- Formulaire Consuel SC 143 IRVE : https://www.consuel.com/wp-content/uploads/2026/03/SC143-IRVE_2.pdf
- Photovoltaique.info, attestation Consuel et cas de raccordement : https://www.photovoltaique.info/fr/realiser-une-installation/regles-conception-mise-en-oeuvre/normes-electriques-applicables-aux-systemes-pv/attestation-consuel-et-rapport-de-controle/
- IBISWorld, installation électrique en France (70 457 entreprises en 2025, estimation privée) : https://www.ibisworld.com/france/industry/electrical-installation/200554/
- Legrand XLPro4 Calcul 400 (gratuit) : https://www.legrand.fr/pro/outils/applis-logiciels-et-configurateurs/logiciel-xlpro4-calcul-400
- Brochure Caneco 2025 : https://www.ige-xao.com/wp-content/uploads/FR-Brochure-Caneco-2025.pdf
- HelloPro, fourchettes de prix des logiciels de notes de calcul : https://www.hellopro.fr/fa/logiciel-de-notes-de-calculs-electrique-66450.html
- Tool-Advisor, prix de Tolteck : https://tool-advisor.fr/logiciel-facturation/comparatif/tolteck/
- Tool-Advisor, comparatif des logiciels de devis pour électriciens (prix d'Obat) : https://tool-advisor.fr/logiciel-facturation/comparatif/logiciel-devis-facture-electricien/

Idées 3 et 5, habilitations et vérifications

- Article R4226-16 du Code du travail (vérifications périodiques) : https://content.preventionbtp.fr/pdf/droit_de_la_prevention/article-r4226-16-du-code-du-travail-utilisation-des-installations-electriques.pdf
- INRS, réglementation du risque électrique : https://www.inrs.fr/risques/electriques/reglementation-prevention-risque-electrique.html
- CCI Pays de la Loire, guide du choix d'une habilitation (recyclage tous les 3 ans) : https://formation.paysdelaloire.cci.fr/sites/default/files/2022-07/2020_guide_du_choix_dune_habilitation_electrique_pour_vous_aider_.pdf
- GContact sur Capterra (à partir de 99 € HT/mois) : https://www.capterra.fr/software/1110004/GCONTACT
- SafeSkills : https://www.lafabriquedunet.fr/logiciel/safeskills
- AFPA, recyclage B1V/B2V/BR/BC (374 €) : https://www.afpa.fr/formation-continue/recyclage-habilitation-electrique-bc-b1-v-b2-v-b2vessai-br-installations-
- MaFormation, recyclage en e-learning (200 €) : https://www.maformation.fr/formation/formation-initiale-ou-recyclage-h0v-b0-bs-be-manoeuvre-b1-b2-b1v-b2v-br-bc-e-learning-204433
- Formation Industries Lorraine, recyclage B0/H0/H0V (120 € HT) : https://www.formation-industries-lorraine.com/UserFiles/File/elec02b-recy-hab-elec-b0-h0-h0v-1j.pdf
- Travail-Industrie, QCM gratuits : https://travail-industrie.com/nos-formations-en-ligne/quizz/habilitation-electrique
- CAPEB, outil d'évaluation des connaissances de l'OPPBTP : https://www.capeb.fr/actualites/habilitation-electrique-un-nouvel-outil-d-evaluation-des-connaissances-electriques-5pq6oi

Idée 4, puissance souscrite

- Opéra Énergie, fin de l'ARENH et VNU : https://opera-energie.com/arenh-2026/
- Hello Watt, effet de la fin de l'ARENH sur les factures : https://www.hellowatt.fr/blog/fin-arenh-impact-facture/
- Énergie-Info, données à fournir pour comparer des offres (courbe de charge) : https://www.energie-info.fr/pro/fiche_pratique/les-tarifs-reglementes-delectricite-ont-disparu-pour-les-puissances-superieures-a-36-kva/
- Selectra, consentement pour la courbe de charge Linky : https://selectra.info/energie/actualites/marche/donnees-linky-rgpd-enedis-2027

Idées 6 à 10

- UFC-Que Choisir, nombre d'abonnés Tempo : https://www.quechoisir.org/actualite-electricite-vers-la-fin-de-la-parenthese-enchantee-pour-l-offre-tempo-n174078/
- HelloPro, logiciels de calcul photovoltaïque (Archelios PRO) : https://www.hellopro.fr/fa/logiciel-de-calcul-photovoltaique-66448.html
- Effy, emploi chez les petits installateurs solaires : https://www.effy.fr/magazine/actualite/emploi-installateurs-solaire
- CAPEB, moratoire photovoltaïque : https://www.capeb.fr/actualites/moratoire-sur-le-photovoltaique-la-capeb-se-mobilise-et-obtient-gain-de-cause-pour-le-moment
- La Fabrique du Net, OpenSolar : https://www.lafabriquedunet.fr/logiciel/opensolar
- Bati-Cube Evolution (418,95 € HT/an en 2019) : https://www.batiproduits.com/amp/fiche/produits/logiciel-pour-calcul-de-bilan-thermique-et-econom-p69323673.html
- Bosch Heat Box : https://www.bosch-homecomfort.com/be/fr/residentiel/professionnels/pour-les-installateurs/heat-box/
- Effy, borne de recharge en copropriété : https://www.effy.fr/renovation-energetique/borne-recharge-voiture-electrique/copropriete
- Mondial de l'Auto, aides 2026 en copropriété : https://mondial.paris/actualites/auto-pratique/borne-de-recharge-en-copropriete-aides-et-demarches-en-2026-68486.html

Coûts techniques

- Vercel, règles d'usage équitable (Hobby non commercial) : https://vercel.com/docs/limits/fair-use-guidelines
- Vercel, tarifs : https://vercel.com/pricing
- Supabase, tarifs : https://supabase.com/pricing
- Supabase, mise en pause des projets gratuits : https://supabase.com/docs/guides/platform/free-project-pausing
