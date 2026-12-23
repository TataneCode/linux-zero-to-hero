# 02 — Commandes quotidiennes et manipulation de fichiers

## Objectifs

Ce chapitre regroupe les commandes les plus utilisées pour naviguer, inspecter des fichiers, transformer du texte et enchaîner des commandes.

## Naviguer et inspecter

```bash
pwd
ls -lah
cd /etc
cd -
find /var/log -maxdepth 2 -type f
file /etc/os-release
stat /etc/os-release
```

- `pwd` affiche le répertoire courant.
- `ls -lah` liste les fichiers avec des détails lisibles, y compris les fichiers cachés.
- `cd -` revient au répertoire précédent.
- `find` recherche des fichiers selon des critères.
- `file` identifie le type d’un fichier.
- `stat` donne des métadonnées détaillées.

## Créer, copier, déplacer et supprimer

```bash
mkdir -p /tmp/linux-demo
cp -a /etc/os-release /tmp/linux-demo/
mv /tmp/linux-demo/os-release /tmp/linux-demo/os-release.txt
ln -s /tmp/linux-demo/os-release.txt /tmp/linux-demo/lien
rm -i /tmp/linux-demo/lien
```

`cp -a` conserve les attributs lors d’une copie. `mv` déplace ou renomme. `ln -s` crée un lien symbolique. `rm -i` demande confirmation avant chaque suppression.

Pour supprimer un répertoire et son contenu, utilise avec prudence :

```bash
rm -ri /tmp/linux-demo
```

Vérifie toujours le chemin avant une suppression récursive.

## Lire et filtrer du texte

```bash
cat /etc/os-release
less /var/log/syslog
head -n 20 /var/log/syslog
tail -n 20 /var/log/syslog
tail -f /var/log/syslog
grep -Rni "error" /var/log
wc -l /etc/os-release
```

`less` permet de parcourir un fichier sans le charger entièrement en mémoire. `tail -f` suit les ajouts en temps réel. `grep` filtre les lignes ; `-R` recherche récursivement, `-n` numérote les lignes et `-i` ignore la casse.

## Transformer du texte

```bash
printf 'debian\nubuntu\nalmalinux\n' | sort
printf 'debian\nubuntu\ndebian\n' | sort | uniq
cat /etc/os-release | cut -d= -f1
cat /etc/os-release | awk -F= '{print $1}'
```

`sort` trie les lignes. `uniq` supprime les lignes adjacentes identiques après un tri. `cut` extrait des colonnes délimitées. `awk` traite des lignes et des champs.

## Redirections et tubes

```bash
printf 'bonjour\n' > /tmp/linux-demo/message.txt
printf 'suite\n' >> /tmp/linux-demo/message.txt
cat /tmp/linux-demo/message.txt
cat /etc/os-release | grep '^ID=' | tee /tmp/linux-demo/identifiant.txt
```

- `>` remplace le contenu d’un fichier.
- `>>` ajoute du contenu à la fin.
- `|` passe la sortie d’une commande à l’entrée de la suivante.
- `tee` écrit dans un fichier tout en affichant le résultat.

Pour capturer les erreurs :

```bash
commande 2> /tmp/linux-demo/erreurs.txt
commande &> /tmp/linux-demo/sortie.txt
```

## Trouver de l’aide

```bash
ls --help
man ls
apropos fichier
whatis grep
```

`man` affiche le manuel d’une commande. `apropos` recherche dans les descriptions. `whatis` affiche une courte description.

## Points de vérification

```bash
pwd
ls -lah /tmp/linux-demo
cat /tmp/linux-demo/message.txt
find /tmp/linux-demo -maxdepth 1 -type f
```

Tu dois savoir distinguer une redirection d’un tube et choisir entre `grep`, `cut` et `awk` selon le besoin.
