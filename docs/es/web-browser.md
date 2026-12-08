---
id: web-browser
title: "WebBrowser: desarrolla y prueba delante de tu agente"
description: Usa el WebBrowser compartido de Kavor para desarrollar aplicaciones web, reproducir bugs, depurar páginas y demostrar flujos E2E.
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/es/docs/web-browser
---

# WebBrowser pone la aplicación delante de ti y de tu agente

WebBrowser es una superficie Chromium viva dentro del Canvas. Un CodingAgent conectado puede observar, interactuar,
esperar, depurar y probar la página que tú también estás viendo.

Consulta la [demostración de WebBrowser en Kavor](https://agentkavor.com/es/videos/web-browser-node) en otra pestaña
mientras lees esta guía.

![Un CodingAgent conectado al WebBrowser que comparte la misma página visible con la persona](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

## El browser como herramienta de desarrollo

Para desarrollar una aplicación web, un CodingAgent necesita más que archivos. Necesita abrir la aplicación, interactuar
con ella, esperar estados reales e investigar qué ocurrió en el browser.

Con una Connection entre CodingAgent y WebBrowser, el agente dispone de una superficie amplia de operaciones mediadas
por Kavor:

- **observar:** leer el estado de la página, obtener un snapshot de accesibilidad y capturar screenshots;
- **interactuar:** hacer clic, rellenar campos, insertar texto, pulsar teclas, seleccionar opciones, marcar controles,
  desplazarse, arrastrar, subir archivos y responder a diálogos;
- **sincronizar:** esperar un selector, texto, URL, carga, inactividad de red o condición específica;
- **depurar:** consultar mensajes de consola, requests de red y cuerpos de respuesta retenidos;
- **probar:** reproducir un bug, ejecutar un flujo E2E y conservar evidencia visual;
- **aislar escenarios:** bloquear, continuar o simular respuestas de red durante una prueba controlada;
- **organizar páginas:** abrir, seleccionar y cerrar pestañas, seguir descargas y atender desafíos de autenticación.

El objetivo no es ocultar el browser detrás de una automatización. Es hacer verificables el estado y las acciones
mientras trabaja el agente.

## Un loop práctico para una aplicación web

Empieza con un WebBrowser y un CodingAgent en el mismo componente. Si la aplicación se ejecuta localmente, conecta
también el Terminal que inicia el servidor.

Pide al agente que observe la página antes de actuar, reproduzca el camino que falla, recopile evidencia de consola,
red o screenshot, cambie el código dentro del alcance definido y valide de nuevo el flujo completo. Registra el
resultado y los riesgos restantes en una [Sticky Note](./sticky-note.md).

Un prompt inicial puede ser:

Abre la aplicación en un WebBrowser alcanzable. Indica URL y comportamiento esperado; define primero en la Specification cualquier alcance de implementación.

```prompt
Abre la aplicación conectada en WebBrowser. Primero observa la página y reproduce el flujo sin cambiar código. Después describe la causa probable, propone el cambio mínimo y valida el recorrido completo con evidencia visual y de consola.
```

**Resultado esperado:** El agente empieza por reproducir y recoger evidencias, no por un cambio supuesto. Debe informar si falta autenticación o intervención humana.

## Tres ejemplos para desarrollar con evidencia

### Reproducir un bug de formulario

Con el servidor en el Terminal y la aplicación abierta en WebBrowser, pide:

Usa datos de prueba en una aplicación que controlas, con servidor y WebBrowser preparados. Autoriza las correcciones de código por separado.

```prompt
Reproduce el envío con un e-mail inválido y luego con uno válido. Antes de editar código, registra el estado de los
campos, el mensaje mostrado y si hubo request. Después de la corrección autorizada, repite ambos caminos y prueba
corregir la dirección sin recargar la página.
```

**Resultado esperado:** La revisión compara las rutas inválida, válida y de recuperación mediante estado visible y red observada, no solo un mensaje de éxito.

Espera comportamiento visible y requests observados. Un screenshot del mensaje no demuestra por sí solo que se
bloqueó el envío; la red ayuda a verificar ese criterio.

### Descubrir por qué la página quedó vacía

Deja abierta la página afectada en el WebBrowser alcanzable. Pega el pedido sin autorizar cambios de código para este diagnóstico.

```prompt
Observa la página, consulta los errores del console e identifica la petición relacionada con el contenido ausente.
Distingue falla de red, respuesta inesperada y error de renderizado. Registra el URL relevante, el status y la
evidencia disponible. Si no puedes observar el cuerpo de la respuesta, indica esa limitación.
```

**Resultado esperado:** El diagnóstico distingue red, respuesta y renderizado con las señales retenidas. El contenido descartado o inaccesible se declara como limitación.

Espera señales que permitan distinguir las causas antes de cambiar código. El contenido ausente no basta para
concluir que falló el backend.

### Validar la recuperación de una falla de red

En una aplicación de pruebas bajo tu control, pide un escenario temporal:

Úsalo solo en una aplicación y entorno de pruebas que controlas. La Specification debe identificar la petición y el comportamiento esperado ante el fallo.

```prompt
Simula una respuesta de error solo en la petición de carga definida en la Specification. Verifica el mensaje de
falla y la opción de reintentar. Después elimina la regla temporal y confirma que el flujo normal se recupera.
Conserva los resultados y termina la prueba con las reglas de red limpias.
```

**Resultado esperado:** La prueba registra fallo y recuperación y elimina su regla temporal. No dejes que la simulación afecte otras peticiones.

Espera cobertura de falla y recuperación en un escenario aislado. Usa endpoints y datos de prueba; la simulación debe
ser suficientemente específica para no cambiar peticiones ajenas al escenario.

## El mismo browser para la persona

También puedes usar WebBrowser como una página normal dentro del Workspace: abrir documentación, ver un vídeo o dejar
una referencia abierta mientras trabajan los agentes.

YouTube y otras páginas comunes son usos naturales. Servicios de streaming como Netflix pueden requerir autenticación,
DRM, permisos o condiciones específicas del sistema; Kavor no promete reproducción para un servicio concreto.

## Una superficie compartida, no un browser invisible

El agente y la persona comparten la misma página viva. Puedes ver las acciones e intervenir; el agente no tiene una
ventana privada; las pestañas persistentes pertenecen al perfil propio del browser de Kavor; y las extensiones, historial
y cookies del Chrome externo no se reutilizan automáticamente.

El contenido de las páginas no es confiable. WebBrowser tampoco es un servicio de browser remoto ni un permiso general
para operar el filesystem de la máquina.

### Las descargas se quedan en el WebBrowser

Un archivo que una página descarga se guarda en tu carpeta Downloads sin un diálogo para guardar. La descarga aparece en
una barra en la parte inferior del Node, con el nombre del archivo y su progreso: **Cancel** mientras corre, y **Open**
y **Show in folder** cuando termina. Una descarga iniciada por un agente usa la misma barra. Si el archivo es una
aplicación o un script, Kavor pregunta antes de abrirlo. Un archivo nunca sobrescribe uno existente; la copia nueva
recibe un número, como `report (1).pdf`.

Para que te pregunten dónde se guarda cada archivo, activa **Ask where to save each file** en **Settings → Web Browser →
Downloads**. Viene desactivada por defecto. Los diálogos de la página, como `alert` y `confirm`, y el selector de
archivos, siguen abriéndose como ventanas normales del sistema.

### Las ventanas emergentes se abren junto al Node

Una página que abre una ventana de inicio de sesión o de pago recibe un popup anclado al Node, no una pestaña nueva, así
que la página mantiene su vínculo con la ventana que abrió. Los enlaces comunes que abren una página nueva siguen
convirtiéndose en pestañas. El popup queda por encima de la ventana de Kavor, pero no por encima de otras aplicaciones.
Se cierra cuando el sitio lo cierra, cuando haces clic en **Close**, o cuando su pestaña o su Node se cierran; Esc no lo
cierra.

El área de dirección del Node muestra **Popup open** con un botón **Show** que trae el popup al frente, y la pestaña
muestra una marca de popup. Una pestaña con un popup abierto no hiberna. Una solicitud de permiso desde el popup te
pregunta en el propio popup, como cualquier otra solicitud.

## Límites y cuidado

### Controla el ciclo de vida y el audio

En los ajustes del Node, **Shutdown** cierra las páginas activas; **Start** abre Browser otra vez. Se conservan pestañas guardadas y datos de sitios, como sesiones iniciadas; pueden perderse formularios no enviados y otro estado en memoria. Apagar no equivale a borrar cookies ni eliminar el Node.

**Mute browser audio** silencia todas las pestañas y popups de ese Browser. La elección de audio y la intención explícita de abierto o apagado se conservan; cambiar de Workspace o remontar la UI no debe deshacerlas.

Una página activa puede seguir disponible para el agente fuera del Canvas visible. No es necesario mantener todas las páginas y procesos abiertos: usa Shutdown para terminar la sesión en vez de suponer que salir de la pantalla la cierra.

CAPTCHAs, passkeys, permisos del sitio, certificados y prompts de autenticación pueden requerir tu intervención. Las
referencias de snapshot expiran después de navegar o cambiar el DOM. Las reglas de red son temporales y deben limpiarse
al terminar la prueba. El perfil de desarrollo acepta certificados autofirmados, expirados y de autoridades privadas,
lo que reduce la protección frente a una red hostil. Un snapshot puede omitir frames cross-origin y los historiales de
console/red están limitados; el agente debe informar lo observado y no inventar lo que no pudo inspeccionar.

Al cambiar de Workspace en la misma ventana, Kavor conserva la página presentada. El CodingAgent puede continuar
operándola mientras otro Workspace está visible. Cerrar la pestaña, eliminar el Node o terminar la sesión acaba esa
continuidad.

### Permisos de sitio

Cuando una página pide un permiso, como la cámara, el micrófono, tu ubicación, las notificaciones o un dispositivo,
Kavor muestra un aviso en el Web Browser. Ningún permiso se concede sin ti. La única excepción es que una página escriba
texto sanitizado en el portapapeles. Cualquier otra solicitud pregunta, incluidos la cámara, el micrófono y dispositivos
como USB, HID y puertos serie. Solo tú puedes responder: un CodingAgent no puede responder a un aviso de permiso, ni
siquiera mientras opera la página.

Kavor recuerda tu respuesta para cada sitio, tanto si la permitiste como si la denegaste, de modo que el sitio no vuelve
a preguntar. Un sitio es un origen: su esquema, host y puerto. `localhost:3000` y `localhost:5173` son dos sitios
distintos. Cuando una página incrusta un frame de otro sitio, el aviso nombra ambos sitios, y la respuesta se recuerda
para ese par.

Para revisar o revocar respuestas recordadas, abre **Settings → Web Browser** y busca **Site permissions**. Después de
quitar una respuesta, recarga la página para que te pregunte de nuevo. Borrar las cookies y los datos de sitios en
**Browser data** no elimina los permisos recordados; solo se eliminan en **Site permissions**.

Una solicitud que termina sin tu respuesta no se recuerda. Por ejemplo, una solicitud que sigue esperando cuando su
pestaña hiberna se deniega, y el sitio puede volver a preguntar más adelante. Compartir pantalla no está disponible en
esta versión, así que una página no puede compartir tu pantalla en el Web Browser.

### Las páginas en segundo plano pueden hibernar

La hibernación de páginas viene desactivada. Para activarla, abre **Settings → Web Browser**, activa
**Hibernate background pages** y elige el tiempo: 1 h, 2 h, 4 h, 8 h o 24 h. Al activarla, 2 h ya viene seleccionado.
La configuración se aplica a todos los WebBrowsers; no hay una regla por Node.

Una pestaña hiberna cuando, durante todo el tiempo elegido, no fue la pestaña visible de un WebBrowser en pantalla y
ningún agente la operó. Una pestaña que reproduce audio, tiene una descarga en curso o un diálogo abierto nunca hiberna.

- **Lo que queda:** la dirección, el título y el icono de la pestaña, y las cookies y los datos de sitios del perfil.
- **Lo que se pierde:** el estado de la página, como un formulario rellenado o una conexión activa, y las reglas de
  red que un agente instaló en ella. El historial de atrás y adelante no está garantizado. Una solicitud de permiso aún
  sin respuesta se deniega, y esa denegación no queda recordada.

La pestaña recarga la dirección cuando se vuelve visible o cuando un agente la opera. En pantalla, muestra la dirección
y **Reloading…** hasta que aparece la página; mientras la recarga no puede empezar, por ejemplo con la ventana oculta,
muestra **Reloads when you open it**. Una operación de agente espera a que la página cargue y luego se ejecuta. Si el
agente necesitaba reglas de red, las instala de nuevo.

## Connection y Guardrail

El par directo CodingAgent + WebBrowser coloca el browser en el componente alcanzable del agente. El grafo puede incluir
Specification, Files, Terminal, Sticky Note y otros CodingAgents mediante caminos válidos; la proximidad visual o una
mención no crean acceso.

WebBrowser no tiene un Guardrail específico propio hoy. Esto no elimina los límites de los recursos del mismo grafo:
un File read-only sigue siendo read-only, el Terminal conserva sus controles y la Specification sigue su lifecycle.

## Continúa

- Consulta la [matriz de Connections](./connections.md) para el contrato de CodingAgent + WebBrowser.
- Lee [cómo ven y construyen el Canvas los CodingAgents](./coding-agents-and-canvas.md).
- Combina browser, código y evidencia en [tu primer loop](./first-loop.md).
- Usa una [Specification](./specification.md) para definir el comportamiento esperado antes de probar la aplicación.
