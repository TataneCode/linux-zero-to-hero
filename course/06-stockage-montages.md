# 06 — Stockage, partitions et montages

## Objectifs

Identifier les disques et partitions, vérifier l’espace disponible et comprendre le rôle de `/etc/fstab`.

## Identifier le stockage

```bash
lsblk
findmnt
df -hT
free -h
swapon --show
```

- `lsblk` affiche les disques, partitions et points de montage.
- `findmnt` affiche les montages.
- `df -hT` montre l’espace utilisé et le type de système de fichiers.
- `free -h` montre la mémoire.
- `swapon --show` montre les fichiers d’échange actifs.

Pour estimer l’espace occupé par un répertoire :

```bash
du -h --max-depth=1 /var
sudo du -h --max-depth=1 /var
```

`sudo` peut être nécessaire pour lire certains répertoires.

## Partitions et systèmes de fichiers

```bash
sudo fdisk -l
sudo parted -l
blkid
```

Ces commandes listent les périphériques et leurs systèmes de fichiers. Ne modifie pas une table de partitions sans sauvegarde et sans vérifier le périphérique.

Le formatage efface les données du périphérique cible. La syntaxe générale est :

```bash
sudo mkfs.ext4 /dev/nom_de_la_partition
```

Cette commande est destructive. Vérifie plusieurs fois le périphérique avec `lsblk`, `blkid` et `findmnt` avant toute exécution réelle.

## Monter et démonter

```bash
sudo mount /dev/nom_de_la_partition /mnt
findmnt /mnt
sudo umount /mnt
```

Le point de montage `/mnt` est un exemple. Choisis un répertoire adapté et vérifie qu’aucun processus n’utilise le montage avant de le démonter.

## Fichier fstab

`/etc/fstab` décrit les montages automatiques. Les entrées utilisent souvent un UUID :

```text
UUID=xxxx-xxxx /mnt/donnees ext4 defaults 0 2
```

Après une modification, vérifie la syntaxe :

```bash
sudo findmnt --verify
```

Une erreur dans `/etc/fstab` peut empêcher le montage au démarrage. Conserve une copie de la configuration avant modification.

## LVM en introduction

LVM permet d’administrer des volumes logiques indépendamment des partitions physiques.

```bash
sudo pvs
sudo vgs
sudo lvs
```

`pvs` montre les volumes physiques, `vgs` les groupes de volumes et `lvs` les volumes logiques. L’extension d’un volume logique nécessite aussi la commande adaptée à son système de fichiers.

## Inodes, démontage et extension LVM

```bash
df -i
sudo fuser -v /mnt
sudo lsof +f -- /mnt
```

Un système de fichiers peut être plein d’inodes alors que `df -h` montre encore de l’espace. `fuser` et `lsof` identifient les processus qui utilisent un montage.

Extension LVM sur une VM de test uniquement :

```bash
sudo lvextend -L +2G /dev/nom_du_groupe/nom_du_volume
sudo resize2fs /dev/nom_du_groupe/nom_du_volume
```

Vérifie le système de fichiers avant d’utiliser `resize2fs` ou `xfs_growfs`, et conserve une sauvegarde.

## Points de vérification

```bash
lsblk -f
findmnt --verify
df -hT
```

Tu dois pouvoir relier un périphérique à sa partition, à son système de fichiers et à son point de montage.
