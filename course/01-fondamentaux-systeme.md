# 01 — Fondamentaux du système Linux

## Objectifs

À la fin de ce chapitre, tu dois pouvoir identifier la distribution, comprendre le rôle du noyau et du shell, et situer les principaux répertoires du système de fichiers.

## Noyau, espace utilisateur et shell

Linux est le noyau du système. Il gère le matériel, les processus, la mémoire et les accès aux périphériques. Les applications et les commandes que tu utilises font partie de l’espace utilisateur.

Le shell est l’interpréteur de commandes. Bash est présent sur la plupart des systèmes Debian, Ubuntu et Red Hat. D’autres shells existent, comme Zsh ou Fish, mais les commandes système restent généralement les mêmes.

Une commande suit généralement cette forme :

```bash
commande -options arguments
```

Par exemple :

```bash
ls -lah /etc
```

Ici, `ls` est la commande, `-lah` modifie son comportement et `/etc` est l’argument.

## Identifier le système

```bash
cat /etc/os-release
uname -a
hostnamectl
```

`cat /etc/os-release` donne le nom et la version de la distribution. `uname -a` donne des informations sur le noyau et l’architecture. `hostnamectl` donne le nom de la machine et des informations sur le système.

## Arborescence des répertoires

Linux utilise une arborescence unique. Les périphériques, les partitions et les montages sont rattachés à cette arborescence.

| Répertoire | Rôle principal |
| --- | --- |
| `/` | Racine de l’arborescence |
| `/bin` | Commandes essentielles accessibles en mode single-user |
| `/sbin` | Commandes d’administration essentielles |
| `/etc` | Fichiers de configuration |
| `/home` | Répertoires personnels des utilisateurs |
| `/root` | Répertoire personnel de l’administrateur |
| `/var` | Données variables : logs, files d’attente, bases locales |
| `/usr` | Applications et fichiers partagés |
| `/opt` | Logiciels tiers |
| `/tmp` | Fichiers temporaires |
| `/dev` | Représente les périphériques |
| `/proc` | Informations sur les processus et le noyau |
| `/sys` | Informations sur les périphériques et le noyau |
| `/run` | Données d’exécution temporaires |
| `/boot` | Fichiers de démarrage |

Pour explorer ces répertoires :

```bash
ls -lah /
ls -lah /etc
ls -lah /var/log
```

## Distributions et gestionnaires de paquets

| Famille | Exemples | Gestionnaire de paquets |
| --- | --- | --- |
| Debian | Debian, Ubuntu | `apt`, `dpkg` |
| Red Hat | RHEL, CentOS, AlmaLinux, Rocky Linux | `dnf`, `rpm` |

Les deux familles utilisent systemd pour les services sur les versions courantes. Les commandes d’administration de base sont donc proches, mais les noms des paquets, les dépôts et certains outils diffèrent.

## Interface graphique ou ligne de commande

L’administration peut utiliser une interface graphique ou le terminal. Ubuntu utilise généralement GNOME ; Debian peut utiliser GNOME, KDE ou une autre interface. Des outils comme `gnome-control-center` ou `systemsettings` ouvrent des panneaux de configuration selon l’environnement installé.

Ce parcours privilégie le terminal, car les commandes restent utilisables sur un serveur sans interface graphique et sur une connexion SSH.

## Chemins et environnement de la VM

Sur les installations récentes avec usrmerge, `/bin` et `/sbin` peuvent être des liens vers `/usr/bin` et `/usr/sbin`. `man hier` donne la description de l’arborescence.

```bash
man hier
realpath ~/.bashrc
systemd-detect-virt
```

`realpath` résout un chemin absolu. `systemd-detect-virt` indique si la machine est une VM ou un conteneur lorsque cette information est disponible.

## Points de vérification

```bash
cat /etc/os-release
uname -m
printf '%s\n' "$SHELL"
ls -ld /etc /home /var/log
```

Tu dois pouvoir expliquer la distribution détectée, l’architecture du processeur, le shell utilisé et le rôle des trois répertoires listés.
