# AGENTS.md — Get-YT-transcript

## Skills (`.cursor/skills/`)

Lire et suivre le skill adapté avant d’agir :

| Skill | Quand l’utiliser |
| --- | --- |
| `tdd` | Nouvelle fonction |
| `diagnosing-bugs` | Bogue |
| `pr` et `code-review` | Pull request |
| `webapp-testing` | Test dans un navigateur de l’extension Chrome |
| `impeccable` | Interface d’après maquette |

Provenance détaillée : `.cursor/skills/SOURCES.md`.

## Règle de livraison

Ouvrir une **PR en brouillon** dont le corps donne la preuve : ce qui a changé, pourquoi, ce qui le prouve, le SHA vérifié, les limites. Les tests et la relecture portent sur le **même commit** que celui de la PR.

## Fusion

Steve · Développeur a le droit de fusionner en toute circonstance connue (décision de Denis du 04/12/2026).

## Modèle de fiche de mission

```markdown
## Fiche de mission : <titre court>
- Tâche Notion : <lien>
- Dépôt et branche de départ : <dépôt> / <branche>, commit de départ <SHA>
- But : <le résultat attendu, en une ou deux phrases>
- Symptômes et reproduction (bogue) : <ce qui se passe, comment le reproduire>
- Exigences : <ce que le système doit faire, comportement et non procédure>
- Fichiers ou zone concernés : <indication, non contraignante>
- Hors périmètre : <ce qu'il ne faut pas changer>
- Critères d'acceptation :
  - [ ] <critère vérifiable 1>
  - [ ] <critère vérifiable 2>
- Preuve attendue : <test qui échoue puis passe, captures avant et après, sortie de commande>
- Livrable : PR en brouillon, dont le corps donne le résumé, la preuve et le SHA vérifié
- Hypothèse éventuelle (non contraignante) : <piste, à vérifier par l'agent>
```
