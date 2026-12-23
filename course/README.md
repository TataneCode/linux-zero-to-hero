# Parcours Linux — Zero to Hero

Ce parcours vise à passer d’un usage quotidien de Linux à une administration plus autonome en ligne de commande.

## Niveau de départ

Le parcours suppose que tu sais déjà naviguer dans un terminal, lancer des commandes et utiliser une machine virtuelle. Il ne repart pas de zéro sur la saisie clavier ou la navigation dans un système de fichiers.

Les chapitres couvrent les fondamentaux, les commandes quotidiennes, les utilisateurs et permissions, les paquets, les services, le stockage, le réseau, la sécurité, les sauvegardes, les bureaux KDE et GNOME, les distributions, le clipboard et les drivers graphiques AMD et NVIDIA. Le dernier chapitre propose une synthèse pour administrer une VM.

## Ordre de lecture

1. [Fondamentaux du système Linux](01-fondamentaux-systeme.md)
2. [Commandes quotidiennes et manipulation de fichiers](02-commandes-quotidiennes.md)
3. [Utilisateurs, groupes, permissions et sudo](03-utilisateurs-groupes-permissions.md)
4. [Paquets, dépôts et mises à jour](04-paquets-depots-mises-a-jour.md)
5. [Processus, services systemd et journaux](05-processus-services-journaux.md)
6. [Stockage, partitions et montages](06-stockage-montages.md)
7. [Réseau, SSH et pare-feu](07-reseau-ssh-pare-feu.md)
8. [Sécurité, sauvegardes et bonnes pratiques](08-securite-sauvegardes.md)
9. [KDE et GNOME](09-bureaux-kde-gnome.md)
10. [Distributions Debian, Ubuntu et Red Hat](10-distributions-debian-ubuntu-redhat.md)
11. [Clipboard Wayland, X11, Vim et Neovim](11-clipboard-wayland-x11-vim-neovim.md)
12. [Drivers graphiques AMD et NVIDIA](12-drivers-graphiques-amd-nvidia.md)
13. [Synthèse : administrer une VM](13-synthese-administration-vm.md)

## EPUB

[Télécharger le EPUB du parcours](../linux-zero-to-hero.epub)

Le EPUB est généré à la racine du dépôt par GitHub Actions avec Pandoc. Il est ajouté au dépôt afin de pouvoir être téléchargé directement depuis GitHub.

## Conventions

Les exemples utilisent des noms génériques comme `utilisateur`, `serveur` ou `paquet`. Remplace-les par les valeurs de ton environnement.

Les commandes de partitionnement, de formatage, de suppression ou de modification de services peuvent entraîner une perte de données ou une interruption de service. Lis-les attentivement et teste-les d’abord sur une VM jetable.

## Points de vérification

Chaque fiche se termine par des commandes permettant de contrôler ton environnement. Elles servent de repères de lecture et ne remplacent pas une validation dans un environnement de test.
