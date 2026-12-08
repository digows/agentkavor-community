---
id: apply-role
title: "Asigna un Role a un CodingAgent"
description: "Asigna un Role a un CodingAgent y comprueba sus instrucciones, su modelo y sus ajustes."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/es/docs/apply-role
---

# Asigna un Role a un CodingAgent

Cuando un CodingAgent implementa un cambio y otro lo revisa, repetir sus responsabilidades en cada conversación supone trabajo adicional. En Kavor puedes asignar un **Role** a cada CodingAgent y comprobar en el Canvas qué instrucciones recibió.

Un **Role** es el papel que orienta el trabajo de un CodingAgent. Reúne instrucciones, preferencias de modelo y nivel de razonamiento e identidad visual. El **provider** es la herramienta de IA que ejecuta el CodingAgent, como Claude Code o Codex.

En este ejemplo, un CodingAgent implementa un cambio pequeño y otro revisa el resultado. Asigna **Full-Stack Engineer** al primero y repite los pasos con **Code Reviewer** para el segundo.

## Antes de empezar

Inicia sesión en Kavor y abre un Workspace con al menos un CodingAgent en el **Canvas**, donde aparecen los Nodes y las Connections. Si necesitas uno, añade un CodingAgent desde la barra de herramientas y elige **Claude Code**. Para probar la sesión, instala el provider e inicia sesión en él. Puedes asignar un Role a un CodingAgent detenido con la sesión aún cerrada.

## Asigna el papel de implementación

Si el CodingAgent aún usa las instrucciones predeterminadas, abre el selector de Role en el propio Node antes de empezar.

1. Abre la pestaña **ROLE** en la cabecera del CodingAgent que va a implementar el cambio. Si ya tiene un Role, haz clic en **Change Role** para abrir la lista.
2. Busca **Full-Stack Engineer** y elige el resultado. Si es el primer Role del CodingAgent, el panel pregunta **Assign Full-Stack Engineer?**. Si vas a sustituir un Role, el panel muestra ambos nombres.
3. Lee qué ocurrirá y haz clic en **Confirm**. Si el CodingAgent está detenido, Kavor guarda el Role para el siguiente inicio y deja el proceso detenido.

[![La pestaña ROLE muestra la pregunta Assign Full-Stack Engineer? y el botón Confirm junto al CodingAgent.](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*El panel ROLE muestra qué Role se aplicará y qué ocurrirá al confirmar.*

Si el CodingAgent ya se está ejecutando, al confirmar se reinicia el proceso de inmediato y se interrumpe cualquier turno en curso. Espera a que termine el turno si quieres que complete la tarea actual. Según el provider y la sesión, Kavor reanuda la sesión existente o abre otra que lee la conversación anterior. Por ejemplo, si la versión instalada de Claude Code puede aplicar el nuevo Role al reanudar, la conversación sigue en la misma sesión. Lee qué ocurrirá en el panel antes de confirmar. Si Kavor bloquea el cambio, consulta allí el motivo antes de volver a intentarlo.

## Comprueba las instrucciones y el modelo en uso

Tras confirmar, el panel **ROLE** muestra qué recibió el CodingAgent.

- Vuelve a abrir **ROLE** y busca **Full-Stack Engineer**, el icono del Role y las instrucciones en **Prompt**. El Node adopta la identidad visual del Role y conserva el nombre que hayas elegido para el CodingAgent.
- Consulta **Role defaults** para ver los ajustes que especifica el Role para cada provider. En **This CodingAgent**, comprueba **Requested**. Si aparece **Running**, esa línea muestra los ajustes que está usando el proceso. Compara ambas líneas si configuraste preferencias para este CodingAgent o si el provider rechazó la configuración solicitada.
- Si tienes un segundo CodingAgent, asígnale **Code Reviewer**. El Canvas muestra quién implementa el cambio y quién lo revisa. Cada CodingAgent conserva su propio proceso y sesión.

[Aprende a repartir responsabilidades en el Canvas](./agents-and-roles.md).
