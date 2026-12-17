# Potager Maudit

Un petit jeu de ferme un peu effrayant, jouable dans le navigateur, sur ordinateur comme sur téléphone.

Tu cultives des légumes **et des zombies** dans ton potager. Les légumes rapportent des pièces et de l'expérience, les zombies rejoignent ta horde. Un zombie qui pousse à côté de légumes mûrs peut **muter** et prendre leur force. Avec ta horde, tu pars envahir les fermes et les villages des alentours.

## Jouer

Tout le jeu tient dans un seul fichier : `index.html`.

- **Sur ton ordinateur** : télécharge `index.html` et ouvre-le dans ton navigateur.
- **En ligne avec GitHub Pages** : dans le dépôt, va dans *Settings → Pages*, choisis la branche `main` et le dossier `/ (root)`, puis enregistre. Le jeu sera disponible quelques minutes plus tard à l'adresse `https://matgeb9.github.io/Potager_Maudit/`.

### L'installer comme une appli

Le jeu a sa propre icône (un zombie qui sort du potager sous la lune).
- **iPhone** : ouvre le lien dans Safari, touche **Partager** puis **Sur l'écran d'accueil**. Le jeu s'ouvre ensuite en plein écran.
- **Mac** : dans Safari (macOS Sonoma ou plus récent), menu **Fichier → Ajouter au Dock**.

L'appli installée garde sa propre partie, séparée de celle du navigateur : utilise **Enregistrer dans un fichier** / **Ouvrir un fichier** pour la déplacer.

## Sauvegarde

- La partie est enregistrée automatiquement dans le navigateur. Dans l'artefact sur claude.ai, elle est aussi synchronisée avec ton compte Claude.
- Pour jouer sur plusieurs appareils (Mac et iPhone par exemple), va dans **Plus → Sauvegarde** :
  - **Enregistrer dans un fichier** crée un fichier `potager-maudit-AAAA-MM-JJ.json`. Range-le dans iCloud Drive (sur iPhone : *Enregistrer dans Fichiers*).
  - **Ouvrir un fichier** recharge ce fichier sur l'autre appareil, après confirmation. Sur ordinateur, tu peux aussi glisser le fichier sur la fenêtre du jeu.
- Une pastille orange sur **Plus** rappelle d'enregistrer un fichier quand la partie n'est pas synchronisée et que le dernier fichier date de plus d'une semaine.
- Le code de sauvegarde à copier-coller reste disponible.

## Ce qu'on trouve dans le jeu

### Au potager
- **Un potager qui s'agrandit jusqu'à 16 × 16** et un caveau jusqu'à 28 places.
- **Missions** : une grande mission qui raconte la progression, et deux missions du moment, avec pièces, cerveaux et expérience à la clé.
- **Feu follet doré** : il passe de temps en temps au-dessus du potager. Attrape-le pour des pièces, un cerveau ou une « pousse éclair ».
- **Bonus quotidien en série** : il grossit chaque jour de suite, le 7ᵉ jour rapporte 3 cerveaux.
- Les zombies récoltés sortent de terre et rentrent au caveau à pied, et une partie de ta horde se promène dans le potager.

### En invasion
- **13 espèces de zombies**, chacune avec son talent : le rôdeur se relève, la fermière galvanise ses voisins, le sprinteur esquive les tirs, le costaud repousse, le croqueur se soigne en mordant, la momie ralentit, le bûcheron frappe deux ennemis, le chevalier encaisse, la sorcière lance des potions de loin, le ballonné explose en tombant, le jardinier soigne la horde, le mastodonte piétine tout autour de lui et le roi des morts relève un zombie tombé.
- **12 invasions**, de la ferme Dupuis au QG des chasseurs de zombies, en passant par le repaire des pirates (un navire à quai, des matelots, des flibustiers et le capitaine Sardine), la boulangerie, la caserne des pompiers, l'hôpital de campagne et le laboratoire du savant. Les nouveaux défenseurs lancent des baguettes, arrosent au jet d'eau, soignent leurs alliés ou tirent au pistolet à rayons.
- **Hurlement** : une jauge se remplit pendant le combat ; déclenchée, elle rend ta horde plus forte et plus rapide pendant quelques secondes.
- **Étoiles** : 3 étoiles si personne ne tombe, et un bonus de cerveaux la première fois.
- La liste des invasions montre les défenseurs et la difficulté estimée face à ta horde, et le combat peut passer en vitesse ×2.

### Graphismes et sons
- **Des décors pour chaque invasion** : ferme et meules de foin, village fleuri, place aux platanes, rue pavée avec réverbères, forêt et feu de camp, château, plage avec palmiers et coffre au trésor, ville éclairée, laboratoire et ses bobines électriques, camp militaire et ses projecteurs ; ciel de crépuscule et bâtiments plus grands.
- **Un potager plus vivant** : ciel de crépuscule, guirlandes lumineuses sur la clôture, citrouilles sculptées qui brillent, petites îles flottantes avec une maison et un moulin.
- Nuit plus vivante : nuages qui passent devant la lune, étoiles filantes, mer de brume sous l'île, champignons lumineux, lucioles, halo de la lanterne.
- Sol texturé, ombres sous les objets, plantations et labours qui « poussent » à l'écran.
- Pièces, cerveaux et expérience qui volent vers les compteurs, confettis aux passages de niveau et aux victoires.
- Effets de combat : impacts, poussière, secousses, défenseurs qui prennent la fuite.
- Petits sons synthétisés (aucun fichier à charger), désactivables dans **Plus → Options**.

Les anciennes sauvegardes se chargent telles quelles.
