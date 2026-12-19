# Journal des modifications

[English](CHANGELOG.md) · **Français**

Toutes les modifications notables du projet sont documentées ici. Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet respecte le [versionnage sémantique](https://semver.org/lang/fr/spec/v2.0.0.html).

## [Non publié]

## [1.5.2] - 2026-12-19

### Corrigé

- L'icône de la zone de notification ne réagissait plus aux clics, et son menu ne faisait plus rien, après un changement de langue ou après avoir désactivé puis réactivé une option de l'icône pendant que le programme tournait.

### Modifié

- `egui` 0.38 : un peu plus d'espace entre les lignes de la liste et du journal ; les traits des colonnes s'arrêtent à la dernière ligne de la liste.
- Dépendances : `toml` 1.2.3, `keyring-core` 1.1.0, `trash` 5.4.0, `crc32fast` 1.5.6, `tray-icon` 0.28, `serde` 1.0.230 et `pin-project-lite` 0.2.19 (leurs versions précédentes ont été retirées), actions CI `cargo-deny-action` 2.1.5 et `action-gh-release` 3.0.6.

## [1.5.1] - 2026-11-26

Les réglages s'enregistrent de nouveau quand le dossier surveillé est indisponible.

### Corrigé

- Les réglages ne pouvaient pas être enregistrés tant que le dossier surveillé était indisponible (disque débranché, partage réseau hors ligne) : aucune autre option ne pouvait donc être changée. Un dossier surveillé ou un `par2.exe` réglé avant l'ouverture de la fenêtre ne donne plus qu'un avertissement ; celui qu'on saisit dans la fenêtre doit toujours exister.

## [1.5.0] - 2026-11-25

Une vérification des mises à jour facultative, désactivée par défaut : Rar N Rush peut te prévenir quand une nouvelle version sort.

### Ajouté

- Vérification des mises à jour, facultative (Réglages → Général → **Vérifier les mises à jour**), désactivée par défaut. Environ une minute après le lancement, puis chaque jour, semaine ou mois selon ton choix, Rar N Rush demande à GitHub le numéro de la dernière version ; si une version plus récente existe, un bandeau donne le lien vers sa page, avec une notification Windows si la fenêtre n'est pas au premier plan. Rien n'est téléchargé ni installé. La requête passe par le `curl.exe` fourni avec Windows : aucun code réseau n'est ajouté au programme.

### Corrigé

- L'exemple de fichier de réglages de la référence des options plaçait `language` et `theme` sous `[window]`.

## [1.4.1] - 2026-11-24

Mises à jour de dépendances pour deux alertes de sécurité ; rien ne change à l'écran.

### Sécurité

- `chrono`, qui n'est plus maintenue (RUSTSEC-2026-0543), est remplacée par `time` pour l'heure locale du journal et des noms de fichiers ; rien ne change à l'écran ni dans les fichiers.
- `url` passe en 2.5.9 (RUSTSEC-2026-0592, débordement de pile sur des URL `blob:` imbriquées). Elle ne sert qu'à la bibliothèque graphique pour ouvrir les liens fixes de la fenêtre À propos : Rar N Rush n'y était pas exposé en pratique.

### Modifié

- Dépendances : `fs4` 1.1 (vérification de l'espace libre), actions de CI `cargo-deny-action` 2.1.3 et `upload-artifact` 7.

## [1.4.0] - 2026-11-16

Une nouvelle icône, désormais affichée aussi par l'Explorateur et la barre des tâches pour `rar-n-rush.exe` lui-même.

### Modifié

- Nouvelle icône : une caisse d'archive sombre avec un éclair sur un carré ambre, dessinée à toutes les tailles utilisées par Windows (16 à 256 px), avec un éclair plus épais aux petites tailles. Elle remplace la flèche blanche sur fond bleu dans la fenêtre, la barre des tâches, la zone de notification, les notifications Windows et le menu Démarrer.

### Ajouté

- L'icône et les informations de version sont intégrées dans `rar-n-rush.exe` : l'Explorateur, un bouton épinglé dans la barre des tâches et le Gestionnaire des tâches affichent désormais l'icône, le nom et la version de Rar N Rush au lieu de l'icône générique.

## [1.3.0] - 2026-11-15

Des fichiers retrouvés sont traités de nouveau par défaut, et les fichiers déjà extraits sont gardés ou écrasés selon les réglages, jamais dupliqués en « nom (1).ext ».

### Modifié

- Des fichiers déjà traités sont **traités de nouveau par défaut** quand on les retrouve (après un redémarrage, ou recopiés), au lieu d'apparaître « Déjà traité ». Seule une extraction que tu as ignorée reste ignorée.
- Avec **Écraser les fichiers existants** décoché, un fichier déjà présent dans le dossier d'extraction est désormais **gardé tel quel** : il n'est pas extrait de nouveau, et aucune deuxième copie (`nom (1).ext`) n'est plus créée. Le journal et la colonne Détail indiquent combien ont été gardés. Le déplacement des autres fichiers (.nfo, échantillons) suit la même règle.
- Les textes en français parlent d'« extraction » ou d'« archive » au lieu de « jeu ».

## [1.2.0] - 2026-11-15

Un téléchargement recopié après son traitement est de nouveau traité, et la version est désormais affichée dans la fenêtre, avec une fenêtre À propos. Recommandée pour tout le monde.

### Ajouté

- Fenêtre **À propos** (bouton de la barre d'outils, **F1**) : version, licence, crédits, et liens vers le code source, le guide utilisateur et les versions.
- La version utilisée est affichée en bas à droite de la fenêtre principale ; un clic ouvre **À propos**.

### Corrigé

- Un jeu déjà traité était ignoré **sans rien dire** quand on le retrouvait, donc recopier le même téléchargement semblait ne rien faire. Désormais :
  - si ses fichiers sont toujours là depuis son traitement, il apparaît **Déjà traité** avec **Réessayer**, et le journal le signale ;
  - si ses fichiers reviennent après avoir disparu (envoyés à la corbeille, ou supprimés, puis recopiés ou retéléchargés), il est retraité tout seul ;
  - un jeu que tu as ignoré reste ignoré.

## [1.1.0] - 2026-11-15

Un dossier d'extraction dans la fenêtre principale, et des archives extraites directement dedans. Si tu utilisais une version précédente, décoche **Extraire dans un sous-dossier au nom du jeu** dans Réglages → Traitement pour avoir le nouveau comportement : tes réglages enregistrés ne sont jamais modifiés à ta place.

### Ajouté

- Barre **Dossier d'extraction** dans la fenêtre principale, sous le dossier surveillé : saisis un chemin, choisis un dossier récent, parcours ou ouvre-le dans l'Explorateur, à tout moment. Laissée vide, elle désigne le dossier surveillé.

### Modifié

- Les archives sont extraites **directement dans le dossier d'extraction**, sans sous-dossier au nom du jeu. Coche **Extraire dans un sous-dossier au nom du jeu** (Réglages → Traitement) pour retrouver l'ancien comportement ; un fichier de réglages qui contient déjà cette option garde sa valeur.
- Sans dossier d'extraction, les archives sont extraites dans le **dossier surveillé** (avant : à côté des fichiers sources, ce qui différait pour les jeux trouvés dans des sous-dossiers).
- Le réglage **Destination** s'appelle maintenant **Dossier d'extraction**.

## [1.0.0] - 2026-11-14

Première version stable : un installateur par utilisateur rejoint le zip portable. Le zip fonctionne comme avant. Pour passer du zip à l'installateur, copie `rar-n-rush.toml` et `rar-n-rush-processed.txt` du dossier du zip vers `%APPDATA%\RarNRush` (s'ils n'y sont pas déjà) ; les mots de passe enregistrés dans le Gestionnaire d'identifiants sont retrouvés.

### Ajouté

- Paquet Windows Installer (`rar-n-rush-vX.Y.Z-windows-x64.msi`), à côté du zip portable. Il installe pour l'utilisateur courant seulement, dans `%LOCALAPPDATA%\Programs\Rar N Rush`, sans droits administrateur, et ajoute un raccourci dans le menu Démarrer. Un paquet plus récent remplace la version installée et garde les réglages, les mots de passe et « Démarrer avec Windows ». Le désinstaller supprime aussi son entrée « Démarrer avec Windows » et son identité de notification ; les réglages et les mots de passe sont conservés. Il est publié avec sa somme SHA-256 et couvert par l'attestation de provenance.

### Modifié

- Le programme installé garde ses réglages dans `%APPDATA%\RarNRush` (fichier repère `rar-n-rush.installed` à côté de lui). Le zip portable ne change pas.

## [0.5.1] - 2026-11-14

Corrige deux façons dont les réglages ou les mots de passe enregistrés pouvaient être perdus, et ajoute le guide utilisateur. Recommandée pour tous.

### Ajouté

- **Guide utilisateur** en anglais et en français ([docs/USER-GUIDE.fr.md](docs/USER-GUIDE.fr.md)) : chaque écran, pas à pas, avec captures, y compris les deux confirmations et le bandeau du fichier de réglages.

### Corrigé

- **Les réglages pouvaient être perdus** quand le fichier de réglages était enregistré par le Bloc-notes en « ANSI » au lieu d'UTF-8 (fréquent avec des chemins accentués) : il était jugé illisible, les valeurs par défaut étaient affichées, et l'enregistrement de la taille de la fenêtre à la fermeture remplaçait le fichier par celles-ci. Un tel fichier est désormais lu en Windows-1252 avec toutes ses valeurs, copié à côté, et réécrit en UTF-8.
- Un fichier de réglages illisible n'est désormais **jamais remplacé** : il est d'abord mis de côté, et si même cela échoue, rien n'est écrit.
- **Les mots de passe d'archives pouvaient être effacés** quand le Gestionnaire d'identifiants Windows était illisible au démarrage : l'enregistrement suivant (même la taille de la fenêtre à la fermeture) écrivait une liste vide par-dessus. Le Gestionnaire d'identifiants n'est désormais plus touché pendant le reste de la session, et les mots de passe saisis entre-temps attendent dans le fichier de réglages jusqu'au lancement suivant.

## [0.5.0] - 2026-11-14

Intégration Windows : une seule instance à la fois, démarrage avec Windows en option, et notifications Windows quand la fenêtre n'est pas au premier plan.

### Ajouté

- **Une seule instance à la fois** : relancer Rar N Rush ramène la fenêtre ouverte au premier plan (même depuis la zone de notification) au lieu de lancer une deuxième copie sur les mêmes réglages.
- **Démarrage avec Windows** (`start_with_windows`, désactivé par défaut) : démarre réduit à l'ouverture de session, ou seulement en icône si *Réduire dans la zone de notification* est activé. L'entrée est mise à jour si le programme est déplacé, et supprimée quand l'option est désactivée.
- **Notifications Windows** (`system_notifications`, activées par défaut) quand un jeu se termine, échoue ou demande un mot de passe alors que la fenêtre est cachée, réduite ou derrière une autre fenêtre. Un clic ramène la fenêtre.

### Modifié

- Les captures de la documentation affichent une heure fixe : les regénérer ne modifie que les images qui ont vraiment changé.

## [0.4.0] - 2026-11-14

PAR2 complet : par2cmdline-turbo fourni dans le zip, tests de bout en bout avec le vrai par2, et tests de capture pixel par pixel des écrans principaux.

### Ajouté

- Le zip de release contient `par2.exe` (par2cmdline-turbo 1.5.0, GPL-2.0, non modifié) à côté de `rar-n-rush.exe`, avec sa licence ; son archive source est jointe à la release. La réparation PAR2 marche sans rien installer, et Rar N Rush ne télécharge toujours rien.
- Tests de bout en bout avec le vrai par2 en CI (version figée, SHA-256 vérifié) : volume abîmé, volume manquant, blocs insuffisants, et un jeu réparé puis extrait dès que ses volumes de récupération arrivent.
- Tests de capture pixel par pixel des écrans principaux (fenêtre principale en anglais clair et foncé et en français, les trois pages des réglages, l'écran d'accueil), rendus sans GPU par le rasteriseur logiciel de Windows, en CI aussi.

### Corrigé

- Les lecteurs d'écran annoncent désormais le nom de chaque champ des réglages : les chemins des dossiers et de `par2.exe`, les deux durées, la liste des langues et la zone des mots de passe n'avaient pas de nom accessible. Trouvé par les nouveaux tests de capture.

### Modifié

- Le fichier `.sha256` d'une release utilise une fin de ligne Unix : `sha256sum -c` marche aussi bien que `Get-FileHash`.

## [0.3.0] - 2026-11-14

Données et sécurité : mots de passe dans le Gestionnaire d'identifiants Windows, vérification de l'espace libre et nettoyage des extractions en échec, fichier journal avec rotation, provenance signée des releases, tests de propriétés et fuzzing, ainsi que la navigation de la liste au clavier et des messages non bloquants.

### Ajouté

- L'espace libre du disque de destination est vérifié avant l'extraction : si le contenu de l'archive plus une réserve de 64 Mo ne tient pas, le jeu échoue avec un message clair (tailles nécessaire et disponible) au lieu d'une extraction à moitié écrite.
- **Les mots de passe d'archives sont conservés dans le Gestionnaire d'identifiants Windows**, et non plus en clair dans `rar-n-rush.toml`. Ceux d'un ancien fichier de réglages y sont déplacés au lancement. Si le Gestionnaire d'identifiants est indisponible, ils restent dans le fichier pour qu'aucun ne soit perdu, et la fenêtre l'indique.
- **Fichier journal** : le journal est aussi écrit dans `rar-n-rush.log` (`log_to_file`, activé par défaut), avec rotation à 1 Mo et trois anciens fichiers conservés. **Exporter…** dans le journal enregistre les lignes affichées dans un fichier texte. Un test vérifie qu'aucun mot de passe n'arrive jamais dans le journal.
- Les archives et exécutables des releases portent une provenance de build signée (attestation d'artefact GitHub) ; `gh attestation verify` la vérifie.
- Navigation de la liste au clavier : **↑/↓** sélectionnent un jeu (un clic aussi), **Suppr** le retire de la liste, **Entrée** ouvre son dossier.
- Courts messages non bloquants en bas à droite quand un jeu se termine, échoue ou demande un mot de passe (`show_toasts`, activé par défaut).
- Activer **Écraser les fichiers existants** demande d'abord une confirmation, car un fichier écrasé ne peut pas être récupéré.
- Tests de propriétés (`proptest`) et cibles de fuzzing (`cargo fuzz`, workflow hebdomadaire **Fuzz**) pour les parseurs de données non fiables : PAR2, SFV, noms RAR, chemins des entrées d'archive, noms de dossiers.

### Corrigé

- À la plus petite taille de fenêtre, la page Traitement des réglages poussait **Enregistrer** hors de la fenêtre ; la page défile désormais et les boutons restent visibles.
- Une ligne sélectionnée pouvait rendre les couleurs de statut trop pâles (moins de 4,5:1) ; la couleur de sélection est désormais plus douce et couverte par le test de contraste.
- Un jeu nommé comme un périphérique réservé de Windows suivi d'une extension (`CON.txt`, `nul.tar`) donnait un dossier d'extraction que Windows ne peut pas créer ; il est désormais préfixé par `_`. Trouvé par les nouveaux tests de propriétés.
- Une extraction en échec ou annulée ne laisse plus de fichiers derrière elle : tout ce qu'elle a créé est supprimé (les fichiers déjà présents sont conservés), donc **Réessayer** repart de zéro au lieu de produire des doublons `nom (1).ext`.

## [0.2.0] - 2026-11-14

Expérience utilisateur : le dossier surveillé dans la fenêtre principale, les options de Par-N-Rar (rangement, zone de notification), les raccourcis clavier et des réglages plus sûrs.

### Ajouté

- Barre **Dossier surveillé** dans la fenêtre principale : le dossier surveillé se change à tout moment, même pendant un traitement, sans ouvrir les réglages. Saisis un chemin et valide avec Entrée (Échap annule), choisis l'un des 10 derniers dossiers dans **Dossiers récents**, ou utilise **Parcourir…**. Un dossier inexistant est refusé avec un message, et les réglages en cours sont conservés.
- Nouveau réglage `recent_watch_dirs` (liste des dossiers surveillés récemment).
- **Déplacement des fichiers annexes** (`move_extra_files`) : après l'extraction, les autres fichiers du jeu (`.nfo`, extraits…) vont dans la destination. Uniquement pour un jeu seul dans son propre sous-dossier : les autres téléchargements ne sont jamais touchés.
- **Suppression des dossiers vides** (`delete_empty_dirs`) : un dossier de jeu resté vide après un traitement réussi part à la corbeille, puis ses parents vides ; jamais le dossier surveillé lui-même.
- **Garder visible le jeu en cours** (`follow_active`, activé par défaut) : la liste défile jusqu'à chaque nouveau jeu traité.
- **Zone de notification** : réduire (`minimize_to_tray`) et/ou fermer (`close_to_tray`) dans une icône ; la surveillance continue, un clic fait revenir la fenêtre, **Quitter** dans son menu ferme l'application.
- Icône de l'application pour la fenêtre, la barre des tâches et la zone de notification.
- Raccourcis clavier : **F5** lance une analyse, **Ctrl+,** ouvre les réglages, **Échap** les ferme.
- La fenêtre des réglages vérifie les valeurs avant d'enregistrer : **Enregistrer** est désactivé, avec la raison affichée, tant que le dossier surveillé n'existe pas, que la destination est un fichier ou en lecture seule, ou que `par2.exe` n'est pas au chemin indiqué.
- Fermer la fenêtre des réglages avec des modifications non enregistrées demande d'abord **Abandonner tes modifications ?**.
- La taille et la position de la fenêtre sont mémorisées (table `window` du fichier de réglages).
- Test automatique : chaque couleur de statut atteint le contraste WCAG 2.2 AA (4,5:1) sur chaque fond, dans les deux thèmes.

### Modifié

- L'état de la surveillance (active / en pause, heure de la dernière analyse) est passé dans la barre d'outils.
- La fenêtre des réglages est découpée en trois pages (Général, Traitement, Fenêtre) : Enregistrer et Annuler restent toujours visibles.

## [0.1.0] - 2026-11-13

Première version publique : toute la chaîne de traitement, des fondations qualité et la documentation.

### Ajouté

- Surveillance d'un dossier de téléchargements (sous-dossiers en option) à intervalle réglable. Un jeu n'est traité qu'une fois ses fichiers stables.
- Regroupement des fichiers en jeux : index et volumes PAR2 (noms protégés lus dans les paquets `FileDesc`), fichiers SFV et volumes RAR (`.partN.rar`, `.rar` + `.rNN`/`.sNN`).
- Vérification et réparation PAR2 via un `par2.exe` externe, avec progression en direct et annulation. Si la réparation est impossible, le jeu attend et repart à l'arrivée de nouveaux fichiers.
- Vérification SFV (CRC32) native.
- Extraction RAR avec la bibliothèque officielle UnRAR : archives multi-volumes, liste de mots de passe, mot de passe saisi dans la fenêtre, en-têtes chiffrés, archives imbriquées (jusqu'à 3 niveaux).
- Protection des données : un fichier existant est conservé (`nom (1).ext`) sauf si l'écrasement est activé ; les entrées à chemin absolu ou contenant `..` sont refusées ; les fichiers sources vont à la corbeille, jamais supprimés définitivement ; un jeu traité est enregistré avant que son statut ne s'affiche.
- Interface egui : liste des jeux avec statut, progression et détail, actions Ignorer, Réessayer, Ouvrir et Retirer, journal filtrable, fenêtre des réglages.
- Interface en français et en anglais, qui suit la langue de Windows par défaut.
- Thème clair, foncé ou automatique (suit Windows en direct).
- Réglages portables à côté de l'exécutable avec écriture atomique, repli sur `%APPDATA%\RarNRush`. Un fichier de réglages existant est toujours retrouvé (d'abord à côté de l'exécutable, puis dans `%APPDATA%`), même après un déplacement de l'exécutable.
- Les réglages ne sont jamais perdus en silence : chaque clé est chargée séparément, une valeur invalide est remise par défaut individuellement après une copie de sauvegarde (`rar-n-rush.toml.<date-heure>.bak`), et un bandeau avertit l'utilisateur. Le BOM UTF-8 du Bloc-notes est accepté.
- Aucun accès réseau : ni vérification de mise à jour, ni télémétrie. Les crates réseau sont interdits par `cargo deny`.
- Documentation en français et en anglais : README, référence des réglages, dépendances, guide de contribution, politique de sécurité, feuille de route, captures générées hors écran.
- CI (GitHub Actions) : formatage, `clippy::pedantic` avec avertissements bloquants, tests unitaires, d'intégration et d'interface sans fenêtre, vérification de la MSRV, `cargo deny`. Workflow de release qui publie le binaire, son SHA-256 et la section correspondante de ce journal.

### Corrigé

- Plantages aléatoires `STATUS_ACCESS_VIOLATION` sur les archives multi-volumes, causés par une lecture hors limites dans le crate `unrar` 0.5.8 (copie corrigée dans `vendor/unrar`).

### Sécurité

- `#![forbid(unsafe_code)]` sur tout le crate ; `unwrap`, `expect` et `panic` sont interdits hors des tests.

[Non publié]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.5.2...HEAD
[1.5.2]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.5.1...v1.0.0
[0.5.1]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/werewolf004/Rar-N-Rush/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/werewolf004/Rar-N-Rush/releases/tag/v0.1.0
