# 04 — Paquets, dépôts et mises à jour

## Objectifs

Savoir installer, rechercher, retirer et mettre à jour des logiciels avec `apt` sur Debian/Ubuntu et `dnf` sur la famille Red Hat.

## Principes

Un paquet contient un logiciel et ses métadonnées. Un dépôt fournit des paquets. Le gestionnaire de paquets résout les dépendances et applique les transactions.

Sur Debian/Ubuntu, `apt` utilise les paquets au format `.deb` et `dpkg` comme outil de bas niveau. Sur RHEL, CentOS et AlmaLinux, `dnf` utilise les paquets RPM et `rpm` comme outil de bas niveau.

## Debian et Ubuntu avec apt

```bash
sudo apt update
apt search paquet
apt show paquet
sudo apt install paquet
sudo apt remove paquet
sudo apt purge paquet
```

- `apt update` actualise la liste des paquets disponibles.
- `apt search` recherche dans les dépôts.
- `apt show` affiche les métadonnées.
- `apt install` installe un paquet.
- `apt remove` retire le paquet mais conserve ses fichiers de configuration.
- `apt purge` retire le paquet et ses fichiers de configuration.

Installer un paquet local :

```bash
sudo apt install ./logiciel.deb
```

Mettre à jour le système :

```bash
sudo apt upgrade
sudo apt full-upgrade
sudo apt autoremove
```

`full-upgrade` peut installer ou retirer des paquets pour résoudre les dépendances. Relis la transaction avant de la confirmer.

## Red Hat, CentOS et AlmaLinux avec dnf

```bash
sudo dnf check-update
dnf search paquet
dnf info paquet
sudo dnf install paquet
sudo dnf remove paquet
sudo dnf upgrade
```

`dnf check-update` liste les mises à jour disponibles. `dnf history` permet d’examiner les transactions.

```bash
dnf history
sudo dnf history undo identifiant
```

L’annulation d’une transaction dépend de son état et doit être vérifiée avant validation.

## Inspecter les paquets installés

Debian/Ubuntu :

```bash
dpkg -l
dpkg -L paquet
dpkg -S /chemin/du/fichier
```

Famille Red Hat :

```bash
rpm -qa
rpm -ql paquet
rpm -qf /chemin/du/fichier
```

`dpkg -L` et `rpm -ql` listent les fichiers d’un paquet. `dpkg -S` et `rpm -qf` identifient le paquet propriétaire d’un fichier.

## Dépôts et sources

Debian/Ubuntu :

```bash
ls -lah /etc/apt/sources.list /etc/apt/sources.list.d
```

Famille Red Hat :

```bash
ls -lah /etc/yum.repos.d
dnf repolist
```

Les fichiers de dépôts définissent les URL, les clés et les paquets accessibles. Une modification de dépôt peut changer l’origine des logiciels installés.

## Mises à jour et redémarrage

Après une mise à jour, vérifie les services et les messages d’erreur. Certains paquets nécessitent un redémarrage pour appliquer tous les changements, notamment ceux liés au noyau ou aux bibliothèques.

```bash
systemctl --failed
journalctl -p err -b
```

Ne redémarre pas une machine de production sans planifier l’interruption.

## Versions, dépendances et intégrité

```bash
apt-cache policy paquet
rpm -V paquet
dnf repoquery --requires paquet
dnf needs-restarting
```

`apt-cache policy` montre les versions et origines disponibles. `rpm -V` vérifie les fichiers d’un paquet RPM. `dnf repoquery` examine les dépendances. `dnf needs-restarting` peut signaler les services concernés par une mise à jour si l’extension est installée.

## Points de vérification

```bash
cat /etc/os-release
command -v apt
command -v dnf
apt list --installed 2>/dev/null | head
dnf repolist 2>/dev/null
```

Utilise la commande correspondant à ta distribution. Tu dois pouvoir expliquer la différence entre `update`, `upgrade` et `install`.
