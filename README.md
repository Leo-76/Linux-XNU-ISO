# Linux-XNU-ISO (dépôt privé)

ISO CD bootable (UEFI) qui lance, au démarrage, une **émulation Linux minimale et hors ligne** : Debian 13 fournie par lsx, noyau Linux 5.10.0-lsx, sur le noyau XNU (Darwin 20.5.0). Pas de commande `xpkg`, pas de réseau. Deux versions : `dash` (v1) et `bash` (v2).

| Fichier | Release | Shell | Taille (octets) | SHA-256 |
|---|---|---|---|---|
| `emulation-linux-xnu.iso` | `v1` | dash | 914100224 | `906a71af89c9dd1cb07f0d687055ae9ed9c4f400b64318df3ab1bc9db0e5a10d` |
| `emulation-bash-xnu.iso` | `v2` | bash 5.2 | 914100224 | `88b40968d42182aafe3caad2814bd5c0244c34985852d3a180c7704422ff287d` |

## Ce qu'elle affiche
`uname -srm` (Linux 5.10.0-lsx x86_64), un calcul `$((6*7))` (42), `PRETTY_NAME` de `/etc/os-release` (Debian GNU/Linux 13 trixie), un tri (`a b c`), puis « Fin de l emulation ».

### v2 (bash)
`uname -srm`, `$BASH_VERSION` (5.2.37), `$((6*7))` (42), `{1..5}` (1 2 3 4 5), un tableau bash trié (`a b c`), `PRETTY_NAME` (Debian GNU/Linux 13 trixie), puis « Fin de l emulation bash ».

## Testé
- **v1 (dash)** : QEMU (UEFI/edk2, hvf, 4 Go, 1 CPU, sans réseau), 3 démarrages de suite, mêmes lignes à chaque fois ; Parallels (VM « OS X (7) ») : démarre et affiche la même sortie.
- **v2 (bash)** : QEMU (mêmes réglages), 3 démarrages de suite, **14 lignes identiques à chaque fois** ; Parallels (VM « OS X (7) », 4 Go, 2 CPU, 1 démarrage) : démarre et affiche la même sortie.
- Captures ci-dessous (réelles, QEMU).

## Non testé
PC ou Mac réel, autre machine que celle de construction ; un seul démarrage sous Parallels pour chaque version. « Reproductible » ne vaut que pour ces sorties, sur les hyperviseurs indiqués.

![émulation dash](captures/01-emulation-linux-qemu.png)

![émulation bash](captures/02-emulation-bash-qemu.png)

## Construction
Image de la release `iso-boot-3` (racine ramdisk de 800 Mo) avec `/usr/libexec/pd-sim-min` (v1) ou `/usr/libexec/pd-sim-bash` (v2) et `/etc/zprofile` modifiés ; `xpkg` retiré.
