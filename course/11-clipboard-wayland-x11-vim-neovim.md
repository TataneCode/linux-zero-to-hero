# 11 — Clipboard Wayland, X11, Vim et Neovim

## Objectifs

Diagnostiquer les problèmes de presse-papiers entre applications, Vim et Neovim selon la session Wayland ou X11.

## X11 et les sélections

Sous X11, le serveur graphique gère notamment deux sélections :

- `PRIMARY` : le texte sélectionné avec la souris ;
- `CLIPBOARD` : le texte copié avec Ctrl+C ou le menu Copier.

Les outils `xclip` et `xsel` permettent d’inspecter ou de modifier ces sélections.

```bash
xclip -selection clipboard -o
xsel --clipboard --output
```

## Wayland et XWayland

Sous Wayland, le compositeur gère le clipboard via les protocoles Wayland. Les applications natives Wayland utilisent ces mécanismes.

Les applications X11 peuvent fonctionner via XWayland, une couche de compatibilité. L’intégration du clipboard entre une application native Wayland et une application X11 dépend alors du compositeur et de la configuration.

Identifier la session :

```bash
printf 'Session : %s\n' "$XDG_SESSION_TYPE"
printf 'Wayland : %s\n' "$WAYLAND_DISPLAY"
printf 'X11 : %s\n' "$DISPLAY"
```

## Outils de clipboard

Sur Debian/Ubuntu, les outils courants sont :

```bash
sudo apt install wl-clipboard xclip xsel
```

Sur la famille Red Hat, les noms et la disponibilité des paquets dépendent des dépôts configurés :

```bash
dnf search wl-clipboard
dnf search xclip
dnf search xsel
```

Tester le clipboard Wayland :

```bash
wl-copy 'texte de test'
wl-paste
```

## Vérifier Vim

Dans Vim :

```vim
:echo has('clipboard')
:set clipboard?
:verbose set clipboard?
```

`has('clipboard')` indique si Vim a été compilé avec le support du clipboard. `clipboard=unnamedplus` relie le registre non nommé à `CLIPBOARD`.

## Vérifier Neovim

Dans Neovim :

```vim
:echo has('clipboard')
:checkhealth
```

Dans la sortie de `:checkhealth`, recherche les informations sur le fournisseur du clipboard. Neovim peut utiliser un outil externe comme `wl-copy`, `wl-paste`, `xclip` ou `xsel`.

## Registres Vim et Neovim

```vim
"+p
"*p
```

- `"+p` colle le contenu de `CLIPBOARD`.
- `"*p` colle le contenu de `PRIMARY`.

Pour utiliser `CLIPBOARD` par défaut :

```vim
:set clipboard=unnamedplus
```

Cette option peut être placée dans la configuration de Vim ou Neovim après validation de son comportement dans ta session.

## Diagnostic des problèmes

Vérifie dans cet ordre :

1. Le type de session avec `XDG_SESSION_TYPE`.
2. La présence des outils `wl-clipboard`, `xclip` ou `xsel`.
3. Le support clipboard de Vim avec `has('clipboard')`.
4. Le fournisseur de Neovim avec `:checkhealth`.
5. Le rôle de XWayland si l’application est X11 sous Wayland.
6. Le rôle de tmux ou du terminal si le collage reste incorrect.

Un problème de clipboard peut venir du serveur graphique, d’un outil manquant, d’une option Vim ou d’une gestion différente du collage par le terminal.

## Sélection primaire et tmux

```bash
wl-copy -p 'texte de sélection'
wl-paste -p
xclip -selection primary -o
tmux set-option -g set-clipboard on
```

`-p` avec `wl-clipboard` utilise la sélection primaire. Sous tmux, `set-clipboard on` demande au terminal de synchroniser le clipboard. Le bracketed paste dépend aussi du terminal et de l’application.

## Points de vérification

```bash
printf '%s\n' "$XDG_SESSION_TYPE" "$WAYLAND_DISPLAY" "$DISPLAY"
command -v wl-copy
command -v wl-paste
command -v xclip
command -v xsel
```

Dans Vim ou Neovim :

```vim
:echo has('clipboard')
:set clipboard?
```

Tu dois pouvoir relier chaque symptôme à la couche Wayland, X11, XWayland ou Vim/Neovim qui le provoque.
