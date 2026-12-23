# 09 — KDE et GNOME

## Objectifs

Distinguer un environnement de bureau, une distribution et un serveur d’affichage. Savoir identifier l’environnement graphique utilisé par une session.

## Distribution, bureau et serveur graphique

Ces trois notions sont souvent confondues :

| Notion | Exemples | Rôle |
| --- | --- | --- |
| Distribution | Debian, Ubuntu, RHEL, AlmaLinux | Assemble les paquets, les mises à jour et les politiques du système |
| Environnement de bureau | GNOME, KDE Plasma | Fournit les panneaux, applications, paramètres et intégration du bureau |
| Serveur d’affichage | Wayland, X11 | Gère les fenêtres, les entrées et les sorties graphiques |

KDE et GNOME ne sont donc pas des distributions. Ils peuvent être installés sur plusieurs distributions.

## GNOME

GNOME utilise généralement Mutter comme gestionnaire de fenêtres et GNOME Shell comme interface. Sur les installations récentes, Wayland est souvent privilégié, avec X11 possible selon la distribution et la version.

Commandes utiles :

```bash
command -v gnome-control-center
gnome-control-center
```

Le gestionnaire de connexion peut être GDM sur une installation GNOME, mais son nom dépend de la configuration.

## KDE Plasma

KDE Plasma utilise généralement KWin comme gestionnaire de fenêtres. Plasma propose Wayland et X11 selon les versions et les choix de la distribution.

Commandes utiles :

```bash
command -v systemsettings
systemsettings
```

Le gestionnaire de connexion peut être SDDM sur une installation KDE.

## Agnostique de la distribution, avec des nuances

KDE et GNOME sont agnostiques au sens où ils ne sont pas propres à une distribution. Ils peuvent être installés sur Debian, Ubuntu, Fedora, RHEL ou AlmaLinux.

La distribution influence néanmoins :

- la version du bureau fournie par les dépôts ;
- les paquets et dépendances installés par défaut ;
- l’intégration avec les outils système ;
- la prise en charge de Wayland ou X11 ;
- le cycle de maintenance et le support.

Par exemple, Ubuntu choisit généralement GNOME par défaut, tandis que KDE neon utilise une base dérivée d’Ubuntu. Cela ne transforme pas KDE ou GNOME en distributions.

## Identifier la session courante

```bash
printf 'Bureau : %s\n' "$XDG_CURRENT_DESKTOP"
printf 'Session : %s\n' "$XDG_SESSION_TYPE"
printf 'Wayland : %s\n' "$WAYLAND_DISPLAY"
printf 'X11 : %s\n' "$DISPLAY"
```

`XDG_SESSION_TYPE` indique généralement `wayland` ou `x11`. `WAYLAND_DISPLAY` et `DISPLAY` sont vidés si la variable correspondante n’est pas définie.

Pour consulter la session avec systemd :

```bash
loginctl list-sessions
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop
```

## Rapport avec le clipboard

Le serveur d’affichage et la couche de compatibilité XWayland influencent le partage du clipboard entre applications. Les problèmes avec Vim ou Neovim sont traités dans le chapitre 11.

## Gestionnaires de connexion et sessions

```bash
systemctl status gdm
systemctl status sddm
loginctl list-sessions
loginctl terminate-session identifiant
```

GDM est associé à GNOME et SDDM à KDE sur de nombreuses installations, sans être exclusif. `loginctl terminate-session` ferme une session graphique ; vérifie l’identifiant avant exécution.

## Points de vérification

```bash
printf '%s\n' "$XDG_CURRENT_DESKTOP" "$XDG_SESSION_TYPE"
command -v gnome-control-center
command -v systemsettings
```

Tu dois pouvoir nommer ton environnement de bureau, ton serveur d’affichage et la distribution sans les confondre.
