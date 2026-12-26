# Parkour Vahy
Package : `mg.parkour.mivoaravahy` · Android 6.0 et plus

## Obtenir l'APK
1. Créer un dépôt GitHub et y envoyer tout le **contenu** de ce dossier (dossier `.github` compris).
2. Onglet **Actions** > **Construire APK** (démarre tout seul, sinon *Run workflow*).
3. Ouvrir l'exécution réussie > **Artifacts** > `ParkourVahy-APK`, décompresser et installer l'APK.

Si `.github` n'a pas été envoyé : **Add file > Create new file**, nom `.github/workflows/build.yml`, coller son contenu.

## À savoir
- Le jeu est dans `app/src/main/assets/index.html`.
- Sur un vieux téléphone, écran noir = mettre à jour **Android System WebView** (version 80 ou plus).
- `app/test.keystore` est une clé de test. Pour le Play Store, créer une clé privée (jamais dans le dépôt) et générer un AAB.
