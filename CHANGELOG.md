# Nouveautés

## 1.7.0 — nouvelle présentation : démarches en cours et dossiers

- **Accueil « Démarches en cours » :** seulement les démarches en cours. Pour chacune : la date de la dernière mise à jour (et d’où elle vient : ANEF, un message ou l’appli), depuis quand elle est sur son étape, la requête ANEF telle qu’ANEF l’envoie (son code, avec ce qu’il veut dire), puis l’étape précédente, l’étape en cours et la suivante.
- **Prochain événement en haut de l’accueil**, seulement s’il y en a un (entretien, rappel).
- **Nouvel onglet « Dossiers »** à la place de « Messages » : chaque dossier, en cours ou terminé, avec ses messages et documents. Dans un dossier, chaque message est rangé sous l’étape qu’il concerne. La liste complète des messages et documents, avec la recherche, reste accessible.
- **Rappels par dossier :** un rappel peut être rattaché à un dossier et s’affiche dans ce dossier.
- **Nouveau style :** fond crème, vert profond et terre cuite, titres plus lisibles ; thème sombre revu.

## 1.6.0 — nouvelle adresse et nouvelle signature

- **Nouvelle adresse :** Mon Parcours est publié sur [dat00u.github.io/mon-parcours-anef](https://dat00u.github.io/mon-parcours-anef).
- **Nouvelle signature :** cette version ne s’installe pas par-dessus la 1.5.0 ou une version plus ancienne. Une seule fois : exportez votre récapitulatif (PDF) dans l’ancienne application, désinstallez-la, puis installez la 1.6.0 et reconnectez votre compte.
- Les versions suivantes s’installeront de nouveau par-dessus, sans rien perdre.

## 1.5.0 — 4 novembre 2026

Nouvelle présentation, plus simple et plus claire, avec chaque information à un seul endroit.

- **Accueil** : une carte par dossier en cours, avec une barre de progression et trois lignes à symbole : la date utile (avec le compte à rebours d’un rendez-vous), le temps écoulé depuis le dépôt et ce que l’administration vous demande. Une pastille « Nouveau » signale un statut qui a changé.
- **Fiche d’un dossier sur une seule page** : le parcours complet, chaque étape avec son symbole, sa date, son origine (ANEF, message ou appli) et le temps passé ; touchez une étape pour ses détails. Puis les messages et documents, les délais et les informations du dossier, repliées.
- **Messages** groupés par mois ; détail d’un message plus lisible, avec ses actions regroupées.
- **Mes rappels** : le rendez-vous en carte claire, la préparation de l’entretien repliée.
- **Profil** : votre titre de séjour en premier, avec sa date de fin.
- **Réglages** sur une seule page : langue, thème, taille du texte et suivi automatique se règlent directement.
- **En-têtes sur une ligne**, avec une flèche de retour. Moins de texte partout ; l’aide reprend les explications détaillées.

Version Android : code **15**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. Vos données, rappels et réglages sont conservés ; les anciennes notifications ouvrent toujours la bonne page.

Tests : 103 tests unitaires sans échec, dont toutes les pages vérifiées en français, anglais et arabe, avec le texte au maximum et sur petit écran ; 30 tests Android sans échec sous Android 17, en texte normal et au maximum.

## 1.4.0 — 24 octobre 2026

- **Accueil et Mes dossiers réunis** : tous vos dossiers en cours sont sur l’accueil. Les dossiers terminés sont repliés en dessous, avec l’avertissement si une rubrique ANEF n’a pas pu être lue.
- **Réglages en onglet** : Accueil, Messages, Profil, Réglages. La roue dentée disparaît des en-têtes, et l’Aide est dans Réglages.
- **Grand texte** : plus rien n’est coupé quand la taille du texte d’Android est au maximum (frise du parcours, onglets, liens, choix de la langue et du thème).
- **Android 17** pris en charge.
- Les dates à confirmer de Mes rappels viennent des messages de toutes les démarches.
- La mention « application indépendante » est en haut de l’Aide. Une ancienne demande sans statut s’affiche « Demande clôturée ».

Version Android : code **14**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. Vos données, rappels et réglages sont conservés ; les anciennes notifications ouvrent toujours la bonne page.

Tests : 95 tests unitaires sans échec, dont toutes les pages vérifiées en français, anglais et arabe, avec le texte au maximum et sur petit écran ; 30 tests Android sans échec sous Android 17.

## 1.3.0 — 22 octobre 2026

Nouvelle organisation de l’application, plus simple, sans perdre de fonction.

- **Quatre onglets** : Accueil, Mes dossiers, Messages, Profil. Les rendez-vous et rappels sont dans **Mes rappels**, accessible depuis l’accueil et les dossiers. Les anciennes notifications ouvrent toujours la bonne page.
- **Accueil « Votre suivi »** : ce qu’il faut faire ou ce qui est nouveau en premier, puis vos dossiers et la prochaine échéance.
- **Fiche de dossier en trois parties** : Résumé (statut expliqué d’abord, références à déplier), Parcours (frise, délais, Journal officiel) et Documents.
- **Page de détail pour chaque message** : pièce jointe, accès au dossier, rappel, réponse sur le site ANEF.
- **Réglages en six rubriques** (Connexion ANEF, Suivi automatique, Notifications, Langue et apparence, Sécurité et données, Mises à jour), ouverts par la roue dentée, avec un retour vers la page d’où vous venez.
- Une rubrique ANEF non lue est signalée avec la date des données conservées.

Version Android : code **13**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. Vos données, rappels et réglages sont conservés.

Tests : 80 tests unitaires et 28 tests Android sans échec, dont des parcours complets avec des données fictives, en français, anglais et arabe.

## 1.2.0 — 20 octobre 2026

- **Récapitulatif PDF** de votre parcours (étapes, dates avec leur origine, délai légal), fabriqué sur le téléphone et enregistré où vous le choisissez. Il porte la mention « sans valeur officielle ».
- **« Ajouter à mon agenda »** pour l’entretien : l’application d’agenda du téléphone s’ouvre avec la date, l’heure et l’adresse.
- **Suivi automatique proposé dès la connexion**, quand vous enregistrez vos identifiants.
- **Tirer vers le bas pour actualiser**, aussi sur Mes demandes et Messages.
- **Widget** : il indique « Rien de nouveau » ou les nouveautés depuis votre dernière visite (« Du nouveau » seulement, en mode discret).
- **Bouton « Envoyer une notification de test »** dans Suivi et notifications : il vérifie qu’Android laisse passer les alertes.
- **Plus rapide** : moins de déchiffrements à l’affichage de l’accueil, et démarrage allégé.
- Libellé de l’entretien corrigé dans la frise.

Version Android : code **12**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. Les versions 1.0.0 à 1.1.0 restent prises en charge.

Tests : 75 tests unitaires (dont une synchronisation contre un faux serveur ANEF) et 26 tests Android sans échec.

## 1.1.0 — 20 octobre 2026

- **Synchronisation plus rapide et qui ne reste plus bloquée** :
  - les lectures ANEF se font en parallèle ;
  - chaque actualisation est limitée à 45 secondes ;
  - le détail des nouveaux messages est lu après l’affichage du résultat ;
  - une rubrique qui ne répond jamais n’est plus retentée.
- **L’étape en cours s’affiche** (« Lecture de votre dossier… »). Un second appui pendant une actualisation est signalé, au lieu d’être ignoré.
- **Message clair après chaque actualisation** : « 2 nouveautés : … » ou « Rien de nouveau depuis la dernière actualisation ». Si ANEF répond trop lentement, l’appli le dit.
- **Accueil simplifié** : une ligne discrète pour l’état de l’actualisation, le bloc « Depuis votre dernière visite » (ancien statut → nouveau statut), la carte du dossier, « À faire », et une seule carte quand une action est nécessaire.
- **Réglages réorganisés** : une page d’accueil avec cinq catégories (compte, suivi et notifications, apparence et langue, sécurité et données, mises à jour). Chacune ouvre sa propre page.
- **Notifications de statut** : elles indiquent le nouveau statut et l’ancien.

Version Android : code **11**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. La 1.0.0 et la 1.0.1 restent prises en charge : installez la 1.1.0 par-dessus quand l’appli vous le propose.

Tests : 67 tests unitaires et 24 tests Android sans échec, dont un tour complet des écrans et des pages de réglages en français, anglais et arabe.

## 1.0.1 — 14 octobre 2026

- Plus fluide : les données chiffrées sont lues une seule fois par écran, au lieu de l’être à chaque affichage ou pour chaque message.
- Notifications plus claires : les catégories portent leur nom dans les réglages d’Android, et un rappel affiché en mode discret dit « Vous avez un rappel ».
- Confirmation après la suppression de données, message quand il n’y a aucun rappel, et retour visible quand on active ou coupe le suivi automatique ou le verrouillage.
- Outils de compilation et bibliothèques mis à jour (Android Gradle Plugin 9.4, Compose 1.12, jsoup 1.23). L’appli se comporte exactement comme avant et pèse un peu moins.

Version Android : code **10**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes. La 1.0.0 reste prise en charge : installez la 1.0.1 par-dessus quand l’appli vous le propose.

Tests : 61 tests unitaires et 23 tests Android sans échec, dont un tour complet des écrans en français, anglais et arabe.

## 1.0.0 — 7 octobre 2026

Première version stable, après un audit de sécurité complet.

- **Mise à jour obligatoire** : les versions 0.5.3 et antérieures ne sont plus prises en charge. Elles affichent « Version plus prise en charge » et n’actualisent plus les données ANEF. Installez la 1.0.0 par-dessus, sans désinstaller : vos données sont conservées.
- Identifiant et mot de passe : le clavier ne les mémorise plus et ne les corrige plus.
- Protection contre les applis qui recouvrent l’écran pendant la connexion et la suppression de données (Android 10 et 11).
- Numéros de dossier copiés marqués comme sensibles : absents de l’aperçu du presse-papiers et de l’historique du clavier.
- Documents PDF déchiffrés uniquement en mémoire pendant la lecture (Android 11 et suivants).
- Widget discret par défaut : le statut ne s’affiche que si vous l’activez dans les réglages.
- Aperçu des applis récentes masqué quand le verrouillage de l’app est activé (Android 13 et suivants).
- Messages d’erreur toujours compréhensibles, sans texte technique.
- Un ancien fichier de versions ne peut plus masquer une version plus récente.

Version Android : code **9**, identifiant **fr.monparcours.anef**. Android 10 et suivants. Même signature que les versions précédentes.

Tests : 58 tests unitaires et 18 tests Android sans échec. Tests de sécurité sur émulateur : écrans internes inaccessibles aux autres applis, données illisibles hors de l’app, application non débogable.

## 0.5.3 — 4 octobre 2026

- Liens longs du profil mieux affichés, sans premières lettres rognées.
- Nom du document dans le titre du lecteur PDF.
- Icônes d’heure et d’aide corrigées ; textes des états vides simplifiés.
- Affichage de la version et textes améliorés en arabe.
- Version de développement séparée de l’application officielle ; variante de démonstration retirée.
- Vérification des mises à jour configurée, avec manifeste signé et liens limités au dépôt de distribution.

Version Android : code **8**, identifiant **fr.monparcours.anef**. Android 10 et suivants.

APK vérifiée : signature Android de production identique aux versions précédentes. Les rapports locaux recensent 56 tests unitaires sans échec. Les 17 tests Android et la mise à jour 0.5.2 → 0.5.3 sans perte des données sont documentés par Claude. Certains avertissements lint ont des exceptions documentées.

À valider au lancement : chaîne réelle de mise à jour via GitHub public. À compléter : téléphone réel, Android 10, TalkBack, relecture arabe et migration Play.
