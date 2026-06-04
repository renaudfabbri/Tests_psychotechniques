# Quiz — Tests psychotechniques (entraînement)

Quiz interactif **autonome** (un seul fichier HTML, sans serveur) pour l'entraînement aux
épreuves de logique des concours paramédicaux : **Matrices, Cartes à jouer, Carrés logiques, Séries**.

Inspiré de l'ouvrage *Tests psychotechniques — Aptitude logique, organisation, attention*,
Bernard Myers (Dunod), pour la formation GRETA / ATRIUM.

---

## Contenu

**20 questions** réparties en 4 thèmes (5 chacun), du niveau **débutant** au niveau **moyen**,
par difficulté croissante à l'intérieur de chaque thème :

| Thème | Familles travaillées |
|------|----------------------|
| ▦ Les Matrices | répartition · transformation (nombre) · déplacement (rotation) · double répartition · superposition |
| ♠ Les Cartes à jouer | séries de valeurs/couleurs · écarts alternés · opérations (somme) |
| \# Les Carrés logiques | déduction « bien placé / mal placé / aucun en commun » (style Mastermind) |
| ∿ Les Séries | déplacement graphique · suites numériques · suite alphabétique · écarts croissants · série mixte |

Chaque thème commence par :
- un **rappel des principes de base** (méthode) ;
- un **exemple résolu** illustré.

Après **chaque réponse**, une **explication détaillée** est affichée — en particulier pour les
mauvaises réponses (raisonnement complet menant à la bonne solution).

> Les 5 carrés logiques ont été **vérifiés par programme** : chacun admet une **solution unique**,
> et chaque mauvaise option enfreint au moins un indice. L'arithmétique des cartes et des séries
> a également été contrôlée.

---

## Remontée des résultats

À la fin du quiz, le bouton **« Envoyer mes résultats au formateur »** ouvre l'application de
messagerie de l'apprenant avec un e-mail pré-rempli (score global + détail par thème) adressé à :

```
r.fabbri@fjt-tarbes.fr
```

Aucune donnée n'est stockée ni transmise sans action de l'apprenant (envoi par `mailto:`).

---

## Mettre en ligne sur GitHub Pages

1. Créer un dépôt (par ex. `quiz-psychotech`) et y déposer **`index.html`** (le nom doit rester `index.html`) ainsi que ce `README.md`.
2. Dans le dépôt : **Settings → Pages**.
3. *Source* : **Deploy from a branch** ; *Branch* : **main** ; dossier **/ (root)** → **Save**.
4. Patienter ~1 minute : l'adresse publique s'affiche, du type
   `https://<votre-compte>.github.io/quiz-psychotech/`.
5. Partager ce lien aux apprenants (il fonctionne sur ordinateur, tablette et mobile).

---

## Personnalisation

- **Changer l'adresse de réception** : ouvrir `index.html`, chercher `var EMAIL =` (au début du
  `<script>`) et remplacer l'adresse.
- **Modifier / ajouter des questions** : le quiz est régénéré par le script `build.py` fourni
  séparément (les données des questions et les vérifications logiques y sont centralisées).

---

## Fichiers

- `index.html` — le quiz (à déposer sur GitHub Pages).
- `README.md` — ce fichier.
