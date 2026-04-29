# AI Toolbox pour Architectes

Ce depot regroupe des artefacts ArcKit et autres outils pour accelerer le travail des architectes: prompts, agents specialises et skills reutilisables.

## Vue d'ensemble

- Prompts: 90 (`.github/prompts/*.prompt.md`)
- Agents: 10 (`.github/agents/*.agent.md`)
- Skills: 4 (`.github/skills/*/SKILL.md`)

## Structure

- `.github/copilot-instructions.md`: conventions ArcKit du projet
- `.github/prompts/`: commandes metier ArcKit (utilisables via `/` dans Copilot Chat)
- `.github/agents/`: agents specialises pour la recherche et la structuration
- `.github/skills/`: skills techniques (ADR, diagrammes, etc.)

## Categories

### Gouvernance (ArcKit)

Reference officielle ArcKit: https://github.com/tractorjuice/arc-kit

Cette categorie regroupe les artefacts lies a la gouvernance, au cadrage, a la conformite, au risque, a la strategy, au procurement et au pilotage.

#### Agents (gouvernance)

| Agent | Role |
|---|---|
| `arckit-aws-research` | Recherche AWS (services, patterns et recommandations Well-Architected). |
| `arckit-azure-research` | Recherche Azure (services, patterns et recommandations de reference). |
| `arckit-datascout` | Identification de sources de donnees externes (APIs, datasets, open data). |
| `arckit-framework` | Transformation des artefacts existants en framework structure et phasage. |
| `arckit-gcp-research` | Recherche Google Cloud (services, patterns et architecture framework). |
| `arckit-gov-code-search` | Recherche semantique dans les depots du gouvernement UK. |
| `arckit-gov-landscape` | Cartographie du paysage technologique UK Government sur un domaine. |
| `arckit-gov-reuse` | Detection de composants open source gouvernementaux reutilisables. |
| `arckit-grants` | Recherche de financements et subventions UK adaptes au projet. |
| `arckit-research` | Etude marche/build-vs-buy et analyse de fournisseurs/solutions. |

#### Skills (gouvernance)

| Skill | Role |
|---|---|
| `adr-generator` | Generation d'Architecture Decision Records (ADR) complets et traces. |

#### Prompts (gouvernance)

Les prompts de gouvernance correspondent a la majorite des commandes `arckit-*` de `.github/prompts/`.

Exemples: `arckit-requirements`, `arckit-risk`, `arckit-sobc`, `arckit-sow`, `arckit-stakeholders`, `arckit-strategy`, `arckit-tcop`, `arckit-traceability`, `arckit-conformance`, `arckit-principles-compliance`.

### Modelisation / Diagrammes

Cette categorie regroupe les outils de modelisation visuelle, generation de schemas et cartographie technique.

#### Skills (modelisation)

| Skill | Role |
|---|---|
| `c4-diagrams` | Generation de diagrammes C4 via PlantUML (Context, Container, Component, Deployment). |
| `d2-gen-azure` | Generation de diagrammes D2 depuis du code infra Azure (Terraform/Terragrunt/Bicep). |
| `drawio` | Generation de diagrammes draw.io (flowcharts, architecture, ERD, sequence, wireframes, etc.). |

#### Prompts (modelisation)

| Prompt | Description |
|---|---|
| `arckit-diagram` | Generation de diagrammes d'architecture (Mermaid/PlantUML C4). |
| `arckit-dfd` | Generation de Data Flow Diagrams (Yourdon-DeMarco). |
| `arckit-wardley` | Creation de Wardley Maps strategiques (positionnement et build-vs-buy). |
| `arckit-wardley.value-chain` | Decomposition des besoins en chaine de valeur pour Wardley Mapping. |
| `arckit-wardley.climate` | Analyse des patterns climatiques affectant les composants d'une Wardley Map. |
| `arckit-wardley.doctrine` | Evaluation de maturite doctrine (cadre Wardley). |
| `arckit-wardley.gameplay` | Analyse des options strategiques (gameplays) Wardley. |

#### Agents (modelisation)

Aucun agent dedie diagrammes dans `.github/agents/` a ce stade.

## Usage rapide

1. Ouvrir Copilot Chat dans VS Code.
2. Taper `/` pour voir les prompts disponibles.
3. Choisir une commande `arckit-*` adaptee a votre besoin.
4. Si necessaire, deleguer a un agent specialise (`.github/agents/`).

## Notes ArcKit

- Les artefacts d'architecture sont attendus dans `projects/`.
- Les templates sont dans `.arckit/templates/` (surcharges: `.arckit/templates-custom/`).
- Les identifiants documentaires suivent le format `ARC-{project}-{type}-v{version}`.
