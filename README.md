# APK — contenu extrait

Ce dépôt contient les fichiers présents dans l'archive `base.zip`, extraits à leur chemin d'origine.

## Important

Cette archive correspond à un **contenu d'APK extrait**. Elle contient notamment `classes.dex`, `classes2.dex`, `resources.arsc`, `AndroidManifest.xml` au format binaire, les ressources et les bibliothèques natives. Elle ne contient pas de sources Java/Kotlin ni de répertoire `smali/` ou de fichier `apktool.yml` : ce dépôt ne doit donc pas être présenté comme une décompilation complète en code source.

## Organisation

- `classes*.dex` : bytecode Android
- `AndroidManifest.xml` et `resources.arsc` : fichiers Android compilés
- `res/`, `assets/`, `lib/` : ressources, assets et bibliothèques natives
- `META-INF/` : métadonnées et fichiers de signature de l'APK

Le contenu a été importé depuis l'archive fournie, sans modification volontaire des fichiers d'origine.
