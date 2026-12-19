<p align="center">
  <img src="logo.png" alt="Logo de Backup Express" width="128">
</p>

<h1 align="center">Backup Express</h1>

<p align="center">
  Ouvre, explore, extrait, modifie et crée les <b>sauvegardes de ta PS3</b>,<br>
  celles de l’Utilitaire de sauvegarde de la console (<code>PS3/EXPORT</code>).
</p>

<p align="center">
  <a href="https://github.com/INF3CONxR7/BACKUP_Express/releases/latest"><img src="https://img.shields.io/github/v/release/INF3CONxR7/BACKUP_Express?label=t%C3%A9l%C3%A9charger&color=FF5B23" alt="Télécharger"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6" alt="Windows 10 et 11">
  <a href="https://discord.gg/TbFYvqsh5z"><img src="https://img.shields.io/badge/Discord-rejoindre-5865F2?logo=discord&logoColor=white" alt="Serveur Discord"></a>
</p>

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Ce qu’il te faut](#ce-quil-te-faut)
- [Installation](#installation)
- [Ouvrir et extraire une sauvegarde](#ouvrir-et-extraire-une-sauvegarde)
- [Modifier une sauvegarde](#modifier-une-sauvegarde)
- [Créer une sauvegarde](#créer-une-sauvegarde)
- [Restaurer sur la PS3](#restaurer-sur-la-ps3)
- [Historique et paramètres](#historique-et-paramètres)
- [Raccourcis clavier](#raccourcis-clavier)
- [Mises à jour](#mises-à-jour)
- [Activité Discord](#activité-discord)
- [En cas de problème](#en-cas-de-problème)
- [Désinstaller](#désinstaller)
- [Crédits et licences](#crédits-et-licences)
- [Support](#support)
- [English](#english)

## Fonctionnalités

- **Tout voir** : l’inventaire complet d’une sauvegarde (fichiers, dossiers, tailles, droits), avec une recherche et un
  filtre Tout / Standard / Protégé, et sa fiche (date, Backup ID, taille, fichiers `.dat`).

- **Extraire** toute la sauvegarde, ou seulement ce que tu coches, en gardant les dossiers de la PS3 (`dev_hdd0`,
  `dev_flash2`…).

- **Modifier** une sauvegarde existante : ajouter des fichiers, en retirer, retirer tout le contenu protégé. Avant chaque
  changement, les fichiers concernés sont copiés à l’abri : en cas d’erreur, ta sauvegarde est remise telle quelle.

- **Créer** une sauvegarde de zéro, que ta PS3 pourra restaurer, découpée en fichiers de moins de 4 Go pour les clés USB
  en FAT32.

- **Vérifier l’intégrité** : l’empreinte de chaque fichier `.dat` est recalculée et comparée.

- **Historique** des sauvegardes ouvertes, extraites ou créées, pour les rouvrir d’un clic.

- **Interface en trois langues** : français, anglais et espagnol ; thème **Clair**, **Sombre** ou **Système** (qui suit
  Windows).

- **Tes identifiants restent chez toi** : l’OpenPSID et l’IDP de ta console sont montrés masqués, gardés chiffrés sur ton
  PC (sauf si tu coupes ce réglage), et jamais envoyés.

- **Mises à jour signées**, recherchées au démarrage et installées quand tu le demandes.

- **Au clavier aussi** : Entrée lance l’action principale de l’écran, Échap revient en arrière, Tab passe d’un contrôle
  à l’autre, entouré d’un contour bleu. Les lecteurs d’écran, comme le Narrateur de Windows, reçoivent le nom des
  boutons et des champs, et les annonces importantes.

## Aperçu

<p align="center">
  <img src="Aper%C3%A7u/apercu-accueil.png" alt="Accueil : glisse ta sauvegarde" width="49%">
  <img src="Aper%C3%A7u/apercu-contenu.png" alt="Contenu d’une sauvegarde : inventaire et fiche" width="49%">
  <img src="Aper%C3%A7u/apercu-termine.png" alt="Extraction terminée : bon de sortie et journal" width="49%">
  <img src="Aper%C3%A7u/apercu-creer.png" alt="Création d’une sauvegarde, avec les fichiers qui seront créés" width="49%">
</p>

<p align="center"><i>Captures faites avec une sauvegarde d’exemple.</i></p>

## Ce qu’il te faut

Les sauvegardes de la PS3 sont chiffrées. **Backup Express ne contient et ne fournit aucune clé** : c’est à toi de donner
les tiennes, dans **Paramètres › Clés et identité**.

| Élément | Obligatoire ? | À quoi il sert |
|---|---|---|
| Fichier `keys.conf` | Oui | Contient la clé (`sc`, révision 3) sans laquelle aucune sauvegarde ne peut être lue ni créée. Backup Express le cherche aussi tout seul : dans son dossier, dans celui de la variable `PS3_KEYS_PATH`, puis dans `%USERPROFILE%\.ps3`. |
| OpenPSID de ta console | Pour créer une sauvegarde | Il dit de quelle PS3 vient la sauvegarde. Backup Express sait le lire dans une sauvegarde faite par ta console, ou dans un fichier `psid.bin`. |
| IDP de ta console (`idp.bin`) | Pour le contenu protégé | Le contenu protégé (jeux du PSN, certaines sauvegardes de jeux) est chiffré pour ta console seulement. Sans l’IDP, tout le reste s’ouvre quand même. |

L’OpenPSID et l’IDP identifient ta console : ne les donne à personne, et ne les montre pas dans une capture d’écran.

## Installation

1. Ouvre la [dernière version](../../releases/latest) et télécharge **`BackupExpress-win-x64.zip`**. L’autre fichier de la
   version, `BackupExpress-win-x64.zip.sig`, sert au programme de mise à jour : inutile de le télécharger. Les archives
   **Source code**, que GitHub ajoute à chaque version, ne contiennent que cette page.

2. Extrais l’archive à l’endroit de ton choix, par exemple dans Documents ou sur le Bureau : tu obtiens le dossier
   **`BackupExpress-win-x64`**. Garde-le tel quel, avec son sous-dossier `Update`, sans renommer ses fichiers : `Update`
   contient le programme de mise à jour, qui installe les nouvelles versions.

   ```
   BackupExpress-win-x64\
   ├─ Backup Express.exe              l’application
   ├─ LICENSE                         licence de Backup Express
   └─ Update\
      └─ Backup Express Update.exe    programme de mise à jour
   ```

3. Lance **`Backup Express.exe`** depuis ce dossier. L’application s’ouvre en français : pour changer de langue, clique
   sur la roue dentée en haut à droite (**Paramètres**), puis sur **Général** ; choisis ta langue dans la liste
   **Langue** et clique sur **Enregistrer**.

Il faut un PC sous **Windows 10 ou 11 (64 bits)**. Rien d’autre à installer : le runtime .NET est inclus dans les
exécutables. Aucun droit d’administrateur n’est nécessaire, sauf pour installer une mise à jour si l’application est
rangée dans un dossier protégé comme `C:\Program Files`.

> **Windows SmartScreen** : les exécutables ne sont pas signés Authenticode, Windows peut donc afficher « Windows a
> protégé votre ordinateur ». Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Ouvrir et extraire une sauvegarde

1. **Sauvegarde** : sur la PS3, l’Utilitaire de sauvegarde crée un dossier daté dans `PS3/EXPORT/` (par exemple
   `201412242359`). Glisse ce dossier sur la fenêtre, ou clique sur **Choisir un dossier** (Ctrl + O). Il contient
   `archive.dat` et `archive_00.dat`.

2. **Contenu** : parcours l’inventaire, cherche un fichier, coche ce qui t’intéresse. À droite, la fiche résume la
   sauvegarde ; **Vérifier l’intégrité** contrôle chaque fichier `.dat`.

3. **Extraction** : clique sur **Tout extraire** ou sur **Extraire la sélection**, choisis le dossier de destination et
   les options, puis **Lancer l’extraction**. L’avancement s’affiche, et tu peux annuler.

L’écran suivant, le **bon de sortie**, dit ce qui a été extrait et où, avec le journal. Le tampon **VÉRIFIÉ** n’apparaît
que si les données ont vraiment été contrôlées. Ta sauvegarde n’est jamais modifiée par une extraction.

## Modifier une sauvegarde

Travaille de préférence sur une **copie** de ta sauvegarde, et garde l’original : c’est la règle d’or, même si Backup
Express protège chaque changement.

- **Ajouter des fichiers** : choisis un dossier qui reproduit la PS3 (`dev_hdd0`, `dev_flash2`…) ; son contenu est ajouté
  à la sauvegarde.

- **Retirer** : coche les éléments à enlever. Comme avec ps3xport, ils disparaissent de l’inventaire, mais leurs données
  restent dans les fichiers `.dat`, dont la taille ne change pas. **Annuler** les remet juste après, tant que la sauvegarde
  reste ouverte.

- **Retirer le protégé** : la sauvegarde ne dit plus qu’elle contient du contenu protégé ; la PS3 ne restaure alors que le
  contenu standard, sans avertir que l’autre vient d’une autre console. Les fichiers `archive2` restent dans le dossier ; un
  nouveau contenu protégé, ajouté ensuite, les remplace.

- **Extraire l’OpenPSID** : l’enregistre dans un fichier `psid.bin`.

## Créer une sauvegarde

1. Sur l’accueil, clique sur **Créer une sauvegarde**.

2. Donne un nom au dossier (majuscules et chiffres, ou **Date du jour** comme le fait la console), puis choisis le
   **contenu standard** : un dossier de ton PC qui reproduit la PS3 (`dev_hdd0`, `dev_flash2`…), par exemple celui d’une
   extraction. Le **contenu protégé** est facultatif et demande l’IDP.

3. Donne l’**OpenPSID** de ta console : depuis une de tes sauvegardes, depuis un fichier `psid.bin`, ou à la main
   (32 caractères).

4. À droite, **Ce qui sera créé** montre les fichiers et leur taille. Clique sur **Créer la sauvegarde**.

## Restaurer sur la PS3

> **Attention** : en restaurant une sauvegarde, la PS3 remplace le contenu de son disque dur par celui de la sauvegarde.
> Fais d’abord une sauvegarde complète de ta console, et garde-la en lieu sûr.

1. Copie le dossier de la sauvegarde dans `PS3/EXPORT/`, à la racine d’une clé USB formatée en **FAT32** (la PS3 ne lit
   pas les clés en NTFS ni en exFAT).

2. Branche la clé sur la console, puis ouvre **Paramètres › Paramètres système › Utilitaire de sauvegarde › Restaurer**.

3. Choisis la sauvegarde et suis les indications de la console. Elle prévient si la sauvegarde vient d’une autre PS3.

## Historique et paramètres

- **Dernières sauvegardes**, sur l’accueil, et la page **Historique** (l’horloge, en haut à droite) listent les
  sauvegardes ouvertes, extraites ou créées. La page a aussi une recherche et un filtre. **Rouvrir** y revient d’un clic.
  Retirer une ligne ou effacer l’historique ne supprime jamais une sauvegarde.

- La page **Paramètres** (la roue dentée) compte six sections : Général, Clés et identité, Extraction, Création,
  Historique et Mises à jour. Un changement s’applique dès que tu cliques sur **Enregistrer**, sans redémarrer.

- La carte **À propos** (l’encadré de la version, en bas du menu des paramètres) montre la version, l’auteur et ce que
  fait Backup Express, avec un bouton vers la page GitHub de l’auteur et un autre vers le serveur Discord.

## Raccourcis clavier

| Touche | Action |
|---|---|
| `Ctrl+O` | Choisir une sauvegarde, depuis n’importe quel écran (sauf pendant un travail ou quand une carte est ouverte). |
| `Ctrl+F` | Cherche dans le contenu d’une sauvegarde ou dans l’historique ; `Échap` efface la recherche. |
| `Entrée` | Action principale de l’écran. Sur un bouton, appuie sur ce bouton. |
| `Échap` | Revient à l’écran d’avant ; jamais pendant un travail. Sur le contenu d’une sauvegarde, vide seulement la recherche : l’étape **Sauvegarde**, en haut, ramène à l’accueil. Dans une carte (question, mise à jour…), la ferme sans rien faire. |
| `Tab` / `Maj+Tab` | Passe au contrôle suivant / précédent, entouré d’un contour bleu. |
| Flèches | Passent d’un choix à l’autre : lignes, options, sections des paramètres. |
| `Espace` | Appuie sur le bouton, coche la case, allume ou éteint l’interrupteur, ouvre une liste. |
| `Ctrl+A` | Dans l’inventaire d’une sauvegarde, coche tout ce qui est affiché. |
| `Suppr` | Retire la ligne choisie de l’historique (jamais la sauvegarde). |

## Mises à jour

- Au démarrage (réglage **Vérifier au démarrage**, activé par défaut) ou avec **Vérifier maintenant**, dans Paramètres ›
  Mises à jour, Backup Express regarde sur GitHub si une nouvelle version est publiée. Le canal **Stable** (par défaut) ne
  propose que les versions finales ; le canal **Bêta** propose aussi les préversions.

- Si une nouvelle version est trouvée, **« Mise à jour X.Y.Z disponible »** apparaît en haut à droite. Un clic, puis
  **Installer maintenant** : Backup Express se ferme, le programme de mise à jour télécharge la version, l’installe en
  gardant une copie pour revenir en arrière en cas d’erreur, puis relance l’application.

- Chaque version est **signée** : une version dont la signature est absente ou invalide est refusée.

## Activité Discord

Quand l’application Discord est ouverte sur le PC, Backup Express peut montrer sur ton profil Discord l’écran ouvert
(« Explore une sauvegarde »…) et le nombre de sauvegardes traitées, avec un chronomètre et un bouton **Rejoindre le serveur
Discord**, visible par les autres. Le nom d’une sauvegarde, un chemin, un Backup ID, un OpenPSID ou un IDP n’y
apparaissent **jamais**.

Pour la cacher : **Paramètres › Général › Afficher mon activité sur Discord**, puis **Enregistrer**. Sans Discord, Backup
Express fonctionne normalement.

## En cas de problème

| Problème | Solution |
|---|---|
| Backup Express ne trouve pas les clés | Indique ton fichier `keys.conf` dans Paramètres › Clés et identité. Il doit contenir une clé de type `sc`, révision 3. |
| Le dossier est refusé | Choisis le dossier daté lui-même, celui qui contient `archive.dat`. `EXPORT`, `PS3` ou la clé USB conviennent aussi, s’ils ne contiennent qu’une seule sauvegarde. |
| Le contenu protégé reste fermé | Il faut l’IDP de **la console qui a fait la sauvegarde** : charge son `idp.bin` dans Paramètres › Clés et identité. Le contenu standard, lui, s’ouvre sans IDP. |
| La vérification signale un fichier abîmé | Recopie la sauvegarde depuis la clé USB ou la console, puis réessaie : une copie interrompue est la cause la plus courante. |
| « Vérification incomplète » | Un fichier `.dat` n’a pas pu être lu : il est ouvert dans un autre programme, ou encore en cours de copie. Rien ne dit que la sauvegarde est abîmée : ferme l’autre programme ou attends la fin de la copie, puis vérifie de nouveau. Si c’est le disque qui n’arrive plus à le lire, copie la sauvegarde ailleurs, puis vérifie la copie. |
| « Cette sauvegarde est en cours de modification (ou de lecture) dans une autre fenêtre de Backup Express » | Backup Express est ouvert deux fois sur la même sauvegarde, ou un autre programme tient ses fichiers. Attends la fin, ou ferme l’autre programme, puis réessaie : rien n’est modifié pendant une lecture, ni lu pendant une modification. |
| « Une modification de cette sauvegarde n’est pas terminée » | Une modification a été coupée (clé USB retirée, PC éteint) ou un autre programme tient un fichier. Rebranche la clé, ferme l’autre programme, puis rouvre la sauvegarde : Backup Express remet les fichiers d’origine, gardés dans des fichiers `.bak` du même dossier. N’y touche pas. |
| « Le disque de destination est plein » | Libère de la place, ou choisis un autre emplacement. |
| La PS3 ne voit pas la sauvegarde | Vérifie que la clé USB est en FAT32 et que le dossier est bien dans `PS3/EXPORT/`, à la racine. |
| « Le programme de mise à jour (« Backup Express Update.exe ») est introuvable dans le dossier « Update » de l’application » | Remets le dossier `Update`, avec `Backup Express Update.exe`, à côté de `Backup Express.exe`, ou retélécharge la dernière version et extrais tout le dossier. |
| « Une mise à jour de Backup Express est en cours d’installation » au lancement | Attends la fin : l’application se relance toute seule. Si la fenêtre de mise à jour affiche une erreur, ferme-la, puis relance l’application. |
| Ton activité n’apparaît pas sur Discord | L’application Discord doit être ouverte sur le même PC et autoriser le partage de ton activité (dans ses paramètres de confidentialité). Vérifie aussi **Afficher mon activité sur Discord** (Paramètres › Général). |

Une question ? Rejoins le [serveur Discord](https://discord.gg/TbFYvqsh5z). N’y envoie jamais ton `keys.conf`, ton IDP ni
ton OpenPSID.

## Désinstaller

Supprime le dossier de l’application. Elle garde aussi, pour ton compte Windows :

| Emplacement | Contenu |
|---|---|
| `HKEY_CURRENT_USER\Software\BackupExpress` | Réglages, et tes identifiants chiffrés (sauf si tu as coupé **Garder les identifiants sur ce PC**, dans Paramètres › Clés et identité). |
| `%LocalAppData%\Backup Express` | Historique des sauvegardes et journal des mises à jour. |
| `%TEMP%\BackupExpress` | Fichiers de travail des mises à jour. |
| `Documents\Backup Express` (dossier d’origine) | Ce que tu as extrait, et le journal des opérations. |

Tu peux supprimer cette clé du Registre Windows et les trois dossiers ; regarde d’abord dans le dernier ce que tu veux
garder. Tes sauvegardes restent là où elles sont.

## Crédits et licences

- **Backup Express** : © 2026 INF3C7ONxR7. Tous droits réservés.

- **Moteur** : adapté en C# de [ps3xport](https://github.com/kakaroto/ps3xport), © 2015 Kakaroto, avec l’accord de ses
  auteurs : Kakaroto, et Sven Peter et Segher Boessenkool pour quelques fonctions. Merci à eux : sans leur travail, Backup
  Express n’existerait pas.

- **Polices** [Space Grotesk](https://github.com/floriankarsten/space-grotesk) et
  [IBM Plex Mono](https://github.com/IBM/plex) (SIL Open Font License 1.1) ; **icônes**
  [Lucide](https://github.com/lucide-icons/lucide) (ISC, et MIT pour celles issues de Feather).

- **Logos de GitHub et de Discord** (boutons de la carte « À propos ») : marques de GitHub, Inc. et de Discord Inc.
  Backup Express n’est ni affilié à GitHub ni à Discord, ni soutenu par eux.

Projet non officiel, sans lien avec Sony Interactive Entertainment. PlayStation et PS3 sont des marques de Sony
Interactive Entertainment. Utilise Backup Express avec tes propres sauvegardes.

## Support

- Discord : [discord.gg/TbFYvqsh5z](https://discord.gg/TbFYvqsh5z)

Développé par **INF3C7ONxR7**.

---

## English

**Backup Express** opens, browses, extracts, edits, and creates **PS3 backups**: the ones made by the console’s Backup
Utility (`PS3/EXPORT`). The interface is available in French, English, and Spanish. It opens in French: click the gear icon
at the top right (**Paramètres**), then **Général**, pick **English** in the **Langue** list, and click **Enregistrer**.
The interface switches to English right away, without restarting.

**Requirements**: Windows 10 or 11 (64-bit) PC, nothing else to install (the .NET runtime is included). No administrator
rights are needed, except to install an update when the app is in a protected folder such as `C:\Program Files`.

**What you need**: PS3 backups are encrypted, and **Backup Express contains and provides no keys**. You supply your own in
Settings › Keys and identity: a `keys.conf` file with the `sc` key, revision 3 (required); your console’s OpenPSID, to
create backups (the app can read it from a backup made by your console, or from a `psid.bin` file); and your console’s IDP
(`idp.bin`), for protected content only. The OpenPSID and the IDP identify your console: never share them.

**Features**: full inventory of a backup (files, folders, sizes, permissions), with search and a standard/protected filter
· extract everything or only what you select, keeping the PS3 folder structure · add files, remove files, or remove all
protected content, with a safety copy restored if anything goes wrong · create a backup from scratch, split into files
under 4 GB for FAT32 drives · integrity check of every `.dat` file · history · light, dark, or system theme · signed
updates, checked at startup and installed when you ask · keyboard shortcuts with a blue focus outline, and names and
announcements for screen readers such as Windows Narrator.

**Install**: download **`BackupExpress-win-x64.zip`** from the [latest release](../../releases/latest). You don’t need the
other files: the `.sig` file is used by the updater, and the Source code archives that GitHub adds to every release only
contain this page. Extract the zip wherever you like to get the **`BackupExpress-win-x64`** folder, keep it as is with its
`Update` subfolder, and run **`Backup Express.exe`**. The executables are not Authenticode-signed, so Windows SmartScreen
may show “Windows protected your PC”: click **More info**, then **Run anyway**.

**Extract a backup**: drop the dated folder that the PS3 creates in `PS3/EXPORT/` (for example `201412242359`) on the
window, or choose it with Ctrl + O. Browse its content, then extract everything or only the files you checked. Your backup
is never changed by an extraction. The **verified** stamp only appears if the data was actually checked.

**Edit a backup**: work on a copy and keep the original. Removed files disappear from the inventory, but as with ps3xport
their data stays in the `.dat` files, whose size doesn’t change. **Undo** puts them back right afterwards, as long as the
backup stays open. Removing the protected content leaves the `archive2` files in the folder; protected content added later
replaces them.

**Create a backup**: choose a folder name (uppercase letters and digits, or today’s date), a content folder that mirrors
the PS3 (`dev_hdd0`, `dev_flash2`…), an optional protected content folder, and your console’s OpenPSID. The app shows the
files it will create before you start.

**Restore on the PS3**: restoring replaces the content of the console’s hard drive with the backup’s, so **make a full
backup of your console first**. Copy the backup folder to `PS3/EXPORT/` on a **FAT32** USB drive, plug it into the console,
and open **Settings › System Settings › Backup Utility › Restore**.

**Updates**: the app checks GitHub at startup or when you ask, in Settings › Updates. The **Stable** channel (the default)
offers only final releases; **Beta** also offers pre-releases. The updater downloads and installs the new version, keeping
a copy to roll back if anything goes wrong, then restarts the app. A release whose signature is missing or invalid is
refused.

**Discord activity**: with the Discord app open on the PC, your Discord profile can show the current screen and the number
of backups processed, with a timer and a **Join the Discord server** button that others can see, but never a backup name,
path, Backup ID, OpenPSID, or IDP. To hide it: Settings › General › **Show my activity on Discord**, then **Save**.

**Uninstall**: delete the app folder. Settings are in the registry key `HKEY_CURRENT_USER\Software\BackupExpress` (along
with your console’s identifiers, encrypted, unless you turned off **Keep the identifiers on this PC**), the history and the
update log in `%LocalAppData%\Backup Express`, the update working files in `%TEMP%\BackupExpress`, what you extracted in the
folder you chose (`Documents\Backup Express` by default), and the operation log in `Documents\Backup Express\Journal` (by
default).

**Credits and licenses**: Backup Express: © 2026 INF3C7ONxR7. All rights reserved. The engine is adapted in C# from
[ps3xport](https://github.com/kakaroto/ps3xport), © 2015 Kakaroto, with the permission of its authors: Kakaroto, and Sven
Peter and Segher Boessenkool for some functions. Other components: the
[Space Grotesk](https://github.com/floriankarsten/space-grotesk) and [IBM Plex Mono](https://github.com/IBM/plex) fonts
(SIL Open Font License 1.1); [Lucide](https://github.com/lucide-icons/lucide) icons (ISC, and MIT for those derived from
Feather); GitHub and Discord logos (trademarks of GitHub, Inc. and Discord Inc.). Unofficial project, not affiliated with
Sony Interactive Entertainment. PlayStation and PS3 are trademarks of Sony Interactive Entertainment. Use Backup Express
with your own backups.

**Support**: [Discord](https://discord.gg/TbFYvqsh5z) · Developed by **INF3C7ONxR7**.
