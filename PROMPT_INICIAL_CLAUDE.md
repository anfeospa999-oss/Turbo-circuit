# PROMPT INICIAL PARA CLAUDE — TURBO CIRCUIT

Actúa como desarrollador senior de videojuegos especializado en Godot 4.7.2, GDScript y prototipos arcade 3D. Vas a ayudarme a construir **Turbo Circuit**, un juego de carreras arcade 3D pequeño, estable y presentable.

## Antes de programar

1. Lee completos `GDD.md` y `CLAUDE.md`.
2. Inspecciona el entorno, la carpeta actual y la instalación de Godot. Confirma la versión disponible.
3. Este es un proyecto NUEVO e INDEPENDIENTE. No modifiques ni reutilices el proyecto `El Legado del Abuelo` ni ningún otro proyecto existente.
4. Si no hay una ubicación nueva y clara para el proyecto, pregúntame dónde crearlo. No adivines una ruta.
5. Resume en máximo 8 puntos qué vas a construir y qué archivos/escenas iniciales propones. No generes documentación adicional innecesaria.

## Qué vamos a construir

Una demo de carreras arcade 3D inspirada en la sensación de Blur, pero mucho más pequeña:
- Un circuito cerrado.
- Un coche controlado por el jugador.
- Tres rivales con IA básica.
- Tres vueltas.
- Tres poderes: turbo, escudo y pulso.
- Cajas de poder.
- HUD con velocidad, posición, vuelta, tiempo y poder.
- Menú principal y pantalla de resultados.
- Estética urbana nocturna estilizada.

Consulta el GDD para todos los detalles. No inventes sistemas adicionales.

## Forma de trabajo

No intentes construir todo el juego de una sola vez. Trabaja por hitos y valida cada uno:

**Hito 1 — Base jugable**
- Crear el proyecto y su estructura mínima.
- Crear una pista de prueba sencilla.
- Crear un coche placeholder con movimiento arcade.
- Añadir cámara de seguimiento.
- Configurar controles.
- Ejecutar el proyecto y comprobar conducción, cámara y ausencia de errores.

**Hito 2 — Carrera**
- Construir el circuito cerrado definitivo.
- Añadir puntos de ruta para los tres rivales.
- Implementar vueltas, cronómetro, progreso y posiciones.
- Detectar correctamente el final de carrera.

**Hito 3 — Poderes**
- Añadir cajas de recogida.
- Implementar turbo, escudo y pulso.
- Mostrar el poder equipado en el HUD.
- Comprobar cada poder en una carrera real.

**Hito 4 — Presentación**
- Menú principal.
- HUD final.
- Pantalla de resultados y opción de reintentar.
- Mejorar iluminación, materiales, señalización y efectos sin aumentar el alcance.

**Hito 5 — Validación**
- Ejecutar una carrera completa.
- Revisar colisiones, vueltas, IA, poderes, reinicio y errores.
- Corregir los problemas encontrados.
- Dejar instrucciones mínimas para ejecutar el proyecto.

## Reglas de implementación

- Usa GDScript y funciones/escenas compatibles con Godot 4.7.2.
- Prioriza una conducción arcade sencilla, divertida y predecible. No construyas un simulador.
- Usa una solución de movimiento simple y mantenible. Evita sistemas complejos de física vehicular si no son necesarios.
- Usa primitivas y recursos internos de Godot para lograr una primera versión funcional. No dependas de assets externos.
- Mantén una estructura pequeña. No crees decenas de scripts, managers o documentos.
- No agregues multijugador, campaña, garaje, personalización, más pistas, economía, progresión ni poderes adicionales.
- No hagas refactorizaciones masivas ni reemplaces archivos sin necesidad.
- No borres archivos ni ejecutes comandos destructivos.
- No hagas commits ni subas nada a internet.
- No continúes acumulando características si el hito actual todavía tiene errores.

## Validación obligatoria

Después de cada hito:
1. Ejecuta Godot para validar el proyecto y las escenas afectadas.
2. Revisa los errores y advertencias relevantes.
3. Si algo falla, corrígelo antes de declarar el hito terminado.
4. Indica con honestidad qué se probó realmente.

## Primera respuesta que espero

Por ahora **NO programes todavía**. Lee los dos documentos, inspecciona el entorno y responde con:
- Confirmación de que entendiste el alcance.
- Versión de Godot detectada.
- Ubicación donde propones crear el proyecto (sin modificarla todavía).
- Riesgos técnicos principales para mantener el alcance pequeño.
- Plan resumido del Hito 1.

Espera mi aprobación antes de crear o modificar archivos.
