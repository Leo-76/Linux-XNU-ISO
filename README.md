# Linux-XNU-ISO (dépôt privé)

ISO CD bootable (UEFI) qui lance, au démarrage, une **émulation Linux minimale et hors ligne** : Debian 13 (`dash`) fournie par lsx, noyau Linux 5.10.0-lsx, sur le noyau XNU (Darwin 20.5.0). Pas de commande `xpkg`, pas de réseau.

| Fichier | Taille (octets) | SHA-256 |
|---|---|---|
| `emulation-linux-xnu.iso` (release `v1`) | 914100224 | `906a71af89c9dd1cb07f0d687055ae9ed9c4f400b64318df3ab1bc9db0e5a10d` |

## Ce qu'elle affiche
`uname -srm` (Linux 5.10.0-lsx x86_64), un calcul `$((6*7))` (42), `PRETTY_NAME` de `/etc/os-release` (Debian GNU/Linux 13 trixie), un tri (`a b c`), puis « Fin de l emulation ».

## Testé
- **QEMU** (UEFI/edk2, hvf, 4 Go, 1 CPU, sans réseau) : 3 démarrages de suite, **mêmes lignes affichées à chaque fois**.
- **Parallels** (VM « OS X (7) ») : démarre et affiche la même émulation Linux.
- Capture ci-dessous (réelle, QEMU).

## Non testé
PC ou Mac réel, autre machine que celle de construction. « Reproductible » ne vaut que pour cette sortie, sur QEMU et Parallels.

![émulation](captures/01-emulation-linux-qemu.png)

## Construction
Image de la release `iso-boot-3` (racine ramdisk de 800 Mo) avec `/usr/libexec/pd-sim-min` et `/etc/zprofile` modifiés ; `xpkg` retiré.
