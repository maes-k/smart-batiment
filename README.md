# Smart Bâtiment — Construction de piscines

Cette version complète ajoute un service de construction de piscines à l’accueil, aux solutions, aux offres et au formulaire de contact. Offre sur devis. Le visuel généré illustre le service, il ne montre pas un chantier réalisé par l’entreprise.

## Mettre à jour votre dépôt existant

1. Sauvegardez votre dossier actuel.
2. Copiez tout le contenu de ce dossier Smart-Batiment dans votre dossier local du dépôt smart-batiment. Conservez le dossier .git de votre dépôt.
3. Envoyez les modifications sur GitHub avec git add ., git commit puis git push.

Si vous utilisez GitHub Actions, conservez .github/workflows/pages.yml. Le workflow reconstruit le site puis publie le résultat.
Si vous utilisez Settings > Pages > Deploy from a branch, sélectionnez main et /docs. Le dossier docs fourni est déjà construit.

## Développement local

```powershell
npm.cmd ci
npm.cmd run dev
```

Après une modification des sources :

```powershell
npm.cmd run build
```

Envoyez les sources et le dossier docs actualisé sur GitHub.

## Organisation

- src/smart-site.tsx : pages, offres et interactions.
- src/home-depth.tsx : sections complémentaires de l’accueil.
- src/styles.css : présentation et styles mobiles.
- public/images : visuels WebP optimisés, dont piscine-photo en trois tailles.
- docs : site construit et pré-rendu, compatible avec GitHub Pages.

Le formulaire prépare un message WhatsApp. Le visiteur choisit ensuite de l’envoyer. Aucun envoi automatique ni base de données.

## Ouvrir la version prête à afficher

Pour voir le site avec Live Server, ouvrir `docs/index.html`. Le fichier `index.html` à la racine est le point d’entrée des sources ; pour celui-ci, utiliser `npm.cmd run dev` et ouvrir l’adresse affichée.

## Kit vidéosurveillance commenté temporairement

L’offre « Kit vidéosurveillance » à partir de 70 000 FCFA est masquée. Elle est conservée en commentaire dans `src/smart-site.tsx`, au repère `OFFRE_KIT_VIDEO_DESACTIVEE`.

Pour la réactiver : retirer uniquement `/*` et `*/` autour de l’objet de cette offre, puis lancer `npm.cmd run build`. Envoyer les fichiers mis à jour sur GitHub, y compris docs si la publication utilise ce dossier. Les tarifs, le sélecteur de caméras et le lien WhatsApp sont conservés pour cette réactivation. Le compteur passe automatiquement de 7 à 8 offres.

Les autres offres de domotique et de sécurité restent présentes, même lorsqu’elles comprennent des caméras.
