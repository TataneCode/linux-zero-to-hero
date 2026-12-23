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

## Afficher des portions de fichier

```bash
less /var/log/syslog
head -n 20 /var/log/syslog
tail -n 20 /var/log/syslog
sed -n '10,25p' /var/log/syslog
tail -f /var/log/syslog
wc -l /etc/os-release
```

- `less` permet de parcourir un fichier sans le charger entièrement en mémoire.
- `head -n 20` affiche les vingt premières lignes.
- `tail -n 20` affiche les vingt dernières lignes.
- `sed -n '10,25p'` affiche les lignes 10 à 25 sans modifier le fichier.
- `tail -f` suit les ajouts en temps réel.
- `wc -l` compte les lignes.

## Rechercher dans un fichier avec grep

```bash
grep -n "error" /var/log/syslog
grep -ni "failed" /var/log/syslog
grep -n "^ID=" /etc/os-release
grep -n "error" /var/log/syslog | head -n 20
grep -Rni "error" /var/log
```

- `grep -n` affiche les lignes correspondantes avec leur numéro.
- `grep -i` ignore la casse.
- `^ID=` recherche une ligne qui commence par `ID=`.
- `head -n 20` limite l’affichage à vingt résultats.
- `grep -R` recherche récursivement dans un répertoire.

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
grep -n "error" /var/log/syslog 2> /tmp/linux-demo/grep-erreurs.txt
grep -n "error" /var/log/syslog 2>&1 | tee /tmp/linux-demo/grep-sortie.txt
grep -n "error" /var/log/syslog &> /tmp/linux-demo/grep-complet.txt
```

- `>` remplace le contenu d’un fichier.
- `>>` ajoute du contenu à la fin.
- `|` passe la sortie d’une commande à l’entrée de la suivante.
- `2>` redirige uniquement les erreurs, ou `stderr`, vers un fichier.
- `2>&1` redirige les erreurs vers la sortie standard avant de les passer dans un tube.
- `&>` capture à la fois la sortie standard et les erreurs.
- `tee` écrit dans un fichier tout en affichant le résultat.

### Code de retour de grep

```bash
grep -n "^ID=" /etc/os-release
echo $?
grep -n "chaine-absente" /etc/os-release
echo $?
```

`echo $?` affiche le code de retour de la commande précédente : `0` si `grep` a trouvé une correspondance, `1` si aucune correspondance n’a été trouvée et `2` en cas d’erreur.

## Options grep et comparaison de fichiers

```bash
grep -E 'error|failed' /var/log/syslog
grep -v '^#' /etc/os-release
grep -c '^ID=' /etc/os-release
grep -l 'error' /var/log/*
grep -C 2 'error' /var/log/syslog
find /tmp/linux-demo -type f -print0 | xargs -0 -r file
diff -u /etc/os-release /tmp/linux-demo/os-release.txt
```

- `-E` accepte une expression régulière étendue.
- `-v` inverse la sélection.
- `-c` compte les correspondances.
- `-l` liste seulement les fichiers concernés.
- `-C 2` affiche deux lignes de contexte.
- `xargs -0` préserve les noms contenant des espaces.
- `diff -u` compare deux fichiers en affichant les différences.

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
