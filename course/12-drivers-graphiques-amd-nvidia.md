# 12 — Drivers graphiques AMD et NVIDIA

## Objectifs

Identifier une carte graphique, choisir le driver adapté et vérifier l’affichage ou le calcul GPU. Cette fiche privilégie Debian et Ubuntu, avec des remarques pour la famille Red Hat.

## Identifier la carte graphique

```bash
cat /etc/os-release
uname -r
sudo lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
```

`lspci -nnk` donne le modèle, l’identifiant PCI et le driver noyau utilisé. La génération NVIDIA est indispensable pour choisir entre les variantes de driver.

## AMD : driver open source et firmware

Les cartes AMD récentes utilisent généralement le driver noyau `amdgpu` et Mesa pour OpenGL, Vulkan et Wayland. Les cartes plus anciennes peuvent utiliser `radeon`.

Le driver est open source, mais certaines cartes nécessitent un firmware binaire fourni par `linux-firmware` ou `firmware-amd-graphics` selon la distribution.

Vérifier le driver et les messages :

```bash
lsmod | grep amdgpu
sudo dmesg | grep -i amdgpu
glxinfo -B
```

`glxinfo` est fourni par `mesa-utils`. Sur Debian, `firmware-amd-graphics` peut être nécessaire si le dépôt `non-free-firmware` est activé. Sur Ubuntu, `linux-firmware` est généralement installé par défaut.

Il n’est généralement pas nécessaire d’installer un driver AMD propriétaire pour un usage personnel.

## NVIDIA : plusieurs niveaux d’open source

Il faut distinguer trois approches :

| Approche | Driver noyau | Composants utilisateur | Usage |
| --- | --- | --- | --- |
| `nouveau` | Open source | Open source | Affichage de base, fonctionnalités et CUDA limités |
| NVIDIA open kernel modules | Open source | Propriétaires | Driver NVIDIA avec noyau open source sur les cartes supportées |
| NVIDIA proprietary kernel modules | Propriétaires | Propriétaires | Cartes plus anciennes ou besoin de compatibilité maximale |

Les kernel modules open source NVIDIA dépendent du firmware GSP et sont supportés sur Turing et les générations suivantes. Les composants utilisateur restent ceux du driver NVIDIA propriétaire. Les cartes plus anciennes nécessitent généralement la variante propriétaire.

## Installer sous Debian

Vérifie d’abord la génération de la carte et active les dépôts `non-free` et `non-free-firmware` si nécessaire.

Pour une carte supportée par les kernel modules open source, installe d’abord le module choisi, puis les composants utilisateur :

```bash
sudo apt update
sudo apt install linux-headers-$(uname -r)
sudo apt install nvidia-open-kernel-dkms nvidia-driver
```

Pour une carte plus ancienne qui ne supporte pas cette variante :

```bash
sudo apt install nvidia-kernel-dkms nvidia-driver
```

Adapte le nom du paquet d’en-têtes à ta version de noyau. Le firmware GSP peut nécessiter `firmware-nvidia-gsp` selon la version de Debian.

## Installer sous Ubuntu

Ubuntu fournit un outil de recommandation :

```bash
ubuntu-drivers devices
sudo ubuntu-drivers install
```

`ubuntu-drivers install` installe le driver recommandé. Pour choisir une branche avec noyau open source, sélectionne un paquet se terminant par `-open` dans la liste proposée, par exemple `nvidia-driver-XXX-open`, en remplaçant `XXX` par la branche disponible.

Ubuntu utilise souvent des modules précompilés signés, pratiques avec Secure Boot.

## Red Hat, CentOS et AlmaLinux

Sur la famille Red Hat, les drivers NVIDIA passent généralement par RPM Fusion, avec des paquets comme `akmod-nvidia`. Vérifie si une variante open est proposée pour ta carte et active les dépôts nécessaires avant l’installation.

## Secure Boot

```bash
mokutil --sb-state
```

Si Secure Boot est actif, utilise de préférence les modules signés fournis par Ubuntu. Avec DKMS sous Debian, une inscription MOK peut être demandée lors de l’installation ou du rechargement des modules.

## CUDA : kit de développement distinct du driver graphique

Le driver permet l’affichage et l’accès au GPU. Le kit de développement CUDA fournit notamment `nvcc` pour compiler des applications de calcul. Il n’est pas nécessaire pour un usage bureautique ou graphique.

Sous Debian, le paquet `nvidia-cuda-toolkit` est disponible dans `non-free` :

```bash
sudo apt install nvidia-cuda-toolkit
nvcc --version
nvidia-smi
```

Sous Ubuntu, utilise le dépôt NVIDIA officiel pour une version récente du kit de développement. La version de CUDA doit être compatible avec le driver installé et la carte.

## Exemple : RTX 4060 (Ada Lovelace)

La RTX 4060 utilise l’architecture Ada Lovelace et est compatible avec les kernel modules NVIDIA open source et le firmware GSP. Les composants utilisateur et CUDA restent propriétaires.

Sous Debian :

```bash
sudo apt update
sudo apt install linux-headers-$(uname -r)
sudo apt install nvidia-open-kernel-dkms nvidia-driver
```

Si le firmware GSP est nécessaire :

```bash
sudo apt install firmware-nvidia-gsp
```

Sous Ubuntu :

```bash
ubuntu-drivers devices
sudo ubuntu-drivers install
```

Vérifie que la branche choisie se termine par `-open`. Avec Secure Boot, privilégie les modules signés fournis par Ubuntu.

Vérification du driver :

```bash
nvidia-smi
```

La RTX 4060 a une compute capability 8.9. Pour le calcul CUDA, installe un kit de développement compatible avec le driver : `nvidia-cuda-toolkit` sous Debian dans `non-free`, ou le dépôt NVIDIA officiel sous Ubuntu.

```bash
nvcc --version
```

## Vérification et diagnostic

```bash
lsmod | grep -E 'amdgpu|nvidia|nouveau'
nvidia-smi
glxinfo -B
sudo dmesg | grep -iE 'amdgpu|nvidia|nouveau'
```

- `nvidia-smi` vérifie le driver NVIDIA et les cartes détectées.
- `glxinfo -B` vérifie le moteur de rendu OpenGL.
- En cas d’échec de compilation DKMS, vérifie les en-têtes du noyau courant.
- Après une mise à jour du driver, redémarre pour synchroniser le module noyau et les composants utilisateur.

## Sources

- [Debian Wiki — NvidiaGraphicsDrivers](https://wiki.debian.org/NvidiaGraphicsDrivers)
- [NVIDIA — open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules)
- [Ubuntu — Install NVIDIA drivers](https://ubuntu.com/desktop/docs/en/latest/how-to/graphics/install-nvidia-drivers/)
- [NVIDIA — CUDA Installation Guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)

## Points de vérification

```bash
cat /etc/os-release
sudo lspci -nnk | grep -A 3 -E 'VGA|3D|Display'
lsmod | grep -E 'amdgpu|nvidia|nouveau'
```

Sur une carte NVIDIA, ajoute :

```bash
nvidia-smi
```

Tu dois pouvoir identifier la carte, nommer le driver utilisé et distinguer l’installation du driver graphique de l’installation du kit de développement CUDA.
