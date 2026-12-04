---
id: provider-handoff
title: "Poursuivez votre travail avec un autre provider"
description: "Changez de provider sur le même CodingAgent, vérifiez que le contexte a été récupéré et configurez le Handoff automatique."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/fr/docs/provider-handoff
---

# Poursuivez votre travail avec un autre provider

Vous avez commencé une tâche et souhaitez la poursuivre avec un autre outil de programmation assistée par IA. Avec le **Handoff**, Kavor change d’outil sur le même CodingAgent et conserve la position du Node et ses Connections sur le Canvas.

Un **provider** est l’outil d’IA qui exécute le CodingAgent. La procédure s’applique aux providers pris en charge par Kavor. L’exemple part de Claude Code, passe à Codex et prévoit un second CodingAgent pour la revue.

## Avant de commencer

- Installez les providers de départ et d’arrivée sur le même ordinateur et connectez-vous à leurs services. Pour suivre l’exemple, préparez Claude Code et Codex. Le panneau des comptes dans l’en-tête permet de vérifier l’accès.
- Ouvrez un Workspace avec un projet d’essai. Sur le même Canvas, préparez un CodingAgent qui utilise le provider de départ pour réaliser la modification. Si vous souhaitez former un duo, ajoutez-en un autre avec le Role **Code Reviewer**. Un **Role** définit la mission et les instructions du CodingAgent.
- Lancez le CodingAgent chargé de l’implémentation avec **Relaunch**. Effectuez au moins un tour avec le provider de départ pour que le provider d’arrivée ait une conversation à consulter.

### Copiez ce prompt

Collez-le dans le CodingAgent qui utilise Claude Code. Choisissez un Workspace d’essai dans lequel vous pouvez créer ou modifier `README.md`.

```prompt
Ajoutez une section « Comment lancer les tests » au fichier README.md, sans modifier d’autres fichiers. Pour ce tour, examinez seulement le projet et indiquez la commande de test que vous avez trouvée. Si vous n’en trouvez aucune, dites-le. Attendez ma confirmation avant toute modification.
```

**Résultat attendu.** Claude Code indique la commande trouvée ou précise qu’il n’en a trouvé aucune. Le fichier reste inchangé. La réponse et la consigne de modifier uniquement le README vous aideront à vérifier la continuité.

## Changez de provider manuellement

Si vous savez déjà avec quel outil poursuivre, ouvrez la ligne du provider.

1. Sur le CodingAgent en cours d’utilisation, cliquez sur la ligne du provider, juste sous son nom. La commande s’appelle **Continue with another provider**.
2. Sélectionnez le provider d’arrivée, par exemple **Codex**. Lisez les détails de la transition et vérifiez **Model**, **Permission** et **Account** si ces informations s’affichent. Si le provider apparaît dans **Needs setup**, terminez l’installation ou la connexion selon le motif indiqué.
3. Cliquez sur **Switch to** suivi du nom du provider, par exemple **Switch to Codex**. Si un tour est en cours, Kavor attend qu’il se termine. Si le CodingAgent est inactif, la transition commence immédiatement.
4. Vérifiez que la ligne du même Node affiche le provider d’arrivée et que les Connections sont toujours visibles. Lors du premier passage, le provider d’arrivée ouvre sa propre session et peut lire ce que le provider précédent a enregistré. La session native d’origine reste chez le provider de départ. Si le nouveau provider ne démarre pas, consultez le message du Node et vérifiez quel provider est resté actif.

![Codex apparaît dans l’en-tête du même CodingAgent, avec la Connection toujours visible et une réponse qui rappelle la contrainte liée au README.](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*Dans cet exemple, le même CodingAgent passe de Claude Code à Codex et retrouve la contrainte définie avant le changement.*

[Voir le changement de provider et la vérification du contexte](https://agentkavor.com/fr/videos/switch-coding-agent-provider)

## Vérifiez que le contexte a été récupéré

Le nouveau provider s’affiche dans l’en-tête lorsque le changement a abouti. Pour vérifier qu’il a récupéré le contexte de la tâche, demandez un résumé dans le même CodingAgent avant d’autoriser la suite. Dans l’exemple, collez la demande ci-dessous une fois la session Codex prête.

```prompt
Avant toute modification, résumez la contrainte et la prochaine étape convenues dans la conversation précédente. Attendez ma confirmation.
```

**Résultat attendu.** Codex indique que les modifications se limitent à `README.md` et explique ce qu’il reste à faire. Si la réponse ne reprend pas cette contrainte, rappelez-la avant d’autoriser la modification. Si vous revenez manuellement à un provider déjà utilisé par ce CodingAgent, Kavor reprend la session précédente de ce provider et lui donne accès à ce qui s’est passé depuis le dernier changement.

## Quand Kavor peut changer de provider automatiquement

Si la capacité d’un provider est épuisée, Kavor peut chercher une autre option à la fin du tour. La rotation des comptes est prioritaire et utilise un autre compte chez le **même provider**. Un Handoff automatique change de **provider** et exige que Kavor confirme l’épuisement de la capacité des comptes éligibles chez le provider actuel. Un compte fixe, des données d’utilisation insuffisantes pour conclure ou de la capacité encore disponible peuvent laisser le CodingAgent sur le provider actuel.

1. Dans le menu de la ligne du provider, vérifiez **Automatic provider handoff** pour ce CodingAgent.
2. Pour **Workspace providers**, ouvrez le panneau des comptes de chaque provider dans l’en-tête et activez **Provider Auto Handoff** pour le provider de départ et au moins un provider d’arrivée. Ces commandes sont désactivées par défaut. Pour une liste propre au CodingAgent, cliquez sur **Change in Settings**, ouvrez **Collaboration** et sélectionnez **This CodingAgent's list**. Cochez le provider de départ et ceux que vous autorisez comme destinations.
3. Le provider d’arrivée doit être installé, disposer d’un compte connecté et avoir de la capacité disponible. Si un Role est attribué, le changement automatique peut utiliser un provider encore jamais utilisé par ce CodingAgent, à condition que Kavor confirme une combinaison de modèle et de niveau de raisonnement pour le compte. Si Kavor confirme que la combinaison est indisponible, il peut demander une alternative.

Pour vérifier un changement automatique, regardez si le même Node affiche un autre provider. En l’absence de destination éligible, le provider actuel reste actif.

![Réglages de Collaboration avec Automatic provider handoff activé et les options Workspace providers et This CodingAgent's list.](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*Dans Collaboration, choisissez la liste des providers autorisés pour les changements automatiques.*

[Comprenez les comptes et leur rotation chez un même provider](./coding-agent-accounts.md).
[Découvrez les commandes du CodingAgent](./coding-agent.md).
