# 07 — Réseau, SSH et pare-feu

## Objectifs

Examiner la configuration réseau, tester la connectivité, administrer une machine à distance avec SSH et comprendre les bases du pare-feu.

## Configuration réseau

```bash
ip addr
ip link
ip route
ss -tulpn
```

- `ip addr` montre les adresses IP.
- `ip link` montre les interfaces.
- `ip route` montre la table de routage.
- `ss -tulpn` liste les sockets, avec les processus quand les permissions le permettent.

## Tests de connectivité

```bash
ping -c 4 192.0.2.1
getent hosts example.com
dig example.com
curl -I https://example.com
```

`192.0.2.1` est une adresse de documentation. Remplace-la par une destination de ton réseau. `getent hosts` résout un nom via la configuration système. `dig` interroge le DNS. `curl` teste une requête HTTP.

## SSH

Connexion :

```bash
ssh utilisateur@serveur
```

Générer une clé Ed25519 :

```bash
ssh-keygen -t ed25519
```

Copier la clé publique sur un serveur :

```bash
ssh-copy-id utilisateur@serveur
```

Le fichier de configuration utilisateur est `~/.ssh/config`. Il peut simplifier les alias, les utilisateurs et les options de connexion.

Vérifier le service SSH :

```bash
systemctl status ssh
systemctl status sshd
ss -tulpn | grep ':22'
```

Le nom de l’unité dépend de la distribution : `ssh` sur Debian/Ubuntu, souvent `sshd` sur Red Hat.

## Pare-feu Debian/Ubuntu avec ufw

```bash
sudo ufw status
sudo ufw allow OpenSSH
sudo ufw allow 443/tcp
sudo ufw deny 80/tcp
```

Autorise d’abord l’accès SSH avant d’activer un pare-feu sur une machine accessible à distance.

## Pare-feu Red Hat avec firewalld

```bash
firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

Les options `--permanent` modifient la configuration persistante. `--reload` l’applique.

## Diagnostics réseau et SSH détaillés

```bash
ip -br addr
ip route get 192.0.2.1
resolvectl status
ssh -v utilisateur@serveur
sudo nft list ruleset
```

`ip -br` donne un affichage court. `ip route get` montre la route choisie pour une destination. `resolvectl` examine systemd-resolved lorsqu’il est utilisé. `ssh -v` détaille la négociation SSH. `nft list ruleset` affiche les règles nftables.

## Points de vérification

```bash
ip route
ss -tulpn
systemctl is-active ssh
systemctl is-active sshd
```

Exécute les commandes présentes sur ton système. Tu dois pouvoir identifier l’interface active, la route par défaut, les ports en écoute et le service SSH.
