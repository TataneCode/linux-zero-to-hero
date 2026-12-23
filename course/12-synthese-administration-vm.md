# 12 — Synthèse : administrer une VM

## Objectifs

Combiner les commandes du parcours pour examiner une VM, préparer une installation logicielle et diagnostiquer un problème courant.

## Scénario

Tu disposes d’une VM Debian/Ubuntu ou Red Hat destinée à déployer un logiciel. Tu dois identifier le système, vérifier les ressources, installer les prérequis, contrôler le service et lire ses journaux.

## Inventaire initial

```bash
cat /etc/os-release
hostnamectl
uptime
whoami
id
```

Ces commandes donnent la distribution, le nom de la machine, la charge, l’utilisateur courant et ses groupes.

## Ressources et stockage

```bash
free -h
df -hT
lsblk -f
```

Vérifie la mémoire, l’espace disque, les partitions et les points de montage avant d’installer ou de créer des données.

## Réseau et services

```bash
ip addr
ip route
ss -tulpn
systemctl --failed
```

Repère les interfaces, les routes, les ports en écoute et les services en échec.

## Installation logicielle

Debian/Ubuntu :

```bash
sudo apt update
sudo apt install paquet
```

Famille Red Hat :

```bash
sudo dnf check-update
sudo dnf install paquet
```

Relis les paquets et dépendances proposés avant de valider.

## Contrôle du service

```bash
systemctl status nom_du_service
systemctl is-active nom_du_service
systemctl is-enabled nom_du_service
journalctl -u nom_du_service -b --no-pager | tail -n 50
```

Un service peut être actif mais mal configuré. Les journaux et les ports en écoute permettent de vérifier son comportement réel.

## Sécurité et sauvegarde

```bash
sudo -l
last -n 10
```

Avant une modification importante, crée une sauvegarde des données et de la configuration concernées. Documente la version du logiciel, les paquets installés et les changements effectués.

## Diagnostic d’une erreur

Une méthode générale :

1. Identifier le service ou la commande en erreur.
2. Lire le message exact avec `journalctl`, le journal du fichier ou la sortie de la commande.
3. Vérifier les ressources, les permissions, le réseau et la configuration.
4. Tester une correction sur une VM de préparation.
5. Appliquer la correction en production avec un plan de retour arrière.

## Vérification après déploiement

```bash
systemctl is-active nom_du_service
systemctl is-enabled nom_du_service
ss -tulpn | grep ':443'
curl -I https://serveur
```

Un déploiement est terminé seulement si le service est actif, le port est accessible et la réponse HTTP est attendue. Conserve les versions installées, les logs et une sauvegarde avant d’appliquer un retour arrière.

## Checklist finale

```bash
cat /etc/os-release
df -hT
free -h
ip route
systemctl --failed
journalctl -p err -b --no-pager | tail -n 30
```

Tu dois pouvoir enchaîner ces vérifications sans chercher chaque commande dans une documentation externe.
