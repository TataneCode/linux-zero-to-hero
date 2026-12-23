# 03 — Utilisateurs, groupes, permissions et sudo

## Objectifs

Comprendre comment Linux identifie les utilisateurs, applique les permissions et permet l’administration avec `sudo`.

## Utilisateurs et groupes

```bash
whoami
id
getent passwd
getent group
```

`id` affiche l’identifiant et les groupes de l’utilisateur courant. `getent passwd` liste les comptes locaux selon la base `passwd`. `getent group` liste les groupes.

Un utilisateur possède un identifiant numérique, un nom, un répertoire personnel et un shell. Un groupe regroupe des utilisateurs et facilite l’attribution de permissions.

## Devenir administrateur

```bash
sudo -l
sudo command
su -
```

`sudo` exécute une commande avec les privilèges d’un autre utilisateur, généralement root. `su -` ouvre une session de superutilisateur si les informations d’authentification sont connues.

Évite de travailler durablement en tant que root. Préfère `sudo` pour les actions précises et auditées.

## Permissions de fichiers

```bash
ls -l /etc/os-release
ls -ld /home /tmp
namei -l /etc/os-release
```

Un fichier possède trois classes de permissions :

| Classe | Lecture | Écriture | Exécution |
| --- | --- | --- | --- |
| Propriétaire | `r` | `w` | `x` |
| Groupe | `r` | `w` | `x` |
| Autres | `r` | `w` | `x` |

Pour un répertoire, `x` permet de le traverser. Pour un fichier, `x` permet de l’exécuter.

Permissions numériques courantes :

| Valeur | Signification |
| --- | --- |
| `644` | Fichier lisible par tous, modifiable seulement par le propriétaire |
| `600` | Fichier accessible seulement au propriétaire |
| `755` | Répertoire ou programme accessible en lecture et traversée par tous |
| `700` | Répertoire accessible seulement au propriétaire |

## Modifier les permissions

```bash
chmod 644 fichier.txt
chmod u+x script.sh
chown utilisateur:groupe fichier.txt
chgrp groupe fichier.txt
```

`chmod` modifie les permissions. `chown` modifie le propriétaire et éventuellement le groupe. `chgrp` modifie seulement le groupe.

Les permissions spéciales existent :

- `setuid` et `setgid` sur des programmes, à utiliser avec prudence.
- `sticky` sur un répertoire partagé, comme `/tmp`, pour limiter la suppression des fichiers par les autres utilisateurs.

## Gérer les comptes

Les commandes suivantes modifient le système. Utilise-les seulement avec les valeurs appropriées à un environnement de test :

```bash
sudo useradd -m -s /bin/bash utilisateur
sudo passwd utilisateur
sudo usermod -aG sudo utilisateur
id utilisateur
```

Sur Red Hat, le groupe d’administration peut être `wheel` au lieu de `sudo` selon la configuration.

Pour consulter les connexions :

```bash
last
who
```

## Masque de permissions

```bash
umask
```

`umask` retire des permissions aux fichiers créés. Un masque `022` donne généralement `644` aux fichiers et `755` aux répertoires.

## Auditer les droits et sudo

```bash
getent passwd utilisateur
getent group
groups utilisateur
sudo visudo
getfacl fichier.txt
setfacl -m u:utilisateur:rwx fichier.txt
find /etc -perm -0002
```

- `visudo` valide le fichier sudoers avant modification.
- `getfacl` et `setfacl` gèrent les ACL lorsque le système de fichiers les prend en charge.
- `find -perm -0002` recherche les fichiers inscriptibles par les autres ; à utiliser avec prudence.

Teste `setfacl` sur un fichier de test avant de l’appliquer à une configuration sensible.

## Points de vérification

```bash
id
sudo -l
ls -ld /tmp /home
namei -l /etc/passwd
```

Tu dois pouvoir lire une permission comme `-rw-r--r--`, identifier le propriétaire et expliquer pourquoi `sudo` ne donne pas automatiquement tous les droits à tous les comptes.
