# Suivi du projet

Dernière mise à jour : 4 décembre 2026, session 1.

À lire au début de chaque session : ce fichier dit où on en est et quelle est la prochaine tâche.

## Objectif

Concevoir, développer et mettre en ligne un produit web complet, au niveau d'une vraie entreprise, qui génère des revenus récurrents chaque mois. La qualité passe avant la vitesse : aucune fonctionnalité à moitié faite, aucune maquette à la place d'une vraie fonction.

## Répartition des rôles

- Associé (étudiant BUT Exploitation & Management de l'énergie) : juridique et administratif (statut, déclaration des revenus, obligations légales, texte des pages légales), création des comptes, achat du nom de domaine, publication sur les réseaux.
- Claude : idée, produit, développement, mise en ligne, monétisation (modèle de revenus, prix, paiement, conversion, fidélisation), contenus d'acquisition.

## Règles de travail

1. Claude ne crée aucun compte et n'utilise aucun bot sur les réseaux sociaux. Quand un compte est nécessaire : lien d'inscription + liste de ce que l'associé doit transmettre.
2. Jamais de mot de passe demandé. Les clés d'API passent par un canal sécurisé (variables d'environnement de l'hébergeur, secrets GitHub), jamais dans la conversation ni dans le code poussé.
3. Pas de faux avis, faux témoignages ou chiffres inventés. Les estimations de revenus sont des fourchettes prudentes avec leurs hypothèses et leurs sources.
4. À chaque « STOP », Claude s'arrête et attend la réponse de l'associé.
5. Commit et push après chaque fonctionnalité terminée, sur la branche `claude/web-product-recurring-revenue-e164xz`.
6. Mettre à jour ce fichier à chaque fin de tâche.

## Avancement par étape

| Étape | Contenu | Statut |
|---|---|---|
| 1 | Trouver l'idée (10 idées notées, top 3 détaillé) | terminée, en attente du choix (STOP) |
| 2 | Cahier des charges + liste des comptes + page d'attente | à faire |
| 3 | Développement (comptes, espace client, admin, blog, tests, CI) | à faire |
| 4 | Revenus (Stripe, tarifs, emails, parrainage, tableau de bord) | à faire |
| 5 | Mise en ligne (préproduction, production, domaine) | à faire |
| 6 | Acquisition (60 scripts vidéo, 30 articles, calendrier, pub, partenaires) | à faire |
| 7 | Automatisation et documentation (README, rapport hebdomadaire) | à faire |

## Fait

- Session 1 : étude des 10 idées dans [docs/etape-1-idees.md](docs/etape-1-idees.md). Classement : 1) assistant décret tertiaire / OPERAT pour petits assujettis (26/30), 2) dossier technique et de conformité pour électriciens (25/30), 3) registre des habilitations et vérifications électriques pour TPE/PME (23/30).

## En cours

- Rien. Attente du choix de l'idée par l'associé.

## Décisions et raisons

- Cibler les professionnels (B2B) plutôt que les particuliers : un professionnel paie pour une obligation légale ou un outil de travail ; un particulier paie peu et résilie dès que le besoin passe. Les idées grand public (Tempo, bornes) sont classées en bas pour cette raison.
- Rester dans l'énergie et l'électricité : c'est la compétence de l'associé, donc sa légitimité face aux clients et une barrière contre les copieurs.
- Recommandation de Claude : idée n°1 (demande forcée par la loi avec échéance annuelle au 30 septembre, fort lien avec le BUT EMÉ, automatisation forte, développement moins risqué que l'idée n°2, pages SEO générables depuis les données ouvertes de l'ADEME).
- Limite connue : volumes de recherche Google non mesurés (pas d'outil depuis l'environnement). Certains chiffres (bilan OPERAT, rapport Consuel) proviennent de résumés de recherche et sont à vérifier via les liens fournis.

## Prochaine tâche

Quand l'associé a choisi l'idée : étape 2, cahier des charges complet (profils, parcours, fonctionnalités par priorité, architecture, modèle de données, plan des pages, écrans, planning jour par jour), liste des comptes à créer avec liens d'inscription, puis page d'attente pour collecter des emails.

## En attente de l'associé

- Choix de l'idée (1, 2, 3 ou une autre).
- Budget de départ et budget mensuel maximum.
- Nombre d'heures disponibles par semaine.
- Compétences à compléter (outils, langages, habilitations, expérience terrain).
- Contacts possibles dans la cible (entreprise de stage ou d'alternance, enseignants, propriétaires de bâtiments, électriciens).

## Journal des sessions

- 2026-12-04, session 1 : création du dépôt, étape 1 réalisée.
