# S-DOC — mises à jour Android

## S-DOC pour Android

[Télécharger S-DOC 2.1.26](https://raw.githubusercontent.com/info-sts/s-doc-maj/main/SPLUS.apk)

La version 2.1.26 affiche la date et l’heure d’envoi sous chaque photo dans le lot et dans son aperçu. Pour les anciennes photos, la mention « Lot envoyé le » indique la date de confirmation du lot lorsqu’elle est connue.

À partir de la version 2.1.24, SDOC+ s’appelle **S-DOC**. Installez l’APK sur l’application existante en choisissant **Mettre à jour** dans Android. Conservez l’application et ses données.

Pour tester la mise à jour intégrée depuis une version antérieure à la 2.1.24, [installez S-DOC 2.1.24](https://raw.githubusercontent.com/info-sts/s-doc-maj/main/S-DOC-2.1.24.apk). Ouvrez ensuite S-DOC et touchez le bandeau de mise à jour en haut de **Mes lots**. Si le bandeau est absent, ouvrez **Menu → Paramètres → Application → Rechercher une mise à jour**. La 2.1.21 nécessite cette première installation manuelle.

L’ancienne application S-DOC 2.1.20 utilise un autre identifiant Android. Elle garde ses propres lots. Si les deux applications sont installées, vérifiez la version tout en bas des paramètres.

## Publication

| Application | Identifiant Android | Manifeste | APK |
| --- | --- | --- | --- |
| S-DOC depuis la 2.1.21 | `sdoc.mobile.next` | `update-plus.json` | `SPLUS.apk` |
| Ancienne version 2.1.20 | `sdoc.mobile.test` | `update.json` | `S-DOC.apk` |

Conserver les noms de fichiers et l’URL exacte du champ `apkUrl` pour les installations existantes. L’APK doit garder le même identifiant et le même certificat de signature. Augmenter `versionCode`, renseigner `version` et `notes` puis publier le manifeste et l’APK ensemble sur `main`.

Ce dépôt public contient uniquement les fichiers de distribution. Conserver les clés privées et les mots de passe hors de ce dépôt.
