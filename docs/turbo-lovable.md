# ⚡ Turbo: publicación automática de Lovable

Turbo es el modo de Blender Play que publica solo tus proyectos de Lovable en cuanto quedan desactualizados, sin que tengas que entrar a lovable.dev y darle **Publish / Update**. Si lo activas también para TestFlight, además pide los builds de iOS cuando una app tiene cambios nativos.

## En una frase

Cada 2 minutos Blender Play revisa tus proyectos. Si alguno está desactualizado, no lo excluiste y lleva **5 minutos sin cambios**, lo publica igual que el botón de Lovable y te avisa con una notificación.

## Cómo se activa

- Botón **⚡ Turbo** en el menú de la barra o en la ventana de proyectos de Lovable.
- O en **Ajustes → Lovable → Turbo: publicar automáticamente**. Ahí también eliges el tiempo de espera: **0, 2, 5 (por defecto), 10 o 30 minutos**.

Con Turbo activo, el ícono de la barra cambia a un corazón con rayo.

## El ciclo, paso a paso

```
cada 2 min ──► leer proyectos de Lovable ──► ¿desactualizado? ──► ¿excluido? ──► ¿lleva N min igual? ──► publicar
                                                  │ no               │ sí              │ no
                                                  ▼                  ▼                 ▼
                                               se olvida          se ignora      espera y muestra
                                                                                 "sale a las HH:MM"
```

### 1. Revisar (cada 2 minutos)

Sin Turbo, Blender Play refresca cada 15 minutos. Con Turbo baja a **cada 2 minutos**. En cada vuelta lee todos tus proyectos de todos tus workspaces con tu misma sesión de lovable.dev: el canal en tiempo real que usa el editor y, si no contesta, `GET /projects/{id}/details`.

### 2. ¿Está desactualizado?

Usa la misma regla con la que lovable.dev ofrece **Update**. Un proyecto está desactualizado si:

- su último commit no es el commit publicado, o
- cambiaron los secretos desde la última publicación.

Los proyectos **que nunca se han publicado no entran**: la primera publicación siempre es manual.

### 3. ¿Lo excluiste?

Si en la lista desmarcaste un proyecto, Blender Play lo recuerda y Turbo nunca lo publica solo. Puedes seguir publicándolo a mano.

### 4. Esperar a que se asiente

Es la pieza clave, para no publicar a medias mientras tú o el agente de Lovable siguen editando.

- Turbo identifica una "versión" como **último commit + hash de secretos**.
- La primera vez que ve una versión, anota la hora.
- Si llega un commit nuevo, **el reloj vuelve a cero**.
- Solo publica cuando la misma versión lleva el tiempo elegido sin moverse (5 min por defecto).

Mientras espera, cada proyecto muestra **a qué hora sale**.

### 5. Publicar

Hace lo mismo que el botón de Lovable:

1. inicia el despliegue;
2. sigue su avance con la misma cadencia que la web (cada 2 s los primeros 20 s, luego cada 5 s);
3. muestra el paso en que va.

Publica **hasta 3 proyectos a la vez**. Cada despliegue tiene un tope de 15 minutos; si se pasa, cuenta como fallido. Si ya hay una publicación en curso, Turbo espera a la siguiente vuelta.

### 6. Avisar y recordar

- **Salió bien**: notificación *"⚡ Turbo publicó N proyecto(s)"*. Esa versión queda marcada para no publicarla dos veces mientras Lovable tarda en reportarla como en vivo.
- **Falló**: notificación *"⚡ Turbo: N con error"*. Esa versión **no se reintenta**, para no ciclarse. El proyecto muestra *"⚡ falló; Turbo espera un cambio nuevo"*. En cuanto hay un commit nuevo, recibe otro intento.

Cuando un proyecto vuelve a estar al día, Turbo olvida todo lo que sabía de él y empieza limpio con el siguiente cambio.

## TestFlight automático (opcional)

En **Ajustes → TestFlight** eliges entre:

| Modo | Qué hace |
| - | - |
| **Preguntar siempre (tope 7/día)** | Antes de pedir un build, muestra cuántos van hoy y, con token de GitHub, si los checks del commit están en verde. |
| **Automático con Turbo, sin tope** | Con Turbo activo, pide TestFlight solo cuando una app tiene cambios nativos sin compilar que ya llevan el tiempo de Turbo sin moverse. |

Reglas del modo automático:

- Usa el **mismo tiempo de espera** que la publicación.
- Pide **una vez por commit**. Si ese build falla, espera al siguiente commit.
- No pide si ya hay un build en curso.
- Respeta las mismas exclusiones.
- Notifica *"⚡ Turbo pidió TestFlight"*.

**Enviar a revisión de App Store nunca es automático.** Es público e irreversible, así que siempre pregunta.

## Lo que Turbo no hace

- No publica proyectos que nunca se han publicado.
- No publica lo que excluiste.
- No reintenta una versión que falló.
- No jala cambios de GitHub que Lovable aún no tiene. Si GitHub va adelante, la lista lo avisa en naranja: publicar no los incluiría.
- No funciona con la Mac apagada o Blender Play cerrado. Para que arranque solo, activa **Abrir al iniciar sesión en la Mac** en Ajustes.

## Detalles útiles

- **Lo que Turbo recuerda vive en memoria.** Al reiniciar Blender Play, el tiempo de espera vuelve a contar desde cero, y una versión que había fallado puede recibir un intento más.
- **Cambiar el tiempo de espera** aplica de inmediato y dispara una revisión.
- **Sesión vencida**: si Lovable deja de aceptar tu sesión, Turbo se detiene hasta que vuelvas a iniciar sesión.
- **Sin API keys ni MCP**: todo pasa con tu sesión de lovable.dev, guardada en el Llavero de tu Mac.

## Dónde está en el código

| Pieza | Archivo |
| - | - |
| Decide qué publicar (espera, fallos, ya publicados) | `Sources/LoveployCore/Turbo.swift` (`TurboPlanner`) |
| Decide qué pedir a TestFlight | `Sources/LoveployCore/TestFlightAutopilot.swift` |
| Regla de "desactualizado" | `Sources/LoveployCore/DeployState.swift` (`DeployState.evaluate`) |
| Publica y sigue el avance (3 a la vez, tope de 15 min) | `Sources/LoveployCore/Deployer.swift` |
| Ciclo de 2 min, notificaciones y ajustes guardados | `Sources/Loveploy/AppModel.swift` (`runTurbo`, `deploy`, `finishDeploy`) |
| Interruptor y tiempo de espera | `Sources/Loveploy/LovableSettingsView.swift`, `Sources/Loveploy/LovableView.swift` |
| Pruebas | `Tests/LoveployCoreTests/TurboTests.swift` |
