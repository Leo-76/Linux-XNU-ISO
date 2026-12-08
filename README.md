# Linux-XNU-ISO

ISO CD UEFI : émulation Linux (Debian 13 via lsx) sur XNU, hors ligne.

| Release | ISO | Contenu |
|---|---|---|
| `v1` | `emulation-linux-xnu.iso` | dash |
| `v2` | `emulation-bash-xnu.iso` | bash |
| `v3` | `emulation-bash-login-xnu.iso` | **obsolète** (mot de passe fixe, ne pas utiliser) |
| `v4` | `emulation-bash-login-v4.iso` | bash + login, mot de passe aléatoire |

SHA-256 dans les notes de chaque release.

**Login (v4)** : au démarrage, la console affiche l'identifiant `root` et un mot de passe tiré au hasard (valable jusqu'au prochain démarrage), puis demande la connexion. Le même mot de passe sert pour le SSH. Aucun mot de passe fixe.

**Testé** : QEMU (UEFI, 4 Go, 1 CPU) ; Parallels pour v1 et v2. v4 : 2 démarrages QEMU (mot de passe différent, SSH accepté, ancien refusé). Rien sur machine réelle.

Captures : dossier [`captures/`](captures).

![émulation](captures/02-emulation-bash-qemu.png)
