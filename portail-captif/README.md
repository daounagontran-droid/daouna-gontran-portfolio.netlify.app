# Portail captif DAOUNA Wi-Fi (MikroTik)

Portail de connexion hotspot pour routeur MikroTik, au nom de DAOUNA.
Fond vert foncé, logo « D » orange avec des ondes Wi-Fi, nom **DAOUNA** en grand, champs blancs bordés de crème, bouton orange « Se Connecter » et tableau doré **Tarifs & Forfaits** (3 h 100 F, 6 h 200 F, 24 h 300 F, 1 mois 4 500 F).

- **Aperçu en ligne** : `apercu.html` (simule le routeur, aucune connexion réelle).
- **Fichiers à envoyer au routeur** : dossier `hotspot/` (ou l'archive `portail-captif-daouna.zip`).

## Ce que fait le portail

| Page | Rôle |
|------|------|
| `login.html` | Connexion par **nom d'utilisateur + mot de passe** (bouton pour afficher le mot de passe), essai gratuit si activé, tableau des tarifs et téléphone |
| `alogin.html` | « Vous êtes connecté » avec le temps restant, puis redirection automatique |
| `status.html` | Temps restant en grand, durée, données utilisées, bouton de déconnexion |
| `logout.html` | Résumé de la session et bouton « Se reconnecter » |
| `error.html` | Message d'erreur clair et bouton « Réessayer » |
| `errors.txt` | Messages d'erreur du routeur traduits en français |
| `style.css` | Toutes les couleurs et la mise en forme (une seule feuille pour toutes les pages) |
| `md5.js` | Chiffrement CHAP du mot de passe (fonction `hexMD5`) |

Aucune police ni image externe : la page s'affiche instantanément, même sans Internet.

## Installation sur le routeur

1. Dans Winbox, ouvrez **Files** et faites une copie de sauvegarde de l'ancien dossier `hotspot`.
2. Glissez **tout le contenu** du dossier `hotspot/` dans le dossier `hotspot` du routeur (remplacez les fichiers).
3. **IP › Hotspot › Server Profiles** : vérifiez que *HTML Directory* vaut `hotspot`, et cochez *HTTP CHAP* (recommandé) et/ou *HTTP PAP*.
4. Créez les tickets dans **IP › Hotspot › Users** (ou avec l'appli MikroTik Manager) avec un identifiant, un mot de passe et le profil du forfait acheté (3 h, 6 h, 24 h ou 1 mois).
5. Pour le bouton « Essai gratuit » : **IP › Hotspot › Server Profiles › Login By › Trial**.

## Personnaliser

- **Nom affiché** : remplacez `DAOUNA` dans les fichiers `.html`.
- **Logo** : le bloc `<div class="logo">` en haut de chaque page (dessin SVG, aucune image à envoyer).
- **Tarifs** : tableau `tariffs` de `login.html`.
- **Téléphone** : bas de `login.html` et de `error.html`.
- **Couleurs** : variables `--bg`, `--orange`, `--gold` en haut de `style.css`.

Après une modification, réenvoyez le fichier sur le routeur puis rechargez la page (le téléphone garde parfois l'ancienne version en cache).
