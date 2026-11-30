# Le Dernier Bunker

Jeu de survie, de fouille et de construction, vue du dessus, pixel art procédural, pensé pour iPad en paysage et jouable au doigt. **Un seul fichier `index.html`**, CSS/JS inline, canvas 2D, zéro dépendance runtime.

**Jouer en ligne :** https://louskyfly.github.io/le-dernier-bunker/  
**Salle de jeux :** https://louskyfly.github.io/salle-de-jeux/

> **V1.1 — chantier libre.** 15 à 20 minutes pour la première évacuation, puis une **garde perpétuelle**. Le bunker n'est plus un plan fixe : creuse la roche, place les six salles où tu veux, ajoute jusqu'à quatre tourelles. Contrats quotidiens, modificateurs de nuit, trois survivants à recruter et réserves qui réapparaissent chaque aube.

---

## Lancer et tester

### En ligne

Ouvrir <https://louskyfly.github.io/le-dernier-bunker/>. La version est aussi accessible depuis la Salle de jeux.

### En local (sauvegarde fiable)

```powershell
cd C:\Users\Lucas\Documents\Jeux\le-dernier-bunker
python -m http.server 8123 --bind 127.0.0.1
```

Puis <http://127.0.0.1:8123/>.

Un double-clic sur `index.html` fonctionne aussi, mais certains navigateurs restreignent `localStorage` sur `file://`.

### Tests intégrés

- Autotest : <http://127.0.0.1:8123/index.html?selftest=1>
  - **31 tests** : sauvegarde/checksum, backup, import/export, normalisation, économie, production hors ligne, chantiers, vagues, modificateurs, aube, équipe, rations, radio, contrats, réserves, creusement, placement libre, tourelles, cheminement des ennemis, boucle complète.
  - N'écrit jamais dans la sauvegarde du joueur.
- Scènes de contrôle (dev, sans sauvegarde) :
  - `?dev=city` · `?dev=cityfar` · `?dev=build` · `?dev=place` · `?dev=dig` · `?dev=rooms` · `?dev=night&advance=20` · `?dev=dawn` · `?dev=end`.
- Vérification syntaxe : `node --check` sur le script extrait.

---

## Commandes

| Action | Tactile | Clavier |
|---|---|---|
| Se déplacer | Joystick, n'importe où dans la moitié gauche | `ZQSD` / `WASD` / flèches |
| Action / creuser / zapper | Gros bouton orange (maintenir pour creuser ou zapper) | `E` ou `Espace` |
| Aménager | `AMÉNAGER` | `B` |
| Verrouiller le sas / nuit | `NUIT` dans le bunker | via pause |
| Contrats du jour | Icône presse-papiers | `C` |
| Carte / rentrer au sas | Icône carte | `M` |
| Aide | Icône `?` | `H` |
| Pause | Icône pause | `Échap` |

---

## Ce qui est jouable

### La ville

- Carte en tuiles déterministe (graine sauvegardée) : rues, ruines, place du bunker, irradiations, épaves, barricades, lampes.
- Brouillard de guerre progressif, minimap, scanner directionnel.
- Points de fouille : eau, vivres, pièces, médicaments, **3 modules radio**, **3 capsules de survivants**.
- Rôdeurs diurnes, dégâts de radiation, rappel d'urgence à la tombée du jour.
- **Réserves de secours** : de nouvelles caisses/barils/débris apparaissent chaque aube (4 à 8 selon la durée de la garde) pour alimenter les longues parties.
- **Rentrer au sas** depuis la carte, avec 10 secondes de jour en moins.

### Le bunker

- **Chantier libre** : une grande chambre rocheuse, six salles à **placer où tu veux** (Sas fixe, Dortoir, Hydroponie, Pompage, Atelier, Radio), trois niveaux chacune.
- **Creuser** : la roche se perce au bouton ACTION (maintenir) ; chaque tunnel agrandit le bunker et peut rapporter des pièces.
- **Tourelles** : jusqu'à quatre modules de défense, placés librement, avec trois niveaux et ligne de vue.
- Ghost de placement, validation du sol, coût, chantier de 12 s ; un seul chantier de salle à la fois, persistant même hors ligne.
- Eau, vivres, pièces, production continue, plafonds de stockage, réparation payante.
- **Dortoir** : capacité de 2, 3 puis 4 survivants.
- **Équipe** : MIRA + **NOA** (médic), **SILEX** (ingénieur) et **BRUNO** (garde), récupérables dans des capsules en ville.
  - Affectation à un poste ; production +20 % par personne, +35 % avec le bon rôle.
  - Radio : −12 s pour MIRA, −6 s pour un autre opérateur.
  - Sas : tourelle +20 %, +15 % pour un garde.
  - Dortoir : +2 moral à l'aube (+2 avec un médic).
  - Moral moyen ≥ 70 : productions +15 %.
