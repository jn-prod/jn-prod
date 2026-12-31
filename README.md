# Écosystème agentique

> Trois domaines interrogeables par un agent, un registre qui les indexe. Les fichiers statiques sont l'API de lecture, l'agent est le runtime, l'état personnel ne quitte jamais l'utilisateur.

Point d'entrée pour un modèle de langage : [agents.nicolasjouanno.com/llms.txt](https://agents.nicolasjouanno.com/llms.txt) (FR, [version anglaise](https://agents.nicolasjouanno.com/en/llms.txt), [manifeste machine](https://agents.nicolasjouanno.com/ecosystem.json)).

## Principe

L'utilisateur déclare à son LLM où vit sa mémoire externe (locale, dépôt Git, API, MCP, serveur) ; le LLM établit la connexion. Chaque domaine ne fournit que la compétence et déclare les données qu'il consomme et produit. Aucun domaine n'héberge d'état personnel, n'exécute de service, ne détient de secret : publication statique, lecture seule. Les choix de stockage, de synchronisation, de chiffrement et de sauvegarde appartiennent à l'utilisateur, hors des domaines.

## Domaines

Un repo par domaine, chacun avec son historique.

### Nutrition — sans gluten (live)

[jn-prod/gluten](https://github.com/jn-prod/gluten) — contexte de référence ouvert sur le sans-gluten en France et dans l'UE : assertions atomiques sourcées et datées, observatoire mensuel des prix, procédures de vérification de produit et d'évaluation de restaurant. Canonique sur [gluten.nicolasjouanno.com](https://gluten.nicolasjouanno.com/llms.txt).

### Entraînement (expérimental)

[jn-prod/training](https://github.com/jn-prod/training) — compétence de lecture d'entraînement : croiser la charge objective avec la disponibilité subjective du journal, et lire le jour. Skill [daily-read](https://raw.githubusercontent.com/jn-prod/training/master/skills/daily-read/SKILL.md) et moteur déterministe servi en statique public, exécuté dans le navigateur ou le runtime de l'hôte : le LLM hôte connecte les sources déclarées par l'utilisateur et présente une entrée JSON normalisée ; le domaine ne fait que la compétence, sans état personnel. Lecture éducative, jamais prescription. Canonique sur [training.nicolasjouanno.com](https://training.nicolasjouanno.com/llms.txt), moteur [dist/index.js](https://training.nicolasjouanno.com/dist/index.js), [playground](https://training.nicolasjouanno.com/playground/).

### Événements outdoor (expérimental)

[jn-prod/outdoor](https://github.com/jn-prod/outdoor) — fiabilisation générique de la recherche d'événements outdoor (VTT, trail, gravel, randonnée pédestre), France au minimum, sur sources publiques distribuées. Résultats normalisés et sourcés (schéma d'événement v0.2.0), inconnues explicites, aucune exhaustivité promise. Canonique sur [outdoor.nicolasjouanno.com](https://outdoor.nicolasjouanno.com/llms.txt), skill [discovery](https://outdoor.nicolasjouanno.com/skills/discovery/SKILL.md).

## Compositions

- `gluten-check` (live) — vérifier si un produit vendu en France ou dans l'UE contient du gluten, d'après son étiquette et, en cas de doute, son code-barres. Composition du seul domaine nutrition.
- `objectif-sportif` (expérimentale) — traverser les trois domaines : déclarer un objectif, trouver les événements qui le préparent, lire son état de forme, préparer la nutrition de chaque déplacement.

## Registre

[jn-prod/orchestrator](https://github.com/jn-prod/orchestrator), publié sur [agents.nicolasjouanno.com](https://agents.nicolasjouanno.com/llms.txt) : `llms.txt` FR/EN et `ecosystem.json`. Le registre ne contient que l'index et les contrats transverses, jamais de copie du contenu des domaines ; chaque ressource se résout à son URL canonique dans son domaine.

## Licences

Pattern commun aux domaines : contenus sous CC BY 4.0, code et schémas sous MIT (relevés de l'observatoire gluten sous ODbL).
