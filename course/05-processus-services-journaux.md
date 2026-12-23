# 05 — Processus, services systemd et journaux

## Objectifs

Savoir observer les processus, piloter un service systemd et lire les journaux pour diagnostiquer un problème.

## Processus

```bash
ps aux
ps -ef
top
pgrep -a nginx
```

`ps` donne un instantané des processus. `top` actualise l’affichage. `pgrep` recherche les processus par nom ou motif.

Pour terminer un processus :

```bash
kill identifiant
kill -TERM identifiant
```

`TERM` demande une terminaison propre. `KILL`, parfois demandé avec `kill -9`, force l’arrêt et peut interrompre une sauvegarde ou une écriture en cours. Reserve-le aux cas où `TERM` ne suffit pas.

## Services avec systemd

```bash
systemctl list-units --type=service
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

Actions sur un service :

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
```

Activation au démarrage :

```bash
sudo systemctl enable nginx
sudo systemctl disable nginx
```

`start` et `stop` agissent immédiatement. `enable` et `disable` agissent sur le démarrage automatique. `reload` recharge la configuration sans toujours interrompre le service, si le service le prend en charge.

Sur Debian/Ubuntu, le service Web peut s’appeler `apache2` au lieu de `nginx` selon le logiciel installé. Sur Red Hat, les noms dépendent également du paquet.

## Journal systemd

```bash
journalctl -u nginx -b
journalctl -u nginx --since today
journalctl -p err -b
journalctl -f
```

- `-u` filtre par unité.
- `-b` limite aux messages du démarrage courant.
- `-p err` filtre par priorité.
- `-f` suit les nouveaux messages.

## Fichiers de journaux

```bash
ls -lah /var/log
tail -n 100 /var/log/syslog
tail -n 100 /var/log/messages
```

`/var/log/syslog` est courant sur Debian/Ubuntu. `/var/log/messages` est courant sur la famille Red Hat. La présence du fichier dépend de la configuration et des services installés.

## Tâches planifiées

```bash
systemctl list-timers --all
crontab -l
ls -lah /etc/cron.d
```

Les timers systemd sont souvent préférables pour les tâches système. `crontab` permet de gérer les tâches de l’utilisateur courant. Les fichiers de `/etc/cron.d` définissent des tâches système.

## Personnaliser une unité et rotation des journaux

```bash
sudo systemctl edit nginx
sudo systemctl daemon-reload
systemctl list-dependencies nginx
journalctl --since yesterday --until today
sudo logrotate -d /etc/logrotate.conf
```

`systemctl edit` crée une surcharge locale d’une unité. `daemon-reload` recharge les définitions systemd. `logrotate -d` simule la rotation sans modifier les logs.

## Points de vérification

```bash
systemctl --failed
systemctl list-timers --all
journalctl -p err -b --no-pager | tail -n 30
```

Tu dois pouvoir distinguer l’état actif d’un service, son activation au démarrage et les messages d’erreur du journal.
