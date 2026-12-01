# Une petite page pour proposer une sortie

Mini-application web d'une seule page, écrite en HTML, CSS et JavaScript, sans aucune dépendance. Elle propose une sortie détendue (café, balade, goûter), avec un ton léger, un peu drôle et une touche de nostalgie. Le thème central : des fleurs qui éclosent au toucher.

Tout tient dans un seul fichier : `sortie-mikaela.html`. Il fonctionne sur téléphone et sur ordinateur.

---

## Le parcours en trois écrans

1. **Accroche.** Un mot d'accueil et une phrase douce.
2. **Les fleurs.** On touche le jardin pour faire éclore des fleurs. Après 5 fleurs, un clin d'œil apparaît et le bouton « Et du coup ? » se débloque.
3. **La proposition.** Deux choix :
   - *« Carrément, on regarde quand »* : un champ optionnel pour écrire ses disponibilités, puis un bouton qui copie le message et ouvre ta page Snapchat ou Instagram.
   - *« Hmm, laisse-moi réfléchir… »* : une réponse drôle, sans pression. Le bouton ne s'enfuit pas.

Le jour de l'anniversaire, la page ajoute automatiquement « Et joyeux anniversaire ! 🎂 ».

---

## Personnaliser : tout est dans `CONFIG`

Ouvre le fichier dans un éditeur de texte et cherche `const CONFIG` dans la balise `<script>`.

| Réglage | Rôle |
|---|---|
| `prenom` | Prénom affiché sur la page. |
| `anniversaire` | Jour et mois. Ce jour-là, la page affiche le mode anniversaire. |
| `styleParDefaut` | Style visuel de départ (voir plus bas). |
| `afficherChoixStyle` | `true` : barre pour comparer les styles. `false` : barre cachée (à mettre avant l'envoi). |
| `canal` | Où arrive la réponse : `"snap"`, `"instagram"`, `"partage"`, `"whatsapp"` ou `"sms"`. |
| `pseudoSnap` / `pseudoInstagram` | Ton pseudo, sans le `@`. |
| `numero` | Seulement pour WhatsApp ou SMS : format international sans `+` ni espaces. |
| `message` | Texte du message envoyé. `{dispo}` est remplacé par ce qu'elle écrit. |
| `musique`, `musiqueVolume`, `musiqueTempo` | Musique d'ambiance : activée ou non, volume (0 à 1), lenteur. |
| `fleursPourContinuer`, `fleursMax` | Nombre de fleurs pour débloquer la suite, et maximum à l'écran. |

Les textes visibles (titres, phrases, boutons) sont directement dans le HTML. Cherche les commentaires `✏️`.

### Ajouter un détail privé

Ajoute une phrase dans un des paragraphes `<p class="texte">` de l'écran voulu. Garde 1 à 2 phrases courtes par écran pour que la lecture reste légère.

---

## Les styles

Six styles, qui ne changent que des variables CSS :

- **Souvenir** : mélange Polaroïd et Aquarelle (taches de couleur, cadre photo, écriture manuscrite). C'est le style par défaut.
- **Terracotta** : crème chaud, terracotta, serif sobre.
- **Jardin** : sauge et pastels.
- **Aquarelle** : taches de rose, bleu et pêche.
- **Polaroïd** : vieux papier, cadre photo penché, écriture manuscrite.
- **Nuit** : sombre et chaleureux.
- **Soleil** : jaune, corail et vert, titres en gras.

Pour comparer, mets `afficherChoixStyle: true` : une barre apparaît en bas de l'écran. Pour créer un style, copie un bloc `[data-theme="..."]` dans le CSS, change les valeurs, puis ajoute son nom dans la liste `STYLES` du script.

On peut aussi forcer un style via l'adresse : `index.html?style=nuit`.

---

## La musique

Une petite pièce composée pour la page, « Premier matin », jouée directement par le navigateur (Web Audio). Elle ne demande ni fichier audio ni connexion.

- Elle démarre au premier clic sur « Je t'écoute » (les navigateurs interdisent le son avant un geste de l'utilisateur).
- Le bouton ♪ en haut à droite la coupe ou la relance.
- Sur iPhone, le mode silencieux peut couper le son.
- Mets `musique: false` pour la retirer entièrement.

---

## Le mode anniversaire

- Il s'active tout seul le jour et le mois définis dans `anniversaire`, selon la date du téléphone de la personne.
- Pour le prévisualiser : ajoute `?anniv=1` à l'adresse (par exemple `https://ton-site/?anniv=1`). Ne mets pas cette option dans le lien que tu envoies.
- Un lien envoyé avant la date affiche la version normale.

---

## L'envoi de la réponse

Snapchat et Instagram n'acceptent pas de texte pré-rempli depuis un lien. Quand la personne clique sur « Envoyer un petit message », la page :

1. copie le message dans le presse-papiers ;
2. ouvre ta page (Snapchat : `snapchat.com/add/<pseudo>`, Instagram : `ig.me/m/<pseudo>`).

Il ne lui reste qu'à coller. Si aucun pseudo n'est renseigné, le bouton ouvre le menu « Partager » du téléphone ou copie simplement le message.

---

## Mise en ligne

La page est un simple fichier statique, donc n'importe quel hébergeur de sites statiques convient.

1. Renomme le fichier en `index.html`.
2. Publie-le, par exemple sur :
   - **Cloudflare Pages** (compte gratuit, envoi direct du dossier) ;
   - **GitHub Pages** (dépôt GitHub, gratuit pour un site statique) ;
   - **Netlify** (attention : un site déposé sans compte est supprimé s'il n'est pas « réclamé » ; crée un compte gratuit et réclame-le tout de suite).
3. Ouvre le lien obtenu **sur ton téléphone** et vérifie le style, la musique et le bouton d'envoi.
4. Envoie le lien sans `?anniv=1`.

Garde toujours une copie du fichier chez toi : aucun hébergeur ne garantit de conserver un site indéfiniment.

---

## Liste de contrôle avant l'envoi

- [ ] `afficherChoixStyle: false`
- [ ] `styleParDefaut` choisi
- [ ] `prenom` et `anniversaire` corrects
- [ ] `canal` et pseudo renseignés
- [ ] Lien testé sur téléphone (style, musique, envoi)
- [ ] Version anniversaire testée avec `?anniv=1`
- [ ] Lien envoyé **sans** `?anniv=1`
- [ ] Une copie du fichier est sauvegardée

---

## Notes techniques

- Aucune bibliothèque, aucun framework, aucun appel réseau (hors liens ouverts au clic).
- Animations en CSS (transformations uniquement) : fluides sur mobile. Elles sont réduites si le téléphone demande « réduire les animations ».
- Le fond est une couche fixe, sans jonction visible au défilement.
- Compatible avec les navigateurs récents (Chrome, Safari, Firefox, Edge).
- Le code est commenté en français pour faciliter les modifications.
