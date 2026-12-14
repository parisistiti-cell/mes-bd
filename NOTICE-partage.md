# Module « Partager » pour les BD

## Installation
1. Déposez `partage-bd.js` à la **racine du site** (à côté de `vues.js`).
2. Dans chaque BD, ajoutez avant `</body>` :

```html
<script src="/partage-bd.js" defer></script>
```

Le bouton se place à droite du bouton Chat. Sans Chat, il va dans la barre du haut ; sans barre, il flotte en haut à droite.
Si vos BD sont produites par un générateur, ajoutez la ligne dans son modèle, sinon elle disparaîtra à la prochaine génération.

## Ce que le module lit dans la page
| Information | Source | Pour forcer |
|---|---|---|
| Lien | `og:url` | `data-url` |
| Titre | `og:title` | `data-titre` |
| Couverture | `og:image` | `data-couverture` |
| Message | « Découvrez cette BD : titre » | `data-texte` |

```html
<script src="/partage-bd.js" defer data-texte="Devinez où c’est !"></script>
```

Autres réglages : `data-cible=".ma-barre"` (autre barre) et `data-fb-app-id="…"` (envoi Messenger direct sur ordinateur, avec un identifiant d’application Meta).

## La couverture dans les partages
Facebook, WhatsApp, X, Threads, etc. fabriquent l’aperçu eux-mêmes à partir des balises `og:image` et `og:title` de la page (votre BD « Lieux » les a déjà). Chaque BD doit avoir les siennes, avec une adresse d’image complète en `https://`.
Après un changement de couverture, l’ancien aperçu peut rester en mémoire ; pour Facebook, utilisez le « Débogueur de partage ».

## Limites des plateformes
- **Instagram** ne permet pas de partager un lien depuis un site. Sur téléphone, le module propose la couverture via le menu de partage et copie le lien ; sur ordinateur, il télécharge la couverture, copie le lien et ouvre Instagram.
- **Messenger** sur ordinateur, sans identifiant d’application : le lien est copié, il reste à le coller.
- **SMS** fonctionne surtout sur téléphone.

## Partager une image précise
Ajoutez `data-bouton="non"` à la ligne `<script>` si la page n’a pas de barre du haut, puis appelez :

```js
PartageBD.ouvrir({ image: "images/05.jpg", url: location.href, titre: "Lieux", texte: "Regardez cette image" });
```
