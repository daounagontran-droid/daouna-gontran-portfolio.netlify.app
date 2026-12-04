# Portail captif DAOUNA Wi-Fi (MikroTik)

Portail de connexion hotspot pour routeur MikroTik, au nom de DAOUNA.
Fond vert foncé, logo Wi-Fi orange (icône « wifi » de Tabler Icons, licence MIT), nom **DAOUNA** en grand, bouton orange « Se Connecter » et tableau doré **Tarifs & Forfaits** (3 h 100 F, 6 h 200 F, 24 h 300 F, 1 mois 4 500 F).

Il reprend toutes les fonctions du modèle *hotspot6* de Laksamadi (Mikhmon), avec un code et un design propres à DAOUNA.

- **Aperçu en ligne** : `apercu.html` (simule le routeur, aucune connexion réelle).
- **Fichiers à envoyer au routeur** : dossier `hotspot/` (ou l'archive `portail-captif-daouna.zip`).

## Ce que fait le portail

| Page | Rôle |
|------|------|
| `login.html` | Trois modes : **Ticket** (un seul code, mot de passe = code), **Membre** (identifiant + mot de passe, bouton œil) et **QR code** (photo du QR du ticket, lue sur le téléphone sans Internet). Message d'aide selon le mode, essai gratuit si activé, erreur, tableau des tarifs, lieu de vente et téléphone |
| `alogin.html` | « Bienvenue » avec le nom du client (ou « Essai gratuit »), nom du réseau, temps restant, ouverture de la petite fenêtre de statut, puis redirection automatique ; boutons « Continuer » et « Vérifier mon statut » |
| `status.html` | IP, MAC, envoyé, reçu, durée, temps restant, données restantes, publicité à voir, actualisation, **date d'expiration** (avec Mikhmon, facultatif), bouton de déconnexion |
| `logout.html` | Résumé de la session (IP, MAC, durée, envoyé, reçu, données et temps restants) et « Se Reconnecter » |
| `error.html` | Message d'erreur clair et bouton « Réessayer » |
| `errors.txt` | Messages d'erreur du routeur traduits en français |
| `style.css` | Toutes les couleurs et la mise en forme |
| `md5.js` | Chiffrement CHAP du mot de passe (fonction `hexMD5`) |
| `jsqr.js` | Lecteur de QR code (jsQR, licence Apache 2.0) |
| `LICENCES.txt` | Licences de l'icône Wi-Fi et du lecteur de QR code |

Aucune police ni image externe : la page s'affiche instantanément, même sans Internet.

## Installation sur le routeur

1. Dans Winbox, ouvrez **Files** et faites une copie de sauvegarde de l'ancien dossier `hotspot`.
2. Glissez **tout le contenu** du dossier `hotspot/` dans le dossier `hotspot` du routeur (remplacez les fichiers).
3. **IP › Hotspot › Server Profiles** : vérifiez que *HTML Directory* vaut `hotspot`, et cochez *HTTP CHAP* (recommandé) et/ou *HTTP PAP*.
4. Créez les tickets dans **IP › Hotspot › Users** (ou avec Mikhmon / l'appli MikroTik Manager) avec le profil du forfait acheté (3 h, 6 h, 24 h ou 1 mois). Pour un ticket « code seul », mettez le même code en identifiant et en mot de passe.
5. Pour le bouton « Essai gratuit » : **IP › Hotspot › Server Profiles › Login By › Trial**.

## Réglages (en bas de `login.html`, bloc CONFIG)

- `modeParDefaut` : `'ticket'` ou `'membre'`, le mode affiché à l'ouverture.
- `minuscules` : `true` pour convertir le code en minuscules pendant la saisie (utile si vos tickets sont en minuscules).

## Date d'expiration avec Mikhmon (facultatif)

En bas de `status.html`, remplissez `MIKHMON_STATUS_URL` (par exemple `http://192.168.88.10/mikhmonv2/status/status.php`) et `MIKHMON_SESSION` (le nom de votre session Mikhmon), puis ajoutez l'IP du serveur Mikhmon dans **IP › Hotspot › Walled Garden IP**. Laissés vides, la ligne « Expire le » ne s'affiche pas.

## QR code

Le mode QR code n'a pas besoin d'Internet ni de Walled Garden : le client photographie le QR de son ticket et le téléphone le lit lui-même. Les QR des tickets Mikhmon (lien `…/login?username=…&password=…`) et les QR qui contiennent seulement le code sont acceptés. Cochez *HTTP CHAP* ou *HTTP PAP* comme d'habitude.

## Personnaliser

- **Nom affiché** : remplacez `DAOUNA` dans les fichiers `.html`.
- **Logo** : le bloc `<div class="logo">` en haut de chaque page (dessin SVG, aucune image à envoyer).
- **Lieu de vente** : la ligne sous le tableau des tarifs de `login.html`.
- **Tarifs** : tableau `tariffs` de `login.html`.
- **Téléphone** : bas de `login.html` et de `error.html`.
- **Couleurs** : variables `--bg`, `--orange`, `--gold` en haut de `style.css`.

Après une modification, réenvoyez le fichier sur le routeur puis rechargez la page (le téléphone garde parfois l'ancienne version en cache).
