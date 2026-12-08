---
id: settings
title: "Settings dans Kavor : catégories, portée et rétention des données"
description: Trouvez chaque réglage de Kavor, sachez s'il s'applique au Workspace ou à tout Kavor et contrôlez combien de temps les données sont conservées.
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/fr/docs/settings
---

# Settings dans Kavor : catégories, portée et rétention des données

Settings regroupe les préférences de Kavor dans une seule fenêtre. La colonne de gauche sépare ce qui s'applique au
Workspace ouvert de ce qui s'applique à tout Kavor, et la page **Storage & retention** indique l'espace occupé par
chaque type de données et la durée pendant laquelle il est conservé.

## Ouvrir Settings

Cliquez sur le bouton **Settings** dans l'en-tête du Workspace. La fenêtre s'ouvre au-dessus de l'application et se
ferme avec **×**, **Esc** ou un clic à l'extérieur.

La première fois, elle s'ouvre sur **Details & roots**. Ensuite, elle rouvre la dernière catégorie utilisée.

Lorsqu'une mise à jour est prête, la catégorie **System** affiche un point cyan, et le bouton de l'en-tête conserve
l'indicateur de mise à jour.

## Ce qui s'applique au Workspace et ce qui s'applique à tout Kavor

La colonne de gauche comporte deux groupes :

- **WORKSPACE**, avec le nom du Workspace ouvert juste en dessous. Ces réglages ne s'appliquent qu'à ce Workspace.
- **KAVOR**. Ces réglages s'appliquent à tous les Workspaces.

Le sous-titre de chaque page rappelle la portée : "Applies to" suivi du nom du Workspace dans Details & roots et "Applies to
all Workspaces" dans les pages du groupe Kavor.

Lorsqu'un réglage a une portée différente de celle de sa page, il porte le badge **This Workspace** à côté de son nom.
Aujourd'hui, seul **Workspace effects**, dans Appearance & performance, est concerné : les effets sont enregistrés par
Workspace, même si la page s'applique à tout Kavor.

## Catégories

