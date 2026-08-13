# Skill Recorder Analyzer

**Transformez une session Skill Recorder en skill réutilisable pour un agent.**

**Langues :** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · Français · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer est un `SKILL.md` composé uniquement d’instructions, destiné aux agents capables d’inspecter des fichiers et des images locaux. Il lit une session de travail enregistrée, reconstitue l’intention de l’utilisateur et l’ordre des opérations, puis transforme le processus observé en skill réutilisable et généralisée.

Ce projet analyse des données de session existantes ; **ce n’est ni un enregistreur d’écran ni un moteur de rejeu d’actions**. Il n’est affilié ni à Microsoft, ni à GitHub, ni à Hermes Agent.

## Fonctionnalités

- Lecture de la chronologie, de la narration facultative, du flux d’événements et des images clés nécessaires.
- Vérification croisée des applications, titres de fenêtres, URL, changements du presse-papiers et commandes du terminal.
- Séparation de l’objectif réel de l’utilisateur et des activités d’interface ou du bruit d’enregistrement.
- Production d’une analyse structurée avec intention, confiance, preuves et étapes ordonnées.
- Généralisation d’un exemple en `SKILL.md` réutilisable, remplacement des valeurs fixes par des jetons et priorité aux API natives, CLI et outils de fichiers.

## Fonctionnement

1. Lire `bundle.json` comme chronologie principale.
2. Utiliser `narration.json` pour ancrer l’analyse dans l’objectif exprimé par l’utilisateur.
3. Examiner `events.jsonl` pour confirmer URL, commandes, changements d’application et détails du presse-papiers.
4. Consulter uniquement les images nécessaires pour lever une ambiguïté.
5. Corréler les preuves, supprimer les détours et décrire le flux réel.
6. Proposer un `SKILL.md` généralisé avec gestion des entrées, cas limites et règles de sortie.

## Structure de session attendue

| Chemin | Rôle |
| --- | --- |
| `session.json` | Métadonnées comme la plateforme et la durée |
| `bundle.json` | Chronologie ordonnée et images associées |
| `events.jsonl` | Événements d’application, navigateur, presse-papiers et terminal |
| `narration.json` | Transcription facultative de la narration |
| `frames/` | Images clés extraites |
| `video.json` | Métadonnées facultatives de la vidéo d’écran |
| `analysis.json` | Analyse existante, le cas échéant |

## Installation

Placez `SKILL.md` dans le répertoire de skills utilisé par votre agent. Exemple Codex :

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## Exemples

```text
Analyse cette session Skill Recorder : /path/to/session
```

```text
Transforme ce flux enregistré en SKILL.md réutilisable et généralise les détails spécifiques.
```

## Sortie

La sortie comprend un titre court, une intention en une phrase, la confiance et sa justification, des étapes ordonnées avec applications et références, ainsi qu’une procédure de skill réutilisable.

## Confidentialité et sécurité

Les sessions peuvent contenir des titres de fenêtres, URL, aperçus du presse-papiers, captures d’écran, commandes de terminal et narration. Vérifiez la session avant de la partager ou de demander à un agent de la traiter. N’enregistrez ni ne publiez jamais de mots de passe, clés API, jetons d’accès, documents privés ou autres informations confidentielles.

Ce dépôt contient uniquement le fichier d’instructions ; il ne contient aucune session enregistrée ni donnée utilisateur. La skill ne téléverse pas de données elle-même, mais l’agent ou le service utilisé peut traiter les fichiers selon ses propres paramètres et politiques.

## Limites

- La session doit respecter la structure Skill Recorder attendue, sinon l’entrée devra être mappée manuellement.
- Une session incomplète ou sans narration peut rendre l’intention ou les règles métier implicites ambiguës.
- Un enregistrement montre ce qui s’est passé, mais pas nécessairement pourquoi c’était correct ; vérifiez les skills générées avant toute action importante.

## Attribution

La méthodologie s’appuie sur le projet open source [Skill Recorder](https://github.com/microsoft/skill-recorder) de Microsoft, avec des prompts adaptés de Hermes Agent Skill. Ce dépôt fournit la skill d’analyse, et non l’application Skill Recorder.

## Licence

MIT. Voir la déclaration de licence dans [`SKILL.md`](SKILL.md).
