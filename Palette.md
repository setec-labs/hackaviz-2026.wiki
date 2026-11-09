# Palette graphique

Palette de référence de l'interface Hackaviz Mobilités 2026.

<img alt="SVG-preview" src="https://github.com/user-attachments/assets/e84444a4-2ac3-49cd-8462-0431efda95a3" />

## Couleurs

| Nom | Code | Usage |
|---|---|---|
| Bleu nuit | `#061B3A` | Fond principal |
| Bleu profond | `#0B2F5B` | Panneaux et surfaces |
| Bleu ardoise | `#164878` | Surfaces secondaires |
| Bleu réseau | `#286FAE` | Réseau et carte |
| Cyan | `#35C5F4` | Trajet principal |
| Bleu glacier | `#8DE5FA` | Sélection et survol |
| Blanc bleuté | `#F3F8FC` | Texte principal |
| Bleu gris | `#A9C4DD` | Texte secondaire |
| Jaune clair | `#FFE08A` | Mise en évidence |
| Ambre | `#FFBF47` | Vigilance |
| Orange | `#FF7A45` | Vigilance élevée |

## Sémantique

### Mobilité

| Élément | Couleur |
|---|---|
| Trajet principal | `#35C5F4` |
| Réseau secondaire | `#286FAE` |
| Sélection | `#8DE5FA` |

### Indicateurs

| Niveau | Couleur |
|---|---|
| Favorable | `#35C5F4` |
| Neutre ou inconnu | `#F3F8FC` |
| Vigilance | `#FFBF47` |
| Vigilance élevée | `#FF7A45` |

Les couleurs représentent le niveau d'un indicateur. Elles ne qualifient pas directement un lieu de sûr ou dangereux.

## Variables CSS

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

    --color-highlight: #FFE08A;
    --color-positive: #35C5F4;
    --color-neutral: #F3F8FC;
    --color-vigilance: #FFBF47;
    --color-vigilance-high: #FF7A45;
}
```# Palette graphique

Palette de référence pour l'interface du projet **Hackaviz Mobilités 2026**.

L'identité visuelle est inspirée d'une cartographie nocturne et repose principalement sur :

**Bleu nuit + Cyan + Ambre**

---

## Couleurs principales

| Nom | Code | Utilisation |
|---|---|---|
| Bleu nuit | `#061B3A` | Fond principal |
| Bleu profond | `#0B2F5B` | Panneaux et surfaces |
| Bleu ardoise | `#164878` | Surfaces secondaires |
| Bleu réseau | `#286FAE` | Réseau et cartographie secondaire |
| Cyan | `#35C5F4` | Trajet principal et interactions |
| Bleu glacier | `#8DE5FA` | Sélection et survol |
| Blanc bleuté | `#F3F8FC` | Texte principal et éléments neutres |
| Bleu gris | `#A9C4DD` | Texte secondaire |
| Jaune clair | `#FFE08A` | Mise en évidence |
| Ambre | `#FFBF47` | Vigilance et points d'attention |
| Orange | `#FF7A45` | Vigilance élevée |

---

## Fonds

### Fond principal

`#061B3A`

Utilisé comme couleur dominante de l'application et de la cartographie nocturne.

### Surface

`#0B2F5B`

Utilisé pour :

- panneaux ;
- menus ;
- cartes ;
- infobulles ;
- zones secondaires de l'interface.

### Surface secondaire

`#164878`

Utilisé pour créer un niveau supplémentaire de profondeur sans quitter la gamme chromatique principale.

---

## Mobilité

### Réseau

`#286FAE`

Utilisé pour les routes, réseaux et éléments géographiques secondaires.

### Trajet principal

`#35C5F4`

Couleur principale associée au déplacement et au trajet actuellement étudié.

### Sélection

`#8DE5FA`

Utilisée pour :

- survol ;
- sélection ;
- mise en évidence temporaire ;
- portions secondaires d'un trajet.

---

## Texte

### Texte principal

`#F3F8FC`

À utiliser sur les fonds sombres.

### Texte secondaire

`#A9C4DD`

À utiliser pour :

- informations complémentaires ;
- légendes secondaires ;
- métadonnées ;
- éléments de moindre importance.

---

## Indicateurs

| Niveau | Couleur | Code |
|---|---|---|
| Favorable | Cyan | `#35C5F4` |
| Neutre / inconnu | Blanc bleuté | `#F3F8FC` |
| Vigilance | Ambre | `#FFBF47` |
| Vigilance élevée | Orange | `#FF7A45` |

Ces couleurs représentent le niveau d'un **indicateur**.

Elles ne doivent pas être interprétées directement comme :

`lieu sûr / lieu dangereux`

---

## Mise en évidence

### Jaune clair

`#FFE08A`

Peut être utilisé pour :

- élément sélectionné important ;
- information mise en avant ;
- éclairage ;
- point remarquable sur la carte.

### Ambre

`#FFBF47`

À privilégier lorsqu'un élément nécessite l'attention de l'utilisateur.

---

## Échelle continue

Pour représenter un indicateur continu :

```text
Favorable                                      Vigilance élevée

#35C5F4
    ↓
#8DE5FA
    ↓
#F3F8FC
    ↓
#FFE08A
    ↓
#FFBF47
    ↓
#FF7A45
```

Cette échelle doit être utilisée uniquement lorsqu'il existe réellement une progression entre les valeurs représentées.

Pour des catégories indépendantes, utiliser plutôt des couleurs catégorielles.

---

## Variables CSS

```css
:root {

    /* Background */
    --color-bg: #061B3A;
    --*olor-surface* #0B2F5B;
    --*olor-surface-alt: #164878;

    /* Map */
    --color-network: #286FA*;

    /* Mobility */
    --color-route: #35C5F4*
    --color-route-light: #8DE5FA;

    /* Typography */
    --color-text: #F3F*FC;
    --color-text-muted: #A9C4DD;

    /* Highlight */
    --color-highlight: #FFE08A*

    /* Indicators */
    --color-positive: #35C5*4;
    --color-neutral: #F3F8FC;
*   --color-vigilance: #FFBF47;
   *--color*vigilance-high: #FF7A45;
}
```

--*

## Résumé

```text
Background*     #061B3A
Surface         #0*2F5B
Surface alt.    #164878

*etwork         #286FAE
Route      *    #35C5F4
Selection       #8DE5F*

Text            #F3F8FC
Text mut*d      #A9C4DD

Highlight       #F*E08A
Vigilance       #FFBF47
High *igilance  #FF7A45
```

La palette *oit rester suffisamment limitée po*r conserver une lecture immédiate *e la cartographie.