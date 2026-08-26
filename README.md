# Radar Trends MMJ

Les formats TikTok qui tournent en ce moment, adaptés au groupement féminin MMJ
(U13F, U15F, U18F, Seniors F). Filtrable par catégorie, par moment de la semaine
et par fraîcheur.

## Mise en ligne (GitHub Pages)

1. Créer un dépôt public — par exemple `radar-trends-mmj`.
2. Y déposer `index.html` (bouton **Add file → Upload files**).
3. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/ (root)`, puis **Save**.
4. Au bout d'une minute, le site est en ligne sur
   `https://<votre-pseudo>.github.io/radar-trends-mmj/`

## Mettre à jour la liste des trends

Tout tient dans `index.html`. Les fiches sont dans le tableau JavaScript `TRENDS`,
en bas du fichier. Une fiche ressemble à ça :

```js
{
  nom: "Le Bob",
  statut: "chaude",              // "chaude" | "monte" | "sure"
  vue: "24 août",                // date de repérage — à retirer pour les "sure"
  son: "FREAKED OUT — Fat Papi & prodshushy",
  principe: "Ce que fait la trend, en une phrase.",
  terrain: "Comment on la tourne chez nous, concrètement.",
  cats: ["U13F","U15F","U18F","SF"],
  moments: ["Entraînement","Avant-match"],
  temps: "5 min"
}
```

Moments possibles : `Avant-match`, `Vestiaire`, `Entraînement`, `Match`,
`Déplacement`, `Hors terrain`.

Pensez à changer la date « Veille du … » dans l'en-tête après chaque mise à jour.

## Technique

Un seul fichier, aucune dépendance à installer, aucun build. Les polices viennent
de Google Fonts ; sans connexion, la page s'affiche avec les polices système.
