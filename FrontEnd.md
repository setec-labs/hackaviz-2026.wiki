# Frontend

Le frontend constitue l'interface de visualisation du projet **Hackaviz Mobilités 2026**.

L'objectif est de proposer une cartographie interactive permettant d'explorer les trajets de nuit en Île-de-France et de mettre en relation plusieurs dimensions :

- le trajet et le temps de parcours ;
- l'accessibilité et les transports disponibles ;
- l'environnement nocturne du trajet ;
- les indicateurs pouvant contribuer au sentiment de sécurité ;
- notamment la présence ou l'absence d'éclairage autour des arrêts et des portions du trajet.

---

## Principes de l'interface

L'interface doit rester centrée sur **la carte et les données**.

Quelques principes à conserver :

- privilégier une interface sombre adaptée à une cartographie nocturne ;
- utiliser le **cyan** pour représenter la mobilité, les trajets et les éléments sélectionnés ;
- utiliser l'**ambre** pour attirer l'attention sur certains indicateurs ;
- conserver les routes et informations secondaires suffisamment discrètes pour ne pas surcharger la carte ;
- limiter le nombre d'informations affichées simultanément ;
- utiliser une sémiologie graphique cohérente sur l'ensemble de l'application.

La hiérarchie visuelle recherchée est :

**Fond → réseau secondaire → données → trajet → points d'attention**

La cartographie doit rester l'élément principal. Les panneaux, graphiques, filtres et contrôles doivent l'accompagner sans prendre visuellement le dessus.

---

## Représentation du sentiment de sécurité

La visualisation doit faire attention à la différence entre :

- une donnée observée ;
- un indicateur calculé ;
- une interprétation de cet indicateur.

Par exemple, l'absence d'éclairage autour d'un arrêt peut être utilisée comme un indicateur susceptible de contribuer au sentiment d'insécurité.

Elle ne signifie cependant pas à elle seule que l'arrêt est objectivement dangereux.

Pour cette raison, on privilégiera des termes tels que :

- favorable ;
- neutre ;
- vigilance ;
- vigilance élevée.

On évitera autant que possible une représentation simpliste :

`vert = sûr / rouge = dangereux`

---

## Identité visuelle

L'identité graphique repose principalement sur trois familles de couleurs :

- **bleu nuit** pour l'environnement et les surfaces ;
- **cyan** pour la mobilité et les interactions ;
- **ambre** pour les points d'attention.

La palette complète et les codes couleur sont décrits dans la page **Palette**.

---

## Cartographie

### Fond de carte

Le fond de carte doit rester sombre et relativement peu contrasté.

L'objectif est de laisser ressortir :

1. le trajet étudié ;
2. les arrêts et correspondances ;
3. les indicateurs ;
4. les éléments sélectionnés par l'utilisateur.

Les routes, limites administratives et autres informations géographiques constituent principalement du contexte.

### Trajet actif

Le trajet actuellement étudié doit constituer l'un des éléments les plus visibles de la carte.

Couleur principale :

`#35C5F4`

Les éléments sélectionnés ou survolés peuvent utiliser :

`#8DE5FA`

### Réseau secondaire

Les réseaux ou trajets qui ne sont pas sélectionnés doivent être moins visibles.

Couleur recommandée :

`#286FAE`

---

## Indicateurs

Les indicateurs doivent pouvoir être distingués des informations relatives au trajet.

Sémantique générale :

| Niveau | Signification |
|---|---|
| Favorable | Indicateur plutôt favorable |
| Neutre | Information neutre, inconnue ou non déterminée |
| Vigilance | Élément nécessitant une attention particulière |
| Vigilance élevée | Indicateur nettement défavorable |

La signification métier exacte doit toujours accompagner la visualisation.

---

## Accessibilité

La couleur ne doit pas être le seul moyen de transmettre une information.

Lorsque cela est pertinent, combiner :

- couleur ;
- icône ;
- forme ;
- taille ;
- libellé ;
- infobulle.

Par exemple, deux niveaux d'indicateurs ne doivent pas devenir impossibles à distinguer simplement parce que l'utilisateur distingue difficilement deux couleurs.

---

## Cohérence des composants

Les couleurs doivent être centralisées dans le thème de l'application et non définies indépendamment dans chaque composant.

Exemple :

```css
:root {
    --color-bg: #061B3A;
    --color-surface: #0B2F5B;
    --color-surface-alt: #164878;

    --color-network: #286FAE;
    --color-route: #35C5F4;
    --color-route-light: #8DE5FA;

    --color-text: #F3F8FC;
    --color-text-muted: #A9C4DD;

    --color-positive: #35C5F4;
    --color-neutral: #F3F8FC;
    --color-vigilance: #FFBF47;
    --color-vigilance-high: #FF7A45;

    --color-highlight: #FFE08A;
}
```

L'objectif est de pouvoir faire évoluer l'identité graphique sans avoir à rechercher des codes couleur dans l'ensemble du frontend.

---

## Règle générale

En cas de doute :

> **La donnée doit attirer l'attention avant l'interface.**

Les éléments d'interface servent principalement à comprendre, filtrer et explorer la cartographie.