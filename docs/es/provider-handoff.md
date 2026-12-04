---
id: provider-handoff
title: "Continúa el trabajo con otro provider"
description: "Cambia de herramienta de programación con IA en el mismo CodingAgent y comprueba que se conserva el contexto de la tarea."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/es/docs/provider-handoff
---

# Continúa el trabajo con otro provider

Has empezado una tarea y quieres continuar con otra herramienta de programación con IA. Con **Handoff**, Kavor cambia la herramienta del mismo CodingAgent y conserva su posición y sus Connections en el Canvas.

Un **provider** es la herramienta de IA que ejecuta un CodingAgent. El procedimiento sirve para los providers compatibles con Kavor. El ejemplo empieza en Claude Code y pasa a Codex, con un segundo CodingAgent para revisar.

## Antes de empezar

- Instala los providers de origen y de destino e inicia sesión en ambos en el mismo equipo. Para seguir el ejemplo, prepara Claude Code y Codex. Usa el panel de cuentas de la cabecera para comprobar el acceso.
- Abre un Workspace con un proyecto de práctica. En su Canvas, usa un CodingAgent en el provider de origen para implementar el cambio. Si quieres seguir el ejemplo con dos CodingAgents, añade otro con **Code Reviewer**. Un **Role** define el trabajo y las instrucciones de ese CodingAgent.
- Haz clic en **Relaunch** en el CodingAgent que va a implementar el cambio. Completa al menos un turno en el provider de origen para que el de destino tenga una conversación que consultar.

### Copia este prompt

Pégalo en el CodingAgent que usa Claude Code. Utiliza un Workspace de práctica donde puedas crear o editar `README.md`.

```prompt
Añade una sección «Cómo probar» a README.md sin modificar otros archivos. En este turno, limítate a examinar el proyecto e indicar el comando de pruebas que encontraste. Si no encontraste ninguno, dilo. Espera mi confirmación antes de editar.
```

**Resultado esperado.** Claude Code indica el comando de pruebas o dice que no encontró ninguno, y el archivo queda como estaba. Esa respuesta y el límite de editar solo el README sirven para comprobar la continuidad.

## Cambia de provider manualmente

Usa la línea del provider cuando ya sepas con qué herramienta quieres continuar.

1. En el CodingAgent que está trabajando, haz clic en la línea del provider, justo debajo de su nombre. El control se llama **Continue with another provider**.
2. Elige el provider de destino, como **Codex**. Lee qué ocurrirá y comprueba **Model**, **Permission** y **Account** cuando aparezcan. Si el provider figura en **Needs setup**, instálalo o inicia sesión según lo que indique el panel.
3. Haz clic en **Switch to** seguido del nombre del provider, como **Switch to Codex**. Si hay un turno en curso, Kavor espera a que termine. Si el CodingAgent está inactivo, el cambio empieza de inmediato.
4. Comprueba que el mismo Node muestra el nuevo provider y conserva sus Connections. En la primera visita, el nuevo provider abre su propia sesión y puede leer lo que guardó el anterior. La sesión nativa original se queda en el provider de origen. Si el nuevo provider no se inicia, comprueba el mensaje del Node y qué provider sigue en uso.

![Codex aparece en la cabecera del CodingAgent. La Connection sigue visible y la respuesta identifica la restricción del README.](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*En este ejemplo, el mismo CodingAgent pasa de Claude Code a Codex y recupera la restricción indicada antes del cambio.*

[Mira un Handoff entre providers](https://agentkavor.com/es/videos/switch-coding-agent-provider)

## Comprueba si la nueva sesión recuperó el contexto

El nuevo provider en la cabecera confirma el cambio. Para saber si recuperó la tarea, pide un resumen en el mismo CodingAgent antes de autorizar el siguiente paso. En el ejemplo, pega este prompt cuando la sesión de Codex esté lista.

```prompt
Antes de editar, resume la restricción y el siguiente paso que acordamos en la conversación anterior. Espera mi confirmación.
```

**Resultado esperado.** Codex identifica que el trabajo se limita a `README.md` y explica qué falta por hacer. Si omite la restricción, repítela antes de autorizar la edición. Si vuelves manualmente a un provider que este CodingAgent ya usó, Kavor reanuda la sesión anterior de ese provider con acceso a lo ocurrido desde la última vez.

## Cuándo puede cambiar Kavor automáticamente

Si un provider agota su capacidad, Kavor puede buscar una alternativa al final del turno. La rotación de cuentas tiene prioridad y utiliza otra cuenta del **mismo provider**. El Handoff automático cambia de **provider** una vez que Kavor confirma que las cuentas elegibles del provider actual ya no tienen capacidad. Una cuenta fija, una lectura de uso no concluyente o la capacidad restante pueden mantener al CodingAgent en el mismo provider.

1. En el menú de la línea del provider, comprueba **Automatic provider handoff** para ese CodingAgent.
2. Para **Workspace providers**, abre el panel de cuentas de cada provider en la cabecera y activa **Provider Auto Handoff** para el provider de origen y al menos uno de destino. Estos controles están desactivados inicialmente. Para usar una lista propia, haz clic en **Change in Settings**, abre **Collaboration** y selecciona **This CodingAgent's list**. Marca el provider de origen y los destinos permitidos.
3. El provider de destino debe estar instalado, con la sesión iniciada y con capacidad disponible. Con un Role, el cambio automático usa un provider que el CodingAgent no ha visitado antes, si Kavor confirma una combinación de modelo y nivel de razonamiento para la cuenta. Si Kavor comprueba que esa combinación no está disponible, puede pedirte que elijas un sustituto.

Para comprobar un cambio automático, fíjate en si el mismo Node muestra otro provider. Si no hay un destino elegible, el provider actual sigue en uso.

![La configuración de Collaboration muestra Automatic provider handoff activado y las opciones Workspace providers y This CodingAgent's list.](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*En Collaboration, elige qué lista define los providers permitidos para el Handoff automático.*

[Consulta cómo funcionan las cuentas y la rotación dentro de un provider](./coding-agent-accounts.md). [Conoce los controles del CodingAgent](./coding-agent.md).
