---
id: settings
title: "Settings en Kavor: categorías, alcance y retención de datos"
description: Encuentra cada ajuste de Kavor, comprueba si se aplica al Workspace o a todo Kavor y controla cuánto tiempo se conservan los datos.
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/es/docs/settings
---

# Settings en Kavor: categorías, alcance y retención de datos

Settings reúne las preferencias de Kavor en una sola ventana. La columna izquierda separa lo que se aplica al Workspace
abierto de lo que se aplica a todo Kavor, y la página **Storage & retention** muestra cuánto espacio ocupa cada tipo de
dato y durante cuánto tiempo se conserva.

## Abrir Settings

Haz clic en el botón **Settings** del encabezado del Workspace. La ventana se abre sobre la aplicación y se cierra con
**×**, **Esc** o un clic fuera de ella.

La primera vez se abre en **Details & roots**. Después, vuelve a abrirse en la última categoría que usaste.

Cuando hay una actualización lista, la categoría **System** muestra un punto cian, y el botón del encabezado conserva el
indicador de actualización.

## Qué se aplica al Workspace y qué a todo Kavor

La columna izquierda tiene dos grupos:

- **WORKSPACE**, con el nombre del Workspace abierto justo debajo. Estos ajustes se aplican solo a ese Workspace.
- **KAVOR**. Estos ajustes se aplican a todos los Workspaces.

El subtítulo de cada página repite el alcance: "Applies to" seguido del nombre del Workspace en Details & roots y "Applies to all
Workspaces" en las páginas del grupo Kavor.

Cuando un ajuste tiene un alcance distinto al de la página donde aparece, lleva la etiqueta **This Workspace** junto a
su nombre. Hoy solo ocurre con **Workspace effects**, en Appearance & performance: los efectos se guardan por Workspace,
aunque la página se aplique a todo Kavor.

## Categorías

