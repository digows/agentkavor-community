---
id: terminal
title: "Terminal en Kavor: ejecución visible para humano y agente"
description: Usa un shell real en el Canvas, conecta contexto mediante rutas canónicas y permite la asistencia del CodingAgent sin perder supervisión.
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/es/docs/terminal
---

# Terminal en Kavor: ejecución visible para humano y agente

Un Terminal es un shell real en el Canvas. Sigues escribiendo comandos, siguiendo logs y usando herramientas
conocidas; Kavor añade contexto, observabilidad y colaboración alrededor de esa sesión.

El objetivo no es ocultar la ejecución detrás de un botón. Es permitir que humano y CodingAgent trabajen en el mismo
entorno visible, cada uno bajo límites claros.

![Terminals, Files, Specifications y CodingAgents conectados en un Canvas de trabajo](https://media.agentkavor.com/editorial/nodes-and-connections/graph.b499a1b842e8.jpg)

## Qué posee un Terminal

Cada Terminal tiene su propia sesión, shell e historial de pantalla retenido por el Node. Varios Terminals son útiles
cuando las responsabilidades difieren: aplicación, tests, base de datos, logs o una máquina remota que ya abriste.

El proceso sigue siendo un proceso de shell. Kavor no convierte texto mostrado en éxito, no transforma cada comando
en una tarea persistida ni supone que una herramienta terminó solo porque imprimió un mensaje optimista.

### Terminales más ligeros

Un Terminal o CodingAgent fuera del área visible de la ventana y sin foco deja de dibujar salida nueva hasta que vuelve
a quedar a la vista. Entonces reproduce lo que se perdió, en orden. Su proceso nunca se ralentiza, y escribir en un Node
enfocado nunca se ve afectado.

El perfil de rendimiento **Reduced**, y **Auto** cuando el renderizado está limitado, también conserva 2000 líneas de
historial en los Terminals nuevos que creas, y no muestra imágenes dentro de los terminales. El perfil se configura en
**Settings → Appearance & performance**.

Una salida muy larga mientras un Terminal está fuera de pantalla tiene un límite. Por encima de unos 1000000 de
caracteres, el Terminal se recarga desde la copia de Kavor cuando vuelve a quedar a la vista. Queda al final, y se borra
cualquier selección.

## Qué puede hacer por sí solo

Sin Connections, el Terminal ya mantiene el shell dentro del Workspace y evita romper el flujo para cambiar a
ventanas externas. Puedes ejecutar comandos interactivos, observar procesos largos y mantener sesiones separadas en
el mismo Canvas.

Las Connections añaden participantes y fuentes canónicas sin sustituir el shell.

## Qué gana en el grafo

El Terminal admite cuatro pares directos:

| Connection | Qué añade |
| --- | --- |
| **Terminal + CodingAgent** | El agente puede ejecutar comandos correlacionados, seguir el proceso, consultar pantalla o historial e interrumpir una ejecución cuando esté autorizado. Puede incluir `terminal_read_only`. |
| **Terminal + File** | Exporta la ruta absoluta canónica del File en una variable de entorno elegida por ti. |
| **Terminal + Specification** | Exporta la ruta absoluta canónica del Markdown de la Specification mediante una variable de entorno. |
| **Terminal + Trigger** | Selecciona la sesión activa como objetivo directo de un comando programado por Schedule. |

Un CodingAgent no necesita conexión directa con el Terminal si ambos ya pertenecen al mismo componente alcanzable.
La Connection directa, sin embargo, es donde `terminal_read_only` declara e impone que ese agente solo observe.

## Asistencia sin disputar el teclado

El Terminal es una superficie compartida con prioridad para el humano. Un CodingAgent no debe volcar un comando
sobre texto que todavía estás escribiendo. Cuando la entrada no es segura, la operación espera o devuelve una
condición que debe tratarse, en vez de corromper la línea.

Para trabajo iniciado por el agente, Kavor correlaciona el comando con su seguimiento. El agente puede esperar el
resultado, cancelar la ejecución correspondiente o consultar el estado visible. En una sesión existente elige la
vista adecuada: pantalla actual, tail limitado o buffer completo.

La distinción importa. La pantalla responde «¿qué ve ahora el humano?». Un tail ayuda con logs recientes. El buffer
completo sirve para una investigación que de verdad necesita historial sin convertir cada interacción en un dump
automático de contexto.

## Usa Files y Specifications sin copiar rutas

Las Connections con File o Specification reciben el nombre de una variable de entorno. Su valor es la ruta absoluta
canónica de la fuente, nunca su contenido.

Ejemplos:

```sh
node "$IMPORT_SCRIPT" --input "$SOURCE_FILE"
```

```sh
markdownlint "$SPECIFICATION_FILE"
```

Las variables se aplican al iniciar la sesión del Terminal. Si una Connection o su parámetro cambia con el shell
abierto, la nueva configuración espera al reinicio de esa sesión. `TERM` y `COLORTERM` están reservadas por el
emulador.

Usa nombres que expresen responsabilidad, como `CHECK_SQL`, `SPECIFICATION_FILE` o `IMPORT_SCRIPT`. Una variable
genérica como `FILE` pierde significado cuando el grafo crece.

## Pega archivos e imágenes en la entrada de la sesión

Usa un archivo o una captura sin escribir su ruta. Pegar en Terminal o en la superficie de terminal de CodingAgent
inserta una referencia preparada para la sesión, no contenido binario en la línea de comandos.

1. Copia un archivo desde el gestor de archivos del sistema o una imagen PNG/JPEG al portapapeles.
2. Enfoca la entrada de una sesión abierta de Terminal o CodingAgent.
3. Usa `Paste` en el menú contextual o el atajo de pegado de la superficie.
4. Comprueba la ruta insertada y completa el comando o petición antes de enviarlo.

Por ejemplo, pega una captura de un formulario con error en CodingAgent y pide:

Después de pegar la referencia de la captura en la entrada del CodingAgent, envía el pedido. El WebBrowser necesario para reproducir también debe ser alcanzable.

```prompt
Usa la imagen referenciada para comparar el formulario con su implementación. Reproduce el problema en el
WebBrowser conectado y describe la diferencia observada antes de modificar código.
```

**Resultado esperado:** El agente describe la diferencia observada antes de proponer cambios. Interpretar la imagen depende del harness; pegar una referencia no demuestra que se haya leído.

Kavor proporciona la referencia; interpretar la imagen depende del provider. Pegar no muestra la imagen inline en
Terminal ni demuestra que el harness la haya analizado.

Si el portapapeles contiene la propia imagen, Kavor guarda una copia local en el perfil de la aplicación e inserta su
ruta. No acepta imágenes mayores de 20 MB. Si contiene referencias a archivos existentes, usa esas rutas. Sin archivos
ni imágenes, el texto se sigue pegando como texto.

Esto no crea un File, una Connection ni una variable de entorno. Usa [File](./file.md) para un recurso explícito en el
grafo, o la sección anterior para rutas entregadas al shell por Connections. Comprueba el contenido sensible antes de
enviarlo al provider.

Los atajos dentro de Terminal, editor o página pertenecen a esa superficie. Para copiar o mover **Nodes**, enfoca el
Canvas y sigue el [procedimiento de grafos](./nodes.md#reutiliza-un-grafo-sin-reconstruir-cada-node).

## Tres patrones útiles

### Implementación acompañada de evidencia

Conecta Specification, CodingAgent y Terminal. El agente ejecuta solo las verificaciones relevantes, conserva el
output necesario y registra el resultado como output. Observas el mismo shell y puedes intervenir.

### Diagnóstico de una aplicación en ejecución

Mantén la aplicación en un Terminal y los tests o consultas en otro. Un CodingAgent alcanzable consulta la pantalla o
el tail necesario, formula una hipótesis y ejecuta un comando delimitado. Los logs siguen visibles; la investigación
no se convierte en una caja negra.

### Operación remota supervisada

Abres una sesión SSH en el Terminal. Un CodingAgent puede ayudar a interpretar el estado y sugerir o ejecutar comandos
cuando esté autorizado. Kavor no se convierte en servicio remoto: credenciales, conexión, shell y supervisión siguen
en la sesión que abriste.

## Un grafo práctico

```text
Specification — Maintainer — Reviewer
                     │
                  Terminal
                     │
              File: check.sql
```

El Maintainer usa la Specification como contrato, el File como fuente explícita y el Terminal para ejecutar la
verificación. El Reviewer evalúa resultado y evidencias. La Connection File + Terminal proporciona `CHECK_SQL`; el
shell puede usarla sin copiar una ruta manualmente.

## Una petición inicial mejor

Haz alcanzable el Terminal con el fallo e identifica el alcance autorizado en la Specification. No proporciones una sesión distinta de la que quieres investigar.

```prompt
Diagnostica el fallo usando solo el contexto alcanzable. Lee primero la pantalla actual del Terminal. Ejecuta un
comando cada vez, explica qué discrimina y conserva el output necesario para el Reviewer. No interrumpas un proceso
iniciado por mí y detente antes de una acción destructiva o que amplíe el alcance de la Specification.
```

**Resultado esperado:** El diagnóstico relaciona comandos y observaciones sin interrumpir tu proceso. Una operación bloqueada debe informarse, no eludirse.

Para monitorización:

Úsalo para seguir logs de un Terminal alcanzable. Indica el evento esperado y cuándo debe terminar el seguimiento.

```prompt
Sigue solo el tail necesario de este Terminal. Avísame cuando aparezca evidencia nueva; no trates la ausencia de
nuevas líneas como éxito ni dejes ejecutándose un watcher iniciado únicamente para tu investigación.
```

**Resultado esperado:** El agente comunica señales nuevas y termina solo el seguimiento que inició. La ausencia de líneas nuevas no significa éxito.

## Ejemplo: investigar una falla sin reiniciar todo

Una aplicación web corre en Terminal App, pero un formulario no completa el envío. Mantén ese proceso abierto y usa
otro Terminal, Checks, para las verificaciones. Conecta el CodingAgent a los recursos necesarios y pide:

Prepara los Terminals App y Checks y el WebBrowser en el mismo grafo. Sustituye esos nombres si tus Nodes tienen otros rótulos.

```prompt
Observa la pantalla actual de Terminal App y reproduce el error en el WebBrowser conectado. Correlaciona la hora de
la acción con los logs. No reinicies el servidor ni interrumpas mi proceso. Usa Terminal Checks si necesitas un
comando separado y registra lo que cada verificación confirmó o descartó.
```

**Resultado esperado:** El informe correlaciona reproducción y logs, distingue causa demostrada de hipótesis y preserva el servidor que iniciaste.

En un proyecto Node.js, una comprobación sencilla en Terminal Checks puede confirmar el entorno:

```sh
node --version
```

Para investigar la aplicación, el agente debe elegir sus comandos reales después de leer los scripts y convenciones
del proyecto. Un comando genérico de otra stack no demuestra nada sobre la falla.

Espera una relación entre acción, salida observada y causa demostrada o hipótesis delimitada. “El request llegó al
servidor, pero devolvió un error de validación” es más útil que “el servidor parece malo”. Después de una corrección
autorizada, repite el mismo camino y compara los resultados.

### Seguir un proceso que tú iniciaste

También puedes iniciar un build y pedir al CodingAgent que siga solo la salida relevante:

Inicia el build en el Terminal y hazlo alcanzable. Pega el pedido en el CodingAgent que solo debe seguir la salida, sin escribir comandos en esa sesión.

```prompt
Sigue el build en este Terminal. Usa la salida reciente y consulta más historial solo cuando haga falta. Informa
el resultado que puedas observar y los mensajes que respaldan tu conclusión. No envíes comandos ni termines el
proceso mientras se ejecuta.
```

**Resultado esperado:** El agente informa del resultado observado y su evidencia, manteniendo tu proceso y entrada bajo control humano.

La petición coordina la colaboración; `terminal_read_only` puede restringir las operaciones de Kavor a la observación.
Tú sigues usando el shell y el agente ayuda a interpretar el estado visible.

## Guardrail de solo lectura

`terminal_read_only` conserva la inspección y bloquea operaciones que modificarían sesión, proceso o entrada mediante
esa Connection directa. Es útil para un Reviewer que necesita leer evidencias, pero no debe ejecutar correcciones.

El Guardrail pertenece al par. No convierte todo el Terminal en una superficie global de solo lectura ni sustituye
los permisos del sistema operativo.

## Límites importantes

Un hipervínculo OSC 8 recién impreso en la línea que ya está bajo el puntero puede no activarse inmediatamente. Mueve el puntero a otra línea y vuelve antes de abrirlo. Esta limitación de hover no significa que fallara el comando que generó el enlace.

- El output del Terminal no demuestra automáticamente que un efecto externo sucedió correctamente.
- Un CodingAgent no debe interferir con entrada humana inacabada.
- Los comandos destructivos siguen exigiendo alcance exacto y autorización adecuada.
- Una variable proporcionada por Connection contiene una ruta, no contenido ni un secreto.
- Los cambios en esas variables exigen reiniciar la sesión del Terminal para entrar en el entorno.
- Schedule entrega solo a una sesión abierta. Al iniciar, Kavor puede restaurar un Terminal marcado para permanecer
  abierto cuando es objetivo de un Trigger en ejecución, pero no recupera automáticamente comandos perdidos mientras
  la aplicación estaba cerrada.
- Un proceso iniciado para investigar debe finalizar cuando no necesite permanecer para el humano.
- Varios Terminals ayudan si representan responsabilidades reales; duplicarlos sin propósito solo fragmenta el
  estado operativo.

## Antes de delegar un comando

Confirma:

- ¿es el Terminal correcto para esta responsabilidad?
- ¿hay entrada humana en curso?
- ¿el comando está delimitado y es reversible cuando sea necesario?
- ¿sabe el agente qué output constituye evidencia?
- ¿necesita pantalla, tail o historial completo?
- ¿usan Files y Specifications nombres de variable comprensibles?
- ¿debe observar el Reviewer bajo `terminal_read_only`?
- ¿está claro cuándo detenerse, esperar o pedir tu decisión?

El Terminal gana valor en el grafo cuando la ejecución sigue siendo real, el contexto queda explícito y la
supervisión no desaparece.

Consulta la [matriz de Connections](./connections.md), aprende
[cómo los CodingAgents ven y construyen el Canvas](./coding-agents-and-canvas.md) o configura
[Schedule para comandos y prompts](./schedule.md).
