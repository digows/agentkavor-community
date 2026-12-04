---
id: apply-role
title: "Attribuez un Role à un CodingAgent"
description: "Attribuez un Role à un CodingAgent et vérifiez les instructions et les réglages du modèle qu’il utilise."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/fr/docs/apply-role
---

# Attribuez un Role à un CodingAgent

Quand un CodingAgent réalise une modification et qu’un autre la relit, redéfinir leurs responsabilités à chaque conversation prend du temps. Dans Kavor, attribuez un **Role** à chacun et vérifiez ses réglages directement sur le Canvas.

Un **Role** définit la mission du CodingAgent. Il réunit des instructions, des préférences de modèle et de niveau de raisonnement, ainsi qu’une identité visuelle. Le **provider** est l’outil d’IA qui exécute le CodingAgent, par exemple Claude Code ou Codex.

Dans cet exemple, un CodingAgent réalise une petite modification et l’autre en fait la revue. Attribuez **Full-Stack Engineer** au premier, puis répétez les étapes avec **Code Reviewer** pour le second.

## Avant de commencer

Connectez-vous à Kavor et ouvrez un Workspace qui contient au moins un CodingAgent sur le **Canvas**, l’espace qui réunit les Nodes et leurs Connections. Au besoin, ajoutez un CodingAgent depuis la barre d’outils et choisissez **Claude Code**. Pour tester la session, installez le provider et connectez-vous à son service. La session peut rester fermée pendant la configuration d’un CodingAgent à l’arrêt.

## Attribuez le Role d’implémentation

Si le CodingAgent utilise encore les instructions par défaut, ouvrez le sélecteur de son Node pour lui attribuer un Role avant de commencer.

1. Dans l’en-tête du CodingAgent chargé de l’implémentation, ouvrez l’onglet **ROLE**. Si un Role est déjà attribué, cliquez sur **Change Role** pour afficher la liste.
2. Recherchez **Full-Stack Engineer** et sélectionnez-le. Pour une première attribution, le panneau affiche **Assign Full-Stack Engineer?**. Si vous remplacez un Role, le panneau affiche les deux noms.
3. Lisez ce qui va se passer, puis cliquez sur **Confirm**. Si le CodingAgent est à l’arrêt, Kavor enregistre le Role pour le prochain démarrage et laisse le processus à l’arrêt.

[![Onglet ROLE ouvert à côté du CodingAgent, avec la question Assign Full-Stack Engineer? et le bouton Confirm.](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*Le panneau ROLE indique le rôle qui sera attribué et l’effet de la confirmation.*

Si le CodingAgent est déjà en cours d’exécution, la confirmation redémarre immédiatement le processus et interrompt le tour en cours. Attendez la fin du tour si vous souhaitez laisser le CodingAgent terminer sa tâche. Selon le provider et la session, Kavor reprend la session existante ou en ouvre une autre qui lit la conversation précédente. Par exemple, si votre installation de Claude Code permet d’appliquer le nouveau Role à la reprise, la conversation se poursuit dans la même session. Lisez l’effet indiqué dans le panneau avant de confirmer. Si Kavor bloque le changement, consultez le motif affiché avant de réessayer.

## Vérifiez les instructions et le modèle utilisé

Après la confirmation, le panneau **ROLE** affiche les informations utiles pour vérifier l’attribution.

- Rouvrez **ROLE**. Vous y trouverez **Full-Stack Engineer**, l’icône du Role et ses instructions dans la section **Prompt**. Le Node adopte l’identité visuelle du Role et conserve le nom que vous avez choisi pour le CodingAgent.
- Consultez **Role defaults** pour voir les préférences du Role par provider. Dans **This CodingAgent**, vérifiez **Requested**. La ligne **Running**, lorsqu’elle est disponible, indique les réglages que le processus utilise. Comparez les deux si vous avez défini des préférences propres au CodingAgent ou si le provider a refusé les réglages demandés.
- Si vous avez un second CodingAgent, attribuez-lui **Code Reviewer**. Le Canvas indique désormais qui réalise la modification et qui la relit. Chacun garde son propre processus et sa propre session.

[Découvrez comment répartir les responsabilités sur le Canvas](./agents-and-roles.md).
