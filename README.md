# Le Dernier Bunker

Jeu de survie et de construction, vue du dessus, pixel art procédural, pensé pour iPad en paysage et jouable au doigt. **Un seul fichier `index.html`**, CSS/JS inline, canvas 2D, zéro dépendance runtime.

> **État : première version jouable (vertical slice).** Boucle complète de 15 à 20 minutes : fouille de la ville, aménagement du bunker, trois nuits de défense, réparation de la radio, deux fins.

---

## Lancer et tester

### Recommandé (sauvegarde fiable)

Dans le dossier du jeu :

```powershell
python -m http.server 8123 --bind 127.0.0.1
```

Puis ouvrir <http://127.0.0.1:8123/>.

Un simple double-clic sur `index.html` fonctionne aussi, mais certains navigateurs restreignent `localStorage` sur `file://` ; le jeu affiche alors un avertissement au moment de sauvegarder. Le serveur local est donc la méthode recommandée.

### Tests intégrés

- Autotest complet : <http://127.0.0.1:8123/index.html?selftest=1>
  - 20 tests : sauvegarde/checksum, backup, import/export, normalisation, économie, production hors ligne, chantiers, vagues, aube, MIRA, radio, boucle complète.
  - N'écrit jamais dans la sauvegarde du joueur.
- Scènes de contrôle (dev, sans sauvegarde) :
  - `?dev=city` : ville au sas.
  - `?dev=cityfar` : ville près d'un module radio.
  - `?dev=rooms` : bunker avec les six salles, plateau d'aménagement ouvert.
  - `?dev=night&advance=20` : nuit, simulation avant rendu.
  - `?dev=dawn` : bilan de nuit avec radio prête.
  - `?dev=end` : écran de fin.
- Vérification de syntaxe : extraire le script et `node --check`.

---

## Commandes

| Action | Tactile | Clavier |
|---|---|---|
| Se déplacer | Joystick, n'importe où dans la moitié gauche | `ZQSD` / `WASD` / flèches |
| Action contextuelle / zapper | Gros bouton orange (maintenir pour zapper) | `E` ou `Espace` |
| Aménager le bunker | Bouton `AMÉNAGER` | `B` |
| Verrouiller le sas / passer la nuit | Bouton `NUIT` dans le bunker | via pause |
| Carte | Icône carte | `M` |
| Aide | Icône point d'interrogation | `H` |
| Pause | Icône pause | `Échap` |

---

## Ce qui est jouable

### La ville

- Carte en tuiles déterministe (graine sauvegardée), 112 × 88 tuiles : rues, ruines, bâtiments, place du bunker, irradiations, épaves, barricades.
- Brouillard de guerre progressif, minimap des zones explorées.
- ~40 points de fouille : eau, vivres, pièces, médicaments, **3 modules radio** répartis dans les bâtiments lointains.
- Rôdeurs diurnes, dégâts de radiation, rappel d'urgence du sas à la tombée du jour.
- Action **Scanner** : élargit le brouillard et indique la direction du prochain écho.

### Le bunker

- Six salles : **Sas, Dortoir, Hydroponie, Pompage, Atelier, Radio**, chacune aménageable et améliorable sur 3 niveaux.
- Un seul chantier à la fois, avec compte à rebours persistant (il continue même hors ligne).
- Trois ressources : eau, vivres, pièces. Production continue des salles, plafonnée.
- **MIRA** : réveillée par le dortoir, à nourrir (2 eaux + 2 rations par aube), moral, repas et conversation une fois par jour ; moral ≥ 70 = +15 % de production.
- Défense : sas, tourelle automatique aux niveaux 2 et 3, réparation payante des salles.
- Radio : niveau 2 + 3 modules + 15 pièces + 50 s de réparation, puis une dernière nuit avant l'évacuation.

### La nuit

- Vagues croissantes (rôdeurs, pillards, colosses), ciblage des salles, dégâts, avaries, tourelle du sas.
- Le gardien zappe au corps à corps, peut tomber en panne (bilan de nuit, pénalité, pas de game over définitif).
- Bilan d'aube : rôdeurs neutralisés, dégâts, rations, moral, pièces de récupération.
- Deux fins : **évacuer** ou **rester et reconstruire**.

### Sauvegarde

