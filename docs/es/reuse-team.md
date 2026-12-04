---
id: reuse-team
title: "Añade un Team y guarda el tuyo"
description: "Añade un Team al Canvas, guarda tu propia selección y reutilízala en otro Workspace."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/es/docs/reuse-team
---

# Añade un Team y guarda el tuyo

Si montas el mismo equipo de implementación y revisión en cada proyecto, guarda la estructura para reutilizarla. En Kavor puedes añadir un **Team** del catálogo y guardar tu propia selección para más adelante.

Un **Team** es una estructura reutilizable de **Nodes** y **Connections**. Los Nodes son elementos del Canvas, como un CodingAgent o una Sticky Note. Las Connections enlazan esos elementos. Un Team puede incluir CodingAgents con responsabilidades predefinidas, llamadas **Roles**.

En este ejemplo usarás una plantilla con Roles de implementación y revisión, y guardarás una selección más pequeña para reutilizarla en otro Workspace.

## Antes de empezar

Inicia sesión en Kavor y abre un Workspace de práctica con espacio libre en el Canvas. Mantén la conexión a Internet para guardar en tu biblioteca. Instala un provider, como Claude Code o Codex, e inicia sesión en él cuando vayas a iniciar el CodingAgent que lo usa.

## Monta un Team a partir de una plantilla

Abre los detalles de la plantilla para ver quién hace qué antes de añadir el Team al Canvas.

1. Abre **Roles & Teams** y selecciona la pestaña **Teams**.
2. Abre **Build & Review Team**. Si la plantilla no está en tu catálogo, elige otra y consulta qué CodingAgents incluye. Para la pareja del ejemplo, busca los Roles **Full-Stack Engineer** y **Code Reviewer**.
3. En los detalles, haz clic en **Add to Canvas**. Kavor inserta juntos los Nodes y las Connections y muestra la selección en el Canvas. Los CodingAgents tienen los Roles de la plantilla y quedan **detenidos**. Para usar uno, elige el provider si se te solicita y haz clic en **Relaunch** en ese Node.

![Add to Canvas inserta el Team y sus Connections. Los CodingAgents quedan detenidos.](https://media.agentkavor.com/releases/3.0.0/guides/add-team/animation.b387736b3200.gif)

*Add to Canvas coloca la estructura del Team. Inicia cada CodingAgent cuando lo necesites.*

## Guarda tu versión del Team

Si solo quieres reutilizar la pareja o has adaptado la estructura a tu proyecto, guarda los Nodes que quieras volver a usar.

1. Arrastra desde una zona vacía del Canvas para seleccionar los Nodes de la pareja. Si quieres guardar una Sticky Note con el objetivo de la tarea, inclúyela en la selección. Para conservar una Connection, incluye los dos Nodes que enlaza.
2. Haz clic con el botón derecho en el área seleccionada del Canvas y elige **Create Team from selection…**.
3. Escribe `Implementación y revisión` en **Name** e `Ingeniería` en **Category**. Comprueba la vista previa, las listas **Nodes** y **Connections** y los elementos que quedaron fuera. Si la selección cambia durante la revisión, haz clic en **Refresh review** cuando aparezca.
4. Haz clic en **Create Team**. En **Roles & Teams → Teams → Yours**, busca **Implementación y revisión**. Abre el Team y usa **Add to Canvas** en otro Workspace para comprobar que puedes reutilizar la estructura.

![El Team guardado está abierto en Yours y se ve la misma estructura de Nodes en el nuevo Workspace.](https://media.agentkavor.com/releases/3.0.0/guides/save-reuse-team/poster.3d3685a8aee2.png)

*Guarda una selección del Canvas en Yours y reutilízala en otro Workspace.*

[Mira cómo guardar y reutilizar un Team](https://agentkavor.com/es/videos/save-reuse-team)

El Team guarda la estructura que revisaste, incluidos los Roles, los Guardrails de las Connections seleccionadas y el texto completo de las Sticky Notes seleccionadas. Las sesiones, credenciales y conversaciones quedan fuera del Team. Revisa el texto de las notas antes de guardarlas en la biblioteca asociada a tu cuenta. Cada vez que usas **Add to Canvas**, se crea un conjunto independiente de Nodes y Connections.

[Aprende a elegir las responsabilidades de los CodingAgents](./agents-and-roles.md).
