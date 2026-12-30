# Atelier 3D — téléchargement Android

**C'est quoi.** L'endroit public où l'on télécharge l'application Android Atelier 3D, un atelier qui fabrique des objets en
3D sur le téléphone. Il n'y a ici que les fichiers d'installation (APK) et le petit fichier qui annonce les mises à jour.
**Le code source n'est pas dans ce dépôt.**

**Pour qui.** Toute personne qui veut installer l'application, pour un usage personnel ([licence](LICENSE)).

## Dernière version : 0.5.3

[Télécharger atelier-3d-0.5.3-arm64.apk](https://github.com/Tuzilucas/atelier-3d-distribution/releases/download/v0.5.3/atelier-3d-0.5.3-arm64.apk)
(23 Mo), publiée le 22/11/2026 à 23 h 17, temps universel.

Empreinte SHA-256, pour vérifier le fichier :

```
5e2ffb1d5f99183b8e8c64fde58a01b81a681243720bb627971831e15e8ede4f
```

Toutes les versions : [page des versions](https://github.com/Tuzilucas/atelier-3d-distribution/releases) et
[CHANGELOG.md](CHANGELOG.md).

## Installer

1. Il faut Android 7 ou plus, et un processeur ARM 64 bits.
2. Ouvrir le lien ci-dessus sur le téléphone, puis le fichier téléchargé.
3. Android demande d'autoriser l'installation depuis le navigateur : accepter.
4. Ensuite, l'application propose elle-même les nouvelles versions.

L'application demande deux autorisations : accéder à Internet et installer sa propre mise à jour.

## Structure

| Élément | Rôle |
|---|---|
| `latest.json` | Lu par l'application pour savoir s'il existe une version plus récente. **Ne pas déplacer ni modifier à la main** |
| `releases/` | Une copie de chaque APK, identique à celle de la page des versions |
| `docs/` | État du dépôt et anciens textes |
| [POCKY.md](POCKY.md) | Résumé en quelques lignes |

## État réel / écarts connus

- Vérifié le 30/12/2026 : les quatre APK correspondent à leur empreinte publiée, et `latest.json` annonce bien la 0.5.3.
- Aucune version depuis le 22/11/2026. Détail : [docs/ETAT.md](docs/ETAT.md).
- Les notes des versions 0.5.2 et 0.5.3 disent seulement « Améliorations et corrections ».

## Prochaine étape

Publier la version suivante. Aucune date annoncée.