- Schéma versionné (`SCHEMA = 1`), migration prévue.
- Enveloppe `{v, t, c, d}` avec checksum FNV-1a.
- Sauvegarde principale + backup ; restauration automatique du backup si le principal est illisible.
- Export/import JSON (fichier ou texte), validation avant remplacement.
- **Aucune nouvelle partie silencieuse** : sauvegarde illisible → écran de récupération explicite.
- États transitoires persistés : minuterie du jour, vague en cours (ennemis, cibles, PV), chantier, production, réparation radio, brouillard, butin, gardes tués, position, moral, rapport d'aube.
- Autosave toutes les 12 s, sur changement de visibilité, avant déchargement et aux moments clés.

### Accessibilité et confort

- Libellés ARIA sur les boutons-icônes, focus visible cyan, piège de focus dans les fenêtres, `aria-live` pour les messages.
- `prefers-reduced-motion` respecté (particules, secousses, animations).
- Textes en français, contrastes soutenus, cibles tactiles ≥ 42 px.
- Pause réelle : la simulation et le rendu canvas s'arrêtent.
- Aide intégrée, journal d'objectifs, retours sonores procéduraux (WebAudio) désactivables.

---

## Décisions de design

- **Top-down 16 px / zoom 2** en ville, **zoom adaptatif 1,5** dans le bunker pour voir les six salles d'un coup.
- Identité **rouille / béton / vert-de-gris / néons ambre et cyan** ; sprites et mobilier entièrement procéduraux, aucune image externe.
- Le bunker est un **plan fixe** plutôt qu'une construction libre : lisible au doigt, les arbitrages portent sur les niveaux et les ressources.
- La boucle économique est **volontairement serrée** : il faut fouiller pour financer le dortoir, la radio et sa réparation ; l'atelier et les nuits apportent un revenu de secours.
- La nuit se joue **dans le bunker**, en défense de couloir, pour tenir une session iPad courte.
- Sauvegarde **défensive** : le backup et la récupération explicite sont prioritaires sur la fluidité du menu.

---

## Limites connues / suite

- Pas encore de service worker ni de PWA hors-ligne installable (prévu par le brief).
- Pas de musique d'ambiance continue, seulement des bruitages procéduraux.
- Contenu : un seul quartier, six salles, deux types d'ennemis + un colosse, deux fins.
- Les améliorations de radio au niveau 3 et certaines salles sont surtout des puits de pièces ; leur rôle pourra être étoffé.
- Pas de sauvegardes multiples (un slot + backup + export).
- Pas de test automatisé du rendu sur Safari/iPad physique ; le slice a été vérifié dans Chromium, en 1440 × 900 et en viewport étroit.

---

## Brief d'origine

### Pitch

Tu es **GARDIEN-7**, un robot de maintenance resté actif dans une ville irradiée. Sous les décombres, un bunker abrite encore des survivants en stase. Le jour, tu fouilles les quartiers en ruine pour trouver eau, nourriture, pièces, médicaments et plans. La nuit, tu verrouilles le sas et tu défends le bunker contre les mutants et les pillards.

Objectif : remettre la **radio d'évacuation** en état de marche et préparer le départ — ou choisir de rester et de reconstruire.

### Piliers

- **Explorer** une ville en ruine, quartier par quartier, avec radiation, pluie de cendres et dangers.
- **Aménager** un bunker : chambres, eau, hydroponie, générateur, atelier, infirmerie, radio, sas, tourelles, barricades.
- **Gérer** des survivants : lits, nourriture, eau, moral, santé, compétences et petits boulots.
- **Survivre** aux nuits : vagues, intrusions, pannes, coupures d'électricité.
- **Évacuer** : réparer la radio, accumuler les pièces, tenir jusqu'au dernier soir.

### Garde-fous appris sur base-spatiale

- Persister les états transitoires (compte à rebours, fabrication en cours, vagues, événements).
- Versionner le monde et la sauvegarde ; prévoir les migrations.
- Ne jamais remplacer une sauvegarde illisible par une nouvelle partie sans avertir.
- Éviter les missions secondaires qui se valident toutes seules au spawn.
- Ne pas rendre l'image en pause ; libellés accessibles ; respect de `prefers-reduced-motion`.
- Prévoir un service worker et un vrai mode hors-ligne avant la diffusion.
