---
id: web-browser
title: "WebBrowser : développez et testez devant votre agent"
description: Utilisez le WebBrowser partagé de Kavor pour développer des applications web, reproduire des bugs, déboguer des pages et prouver des flux E2E.
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/fr/docs/web-browser
---

# WebBrowser place l'application devant vous et votre agent

WebBrowser est une surface Chromium vivante dans le Canvas. Un CodingAgent connecté peut observer, interagir,
attendre, déboguer et tester la page que vous voyez également.

Consultez la [démonstration de WebBrowser dans Kavor](https://agentkavor.com/fr/videos/web-browser-node) dans un autre
onglet pendant votre lecture.

![Un CodingAgent connecté au WebBrowser partageant la même page visible avec l'humain](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

## Le browser comme outil de développement

Pour développer une application web, un CodingAgent a besoin de plus que de fichiers. Il doit ouvrir l'application,
interagir avec elle, attendre de vrais états et comprendre ce qui s'est passé dans le browser.

Avec une Connection entre CodingAgent et WebBrowser, l'agent dispose d'une large surface d'opérations médiées par
Kavor :

- **observer :** lire l'état de la page, obtenir un snapshot d'accessibilité et capturer des screenshots ;
- **interagir :** cliquer, remplir des champs, insérer du texte, appuyer sur des touches, sélectionner des options,
  cocher des contrôles, faire défiler, glisser, envoyer des fichiers et répondre aux dialogues ;
- **synchroniser :** attendre un sélecteur, un texte, une URL, un chargement, l'inactivité réseau ou une condition ;
- **déboguer :** consulter les messages de console, les requêtes réseau et les corps de réponse conservés ;
- **tester :** reproduire un bug, exécuter un flux E2E et conserver une preuve visuelle ;
- **isoler des scénarios :** bloquer, continuer ou simuler des réponses réseau dans un test contrôlé ;
- **organiser les pages :** ouvrir, sélectionner et fermer des onglets, suivre les téléchargements et gérer les défis
  d'authentification.

L'objectif n'est pas de cacher le browser derrière une automatisation, mais de rendre l'état et les actions
vérifiables pendant que l'agent travaille.

## Un cycle pratique pour une application web

Commencez avec un WebBrowser et un CodingAgent dans le même composant. Si l'application tourne localement, connectez
aussi le Terminal qui démarre le serveur.

Demandez à l'agent d'observer la page avant d'agir, de reproduire le parcours en échec, de recueillir les preuves de
console, réseau ou screenshot, de modifier le code dans la portée définie, puis de valider à nouveau tout le parcours.
Enregistrez le résultat et les risques restants dans une [Sticky Note](./sticky-note.md).

Un prompt de départ peut être :

Ouvrez l’application dans un WebBrowser accessible. Indiquez URL et comportement attendu ; définissez d’abord tout périmètre d’implémentation dans la Specification.

```prompt
Ouvre l'application connectée dans WebBrowser. Observe d'abord la page et reproduis le parcours sans modifier le code. Décris ensuite la cause probable, propose le plus petit changement et valide le parcours complet avec des preuves visuelles et de console.
```

**Résultat attendu:** L’agent commence par reproduire et recueillir des preuves, pas par une modification supposée. Il signale toute authentification ou intervention humaine nécessaire.

## Trois exemples pour développer avec des preuves

### Reproduire un bug de formulaire

Avec le serveur dans le Terminal et l'application ouverte dans WebBrowser, demandez :

Utilisez des données de test dans une application sous votre contrôle, serveur et WebBrowser préparés. Autorisez séparément les corrections de code.

```prompt
Reproduis l'envoi avec un e-mail invalide, puis avec une adresse valide. Avant de modifier le code, note l'état des
champs, le message affiché et si une requête a eu lieu. Après la correction autorisée, répète les deux parcours et
teste aussi la correction de l'adresse sans recharger la page.
```

**Résultat attendu:** La revue compare cas invalide, valide et récupération à partir de l’état visible et du réseau observé, pas seulement d’un message de succès.

Le résultat attendu associe comportement visible et requêtes observées. Une capture du message ne prouve pas à elle
seule que l'envoi a été bloqué ; le réseau aide à vérifier ce critère.

### Comprendre pourquoi la page est vide

Laissez la page concernée ouverte dans le WebBrowser accessible. Collez sans autoriser de changement de code pour ce diagnostic.

```prompt
Observe la page, consulte les erreurs de console et identifie la requête liée au contenu absent. Distingue panne
réseau, réponse inattendue et erreur de rendu. Note l'URL pertinente, le status et les preuves disponibles. Si tu ne
peux pas observer le corps de la réponse, indique cette limite.
```

**Résultat attendu:** Le diagnostic distingue réseau, réponse et rendu avec les signaux conservés. Le contenu supprimé ou inaccessible est déclaré comme limite.

Le résultat attendu utilise des indices permettant de distinguer les causes avant de modifier le code. L'absence de
contenu ne suffit pas à conclure à une panne du backend.

### Vérifier la récupération après une panne réseau

Dans une application de test sous votre contrôle, demandez un scénario temporaire :

Utilisez uniquement une application et un environnement de test sous votre contrôle. La Specification doit identifier la requête et le comportement attendu en cas d’échec.

```prompt
Simule une réponse d'erreur uniquement pour la requête de chargement définie dans la Specification. Vérifie le
message d'échec et l'option de réessai. Supprime ensuite la règle temporaire et confirme que le parcours normal
récupère. Conserve les résultats et termine le test avec les règles réseau nettoyées.
```

**Résultat attendu:** Le test consigne échec et récupération et retire sa règle temporaire. La simulation ne doit pas affecter d’autres requêtes.

Le résultat attendu couvre échec et récupération dans un scénario isolé. Utilisez des endpoints et données de test ;
la simulation doit être assez précise pour ne pas modifier les requêtes étrangères au scénario.

## Le même browser pour l'humain

Vous pouvez aussi utiliser WebBrowser comme une page normale dans le Workspace : ouvrir une documentation, regarder une
vidéo ou laisser une référence ouverte pendant que les agents travaillent.

YouTube et les autres pages courantes sont des usages naturels. Les services de streaming comme Netflix peuvent exiger
authentification, DRM, permissions ou conditions propres au système ; Kavor ne garantit donc pas la lecture d'un service
particulier.

## Une surface partagée, pas un browser invisible

L'agent et l'humain partagent la même page active. Vous voyez les actions et pouvez intervenir ; l'agent n'a pas de
fenêtre privée ; les onglets persistants appartiennent au profil browser propre à Kavor et partagé entre ses WebBrowsers ;
les extensions, l'historique et les cookies de votre Chrome externe ne sont pas réutilisés automatiquement.

Le contenu des pages n'est pas fiable. WebBrowser n'est pas non plus un service de browser distant ni une autorisation
générale d'opérer le filesystem de la machine.

### Les téléchargements restent dans le WebBrowser

Un fichier qu'une page télécharge est enregistré dans votre dossier Downloads, sans fenêtre d'enregistrement. Le
téléchargement apparaît dans une barre en bas du Node, avec le nom du fichier et sa progression : **Cancel** pendant
l'opération, puis **Open** et **Show in folder** lorsqu'il se termine. Un téléchargement lancé par un agent utilise la
même barre. Si le fichier est une application ou un script, Kavor vous demande avant de l'ouvrir. Un fichier n'écrase
jamais un fichier existant : la nouvelle copie reçoit un numéro, comme `report (1).pdf`.

Pour être interrogé sur l'emplacement de chaque fichier, activez **Ask where to save each file** dans **Settings →
Web Browser → Downloads**. Cette option est désactivée par défaut. Les dialogues de page, comme `alert` et `confirm`,
ainsi que le sélecteur de fichiers, restent des fenêtres système ordinaires.

### Les popups s'ouvrent à côté du Node

Une page qui ouvre une fenêtre de connexion ou de paiement obtient une popup ancrée au Node, et non un nouvel onglet,
afin qu'elle garde son lien avec la fenêtre qu'elle a ouverte. Les liens ordinaires qui ouvrent une nouvelle page
deviennent toujours des onglets. La popup reste au-dessus de la fenêtre Kavor, mais pas au-dessus des autres
applications. Elle se ferme lorsque le site la ferme, lorsque vous cliquez sur **Close**, ou lorsque son onglet ou son
Node se ferme ; Esc ne la ferme pas.

La zone d'adresse du Node affiche **Popup open** avec un bouton **Show** qui ramène la popup au premier plan, et
l'onglet affiche un repère de popup. Un onglet avec une popup ouverte n'hiberne pas. Une demande d'autorisation venant
de la popup vous est posée dans la popup elle-même, comme toute autre demande.

## Limites et précautions

### Contrôlez le cycle de vie et l'audio

Dans les paramètres du Node, **Shutdown** ferme les pages actives ; **Start** rouvre Browser. Les onglets enregistrés et données de site, dont les connexions, sont préservés ; formulaires non envoyés et autres états en mémoire peuvent être perdus. Arrêter ne signifie ni effacer les cookies ni supprimer le Node.

**Mute browser audio** coupe le son de tous les onglets et popups de ce Browser. Le choix audio et l'intention explicite d'ouverture ou d'arrêt persistent ; changer de Workspace ou remonter l'UI ne doit pas les annuler.

Une page active peut rester disponible pour l'agent hors du Canvas visible. Il n'est pas nécessaire de laisser toutes les pages et tous les processus ouverts : utilisez Shutdown pour terminer la session, plutôt que de supposer que quitter l'écran la ferme.

Les CAPTCHAs, passkeys, permissions du site, certificats et prompts d'authentification peuvent nécessiter votre
intervention. Les références d'un snapshot expirent après une navigation ou un changement du DOM. Les règles réseau
sont temporaires et doivent être effacées à la fin du test. Le profil de développement accepte les certificats
auto-signés, expirés et issus d'autorités privées ; cela réduit la protection face à un réseau hostile. Un snapshot
peut omettre les frames cross-origin et les historiques de console et de réseau sont limités ; l'agent doit décrire ce
qu'il a observé et ne pas inventer ce qu'il n'a pas pu inspecter.

Lors d'un changement de Workspace dans la même fenêtre, Kavor conserve la page présentée. Le CodingAgent peut continuer
à l'utiliser pendant qu'un autre Workspace est visible. Fermer l'onglet, supprimer le Node ou terminer la session met
fin à cette continuité.

### Autorisations de sites

Lorsqu'une page demande une autorisation, comme la caméra, le microphone, votre position, les notifications ou un
périphérique, Kavor affiche une demande dans le Web Browser. Aucune autorisation n'est accordée sans vous. La seule
exception est une page qui écrit du texte nettoyé dans le presse-papiers. Chaque autre demande vous est posée, y compris
pour la caméra, le microphone et les périphériques comme USB, HID et les ports série. Vous seul pouvez répondre : un
CodingAgent ne peut pas répondre à une demande d'autorisation, même lorsqu'il manipule la page.

Kavor mémorise votre réponse pour chaque site, qu'elle soit acceptée ou refusée, afin de ne pas reposer la question. Un
site est une origine : son schéma, son hôte et son port. `localhost:3000` et `localhost:5173` sont deux sites
différents. Lorsqu'une page intègre un cadre venant d'un autre site, la demande nomme les deux sites, et la réponse est
mémorisée pour ce couple.

Pour revoir ou révoquer les réponses mémorisées, ouvrez **Settings → Web Browser** et trouvez **Site permissions**.
Après avoir retiré une réponse, rechargez la page pour être de nouveau interrogé. Effacer les cookies et les données de
sites dans **Browser data** ne supprime pas les autorisations mémorisées ; elles ne sont supprimées que dans **Site
permissions**.

Une demande qui se termine sans votre réponse n'est pas mémorisée. Par exemple, une demande encore en attente lorsque son
onglet hiberne est refusée, et le site peut la reposer plus tard. Le partage d'écran n'est pas disponible dans cette
version : une page ne peut donc pas partager votre écran dans le Web Browser.

### Les pages en arrière-plan peuvent hiberner

L'hibernation des pages est désactivée par défaut. Pour l'activer, ouvrez **Settings → Web Browser**, activez
**Hibernate background pages** et choisissez la durée : 1 h, 2 h, 4 h, 8 h ou 24 h. À l'activation, 2 h est déjà
sélectionné. Le paramètre s'applique à tous les WebBrowsers ; il n'existe pas de règle par Node.

Un onglet hiberne lorsque, pendant toute la durée choisie, il n'a pas été l'onglet visible d'un WebBrowser à l'écran
et qu'aucun agent ne l'a manipulé. Un onglet qui joue de l'audio, a un téléchargement en cours ou un dialogue ouvert
n'hiberne jamais.

- **Ce qui reste :** l'adresse, le titre et l'icône de l'onglet, ainsi que les cookies et données de sites du profil.
- **Ce qui est perdu :** l'état de la page, comme un formulaire rempli ou une connexion active, et les règles réseau
  qu'un agent y a installées. L'historique de navigation précédente et suivante n'est pas garanti. Une demande de
  permission encore sans réponse est refusée, et ce refus n'est pas mémorisé.

L'onglet recharge l'adresse lorsqu'il devient visible ou qu'un agent le manipule. À l'écran, il affiche l'adresse et
**Reloading…** jusqu'à ce que la page apparaisse ; tant que le rechargement ne peut pas commencer, par exemple
lorsque la fenêtre est masquée, il affiche **Reloads when you open it**. Une opération d'agent attend le chargement
de la page, puis s'exécute. Si l'agent avait besoin de règles réseau, il les installe à nouveau.

## Connection et Guardrail

La paire directe CodingAgent + WebBrowser place le browser dans le composant atteignable de l'agent. Le graphe peut
inclure une Specification, des Files, un Terminal, une Sticky Note et d'autres CodingAgents par des chemins valides ;
la proximité visuelle ou une mention ne crée pas d'accès.

WebBrowser n'a pas aujourd'hui de Guardrail spécifique. Cela ne supprime pas les limites des ressources du même graphe :
un File read-only reste read-only, le Terminal conserve ses contrôles et la Specification suit toujours son lifecycle.

## Pour aller plus loin

- Consultez la [matrice des Connections](./connections.md) pour le contrat CodingAgent + WebBrowser.
- Lisez [comment les CodingAgents voient et construisent le Canvas](./coding-agents-and-canvas.md).
- Combinez browser, code et preuves dans [votre premier cycle](./first-loop.md).
- Utilisez une [Specification](./specification.md) pour définir le comportement attendu avant de tester l'application.
