# 08 — Sécurité, sauvegardes et bonnes pratiques

## Objectifs

Adopter une administration limitée aux droits nécessaires, suivre les accès et créer une sauvegarde restaurable.

## Principes de sécurité

- Utiliser un compte administrateur distinct du compte quotidien quand c’est possible.
- Préférer `sudo` à une session root permanente.
- Limiter les permissions des fichiers sensibles.
- Garder les paquets et le système à jour.
- Surveiller les connexions et les erreurs de service.
- Tester les sauvegardes et leur restauration.

## Permissions et accès

```bash
ls -lah ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
```

Les permissions exactes dépendent de la configuration. Une clé privée ne doit pas être lisible par les autres utilisateurs.

Consulter les connexions :

```bash
last
lastb
who
```

`lastb` affiche les tentatives de connexion échouées lorsque le journal est disponible.

## Sauvegarde avec tar

Créer une archive de `/home` vers un autre montage :

```bash
sudo tar -C /home -czf /mnt/backup/home.tar.gz .
ls -lh /mnt/backup/home.tar.gz
```

Vérifier le contenu de l’archive :

```bash
tar -tzf /mnt/backup/home.tar.gz | head
```

Le répertoire de destination doit exister et avoir suffisamment d’espace. Ne stocke pas la seule copie sur le disque du serveur.

## Sauvegarde avec rsync

```bash
sudo rsync -aAXH /home/ /mnt/backup/home/
```

`rsync` copie les fichiers et préserve les attributs. La barre oblique à la fin de la source indique le contenu du répertoire, pas le répertoire lui-même.

Pour une synchronisation avec suppression des fichiers absents de la source, `--delete` est puissant mais destructif. Vérifie la source et la destination avant de l’utiliser.

## Stratégie de sauvegarde

La règle 3-2-1 recommande :

- trois copies des données ;
- deux supports ou systèmes différents ;
- une copie hors site ou hors de l’infrastructure principale.

Une sauvegarde non testée n’est pas une sauvegarde validée. Planifie une restauration de test sur une VM.

## Journalisation et durcissement

```bash
journalctl -p err -b
sudo journalctl --disk-usage
```

Limite les services exposés, utilise SSH avec clés plutôt que mots de passe lorsque possible et documente les changements d’administration.

## Tester une restauration

```bash
mkdir -p /tmp/restauration-test
tar -xzf /mnt/backup/home.tar.gz -C /tmp/restauration-test
rsync -n -aAXH --delete /home/ /mnt/backup/home/
```

La restauration dans `/tmp` ne modifie pas les données sources. `rsync -n` simule la synchronisation ; relis la sortie avant d’ajouter `--delete` pour de vrai.

Pour les sauvegardes sensibles, ajoute un chiffrement avec `gpg`, `restic` ou `borg` selon les outils disponibles.

## Points de vérification

```bash
ls -ld ~/.ssh
last -n 10
journalctl -p err -b --no-pager | tail -n 30
```

Tu dois pouvoir identifier les accès récents et expliquer où sont stockées les copies de sauvegarde.
