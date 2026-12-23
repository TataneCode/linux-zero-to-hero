# 10 — Distributions Debian, Ubuntu et Red Hat

## Objectifs

Comprendre les rapprochements et les différences entre les familles Debian et Red Hat, avec une place explicite pour Ubuntu.

## Les familles de distributions

| Famille | Distributions ou dérivées | Particularités |
| --- | --- | --- |
| Debian | Debian | Distribution communautaire centrée sur la stabilité |
| Debian | Ubuntu | Dérivée de Debian, maintenue par Canonical |
| Debian | Linux Mint | Dérivée d’Ubuntu ou de Debian selon les éditions |
| Red Hat | Fedora | Plateforme communautaire en amont de RHEL |
| Red Hat | RHEL | Distribution d’entreprise avec support commercial |
| Red Hat | CentOS Stream | Développements en amont de RHEL |
| Red Hat | AlmaLinux, Rocky Linux | Distributions compatibles avec RHEL |

Ubuntu doit donc être inclus dans la famille Debian. Le terme « dérivée de Debian » est plus précis que « fork » : Ubuntu réutilise une base de paquets Debian tout en ayant son propre cycle de publication et ses propres choix.

## Rapprochements

Les deux familles partagent de nombreux fondamentaux :

- noyau Linux et arborescence des fichiers ;
- permissions UNIX et comptes utilisateurs ;
- shell et commandes GNU de base ;
- systemd pour les services sur les versions courantes ;
- `journalctl` pour les journaux système ;
- gestionnaires de paquets qui résolvent les dépendances ;
- outils réseau comme `ip`, `ss` et `curl`.

Une fois ces fondamentaux acquis, une grande partie des commandes reste transférable.

## Différences principales

| Sujet | Famille Debian | Famille Red Hat |
| --- | --- | --- |
| Format de paquet | `.deb` | `.rpm` |
| Gestionnaire courant | `apt` | `dnf` |
| Outil bas niveau | `dpkg` | `rpm` |
| Dépôts | `/etc/apt/sources.list` et `/etc/apt/sources.list.d` | `/etc/yum.repos.d` |
| Pare-feu courant | `ufw` | `firewalld` |
| Contrôle d’accès | AppArmor sur Debian/Ubuntu | SELinux sur RHEL et ses dérivées |
| Groupe d’administration | `sudo` | `wheel` selon la configuration |
| Cycle de vie | Stable, LTS ou intermédiaire selon le choix | RHEL avec support, Fedora en amont, clones compatibles |

## Debian

Debian privilégie la stabilité et dispose d’un immense écosystème de paquets. APT gère les dépôts et les dépendances.

```bash
cat /etc/os-release
apt policy paquet
sudo apt update
sudo apt upgrade
```

## Ubuntu

Ubuntu est dérivée de Debian et maintenue par Canonical. Elle conserve APT et le format `.deb`, tout en ajoutant ses propres choix :

- versions de paquets et cycle de publication propre ;
- support LTS standard et options de support étendues de Canonical ;
- PPAs pour des dépôts tiers ;
- Snaps pour certaines applications.

```bash
cat /etc/os-release
apt policy paquet
snap list
```

La présence de Snaps ne remplace pas APT : ce sont deux écosystèmes de paquets avec des compromis différents.

## Famille Red Hat

RHEL est une distribution d’entreprise. Fedora sert de plateforme communautaire en amont. CentOS Stream sert de plateforme de développement en amont de RHEL, tandis qu’AlmaLinux et Rocky Linux visent la compatibilité binaire avec RHEL.

```bash
cat /etc/os-release
dnf repolist
sudo dnf install paquet
getenforce
firewall-cmd --state
```

SELinux ajoute un contrôle d’accès obligatoire. Un service peut être actif mais bloqué par SELinux ; les logs et les outils d’audit permettent alors de diagnostiquer le problème.

## Commandes de comparaison

Sur une machine Debian/Ubuntu :

```bash
command -v apt
command -v dpkg
command -v dnf
```

Sur une machine Red Hat :

```bash
command -v dnf
command -v rpm
command -v apt
```

L’absence d’une commande est normale si elle appartient à l’autre famille.

## Cycles de publication et migration

| Distribution | Canal ou modèle |
| --- | --- |
| Debian | stable, testing, unstable |
| Ubuntu | LTS ou version intermédiaire |
| Fedora | versions courtes en amont de RHEL |
| RHEL | support d’entreprise |
| CentOS Stream | développement en amont de RHEL |
| AlmaLinux, Rocky Linux | compatibilité avec RHEL |

Avant une migration entre familles, vérifie les paquets, les dépôts, les noms des services, AppArmor ou SELinux, ainsi que les sauvegardes.

## Points de vérification

```bash
cat /etc/os-release
command -v apt
command -v dnf
command -v dpkg
command -v rpm
```

Tu dois pouvoir situer ta distribution dans une famille, nommer son gestionnaire de paquets et expliquer pourquoi Ubuntu appartient au côté Debian.
