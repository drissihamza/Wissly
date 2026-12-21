# Wissly : mettre l’application en ligne sous votre nom

## Contenu
- `index.html` : l’application (minuteur, cartes, quiz, plan, tuteur, progrès).
- `api/ai.js` : petite fonction serveur qui répond au tuteur, aux quiz et aux cartes avec Gemini.

## Étapes
1. Déposez ces fichiers sur GitHub (nouveau dépôt, « Upload files »).
2. Sur vercel.com : Add New > Project, choisissez le dépôt, puis Deploy.
3. Créez une clé sur aistudio.google.com (Get API key / Create API key).
4. Dans Vercel : Settings > Environment Variables. Nom : `GEMINI_API_KEY`. Valeur : votre clé. Save, puis Deployments > Redeploy.
5. Si l’IA répond « erreur », ajoutez aussi `GEMINI_MODEL` avec le nom d’un modèle disponible dans votre compte (voir aistudio.google.com/rate-limit), puis Redeploy.

## À savoir
- L’offre gratuite a des limites par minute et par jour : si beaucoup d’élèves posent des questions en même temps, certains verront « Trop de demandes ».
- Google peut demander de vérifier votre âge, votre téléphone ou la validation en deux étapes avant d’autoriser la clé.
- Vérifiez dans les conditions de Google si les textes envoyés par l’offre gratuite peuvent servir à améliorer leurs produits. Les élèves sont souvent mineurs : évitez qu’ils écrivent leur nom ou des données personnelles.
- Les statistiques restent sur l’appareil de chaque élève. L’onglet Amis est masqué : il demande un serveur de comptes.
- Gardez la mention « Les explications sont générées automatiquement » sous le tuteur.
