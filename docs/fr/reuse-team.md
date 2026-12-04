---
id: reuse-team
title: "Ajoutez un Team et enregistrez votre équipe"
description: "Ajoutez un Team au Canvas, puis enregistrez les Nodes et les Connections d’une sélection pour les réutiliser."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/fr/docs/reuse-team
---

# Ajoutez un Team et enregistrez votre équipe

Si vous recréez la même équipe d’implémentation et de revue pour chaque projet, vous pouvez réutiliser sa structure. Kavor vous permet d’ajouter un **Team** du catalogue, puis d’enregistrer votre propre sélection pour la réutiliser.

Un **Team** est un ensemble réutilisable de **Nodes** et de **Connections**. Les Nodes sont les éléments du Canvas, par exemple un CodingAgent ou une Sticky Note. Les Connections relient ces éléments. Un Team peut inclure des CodingAgents dont les **Roles**, c’est-à-dire les missions, sont déjà définis.

Nous allons partir d’un modèle qui inclut l’implémentation et la revue, puis enregistrer une sélection plus petite à réutiliser dans un autre Workspace.

## Avant de commencer

Connectez-vous à Kavor et ouvrez un Workspace d’essai avec de la place sur le Canvas. L’enregistrement dans votre bibliothèque nécessite une connexion à Internet. Vous n’avez besoin d’installer un provider, comme Claude Code ou Codex, et de vous y connecter que pour démarrer le CodingAgent qui l’utilise.

## Créez une équipe à partir d’un modèle

Ouvrez la fiche du modèle pour vérifier les Roles avant de l’ajouter au Canvas.

1. Ouvrez **Roles & Teams** et sélectionnez l’onglet **Teams**.
2. Ouvrez **Build & Review Team**. Si ce modèle ne figure pas dans votre catalogue, choisissez-en un autre et vérifiez quels CodingAgents il inclut. Pour former le duo de cet exemple, recherchez les Roles **Full-Stack Engineer** et **Code Reviewer**.
3. Dans la fiche, cliquez sur **Add to Canvas**. Kavor ajoute les Nodes et les Connections ensemble, puis affiche la sélection sur le Canvas. Les CodingAgents reçoivent les Roles du modèle et restent **à l’arrêt**. Pour en lancer un, choisissez un provider si Kavor vous le demande, puis cliquez sur **Relaunch** dans le Node.

![La commande Add to Canvas ajoute l’équipe et ses Connections. Les CodingAgents restent à l’arrêt.](https://media.agentkavor.com/releases/3.0.0/guides/add-team/animation.b387736b3200.gif)

*Add to Canvas place la structure de l’équipe. Vous choisissez quand démarrer chaque CodingAgent.*

## Enregistrez votre propre équipe

Si vous voulez réutiliser seulement le duo ou si vous avez adapté la structure à votre projet, enregistrez les Nodes que vous souhaitez retrouver plus tard.

1. Sur le Canvas, faites glisser le pointeur depuis une zone vide pour sélectionner les Nodes du duo. Pour conserver aussi une Sticky Note qui décrit l’objectif, ajoutez-la à la sélection. Pour conserver une Connection, sélectionnez les deux Nodes qu’elle relie.
2. Faites un clic droit dans la zone sélectionnée, puis choisissez **Create Team from selection…**.
3. Saisissez `Implémentation et revue` dans **Name** et `Ingénierie` dans **Category**. Vérifiez l’aperçu, les listes **Nodes** et **Connections**, ainsi que les éléments exclus. Si la sélection change pendant la vérification, cliquez sur **Refresh review** lorsque l’option apparaît.
4. Cliquez sur **Create Team**. Dans **Roles & Teams → Teams → Yours**, retrouvez **Implémentation et revue**. Ouvrez le Team et utilisez **Add to Canvas** dans un autre Workspace pour vérifier que vous pouvez réutiliser la structure.

![Team enregistré ouvert dans Yours, avec le même ensemble de Nodes sur le nouveau Workspace.](https://media.agentkavor.com/releases/3.0.0/guides/save-reuse-team/poster.3d3685a8aee2.png)

*L’équipe passe de la sélection sur le Canvas à la bibliothèque Yours, puis peut être ajoutée à un autre Workspace.*

[Voir comment enregistrer et réutiliser un Team](https://agentkavor.com/fr/videos/save-reuse-team)

Le Team conserve la structure que vous avez vérifiée, notamment les Roles, les Guardrails des Connections incluses et le texte intégral des Sticky Notes sélectionnées. Les sessions, les identifiants et les conversations restent hors du Team. Relisez le texte des notes avant de les enregistrer dans la bibliothèque liée à votre compte. Chaque ajout crée une équipe indépendante sur le Canvas.

[Apprenez à répartir les responsabilités entre les CodingAgents](./agents-and-roles.md).