| Categoría | Grupo | Qué reúne |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details** (el nombre que se muestra en el encabezado y en el selector de Workspaces, y la carpeta raíz del Workspace), **Documentation roots** y **Diagrams folder**. |
| **Appearance & performance** | Kavor | El **Performance profile**, que limita los efectos opcionales en todo Kavor, y los **Workspace effects**, guardados por Workspace. El perfil **Reduced**, y **Auto** cuando el renderizado está limitado, también conserva 2000 líneas de historial en los Terminals nuevos y no muestra imágenes dentro de los terminales. |
| **Agents** | Kavor | La hibernación de los CodingAgents inactivos. |
| **Web Browser** | Kavor | **Browser data**, para borrar el historial, los archivos en caché, las cookies y los datos de sitios del perfil compartido de los Web Browsers, **Site permissions** (la lista de respuestas recordadas, que se revisa y revoca ahí), y la hibernación de páginas en segundo plano. |
| **Storage & retention** | Kavor | Los límites de retención de cada tipo de dato y la limpieza manual. Consulta [Storage & retention](#storage-retention). |
| **Privacy** | Kavor | La vista previa de la última respuesta del agente en las notificaciones del sistema y el envío de analíticas anónimas de uso y rendimiento. |
| **System** | Kavor | **Background operation**, **Software update** (incluido **Include unstable releases**) y la información del build. |

Cambiar un ajuste de ubicación no ha cambiado su comportamiento: cada uno se sigue guardando y aplicando como antes.

Para las roots y la carpeta de Diagrams, consulta
[Specification](./specification.md#organiza-specifications-y-diagrams-con-documentation-roots) y
[Diagrams](./diagrams.md). Las cuentas de provider están en el grupo **Accounts** del encabezado, no en Settings;
consulta [CodingAgent Accounts](./coding-agent-accounts.md).

## Storage & retention

Por defecto, Kavor limita cuántos datos conserva. Sin esa limpieza, los mensajes antiguos, los backups de migración y
las cachés crecen sin parar. La retención ya viene activada en un perfil nuevo, y puedes cambiar cada límite en esta
página.

### Qué controla cada fila

| Fila | Predeterminado | Opciones |
| --- | --- | --- |
| **Messages between CodingAgents** (con los destinatarios de cada mensaje) | 180 días | 30, 90, 180 o 365 días, o Forever |
| **Channel messages** | 180 días | 30, 90, 180 o 365 días, o Forever |
| **Migration backups** | Los 3 más recientes | Last 1, Last 3 o Last 5 |
| **Web Browser cache** (caché HTTP y de código del perfil compartido) | 1 GB | 256 MB, 512 MB, 1 GB o 2 GB |
| **Kavor Code Cache and GPU caches** | 512 MB en total | 256 MB, 512 MB o 1 GB |
| **Terminal recovery and history of deleted Nodes** | Se eliminan en la próxima limpieza | Sin opciones |
| **Crash reports** | 30 días | 7, 30 o 90 días |

Cómo funciona cada límite:

- **La antigüedad de un mensaje se cuenta desde su creación.** Un mensaje entre CodingAgents más antiguo que el límite
  se borra junto con sus destinatarios.
- **Channel messages** incluyen los registros de procesamiento de los Channels y la transcripción del Agent. Un mensaje
  eliminado se lleva consigo la solicitud al Agent, la respuesta del Agent y los registros de adjuntos. La caducidad de
  los adjuntos de WhatsApp a los siete días no cambia.
- **Migration backups** son las copias `kavor.before-schema-v*` que Kavor crea antes de migrar la base de datos. Se
  conservan las más recientes, dentro del límite. Los demás archivos `kavor.before-*`, como las copias que hiciste a
  mano, nunca se tocan.
- **Una caché que supera el límite se vacía por completo**, porque no es posible eliminar solo las entradas más
  antiguas.
- **El Kavor Code Cache y las cachés de GPU** permanecen abiertos mientras Kavor está en ejecución. Cuando superan el
  límite, se vacían la próxima vez que Kavor se inicia. Su tamaño baja después de ese reinicio, y la fila no muestra
  espacio liberado por la limpieza.
- **Lo que queda de un Terminal eliminado**, la recuperación y el historial, se borra en la próxima limpieza.

La propia base de datos de Kavor reutiliza el espacio que se libera dentro de ella. Por eso, la página informa de lo que
se borró, y el archivo de la base de datos no reduce su tamaño.

### Nunca se borra

- un mensaje con la entrega retenida, en cola o todavía sin entregar;
- una conversación de Channel sin concluir, como una pregunta pendiente;
- un mensaje citado en el historial de respuestas de una entrega sin concluir, o en un cambio de provider en curso,
  hasta que termine;
- las cookies y los datos de sitios del Web Browser;
- la recuperación y el historial de un Terminal que todavía existe;
- el backup que Kavor está restaurando o desde el que está migrando.

El pie de la página resume esta lista.

### Cuando un mensaje antiguo ya se eliminó

Un mensaje más reciente puede responder a otro que la retención ya borró. El mensaje más reciente se conserva; en el
historial de respuestas, el lugar del antiguo muestra **Earlier message removed by retention**. La lectura de la sesión
o del mensaje sigue funcionando.

Responder directamente a un mensaje eliminado falla con un error que indica que el mensaje ya no existe, y no se envía
nada. Esto se aplica a los mensajes entre CodingAgents y a los Channel messages.

### Cuándo se ejecuta la limpieza

La primera limpieza se ejecuta 10 minutos después de que Kavor se inicie, y las siguientes cada 24 horas. Se ejecuta en
segundo plano, sin bloquear la interfaz ni retrasar la entrega de mensajes.

Un límite modificado se aplica a partir de la próxima limpieza. Hasta entonces, la fila muestra **Applies at the next
cleanup**. Cambiar un límite no pide confirmación, porque en ese momento no se borra nada.

### Limpiar ahora

1. Abre **Settings → Storage & retention**.
2. Haz clic en **Clean up now**.

Mientras la limpieza está en curso, el botón queda desactivado y muestra **Cleaning up…**. Cuando termina, la parte
superior de la página muestra algo como "Last cleanup: today 09:12 · freed 412 MB". En la tabla, el tamaño de cada fila
se actualiza y, debajo, aparece cuánto liberó esa fila, como "−120 MB last cleanup".

Antes de la primera limpieza, la parte superior muestra **No cleanup yet**. Un tamaño que todavía se está midiendo
aparece como "—", y un tamaño que no se puede leer aparece como **Unavailable**.

### Si la limpieza falla

La parte superior muestra **Last cleanup failed** con el motivo. Los datos quedan como estaban: la limpieza nunca borra
solo una parte de un mensaje y de sus destinatarios. Un fallo en una fila no impide la limpieza de las demás.

## Límites

- La retención no borra las transcripciones nativas de las CLI de los providers, como las de Claude Code o Codex.
- Las cookies y los datos de sitios solo se eliminan cuando usas **Browser data**, en **Web Browser**.
- El archivo de la base de datos de Kavor no se reduce después de una limpieza; el espacio se reutiliza internamente.
