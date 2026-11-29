# Le Dernier Bunker

Jeu de survie et de construction, vue du dessus, pixel art, pensé pour iPad en paysage et jouable au doigt.

## Pitch

Tu es **GARDIEN-7**, un robot de maintenance resté actif dans une ville irradiée. Sous les décombres, un bunker abrite encore des survivants en stase. Le jour, tu fouilles les quartiers en ruine pour trouver eau, nourriture, pièces, médicaments et plans. La nuit, tu verrouilles le sas et tu défends le bunker contre les mutants et les pillards.

Objectif : remettre la **radio d'évacuation** en état de marche et préparer le départ — ou choisir de rester et de reconstruire.

## Piliers

- **Explorer** une ville en ruine, quartier par quartier, avec radiation, pluie de cendres et dangers.
- **Aménager** un bunker : chambres, eau, hydroponie, générateur, atelier, infirmerie, radio, sas, tourelles, barricades.
- **Gérer** des survivants : lits, nourriture, eau, moral, santé, compétences et petits boulots.
- **Survivre** aux nuits : vagues, intrusions, pannes, coupures d'électricité.
- **Évacuer** : réparer la radio, accumuler les pièces, tenir jusqu'au dernier soir.

## Boucle de jeu

1. Le matin : choisir un quartier, partir en expédition avec un sac limité.
2. Le jour : fouiller, éviter ou affronter, récupérer, ramener au bunker.
3. Le soir : construire/améliorer, distribuer les ressources, soigner, assigner les survivants.
4. La nuit : défendre le sas, réparer les pannes, survivre jusqu'à l'aube.
5. Répéter en améliorant le bunker et en repoussant les limites de la ville.

## Direction artistique

- Vue du dessus, tuiles de 16 px, sprites procéduraux ou pixel art maison.
- Palette rouille / béton / vert-de-gris, néons d'urgence orange et cyan.
- Lumière chaude dans le bunker, obscurité froide dehors ; pluie de cendres et halos.
- Interface lisible au doigt, textes en français, ambiance tendue mais pas gore.

## Contraintes techniques

- **Un seul `index.html`** pour le prototype : CSS et JS inline, aucune dépendance runtime.
- Canvas 2D, contrôles tactiles (joystick + action contextuelle + construction), clavier en secours.
- Sauvegarde locale versionnée, avec backup et export/import ; aucune perte silencieuse.
- 60 fps visés sur iPad récent, adaptation de la qualité si besoin.
- Git dès le départ, commits réguliers, README à jour.
- Le jeu existant `base-spatiale` est une référence d'ambiance et de structure, pas un code à copier.

## Vertical slice (première livraison)

- Écran titre, Nouvelle partie / Continuer, pause.
- Une ville avec un quartier fouillable et une entrée de bunker.
- Six salles constructibles et améliorables.
- Trois ressources : eau, nourriture, pièces.
- Un survivant à loger et nourrir.
- Une nuit avec une vague et des dégâts sur les salles.
- Sauvegarde/chargement fiable, testée par un rechargement complet.
- 15 à 20 minutes de jeu, jouable de bout en bout.

## Garde-fous appris sur base-spatiale

- Persister les états transitoires (compte à rebours, fabrication en cours, vagues, événements).
- Versionner le monde et la sauvegarde ; prévoir les migrations.
- Ne jamais remplacer une sauvegarde illisible par une nouvelle partie sans avertir.
- Éviter les missions secondaires qui se valident toutes seules au spawn.
- Ne pas rendre l'image en pause ; libellés accessibles ; respect de `prefers-reduced-motion`.
- Prévoir un service worker et un vrai mode hors-ligne avant la diffusion.
