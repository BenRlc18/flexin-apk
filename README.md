# Flexin

**Flexin** est une appli pour **Android TV, Google TV et Fire TV** qui sert à regarder les films et les séries d'un serveur **Jellyfin**. Elle est pensée d'abord pour la télécommande : grandes affiches, fonds animés, tout se fait avec les flèches et le bouton OK.

Flexin est un **client** : elle n'héberge aucun film. Les films et les séries sont sur un serveur Jellyfin, et Flexin les affiche et les lit. Aujourd'hui, elle est réglée sur le serveur de **benplex**.

> **Sur la TV, dans l'appli Downloader : tape le code `2855295`**
>
> **Télécharger la dernière version :** [flexin-universel.apk](https://github.com/BenRlc18/flexin-apk/releases/latest/download/flexin-universel.apk) · [toutes les versions](https://github.com/BenRlc18/flexin-apk/releases)

---

## Sommaire

1. [Ce qu'il te faut](#1-ce-quil-te-faut)
2. [Installer Flexin](#2-installer-flexin)
3. [Se connecter ou créer un compte](#3-se-connecter-ou-créer-un-compte)
4. [Se servir de la télécommande](#4-se-servir-de-la-télécommande)
5. [Les écrans de l'appli](#5-les-écrans-de-lappli)
6. [La lecture vidéo](#6-la-lecture-vidéo)
7. [Comment ça marche](#7-comment-ça-marche)
8. [Le serveur Jellyfin](#8-le-serveur-jellyfin)
9. [Problèmes fréquents](#9-problèmes-fréquents)
10. [Versions](#10-versions)

---

## 1. Ce qu'il te faut

| | |
|---|---|
| **Un appareil Android TV** | une TV Android ou Google TV (TCL, Sony, Philips, Hisense Android…), un stick ou un boîtier (Chromecast avec Google TV, Xiaomi Mi TV Stick, Fire TV Stick, Nvidia Shield…). Android 6 au minimum. |
| **Une connexion internet** | le serveur est consulté par internet, chez toi comme ailleurs. |
| **Un compte sur le serveur** | celui que tu utilises déjà sur Jellyfin. Si tu n'en as pas, il te faut un **code d'invitation** pour en créer un (voir [partie 3](#3-se-connecter-ou-créer-un-compte)). |

Flexin ne marche pas sur les TV Samsung (Tizen), LG (webOS) ni sur les TV Hisense en VIDAA : ces systèmes n'installent pas d'applis Android. Pour ces TV, la solution la plus simple est un stick Android (environ 30 à 40 €).

---

## 2. Installer Flexin

Flexin n'est pas sur le Play Store. On l'installe à partir d'un fichier **APK**.

### Quel fichier choisir ?

| Fichier | Pour quoi |
|---|---|
| **flexin-universel.apk** | **Marche partout.** Prends celui-là si tu hésites. |
| flexin-tv-arm.apk / flexin-tv-arm64.apk | Versions plus légères (environ 4 Mo) pour TV et sticks |
| flexin-emulateur-x86_64.apk | Uniquement pour l'émulateur Android TV d'un PC |

### Méthode A : avec l'appli Downloader (la plus simple, sur la TV)

1. Sur la TV, installe **Downloader** depuis le Play Store (ou l'Appstore Amazon sur Fire TV) : [Downloader sur Google Play](https://play.google.com/store/apps/details?id=com.esaba.downloader).
2. Autorise Downloader à installer des applis :
   - **Google TV / Android TV** : Paramètres → Système → À propos → appuie 7 fois sur « Build Android TV OS » pour activer le mode développeur. Ensuite : Paramètres → Applis → Sécurité et restrictions → **Sources inconnues** → active **Downloader**.
   - **Fire TV** : Paramètres → Ma Fire TV → Options pour les développeurs → **Installer des applications inconnues** → active **Downloader**. Si le menu n'existe pas : Paramètres → Ma Fire TV → À propos → appuie 7 fois sur le nom de l'appareil.
3. Ouvre Downloader et tape simplement le code :
   ```
   2855295
   ```
   Ce code renvoie vers l'adresse complète, que tu peux aussi taper si le code ne passe pas :
   ```
   https://github.com/BenRlc18/flexin-apk/releases/latest/download/flexin-universel.apk
   ```
4. Le téléchargement se lance, puis Android propose **Installer** : accepte.
5. Flexin apparaît dans la liste de tes applis. Tu peux ensuite supprimer le fichier téléchargé, comme Downloader te le propose.

Le code et l'adresse renvoient **toujours vers la dernière version** : pour mettre Flexin à jour, refais simplement la même manip.

### Méthode B : avec une clé USB

1. Télécharge `flexin-universel.apk` sur ton ordinateur et copie-le sur une clé USB.
2. Branche la clé sur la TV et ouvre le fichier avec un gestionnaire de fichiers (par exemple « File Commander » ou « X-plore »).
3. Autorise ce gestionnaire à installer des applis quand Android le demande, puis installe.

### Méthode C : par ADB (pour les habitués)

```bash
adb connect ADRESSE_IP_DE_LA_TV
adb install -r flexin-universel.apk
```

### Méthode D : sur un PC, dans l'émulateur Android TV (pour tester)

1. Installe [Android Studio](https://developer.android.com/studio). La version stable suffit, pas besoin de créer de projet.
2. Sous Windows, active la virtualisation : tape « Activer ou désactiver des fonctionnalités Windows », coche **Plateforme de l'hyperviseur Windows**, puis redémarre. Si l'option reste grisée, active Intel VT-x ou AMD SVM dans le BIOS.
3. Dans Android Studio : **More Actions → Virtual Device Manager → +**, catégorie **TV**, choisis **Television (1080p)** et l'image **Android TV, API 34, x86_64**.
4. Lance l'émulateur et **glisse `flexin-emulateur-x86_64.apk` sur sa fenêtre**.
5. Au clavier : les **flèches** servent de télécommande, **Entrée** fait OK, **Échap** fait Retour.

---

## 3. Se connecter ou créer un compte

### Tu as déjà un compte

1. Ouvre Flexin.
2. Entre ton **nom d'utilisateur** et ton **mot de passe** Jellyfin. L'œil à droite du mot de passe permet de vérifier ce que tu as tapé.
3. Laisse **Rester connecté** coché pour ne plus avoir à te reconnecter, même après un redémarrage de la TV. Décoche-le sur une TV que d'autres utilisent.
4. **Se connecter**.

L'adresse du serveur de benplex est déjà réglée dans l'appli : tu n'as rien d'autre à taper.

### Tu veux utiliser ton propre serveur Jellyfin

Sur la page de connexion, choisis **Options avancées**, entre l'adresse de ton serveur (par exemple `jellyfin.mondomaine.fr` ou `192.168.1.20:8096`), puis **Utiliser ce serveur**. Flexin vérifie qu'un serveur Jellyfin répond bien à cette adresse. Le bouton **Serveur benplex** permet de revenir au serveur d'origine.

Sur un autre serveur, « Créer un compte » n'apparaît pas (les codes d'invitation ne servent que sur le serveur de benplex), et l'accueil n'a pas les rangées Tendances et Top 10, qui sont préparées par le serveur de benplex.

### Tu n'as pas de compte

Les comptes se créent **sur invitation** uniquement.

1. Demande un **code d'invitation** à Ben ou à Charles. Il ressemble à `FLX-7K2P-QM4D`, et il sert une seule fois pendant quelques jours.
2. Sur la page de connexion, choisis **Créer un compte**.
3. Entre le code, choisis ton nom d'utilisateur (3 à 20 caractères : lettres, chiffres, point ou tiret) et un mot de passe (6 caractères minimum), puis confirme le mot de passe.
4. **Créer mon compte** : tu es connecté directement.

Ton compte marche aussi sur le site et les autres applis Jellyfin du serveur, avec le même nom et le même mot de passe.

---

## 4. Se servir de la télécommande

| Touche | Ce qu'elle fait |
|---|---|
| **← → ↑ ↓** | se déplacer. L'élément sélectionné grossit et s'entoure de blanc. |
| **OK** (bouton central) | ouvrir, lancer, valider |
| **Retour** | revenir à l'écran précédent, fermer un menu |
| **Accueil** | quitter Flexin |

Sur l'accueil, dans le grand carrousel du haut :
- **← →** passent d'un film à l'autre ;
- **OK** ouvre la fiche du film ;
- **↓** descend vers les rangées ;
- **↑** remonte au menu.

---

## 5. Les écrans de l'appli

### Le menu du haut

**Accueil · Films · Séries · Animation · Ma liste · Recherche**, et ta pastille de profil à droite.

OK sur la pastille ouvre un menu :
- **Compte** : ton nom, le serveur utilisé, et le changement de mot de passe ;
- **Paramètres** : langue audio et sous-titres préférés, qualité de lecture (Originale, 1080p, 720p pour une connexion lente) ;
- **Déconnexion** : demande une confirmation avant de te déconnecter.

### L'accueil

De haut en bas :

1. **Le carrousel des tendances.** Les films dont tout le monde parle en ce moment (d'après [TMDB](https://www.themoviedb.org/), la base de films qu'utilise Jellyfin), **mais seulement ceux disponibles sur le serveur**. L'étiquette « TENDANCE N° 1, 2, 3… » donne leur rang. Le carrousel avance tout seul toutes les 10 secondes, avec le fond du film qui zoome doucement. La liste est mise à jour chaque matin.
2. **Continuer à regarder.** Ce que tu as commencé sans finir, avec une barre de progression, puis l'épisode suivant des séries que tu suis. OK reprend la lecture là où tu t'étais arrêté.
3. **Top 10 des films** et **Top 10 des séries.** Ce qui a été le plus regardé sur le serveur, par tout le monde, ces 30 derniers jours. Le grand chiffre donne le rang. Le classement est mis à jour chaque matin.
4. **Ajoutés récemment.** Les nouveautés, dans l'ordre : Films, Séries, Films d'animation, Anime, puis les autres bibliothèques.

Quand tu descends dans les rangées, le carrousel se réduit pour laisser la place. Le haut de l'écran affiche alors les infos de l'affiche sélectionnée : titre, année, note, durée, résumé.

### Films, Séries, Animation

Toute la bibliothèque en grille d'affiches :
- **Films** regroupe tous les films, ceux d'animation et les anime compris.
- **Séries** regroupe toutes les séries, dessins animés et anime compris.
- **Animation** rassemble tout ce qui est animé, films et séries.

En haut de la grille, deux menus :
- **Genre** : Action, Animation, Comédie, Horreur, Science-fiction… avec le nombre de titres pour chacun ;
- **Trier par** : Titre (A → Z), Date d'ajout, Sortie récente, Sortie ancienne, Note.

OK ouvre un menu, OK choisit, Retour le ferme sans rien changer. Tes choix sont gardés quand tu ouvres une fiche puis reviens.

### Ma liste

Tout ce que tu as ajouté avec le bouton **+ Ma liste** de la fiche d'un film ou d'une série. Ta liste est la même que les « Favoris » de Jellyfin.

### Recherche

Tape au moins deux lettres : les résultats s'affichent en affiches au fur et à mesure.

### La fiche d'un film ou d'une série

- Le fond du film en plein écran, avec son logo, ses infos et son résumé.
- Pour un film, l'**heure de fin** si tu le lances maintenant (« Fin à 22:47 »).
- **Lecture** ou **Reprendre** si tu l'as commencé, **Depuis le début**, et **Ma liste**.
- Pour une série : les **saisons**, puis leurs **épisodes**, avec ce que tu as déjà vu. Le bouton principal lance directement le bon épisode (« Reprendre S2 · É5 »).
- **Dans le même genre** : des titres proches, en bas de la fiche.

---

## 6. La lecture vidéo

- Pendant la lecture, **OK** ou **↓** affichent les commandes : pause, avance, recul et barre de progression. Le bouton **⚙ Réglages** permet de choisir la **langue audio** (et la vitesse), le bouton **CC** les **sous-titres**.
- Par défaut, Flexin choisit le **son en français** quand il existe.
- Ta position est enregistrée sur le serveur toutes les 10 secondes : tu reprends au même endroit, même depuis une autre appli Jellyfin ou un autre appareil.

### Lecture directe ou conversion ?

Flexin essaie toujours d'abord la **lecture directe** : le fichier est envoyé tel quel et c'est la TV qui le décode. C'est la meilleure qualité, et ça ne charge pas le serveur.
- **Si la TV ne sait pas lire le son** du fichier (DTS, TrueHD…), Flexin le décode lui-même : le son passe toujours.
- **Si la TV ne sait pas lire la vidéo**, Flexin demande au serveur de la **convertir à la volée**. Le serveur s'en charge avec sa carte graphique. La lecture démarre alors quelques secondes plus tard.

---

## 7. Comment ça marche

```mermaid
flowchart LR
    TV["📺 Flexin<br/>sur la TV"] -- "films, séries,<br/>lecture" --> JF["Serveur Jellyfin<br/>(benplex)"]
    TV -- "création de compte<br/>avec code" --> INS["Service d'inscription"]
    INS -- "crée le compte" --> JF
    NAS["Tâches du matin<br/>(8 h 30)"] -- "Tendances<br/>Top 10" --> JF
    TMDB["TMDB<br/>(tendances mondiales)"] --> NAS
```

- **Le serveur Jellyfin** contient les films et les séries, les comptes, ce que chacun a vu et les listes. Flexin lui pose toutes ses questions.
- **Chaque matin**, le serveur prépare trois listes que Flexin affiche sur l'accueil :
  - les films **en tendance** sur TMDB qui sont disponibles sur le serveur ;
  - le **Top 10 des films** et le **Top 10 des séries** les plus regardés sur le serveur ces 30 derniers jours.
- **Le service d'inscription** vérifie les codes d'invitation et crée les comptes. L'appli ne contient aucun mot de passe ni aucune clé d'accès au serveur.
- **Les images** (affiches, fonds, logos) viennent de Jellyfin, qui les récupère surtout sur TMDB.

---

## 8. Le serveur Jellyfin

[Jellyfin](https://jellyfin.org/) est un serveur multimédia **libre et gratuit** : tu le mets sur un ordinateur ou un NAS qui contient tes films et tes séries, et il les rend accessibles sur tous tes écrans, comme un Netflix perso.

Flexin est réglée par défaut sur le serveur de benplex, mais tu peux la brancher sur **ton propre serveur** avec **Options avancées** sur la page de connexion (voir la [partie 3](#3-se-connecter-ou-créer-un-compte)).

Pour monter ton serveur :

| Étape | Documentation officielle |
|---|---|
| Télécharger Jellyfin (Windows, macOS, Linux, Docker, NAS…) | [jellyfin.org/downloads/server](https://jellyfin.org/downloads/server) |
| L'installer pas à pas | [Guide d'installation](https://jellyfin.org/docs/general/installation/) |
| Bien nommer et ranger ses **films** | [Films](https://jellyfin.org/docs/general/server/media/movies/) |
| Bien nommer et ranger ses **séries** | [Séries](https://jellyfin.org/docs/general/server/media/shows/) |
| Y accéder depuis l'extérieur de chez soi | [Réseau et accès à distance](https://jellyfin.org/docs/general/post-install/networking/) |
| Utiliser la carte graphique pour convertir les vidéos | [Accélération matérielle](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) |

---

## 9. Problèmes fréquents

| Problème | Solution |
|---|---|
| **« INSTALL_FAILED_NO_MATCHING_ABIS »** à l'installation | Tu as pris un APK qui ne correspond pas à l'appareil. Prends **flexin-universel.apk**. |
| **Android refuse d'installer** (« installation bloquée ») | Autorise l'appli qui installe (Downloader ou le gestionnaire de fichiers) dans les **sources inconnues**. Voir la [partie 2](#2-installer-flexin). |
| **« Identifiants refusés »** | Vérifie ton nom d'utilisateur et ton mot de passe avec l'œil. Ce sont les mêmes que sur le site Jellyfin. |
| **« Le service d'inscription ne répond pas »** | Le service est momentanément indisponible : réessaie plus tard. |
| **« Code d'invitation invalide » / « déjà utilisé » / « expiré »** | Demande un nouveau code. Chaque code ne sert qu'une fois et seulement quelques jours. |
| **La vidéo saccade** | Ta connexion internet est sans doute trop lente pour le fichier d'origine (une 4K demande au moins 40 à 60 Mb/s). Choisis une qualité plus basse dans **Paramètres** (pastille de profil) : 1080p ou 720p. |
| **Pas de son** | Pendant la lecture, choisis une autre piste audio avec le bouton **⚙ Réglages**. |
| **L'ancien logo reste affiché dans le menu de la TV** après une mise à jour | C'est la TV qui garde l'ancienne image en mémoire. Redémarre-la, ou désinstalle puis réinstalle Flexin. |
| **Émulateur : « Windows Hypervisor Platform is not enabled »** | Active la **Plateforme de l'hyperviseur Windows** et redémarre (voir la [méthode D](#méthode-d--sur-un-pc-dans-lémulateur-android-tv-pour-tester)). |

---

## 10. Versions

Chaque version est publiée dans les [Releases](https://github.com/BenRlc18/flexin-apk/releases), avec la liste de ses nouveautés. Le lien `releases/latest/download/flexin-universel.apk` pointe toujours vers la plus récente.

Flexin est développé par Charles (rheyou) et Ben (benplex).