| Catégorie | Groupe | Contenu |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details** (nom affiché dans l'en-tête et dans le sélecteur de Workspaces, et dossier racine du Workspace), **Documentation roots** et **Diagrams folder**. |
| **Appearance & performance** | Kavor | Le **Performance profile**, qui limite les effets optionnels dans tout Kavor, et les **Workspace effects**, enregistrés par Workspace. Le profil **Reduced**, et **Auto** lorsque le rendu est limité, conserve aussi 2 000 lignes d'historique dans les nouveaux Terminals et n'affiche pas les images dans les terminaux. |
| **Agents** | Kavor | L'hibernation des CodingAgents inactifs. |
| **Web Browser** | Kavor | **Browser data**, pour effacer l'historique, les fichiers en cache, les cookies et les données de sites du profil partagé des Web Browsers, **Site permissions** (la liste des réponses mémorisées, à revoir et à révoquer là), et l'hibernation des pages en arrière-plan. |
| **Storage & retention** | Kavor | Les limites de rétention de chaque type de données et le nettoyage manuel. Consultez [Storage & retention](#storage-retention). |
| **Privacy** | Kavor | L'aperçu de la dernière réponse de l'agent dans les notifications système et l'envoi d'analyses anonymes d'utilisation et de performances. |
| **System** | Kavor | **Background operation**, **Software update** (y compris **Include unstable releases**) et les informations du build. |

Le déplacement d'un réglage n'a pas changé son comportement : chacun reste enregistré et appliqué comme auparavant.

Pour les roots et le dossier des Diagrams, consultez
[Specification](./specification.md#organiser-specifications-et-diagrams-avec-documentation-roots) et
[Diagrams](./diagrams.md). Les comptes des providers se trouvent dans le groupe **Accounts** de l'en-tête, et non dans
Settings ; consultez [CodingAgent Accounts](./coding-agent-accounts.md).

## Storage & retention

Par défaut, Kavor limite la quantité de données qu'il conserve. Sans ce nettoyage, les anciens messages, les backups de
migration et les caches grossissent indéfiniment. La rétention est activée dès la création d'un profil, et vous pouvez
modifier chaque limite sur cette page.

### Ce que contrôle chaque ligne

| Ligne | Par défaut | Options |
| --- | --- | --- |
| **Messages between CodingAgents** (avec les destinataires de chaque message) | 180 jours | 30, 90, 180 ou 365 jours, ou Forever |
| **Channel messages** | 180 jours | 30, 90, 180 ou 365 jours, ou Forever |
| **Migration backups** | Les 3 plus récents | Last 1, Last 3 ou Last 5 |
| **Web Browser cache** (cache HTTP et cache de code du profil partagé) | 1 GB | 256 MB, 512 MB, 1 GB ou 2 GB |
| **Kavor Code Cache and GPU caches** | 512 MB au total | 256 MB, 512 MB ou 1 GB |
| **Terminal recovery and history of deleted Nodes** | Supprimés au prochain nettoyage | Aucune option |
| **Crash reports** | 30 jours | 7, 30 ou 90 jours |

Fonctionnement de chaque limite :

- **L'âge d'un message se compte à partir de sa création.** Un message entre CodingAgents plus ancien que la limite est
  supprimé avec ses destinataires.
- **Channel messages** comprend les enregistrements de traitement des Channels et la transcription de l'Agent. Un
  message supprimé part avec la demande adressée à l'Agent, la réponse de l'Agent et les enregistrements des pièces
  jointes. L'expiration des pièces jointes WhatsApp au bout de sept jours reste inchangée.
- **Migration backups** désigne les copies `kavor.before-schema-v*` que Kavor crée avant de migrer la base de données.
  Les plus récentes sont conservées, dans la limite fixée. Les autres fichiers `kavor.before-*`, comme les copies que
  vous avez faites à la main, ne sont jamais touchés.
- **Un cache qui dépasse sa limite est vidé entièrement**, car il est impossible de supprimer uniquement les entrées
  les plus anciennes.
- **Le Kavor Code Cache et les caches GPU** restent ouverts tant que Kavor tourne. Lorsqu'ils dépassent leur limite,
  ils sont vidés au prochain démarrage de Kavor. Leur taille baisse après ce redémarrage, et la ligne n'affiche pas
  d'espace libéré par le nettoyage.
- **Ce qui reste d'un Terminal supprimé**, sa récupération et son historique, disparaît au prochain nettoyage.

L'espace libéré dans la base de données de Kavor est réutilisé par la base elle-même. La page indique donc ce qui a été
supprimé, mais le fichier de la base ne diminue pas.

### Jamais supprimé

- un message dont la livraison est retenue, en file d'attente ou pas encore livrée ;
- une conversation de Channel non terminée, comme une question en attente ;
- un message cité dans l'historique des réponses d'une livraison non terminée, ou dans un changement de provider en
  cours, jusqu'à ce que celui-ci se termine ;
- les cookies et les données de sites du Web Browser ;
- la récupération et l'historique d'un Terminal qui existe encore ;
- le backup que Kavor est en train de restaurer ou à partir duquel il migre.

Le pied de page résume cette liste.

### Quand un ancien message a déjà été supprimé

Un message plus récent peut répondre à un autre que la rétention a déjà supprimé. Le message plus récent reste en
place ; dans l'historique des réponses, l'emplacement de l'ancien affiche **Earlier message removed by retention**. La
lecture de la session ou du message continue de fonctionner.

Répondre directement à un message supprimé échoue avec une erreur indiquant que le message n'existe plus, et rien
n'est envoyé. Cela vaut pour les messages entre CodingAgents comme pour les Channel messages.

### Quand le nettoyage s'exécute

Le premier nettoyage s'exécute 10 minutes après le démarrage de Kavor, puis toutes les 24 heures. Il tourne en
arrière-plan, sans bloquer l'interface ni retarder la livraison des messages.

Une limite modifiée s'applique à partir du prochain nettoyage. D'ici là, la ligne affiche
**Applies at the next cleanup**. Modifier une limite ne demande pas de confirmation, car rien n'est supprimé à ce
moment-là.

### Nettoyer maintenant

1. Ouvrez **Settings → Storage & retention**.
2. Cliquez sur **Clean up now**.

Pendant le nettoyage, le bouton est désactivé et affiche **Cleaning up…**. Une fois terminé, le haut de la page
affiche par exemple "Last cleanup: today 09:12 · freed 412 MB". Dans le tableau, la taille de chaque ligne est mise à
jour et, en dessous, apparaît l'espace libéré par cette ligne, par exemple "−120 MB last cleanup".

Avant le premier nettoyage, le haut de la page affiche **No cleanup yet**. Une taille encore en cours de mesure
apparaît sous la forme "—", et une taille illisible apparaît comme **Unavailable**.

### Si le nettoyage échoue

Le haut de la page affiche **Last cleanup failed** avec la raison. Les données restent telles quelles : le nettoyage
ne supprime jamais seulement une partie d'un message et de ses destinataires. L'échec d'une ligne n'empêche pas le
nettoyage des autres.

## Limites

- La rétention ne supprime pas les transcriptions natives des CLIs des providers, comme celles de Claude Code ou de
  Codex.
- Les cookies et les données de sites ne sont supprimés que lorsque vous utilisez **Browser data**, dans
  **Web Browser**.
- Le fichier de la base de données de Kavor ne rétrécit pas après un nettoyage ; l'espace est réutilisé en interne.