- **MIRA** et l'équipe : moral, rations, conversation, postes.
- Radio : niveau 2 + 3 modules + 15 pièces + réparation de 24 à 50 s selon l'équipe.

### Les nuits

- Vagues croissantes : rôdeurs, pillards, colosses ; ciblage des salles, dégâts, tourelle du sas.
- **Modificateurs** dès la nuit 2 : Horde, Coupure (tourelle et lumière), Pillage (dégâts et butin), Pluie de cendre, Colosse, Nuit calme.
- Le gardien peut tomber en panne : bilan de nuit, pénalité, pas de game over définitif.
- Bilan d'aube : dégâts, rations, moral moyen, pièces, menace de la nuit.

### Longue durée

- **Contrats quotidiens** : trois objectifs tirés à l'aube (ratissage, nettoyage, eau, vivres, ferraille, chantier, module rare), récompensés automatiquement. Le presse-papiers affiche la progression.
- **Garde perpétuelle** : après la réparation radio, on peut évacuer **ou** rester. Rester enchaîne les jours ; chaque aube redonne le choix d'évacuer, avec des nuits toujours plus dures, des modificateurs et un record de nuits.
- **Caches quotidiens** et production pour tenir sur la durée.
- Deux fins possibles : **évacuer** ou **mettre fin à la garde** depuis la pause.

### Sauvegarde

- Schéma versionné (`SCHEMA = 1`), migration et normalisation défensive.
- Enveloppe `{v, t, c, d}` et checksum FNV-1a.
- Sauvegarde principale + backup ; restauration automatique du backup si le principal est illisible.
- Export/import JSON (fichier ou texte), validation avant remplacement.
- **Aucune nouvelle partie silencieuse** : sauvegarde illisible → écran de récupération explicite.
- Persistance : minuterie du jour, vague (ennemis, PV, cibles), chantier, production, réparation radio, brouillard, butin, gardes tués, position, moral, contrats, compteurs du jour, équipe, affectations, réserves quotidiennes, rapport d'aube.
- Autosave toutes les 12 s, sur visibilité, avant déchargement et aux moments clés.

### Accessibilité et confort

- Libellés ARIA sur les boutons-icônes, focus visible, piège de focus incluant les sélecteurs, `aria-live`.
- `prefers-reduced-motion` respecté.
- Textes français, contrastes soutenus, cibles tactiles ≥ 42 px.
- Pause réelle : simulation et rendu canvas arrêtés.
- Aide intégrée, contrats, journal d'objectifs, bruitages procéduraux désactivables.

---

## Décisions de design

- **Bunker excavable + placement libre** : on creuse la roche, puis on pose les modules sur le sol ; le fantôme de placement suit le robot et valide le terrain.
- **Six salles uniques + tourelles répétables** : assez de liberté pour dessiner son bunker, sans perdre la lisibilité des modules au doigt.
- **Ville générée par graine** et chunks en cache ; brouillard et butin persistés.
- **Économie tendue** : la radio est l'objectif, l'équipe et les contrats créent la boucle longue ; le creusement offre un revenu lent.
- **Contrats et caches quotidiens** pour que la garde puisse durer sans être bloquée par l'épuisement du butin.
- **Nuit modifiée** à chaque jour dès la nuit 2 pour varier les défenses.
- **Sauvegarde défensive** prioritaire sur la fluidité des menus.
- La salle de jeux ouvre le jeu en iframe de même origine : la sauvegarde est partagée, le jeu se met à jour avec GitHub Pages.

---

## Limites connues / suite

- Pas encore de service worker ni de PWA hors-ligne installable.
- Pas de musique continue, seulement des bruitages.
- Un seul quartier généré, trois types d'ennemis.
- Pas de test sur iPad Safari physique ; vérifié dans Chromium en 1440 × 900 et en viewport étroit.
- Pas encore de déplacement/démolition d'une salle déjà construite : le plan se choisit au placement.
- Les niveaux 3 de certaines salles restent des puits de pièces ; l'équipe et la garde perpétuelle leur donnent davantage de valeur.
- Un seul slot + backup + export.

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
