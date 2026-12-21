# NI-Tool-Release

Dépôt de distribution des mises à jour automatiques (Sparkle) de :

| Produit | Dossier de l'appcast | Tag du release GitHub |
|---|---|---|
| NIArtwork | `NIArtwork/appcast.xml` | `NIArtwork` |
| NImBank Manager | `NImBankManager/appcast.xml` | `NImBankManager` |

Chaque produit a son propre `appcast.xml` (liste des versions) ; les archives `.zip` sont attachées à un release GitHub par produit.
**Le dépôt doit être public** : l'application télécharge l'appcast et les zips sans authentification.

## Adresses à mettre dans l'Info.plist de chaque application

| Produit | `SUFeedURL` |
|---|---|
| NIArtwork | `https://raw.githubusercontent.com/LordJouss/NI-Tool-Release/main/NIArtwork/appcast.xml` |
| NImBank Manager | `https://raw.githubusercontent.com/LordJouss/NI-Tool-Release/main/NImBankManager/appcast.xml` |

**Attention** : l'adresse `https://github.com/LordJouss/NI-Tool-Release/tree/main/NIArtwork` est la page web du dossier, pas le fichier XML : Sparkle a besoin de l'adresse « raw » du fichier (`raw.githubusercontent.com/…/NIArtwork/appcast.xml`). Si la branche par défaut n'est pas `main`, adapte l'adresse. GitHub met ces fichiers en cache quelques minutes.

## Mise en place unique

1. **Compte Apple Developer** : signature « Developer ID Application » et notarisation (sans elles, macOS bloque l'app mise à jour).
2. **Sparkle dans Xcode** : *File > Add Package Dependencies…* → `https://github.com/sparkle-project/Sparkle` (cible de l'app). Télécharge aussi l'archive `Sparkle-2.x.tar.xz` de la page *Releases* du projet Sparkle et décompresse-la dans `~/Sparkle` : elle contient les outils `bin/generate_keys` et `bin/generate_appcast`.
3. **Clé de signature** : lance `~/Sparkle/bin/generate_keys`. Elle crée la clé privée dans ton trousseau et affiche la **clé publique** (une seule paire peut servir aux deux produits). Sauvegarde la clé privée : `generate_keys -x sauvegarde.key` (à garder hors du dépôt !). Perdre cette clé empêche de publier des mises à jour aux utilisateurs existants.
4. **GitHub CLI** : `brew install gh` puis `gh auth login`.
5. **Info.plist de chaque app** (cible > onglet *Info* > *Custom macOS Application Target Properties*) :

| Clé | Type | Valeur |
|---|---|---|
| `SUFeedURL` | String | l'adresse du tableau ci-dessus |
| `SUPublicEDKey` | String | la clé publique de `generate_keys` |
| `SUEnableInstallerLauncherService` | Boolean | `YES` (app sandboxée) |
| `SUEnableAutomaticChecks` | Boolean | `YES` (optionnel : évite la question à l'utilisateur au 2e lancement) |

6. **Signing & Capabilities de chaque app** (sandbox) :
   - *App Sandbox* > *Outgoing Connections (Client)* coché (`com.apple.security.network.client`) ;
   - dans le fichier `.entitlements`, ajouter (Sparkle l'exige pour installer hors sandbox) :

```xml
<key>com.apple.security.temporary-exception.mach-lookup.global-name</key>
<array>
    <string>$(PRODUCT_BUNDLE_IDENTIFIER)-spks</string>
    <string>$(PRODUCT_BUNDLE_IDENTIFIER)-spki</string>
</array>
```

7. Les numéros : `CFBundleShortVersionString` (ex. 1.2.0, affiché) et **`CFBundleVersion` (build) qui doit augmenter à chaque version** : c'est lui que Sparkle compare.

## Publier une version

1. Dans Xcode : *Product > Archive*, puis *Distribute App > Direct Distribution* (Developer ID + notarisation). Exporte le `.app` notarisé.
2. (Facultatif) écris `notes.html` ou `notes.md` : les nouveautés affichées dans la fenêtre de mise à jour.
3. Lance :

```bash
scripts/release.sh NIArtwork ~/Desktop/Export/NIArtwork.app notes.html
scripts/release.sh NImBankManager ~/Desktop/Export/NImBank\ Manager.app
```

Le script vérifie la notarisation, crée le zip, signe et met à jour l'`appcast.xml` du produit, attache le zip au release GitHub (le crée au besoin), puis commit et pousse l'appcast.

Le dossier `dist/<produit>/` (ignoré par git) garde les zips déjà publiés : conserve-le pour que l'appcast garde l'historique des versions.

## Tester

1. Installe une version N de l'app, publie une version N+1, puis dans l'app : menu *NIArtwork > Rechercher des mises à jour…*.
2. En cas de souci : ouvre *Console.app* et filtre sur « Sparkle » ; vérifie que l'adresse `SUFeedURL` s'ouvre dans un navigateur et que `SUPublicEDKey` correspond à la clé du trousseau.

## Code commun aux deux applications

Le code partagé (traduction `L()`, choix de la langue, mises à jour Sparkle, sections « Langue » et « Mises à jour » des Réglages) est dans `Shared/Core/SharedApp.swift` (dossier `Shared` placé à côté des dossiers des deux projets Xcode), avec ses textes traduits dans `Shared/Core/Shared.xcstrings`. Ces deux fichiers sont ajoutés aux cibles de **NIArtwork** et de **NImBank Manager** (dans Xcode : *Add Files…*, sans cocher « Copy items if needed », pour qu'ils restent partagés).
