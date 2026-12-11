---
id: coding-agent
title: "CodingAgent dans Kavor : votre harness préféré au sein d'un graphe"
description: Choisissez un provider, conservez son expérience native et reliez le CodingAgent au contexte, aux outils et aux participants appropriés.
kind: guide
lastReviewedAt: 2026-11-03
canonicalUrl: https://agentkavor.com/fr/docs/coding-agent
---

# CodingAgent dans Kavor : votre harness préféré au sein d'un graphe

Un CodingAgent est votre agent de programmation exécuté dans l'interface native de son provider, désormais visible
comme participant du Canvas.

Kavor ne remplace pas chaque harness par un chat générique. Il conserve l'expérience du provider et ajoute une
structure autour d'elle : responsabilité explicite, contexte accessible, outils, autres CodingAgents et limites que
vous pouvez inspecter.

![Sélecteur de provider dans la toolbar Kavor avant l'ajout d'un CodingAgent au Canvas.](https://media.agentkavor.com/demos/coding-agent-provider-selector/poster.22c2dccb70c5.jpg)

[Voyez le choix du provider en vidéo →](https://agentkavor.com/fr/videos/coding-agent-provider-selector)

## Ce que possède un CodingAgent

Chaque CodingAgent représente une session distincte. Le Node conserve la configuration et l'état nécessaires à ce
rôle, notamment le provider choisi et, lorsque celui-ci les propose, le modèle, le niveau d'effort, les permissions
et la session native.

Le provider est un réglage du CodingAgent, pas un autre type de Node. Le sélecteur comprend :

- Anthropic Claude Code ;
- OpenAI Codex ;
- Google Antigravity ;
- xAI Grok ;
- SST OpenCode.

Quand vous ajoutez un CodingAgent depuis la toolbar, vous choisissez d'abord le provider. Vous configurez ensuite la
session pour le travail. Les options peuvent différer, car Kavor préserve les capacités réelles de chaque harness au
lieu de prétendre qu'ils partagent tous le même contrat.

## Comptes, utilisation et rotation

Vous pouvez suivre l'utilisation des providers dans l'en-tête et ouvrir le panneau **Accounts** pour ajouter des
comptes, choisir ceux qui participent à chaque Workspace et utiliser la sélection **Automatic** ou un compte fixe.
La connexion native reste disponible ; configurer d'autres comptes est facultatif et ne remplace pas la connexion
des applications du provider.

Le [guide CodingAgent Accounts](./coding-agent-accounts.md) explique les fenêtres d'utilisation, la répartition
entre Workspaces, la copie initiale des préférences, le changement avec continuité de session et les limites de
chaque provider.

## Ce qu'il peut faire seul

Sans Connection, un CodingAgent reste une session provider-native dans le Workspace. Vous pouvez dialoguer, utiliser
les outils du harness et choisir son répertoire de travail. Ce répertoire peut se trouver hors de la racine du
Workspace lorsque le rôle exige un autre dépôt ou worktree ; l'association reste explicite dans la session.

Le Node aide déjà à séparer les contextes : une session peut enquêter pendant qu'une autre implémente. Sans graphe,
le contexte partagé dépend toutefois encore de ce que vous fournissez dans chaque conversation.

La Connection transforme la session isolée en participant d'un système de travail.

### Fournir un fichier ou une capture dans la saisie

Dans une session ouverte, vous pouvez coller des fichiers du presse-papiers système ou des images PNG/JPEG. Kavor
insère une référence sans créer de File ni de Connection sur le Canvas. Vérifiez le chemin et rédigez la demande
avant de l'envoyer ; interpréter l'image dépend toujours du harness.

Le [guide Terminal](./terminal.md#coller-des-fichiers-et-images-dans-la-saisie-dune-session) explique la procédure,
les limites et la différence entre une référence collée et une ressource conservée dans le graphe.

## Démarrer, redémarrer ou arrêter l’exécution

Le Node et le processus du provider sont deux choses différentes. Un CodingAgent peut rester sur le Canvas lorsque son exécution est arrêtée.

- **Start** démarre une session arrêtée dans le répertoire sélectionné. Répéter Start sur une session en cours ne crée pas un autre processus.
- **Restart** ferme le processus actuel et démarre son remplaçant, en conservant le compte, la racine de travail et l’intention de reprendre la session native. Cela n’efface pas l’historique et n’annule pas les changements du projet.
- **Shutdown** arrête l’exécution sans supprimer le Node ni l’historique natif. Utilisez Start pour le relancer.

Kavor affiche les étapes de préparation et indique si le provider est prêt ou si le démarrage a échoué. L’authentification,
les approbations d’outils et les confirmations MCP restent sous votre contrôle. La préférence **Skip trust prompts**,
décrite ci-dessous, concerne spécifiquement la confiance accordée au dossier et à ses hooks ; elle n’autorise pas à
répondre à d’autres dialogues de manière générale.

En cas d’échec, lisez l’erreur avant de réessayer. Corrigez le répertoire manquant, l’installation, l’authentification ou l’autre prérequis indiqué, puis utilisez **Retry**. Une nouvelle tentative n’est ni la session précédente ni la preuve que la tâche a été exécutée.

## Mettez en hibernation les CodingAgents inactifs

L’hibernation libère la mémoire d’un CodingAgent que personne n’utilise et le ramène, dans la même session, lorsqu’il
est nécessaire. Hiberner est le même Shutdown que d’habitude, et se réveiller le même Start : la reprise de la session
et le choix du compte suivent les règles normales de démarrage.

L’hibernation est désactivée par défaut. Pour l’activer dans tous les Workspaces :

1. Ouvrez **Settings → Agents**.
2. Activez **Hibernate idle CodingAgents**.
3. Dans **After idle for**, choisissez 1 h, 2 h, 4 h, 8 h ou 24 h. À l’activation, 2 h est déjà sélectionné.

Chaque CodingAgent peut avoir sa propre règle. Dans l’onglet **Session** des paramètres du CodingAgent, le champ
**Hibernate when idle** propose **Use Kavor setting**, la valeur par défaut qui affiche le réglage actuel, **Never** ou
l’une des durées de la liste. Ce choix s’applique même lorsque le paramètre de Kavor est désactivé et prend effet
immédiatement.

### Ce qui compte comme inactif

Un CodingAgent est inactif lorsque, pendant toute la durée choisie, il n’y a eu ni tour, ni saisie de votre part dans
le terminal, ni message livré, ni événement de hook du provider. Ouvrir le CodingAgent ou lui donner le focus remet le
décompte à zéro.

Il n’hiberne jamais tant qu’il :

- travaille ou a du travail en arrière-plan ;
- a une question ou une approbation en attente ;
- a un message retenu ou en file d’attente qui lui est destiné ;
- est en plein changement de provider ou de compte.

Lorsque cela prend fin, le décompte doit de nouveau atteindre la durée complète.

### Comment il apparaît en hibernation

Le statut affiche **Hibernated** avec un anneau vide. Le dernier écran est estompé, avec **Hibernated** et
**Click or type to wake** au centre. Cet écran n’apparaît que tant que Kavor reste ouvert : après un redémarrage de
Kavor, la zone affiche seulement le badge **Hibernated**. Dans le tableau d’état, un CodingAgent en hibernation compte
comme Idle.

Un CodingAgent en hibernation le reste lorsque Kavor redémarre ; Kavor ne le démarre pas à l’ouverture.

### Ce qui le réveille

- cliquer dessus, lui donner le focus ou taper dans la zone du terminal. Ce que vous tapez pendant son réveil est
  conservé et envoyé dès que la session est prête ;
- un message d’un autre CodingAgent ;
- un message de Chat qui arrive par un Channel ;
- un Trigger ou une autre opération de Kavor qui a besoin qu’il soit en cours d’exécution.

Pendant le réveil, le statut affiche **Waking…**. Un message destiné à un CodingAgent en hibernation démarre le
destinataire, attend qu’il soit prêt et est livré une seule fois, avec le même mode de livraison et les mêmes
Guardrails que pour un destinataire en cours d’exécution. Un message retenu ne le réveille pas ; il se réveille
lorsque vous l’approuvez.

Un CodingAgent que vous avez arrêté avec **Shutdown** n’est réveillé ni par les messages ni par les Triggers. Pour le
Chat, il continue de répondre qu’il faut utiliser `/start`.

Si le démarrage échoue, le CodingAgent affiche l’erreur réelle, comme pour tout échec de démarrage, et reste arrêté.
Le message qui a tenté de le réveiller échoue avec cette erreur, visible pour l’expéditeur, et les suivants restent en
file d’attente jusqu’à ce que quelque chose le démarre.

## Démarrer sans confirmation de confiance

**Skip trust prompts** évite que le démarrage interactif géré par Kavor s’interrompe pour vous demander si vous faites
confiance au dossier ou à ses hooks. Cette préférence est **activée par défaut**, y compris pour les CodingAgents
existants qui n’ont pas encore de valeur enregistrée. Elle appartient au Node, pas au Workspace ni à un réglage global.

Elle vise le **répertoire effectif de démarrage** : la racine du Workspace, un répertoire choisi dans **Working directory**
ou le répertoire associé au CodingAgent. Elle s’applique aux nouveaux démarrages, aux reprises et aux redémarrages
gérés par Kavor, avec le compte Main comme avec les comptes gérés par Kavor.

**N’ouvrez pas de code inconnu en comptant sur la confirmation de confiance comme barrière.** En choisissant un dossier
où travailler avec cette préférence activée, vous acceptez le contenu que le provider charge depuis un dépôt de
confiance. Cela inclut les hooks du projet lui-même, pas seulement les hooks d’intégration de Kavor.

### Modifier la préférence avant le prochain démarrage

1. Ouvrez **Settings** dans le CodingAgent et repérez **Skip trust prompts** dans la section **Startup**, sous **Permission**.
2. Désactivez l’option si vous souhaitez que le provider utilise son comportement natif de confiance.
3. Vérifiez aussi **Working directory** et **CLI args**. Une configuration native explicite reste prioritaire.
4. Appliquez le changement avec l’action de démarrage affichée dans le panneau — **Save & restart**, **Start** ou sa
   confirmation intégrée. Redémarrer met fin à l’exécution en cours ; changer seulement l’interrupteur ne le fait pas.

**Applies on next start** signifie que le changement prend effet au prochain démarrage. Lorsqu’une session est en cours,
un changement qui n’a pas encore été appliqué apparaît comme **Pending — applies on next start**. Fermer le panneau
n’enregistre pas le brouillon, ne redémarre pas le provider et ne répond pas à une demande déjà affichée.

Si l’application du changement échoue, le panneau conserve le brouillon et l’erreur pour vous permettre de corriger le
problème et de réessayer. Désactiver la préférence fait cesser les mécanismes fournis par Kavor pour éviter ces
confirmations et sa réponse automatique à la confirmation du dossier ; cela n’annule pas les actions déjà exécutées
et ne révoque pas la confiance enregistrée par le CLI lui-même. Un dossier déjà approuvé peut ne plus faire l’objet
d’une demande de confirmation.

Changer de provider conserve la préférence. Cloner le Node, effectuer un Fork pris en charge ou copier le Node sur le
Canvas conserve aussi sa valeur, même si vous l’avez désactivée. Cela ne transforme pas une copie du Node en copie de
la conversation native.

### L’effet dépend du provider

| Provider | Ce qui change au démarrage |
| --- | --- |
| **Codex** | Kavor déclare le dossier effectif comme fiable et dispense de la confirmation des hooks, y compris ceux du dépôt. Cela ne change pas le préréglage des permissions des outils. |
| **Claude Code** | Kavor répond à l’écran de confiance du dossier lorsqu’il le reconnaît de manière sûre. Cet écran peut apparaître brièvement. L’approbation du MCP du projet reste séparée. |
| **Antigravity** | Kavor déclare le dossier comme fiable dans la configuration de démarrage, sans enregistrer cette préférence de confiance dans le fichier natif. |
| **Grok** | Kavor demande au CLI de faire confiance au dossier. Grok peut lui-même enregistrer cette confiance dans son fichier natif. |
| **OpenCode** | Il n’y a pas de confirmation de confiance pour le dossier ou les hooks. L’interrupteur est désactivé avec la mention **Not required** ; sa valeur est conservée pour un futur changement de provider, sans appliquer de mécanisme de contournement à OpenCode. |

Kavor n’écrit pas dans les fichiers natifs de confiance. Cela n’empêche pas le provider lui-même d’enregistrer une
décision : Claude Code peut mémoriser le dossier accepté dans `.claude.json`, et Grok dans `trusted_folders.toml`.

Avec Claude Code, Kavor confirme uniquement l’écran de confiance du dossier qu’il reconnaît, au maximum une fois par
démarrage, et vérifie que **Yes, I trust this folder** est sélectionné avant d’envoyer la confirmation. Si l’écran n’est
pas reconnu ou si vous avez déjà commencé à interagir avec la session, il ne répond pas automatiquement. Dans le
répertoire personnel, Claude Code peut ne conserver cette confiance que pour la durée de la session et la redemander
au prochain démarrage.

Si une mise à jour du CLI modifie la demande ou la manière de l’éviter, la confirmation peut apparaître normalement
dans le Terminal. Lisez ce qui est demandé et répondez vous-même ; cette préférence ne promet pas de supprimer tous
les dialogues.

### Ce que la confiance dans le dossier permet de charger

Faire confiance ne consiste pas seulement à masquer un avertissement. Chaque provider applique ses propres règles
au contenu du projet :

- **Codex :** configuration du projet dans `.codex`, règles, serveurs MCP déclarés et hooks.
- **Claude Code :** configuration, hooks, instructions, règles, skills et permissions déclarées par le dépôt.
  Des autorisations comme `permissions.allow` et `additionalDirectories` deviennent admissibles selon les règles natives.
- **Antigravity :** `AGENTS.md`, `GEMINI.md`, règles et skills dans `.agents`, agents personnalisés, plugins, hooks et configuration MCP.
- **Grok :** configuration MCP et LSP, hooks, instructions, skills, permissions, plugins et workflows du projet, ainsi que
  le chargement de `.envrc`.

Ce contenu peut affecter la session avant la première demande au modèle. Des hooks peuvent s’exécuter à l’ouverture
du CodingAgent ; découvrir une skill, une règle ou un script ne signifie toutefois pas qu’ils s’exécutent tous
automatiquement. L’effet dépend du contenu, de la configuration et des règles natives du provider.

Vérifiez donc l’origine et le contenu du dépôt avant de le démarrer comme dépôt de confiance. Désactivez la préférence
**avant de démarrer le CodingAgent dans ce répertoire** si vous souhaitez conserver la demande native. Ce n’est pas
un mode isolé pour analyser du code hostile, ni une garantie qu’un provider déjà configuré reposera la question.

### La confiance ne remplace pas les autres approbations

**Skip trust prompts** ne choisit pas de préréglage de permissions, n’accorde pas d’autorisations d’outils et ne vous
connecte pas au provider. Les permissions déclarées par le projet lui-même peuvent s’appliquer selon les règles
natives une fois la confiance accordée, comme indiqué ci-dessus.
L’authentification, les consentements initiaux du provider, les approbations d’outils et les autres dialogues restent
régis par le contrat natif. La préférence ne modifie pas non plus les Connections, les Guardrails ou `Allow workspace editing`.

Avec **Claude Code**, le `.mcp.json` du dépôt conserve sa propre approbation des serveurs MCP. Kavor n’y répond pas et
n’écrit pas de configuration pour l’approuver. Cette confirmation est distincte de l’intégration MCP de Kavor.

Les arguments natifs explicites dans **CLI args** l’emportent sur les valeurs par défaut générées en cas de conflit.
Une sous-commande native ne reçoit pas les mécanismes générés par Kavor pour éviter ces confirmations. Dans Codex,
une option `-c` concernant un autre réglage, comme le choix du modèle, n’annule pas la confiance générée pour le dossier ;
une configuration qui remplace la même clé de confiance peut le faire. Désactiver l’interrupteur ne neutralise pas
non plus une option de confiance que vous avez fournie vous-même.

## Séparer le travail avec des Git worktrees

Une nouvelle conversation sépare le contexte. Un Git worktree sépare aussi le checkout, avec son propre répertoire, ses fichiers et son index. Deux CodingAgents peuvent travailler sur des branches distinctes sans changer celle du checkout partagé.

Dans le contrôle **Git** du CodingAgent :

1. Choisissez la référence de départ et un nom de worktree.
2. Utilisez **Create** pour créer un worktree géré sous `.worktrees/` et l’associer à ce CodingAgent.
3. Ou choisissez **Use** sur un worktree existant pour sélectionner son répertoire.
4. Vérifiez la racine et la branche affichées avant de demander des modifications ou des commits.

**Workspace root → Use** ramène le CodingAgent à la racine du Workspace sans supprimer l’ancien worktree. Créer ou sélectionner un worktree pour l’agent ne change pas la branche, l’index ou les fichiers du checkout partagé. Le merge et le nettoyage ultérieurs sont des décisions séparées.

Lorsque l’association Git d’un CodingAgent en cours change, Kavor le relance dans la racine choisie en conservant l’identité native pour la reprise lorsque le provider le permet. Une session volontairement arrêtée reste arrêtée. Si la reprise échoue, l’erreur reste visible pour correction et Retry ; le changement de racine ne prouve pas que la session est prête.

Un worktree n’est pas une copie complète de l’environnement local. Les dépendances installées et les fichiers non suivis, comme la configuration locale, peuvent être absents. Préparez les prérequis du projet sans copier automatiquement les identifiants. Un chemin absent ou un worktree invalide doit être corrigé avant le démarrage, pas remplacé silencieusement par un autre répertoire.

Supprimer un worktree n’est pas supprimer son Node. Kavor refuse de supprimer ou de finaliser un worktree encore référencé par un autre CodingAgent. Si le dossier a été supprimé hors de Kavor, vérifiez l’état Git et réparez l’association avant de continuer.

## Travailler avec plusieurs Git roots

Un dossier de Workspace peut contenir plusieurs dépôts. Kavor traite chaque dépôt que vous confirmez comme une **Git root** du Workspace, et chaque root garde sa propre branche, ses modifications, ses commits et ses opérations distantes. Un dossier de Workspace qui est un seul dépôt, sans dépôts imbriqués, garde la mise en page à dépôt unique d'aujourd'hui.

**Détecter et confirmer les roots.** Kavor cherche les dépôts dans le dossier du Workspace et les liste sous **Detected** (Détectés), avec leur chemin relatif, par exemple `kavor-web/packages/ui-kit`. Rien ne change sur le disque tant que vous ne choisissez pas **Add** (Ajouter), qui fait du dépôt une root et la sélectionne. Pour ajouter un dépôt non détecté, utilisez **Add root…** (Ajouter une root…), qui ouvre le sélecteur de dossiers au niveau du Workspace. Kavor refuse un dossier hors du Workspace, un dossier qui n'est pas un dépôt, et un dossier qui est déjà une root.

La détection est volontairement limitée. Kavor ne détecte pas le worktree d'une root, y compris le worktree géré d'un CodingAgent, et ignore les submodules Git, car leur dépôt parent les gère. Il saute les dossiers ignorés par le dépôt qui les contient, comme `node_modules` ou les sorties de build, et s'arrête à une profondeur fixe. Un dépôt détecté reste listé jusqu'à ce que vous l'ajoutiez ; il n'existe pas d'action de rejet. Un dépôt qui apparaît plus tard, par exemple après un clone, s'affiche comme détecté et ne bloque jamais rien.

**Retirer une root.** **Remove root** (Retirer la root) retire le dépôt de la liste du Workspace et le renvoie dans **Detected**. Ses fichiers restent sur le disque. Kavor refuse de retirer une root à laquelle un CodingAgent est fixé, et indique ces CodingAgents pour que vous les déplaciez ou les détachiez d'abord.

**Travailler par root.** Le sélecteur de branche liste toutes les roots dans une colonne **Repositories** (Dépôts), avec l'état et la synchronisation de chacune. Sélectionner une root limite les contrôles Git, les références, la recherche et les actions à cette root ; les autres roots ne changent pas. Kavor ne change ni ne crée jamais de branche dans plusieurs roots à la fois. Dans **Changes** (Modifications), chaque root est un groupe au-dessus de Staged, Unstaged et Conflicts, avec sa branche et son nombre de fichiers. Le compositeur affiche **Commit to** (Commit dans) avec la root et la branche sélectionnées, et un commit ne prend que les fichiers indexés de cette root. **Commit + Push** ne pousse que cette root. La barre d'état affiche l'état le plus défavorable parmi les roots et le nombre de dépôts détectés.

**Choisir une root pour un CodingAgent.** Par défaut, un CodingAgent s'ouvre dans le dossier du Workspace et voit tous les projets ; son état Git et ses modifications sont affichés par root. Dans son popover Git Root, vous pouvez le fixer à une root, soit sur le checkout partagé de cette root, soit dans un de ses worktrees. Il s'ouvre alors dans cette root ou ce worktree, et Changes n'affiche que cette root. Changer de root redémarre le CodingAgent et reprend la même session lorsque le provider le permet. Les états occupés qui désactivent déjà ce choix restent valables.

Limite : les roots ne sont trouvées qu'à l'intérieur du dossier du Workspace. Un dépôt situé en dehors ne peut pas être une root.

**Limite connue :** si le dossier du Workspace passe par un raccourci de dossier (symlink), un CodingAgent fixé à une root peut ne pas afficher son élément Git dans la barre d'état, et le panneau Changes peut lister toutes les roots pour ce CodingAgent. Sous Windows, la même chose peut se produire si la lettre du lecteur est enregistrée en minuscule. Les actions Git agissent toujours sur la bonne root. La correction arrive dans la prochaine version.

## Explorer une autre voie avec Fork

**Fork** crée un autre CodingAgent à partir de l’historique natif d’une session existante. La source reste indépendante ; le nouveau Node reçoit une autre identité de session et une Connection avec le demandeur du Fork.

Utilisez-le pour explorer une alternative sans recommencer la conversation, ou pour séparer une investigation à partir d’un contexte établi. Définissez ensuite l’objectif et la condition d’arrêt du nouveau CodingAgent.

Le support dépend du provider et de la version installée. Claude Code, Codex, Grok et OpenCode disposent d’une intégration Fork ; Antigravity ne propose pas cette capacité dans Kavor. Une session native pouvant être bifurquée doit exister. Si l’historique est indisponible ou si le provider refuse l’opération, Kavor signale l’échec au lieu de présenter une conversation vide comme un Fork.

Fork ne crée pas de branche Git, ne prépare pas les dépendances et n’isole pas les fichiers à lui seul. Par défaut, la nouvelle session utilise la racine de la source ; choisissez un worktree distinct et préparé si l’alternative nécessite aussi une isolation du code. Copier-coller un Node du Canvas ne remplace pas Fork : la copie ne transporte pas l’historique natif de la session.

## Échangez via Channels

Vous pouvez aussi parler à ce même CodingAgent via un Channel, à commencer par WhatsApp. L'agent reste sur le desktop avec le contexte et les limites de son Workspace ; la conversation distante ne remplace pas le harness et ne crée pas un autre agent cloud. Consultez [Agent Kavor et Channels](./agent-kavor.md) pour configurer la conversation et son destinataire.

Vous pouvez demander au CodingAgent de publier un résultat dans une conversation activée de ce Workspace, même si
le travail a commencé sur le desktop. Cet envoi choisit une destination explicite : ce n'est ni un message à un autre
CodingAgent ni une diffusion à tous les Channels. Une réponse à une demande humaine conserve la conversation d'origine.
Voyez [comment recevoir des nouvelles sans lancer une autre demande WhatsApp](./agent-kavor.md#recevez-des-nouvelles-sans-lancer-une-autre-demande-whatsapp).

Le même guide explique la préparation automatique de l'audio reçu, la conservation de l'original et les limites réelles
des images et vidéos. Ces fonctions ne font pas de tous les providers des lecteurs universels et ne contournent pas
les approbations du desktop.

### Notifications d'attention dans vos Channels

Lorsqu'un CodingAgent s'arrête sur une question ou une approbation, Kavor envoie une notification dans la conversation
de Channel dont la demande a lancé ce travail. Les autres travaux notifient le groupe du Workspace, ou votre
conversation personnelle lorsque le Workspace n'en a pas. La notification nomme le Workspace et le CodingAgent.

Lorsque le fournisseur le permet, vous répondez à la notification directement là, avec des boutons ou une liste sur
WhatsApp, et le CodingAgent continue dans la même session. La notification se termine ensuite par l'origine de la
réponse : **Answered here**, **Answered in Kavor**, ou **Answered on** l'autre Channel. Si la demande disparaît avant
que quiconque ait répondu, elle se termine par **No longer waiting**. Une notification répondue ou fermée ailleurs ne
peut plus recevoir de réponse depuis le Channel.

Dans la 3.0.2, vous pouvez répondre à ces demandes depuis un Channel :

- **Claude Code** 2.1.337 ou ultérieure : approbations et questions. La boîte de dialogue du terminal reste visible, et
  la première réponse, venue du Channel ou du terminal, l'emporte.
- **OpenCode** : questions et approbations.
- **Grok** 1.0.104 sur macOS et Linux : questions, approbations et plans. Un plan est approuvé ou maintenu en
  planification, avec un retour facultatif.
- **Codex** : questions asynchrones de gpt-6.2-sol et gpt-6.2-astra sur codex-cli 0.172.0 pour macOS sur Apple silicon.

Chaque autre question ou approbation envoie tout de même une notification, à laquelle vous répondez dans Kavor. Limites
du fournisseur :

- **Claude Code** en dessous de 2.1.337 reçoit sa réponse dans Kavor. L'elicitation MCP reçoit toujours sa réponse dans
  le terminal.
- **Codex** : les approbations reçoivent leur réponse dans le terminal, et leur notification montre la demande en
  lecture seule.
- **Grok** sous un profil sandbox, sous Windows ou sur une autre version reçoit sa réponse dans Kavor.
- **Antigravity** reçoit sa réponse dans Kavor.

## Ce qu'il gagne dans le graphe

Un CodingAgent peut travailler avec tout Node accessible par un chemin de Connections valides dans son composant.
Chaque ressource n'a pas besoin de lui être directement reliée.

Les Connections directes impliquant un CodingAgent ont des rôles précis :

| Connection | Ce qu'elle ajoute |
| --- | --- |
| **CodingAgent + Specification** | Place intention, périmètre et critères durables dans le graphe. Elle peut porter `specification_read_only`. |
| **CodingAgent + Sticky Note** | Ajoute une mémoire informelle partagée pour décisions ouvertes, progression et findings. Elle peut porter `sticky_note_read_only`. |
| **CodingAgent + File** | Rend explicite une source canonique du filesystem. Elle peut porter `file_read_only`. |
| **CodingAgent + Terminal** | Permet d'exécuter des commandes, suivre des processus et consulter les preuves du shell. Elle peut porter `terminal_read_only`. |
| **CodingAgent + WebBrowser** | Permet d'observer et d'utiliser les pages réelles de ce WebBrowser dans le même état visible par l'humain. |
| **CodingAgent + CodingAgent** | Réunit les participants dans un même composant. Les CodingAgents accessibles peuvent échanger des messages asynchrones et consulter le contexte nécessaire à leur coordination. |
| **Trigger + CodingAgent** | Sélectionne cette session active comme cible directe d'un prompt planifié. Un Trigger ne démarre pas une session que vous avez fermée. |

L'accessibilité n'efface pas les contrats directs. Si la Connection exacte entre un CodingAgent et une ressource
possède un Guardrail, cette restriction continue de régir la paire même si un autre chemin existe dans le graphe.

## Schémas utiles

### Implémenter à partir d'un contrat

Reliez une Specification, un CodingAgent au rôle d'Implementer et un Terminal. L'agent lit le contrat à sa source,
ne modifie que le périmètre nécessaire, exécute les vérifications et enregistre les outputs dans la Specification.

L'intention reste ainsi hors de l'historique de conversation et les preuves demeurent dans le Workspace.

### Séparer implémentation et revue

Utilisez des sessions distinctes pour l'Implementer et le Reviewer. Tous deux accèdent à la même Specification et
aux mêmes preuves, mais reçoivent une question différente.

L'Implementer demande « comment respecter le contrat ? ». Le Reviewer demande « le résultat respecte-t-il vraiment
le contrat et quels risques subsistent ? ». Cette séparation réduit le risque que la revue hérite automatiquement
des hypothèses de l'auteur.

### Combiner des providers sans créer un concours

Des providers différents peuvent participer au même graphe. Combinez-les lorsqu'une autre interface, un autre modèle
ou une autre approche de raisonnement améliore une responsabilité concrète.

N'ajoutez pas un provider uniquement pour augmenter le nombre d'agents. Définissez d'abord le rôle, le résultat
attendu et la condition d'arrêt, puis choisissez le harness qui sert le mieux le travail.

### Travailler avec une page active

Connectez un WebBrowser lorsque la tâche dépend d'une véritable interface web. Vous continuez à voir et utiliser les
mêmes onglets ; le CodingAgent peut naviguer, interagir, attendre des changements et capturer des preuves sans
reconstruire la page à partir de texte copié dans le chat.

Le WebBrowser peut rester actif lorsque vous changez de Workspace et revenir dans le même état. L'agent poursuit
ainsi un travail déjà autorisé sans recharger la page à chaque changement de contexte visuel.

![CodingAgent et WebBrowser connectés sur le Canvas](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

[Voyez le CodingAgent et le WebBrowser travailler ensemble →](https://agentkavor.com/fr/videos/web-browser-node)

### Consulter la session actuelle d'un autre CodingAgent

Un CodingAgent accessible peut parcourir passivement, page par page, les tours terminés de la session provider-native
actuelle d'un autre CodingAgent. Cette lecture récupère le raisonnement, les preuves et le contexte qui ne sont pas
encore devenus un message ou un output durable.

Elle n'envoie aucune entrée au provider, n'active pas la session consultée et ne remplace pas un message lorsque
l'autre agent doit agir, décider ou répondre. Si la session change pendant la pagination, l'ancienne continuation
est refusée ; le lecteur doit recommencer pour ne pas mélanger des historiques différents.

## Un graphe pratique

```text
Specification — Implementer — Reviewer
                    │            │
                  Terminal    Sticky Note
                    │
                   File
```

Les lignes représentent des Connections sans direction persistée. Tous les Nodes appartiennent au même composant
accessible. L'Implementer exécute le contrat, le Reviewer produit une évaluation indépendante et la Sticky Note garde
les questions ou findings visibles pour la décision humaine.

Ce schéma n'est pas une séquence automatique. Les messages coordonnent les handoffs ; les Specifications et autres
ressources préservent ce qui doit survivre aux sessions ; vous décidez quand le travail est accepté.

## Un meilleur prompt initial

Pour un Implementer :

Collez dans l’Implementer avec une Specification prête à implémenter, les Files utiles et un Terminal accessibles. Le Reviewer doit partager le graphe pour recevoir la demande.

```prompt
Implémente uniquement le périmètre défini dans la Specification accessible. Avant de modifier le code, identifie
les Files et vérifications pertinents. Utilise le Terminal pour produire des preuves, enregistre le résultat comme
output de la Specification et demande au Reviewer une évaluation indépendante. Arrête-toi si une décision
nécessaire sort du contrat.
```

**Résultat attendu:** Une livraison délimitée consigne les changements et contrôles réels, puis demande une revue. Tout contexte ou choix contractuel manquant est signalé.

Pour un Reviewer :

Utilisez avec le Reviewer après identification de la livraison et stabilisation du commit ou diff par l’Implementer. Rendez la Specification et les preuves accessibles.

```prompt
Compare l'implémentation et les preuves aux critères de la Specification. Recherche les comportements incorrects,
scénarios manquants, régressions et risques opérationnels. Enregistre des findings concrets avant de proposer des
changements et n'approuve pas seulement parce que les tests existants ont réussi.
```

**Résultat attendu:** La revue rapporte des findings vérifiables ou les critères examinés sans blocage identifié. Des tests existants réussis ne remplacent pas la revue.

## Exemple : un handoff que le Reviewer peut vérifier

Imaginez une correction du formulaire d'inscription. La Specification exige qu'un e-mail invalide affiche un
message, que l'envoi soit bloqué et qu'un e-mail valide continue de fonctionner. Utilisez le graphe ci-dessus et
gardez Builder et Reviewer dans des sessions distinctes.

Demande au Builder :

Utilisez avec le Builder après adaptation de la Specification au formulaire réel. Gardez Terminal et Reviewer dans le même graphe ; la publication est hors périmètre.

```prompt
Implémente la validation définie dans la Specification. Préserve le comportement du parcours valide. Exécute les
tests pertinents dans le Terminal et consigne les fichiers modifiés, commandes et résultats. Envoie ensuite au
Reviewer le handle de la Specification et le commit ou diff exact à revoir. Signale les points en suspens et
arrête-toi avant de publier.
```

**Résultat attendu:** Le Builder identifie la livraison et référence le contexte canonique de revue, sans prétendre avoir exécuté des contrôles non réalisés.

Un handoff utile identifie la livraison plutôt que de copier toute la conversation :

> L'implémentation se trouve dans le commit indiqué dans les outputs de la Specification. Les tests d'e-mail invalide,
> vide et valide ont réussi dans le Terminal Checks. Examine les critères et les parcours d'échec dans ce commit.
> Consigne les findings avec fichier, scénario et preuve ; réponds lorsque tu as terminé. Ne modifie pas le code
> pendant cette revue.

Demande au Reviewer :

Utilisez avec le Reviewer lorsque la livraison référencée est stable. Rendez Specification et Sticky Note accessibles et autorisez l’inscription de la revue dans la note.

```prompt
Lis le contrat et examine la livraison référencée. Vérifie chaque critère, reproduis les scénarios pertinents et
ajoute tes conclusions à la Sticky Note. Distingue un défaut démontré d'une hypothèse. Si tu trouves un blocage,
explique quel comportement échoue et renvoie le travail au Builder pour correction.
```

**Résultat attendu:** Les critères reçoivent une évaluation étayée. Les findings reviennent au Builder ; le manque de preuves est une limite, pas une approbation.

Le résultat attendu est un changement identifiable, une revue indépendante et votre décision fondée sur des preuves.
Si le Builder modifie encore la livraison, attendez qu'il stabilise le résultat ou délimitez explicitement ce qui est
prêt à être revu. Deux agents examinant des révisions différentes du code n'évaluent pas la même livraison.

## Limites importantes

- Un CodingAgent n'obtient pas d'accès par proximité visuelle ; un chemin de Connections doit exister.
- Référencer un Node dans un message ne lui accorde pas l'accès.
- La lecture passive de la session d'un autre CodingAgent ne l'active pas et ne transfère pas une décision durable
  dans la Specification.
- Un Guardrail limite la paire directe à laquelle il appartient ; ce n'est pas une politique globale du Workspace.
- Les messages coordonnent le travail, mais ne doivent pas être le seul lieu d'une décision durable.
- Les providers ne proposent pas nécessairement les mêmes modèles, permissions, événements ou opérations de session.
- Un Trigger remet un prompt à une session active ; il n'étend pas les permissions et ne garantit pas qu'un effet
  externe se produise exactement une fois.
- Avec `Allow workspace editing`, un CodingAgent peut contrôler les sessions et supprimer des Nodes accessibles dans le cadre de la demande autorisée. Cela ne permet ni de modifier les Guardrails ni de contourner les approbations humaines. Consultez les [limites d’édition du Canvas](./coding-agents-and-canvas.md#allow-workspace-editing).
  restent humaines.

## Avant de démarrer la session

Vérifiez :

- la responsabilité de ce CodingAgent ;
- le résultat observable qu'il doit produire ;
- les Nodes qui doivent être accessibles ;
- les Guardrails nécessaires sur les Connections directes ;
- si provider, modèle et effort correspondent au risque de la tâche ;
- si vous faites confiance au dossier et au contenu que le provider y charge, et quel est l’état de **Skip trust prompts** ;
- où préserver décisions, progression et preuves ;
- avec qui il doit communiquer et quand il doit s'arrêter.

Un CodingAgent ne devient pas puissant grâce à un prompt plus long. Il devient plus utile quand responsabilité,
contexte, outils, collaboration et limites forment un ensemble cohérent.

Poursuivez avec [Comment choisir les CodingAgents et définir les rôles](./agents-and-roles.md), découvrez
[comment les CodingAgents voient et construisent le Canvas](./coding-agents-and-canvas.md) ou consultez la
[matrice des Connections prises en charge](./connections.md).
