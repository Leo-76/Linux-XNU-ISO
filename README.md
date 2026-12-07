# Simulation-Linux-XNU-ISO (dépôt privé)

ISO CD bootable (UEFI) qui lance, au démarrage, une **simulation Linux minimale et hors ligne** : Debian 13 (`dash`) fournie par lsx, noyau Linux 5.10.0-lsx, sur le noyau XNU (Darwin 20.5.0). Pas de commande `xpkg`, pas de réseau.

| Fichier | Taille (octets) | SHA-256 |
|---|---|---|
| `sim-linux-xnu.iso` (release `v1`) | 914100224 | `942a291e133d4597aaae80e8ad64c4056bf30871f4299c0f7a86f3097d2b8008` |

## Ce qu'elle affiche
`uname -srm` (Linux 5.10.0-lsx x86_64), un calcul `$((6*7))`, `PRETTY_NAME` de `/etc/os-release` (Debian 13), un tri, puis le **SHA-256 de cette sortie**.
SHA-256 attendu de la sortie : `44344b59a0b997b7c25b6e27259ab10c10a9b0e1f38ba340a7d6aa613027336d`

## Testé
QEMU (UEFI/edk2, hvf, 4 Go, 1 CPU, sans réseau) : 3 démarrages de suite, **même SHA-256 de sortie à chaque fois**. Capture ci-dessous (réelle).

## Non testé
Parallels, PC ou Mac réel, autre machine que celle de construction. « Reproduit à 100 % » ne vaut que pour cette sortie, sur QEMU.

![simulation](captures/01-simulation-linux-qemu.png)

## Construction
Image de la release `iso-boot-3` (racine ramdisk de 800 Mo) avec `/usr/libexec/pd-sim-min` et `/etc/zprofile` modifiés ; `xpkg` retiré.
