# Palette graphique

Palette de référence de l'interface Hackaviz Mobilités 2026.

<img alt="SVG-preview" src="https://github.com/user-attachments/assets/c0d6b32f-bcf3-491d-976c-bf4820e3d119" />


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
```