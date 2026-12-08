# Linux-XNU-ISO

ISO CD UEFI : émulation Linux (Debian 13 via lsx) sur XNU, hors ligne.

| Release | ISO | Contenu |
|---|---|---|
| `v1` | `emulation-linux-xnu.iso` | dash |
| `v2` | `emulation-bash-xnu.iso` | bash |
| `v3` | `emulation-bash-login-xnu.iso` | bash + login |

SHA-256 dans les notes de chaque release.

**Login (v3)** : `root` / `xnudemo1` (démo hors ligne ; le mot de passe s'affiche à la saisie).

**Testé** : QEMU (UEFI, 4 Go, 1 CPU) ; Parallels pour v1 et v2. Rien sur machine réelle.

Captures : dossier [`captures/`](captures) (01 dash, 02 bash, 03 login).

![émulation](captures/02-emulation-bash-qemu.png)
