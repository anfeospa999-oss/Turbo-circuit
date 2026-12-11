# CLAUDE.md — Contexto y reglas del proyecto

## Proyecto

**Turbo Circuit** es un juego nuevo e independiente: carreras arcade 3D para PC, inspirado en la idea de carreras con poderes de Blur, pero sin copiar sus recursos, circuitos, vehículos, interfaz ni identidad.

Se desarrolla con **Godot 4.7.2 y GDScript** en Windows. El usuario trabajará con Claude desde su entorno de desarrollo.

El proyecto NO pertenece a `El Legado del Abuelo` ni debe modificarlo. Debe crearse en una carpeta nueva y separada. No asumir ni reutilizar archivos del proyecto anterior.

## Objetivo

Construir una demo pequeña y presentable:
- 1 circuito cerrado.
- 1 coche del jugador.
- 3 rivales con IA sencilla.
- 3 vueltas.
- 3 poderes: turbo, escudo y pulso.
- Menú, HUD y resultados.
- Una carrera completa que se pueda demostrar en pocos minutos.

Consulta `GDD.md` para el alcance y los criterios de aceptación.

## Reglas obligatorias para Claude

1. **Inspeccionar antes de actuar.** Comprueba la carpeta de trabajo y la versión de Godot antes de crear o modificar archivos.
2. **Proyecto independiente.** Crea el juego en una carpeta nueva llamada `TurboCircuit` (o pide una ubicación si no hay una carpeta de destino clara). No trabajes dentro de `El Legado del Abuelo`.
3. **No destructivo.** No borrar, sobrescribir, limpiar ni reorganizar archivos existentes que no pertenezcan al nuevo proyecto. No ejecutar `git reset`, `git clean` ni comandos destructivos.
4. **Alcance cerrado.** No añadir características fuera del GDD. Si una idea aumenta significativamente el trabajo, dejarla fuera y consultar antes.
5. **Simplicidad técnica.** Preferir GDScript claro, escenas pequeñas y sistemas fáciles de mantener. Evitar arquitectura empresarial, patrones innecesarios, dependencias externas y plugins que no sean imprescindibles.
6. **Sin recursos obligatorios externos.** La primera versión debe poder construirse con primitivas, materiales, luces y recursos generados dentro de Godot. No bloquear el avance por buscar modelos 3D.
7. **Cambios pequeños y verificables.** Implementar por etapas. Al terminar cada etapa, ejecutar el proyecto o una comprobación adecuada y corregir errores antes de continuar.
8. **No fingir validación.** Informar qué se ejecutó realmente, qué funcionó y qué falta probar. No afirmar que algo funciona si no se verificó.
9. **No commits automáticos.** No crear commits, publicar repositorios ni subir archivos sin autorización expresa.
10. **Informes breves.** Al final de cada etapa, resumir: archivos creados/modificados, funcionalidad comprobada, errores pendientes y siguiente paso concreto.

## Criterio visual

Buscar una estética arcade 3D estilizada y coherente:
- Pista urbana nocturna.
- Colores luminosos y señalización legible.
- Vehículos reconocibles, aunque sean modelos sencillos.
- Efectos breves y claros para los poderes.
- HUD legible.

No sacrificar controles, cámara, rendimiento o estabilidad por efectos visuales.

## Decisiones técnicas

- Usar Godot 4.7.2, GDScript y escenas `.tscn`.
- Priorizar controles arcade sencillos sobre física realista.
- La IA puede seguir puntos de ruta.
- El sistema de carrera debe tener una única fuente de verdad para vueltas, progreso y posiciones.
- Mantener los scripts comprensibles y evitar duplicación evidente.
- No instalar herramientas ni paquetes sin explicar por qué son necesarios y pedir autorización.

## Definición de terminado

La demo está lista cuando cumple todos los criterios de aceptación de `GDD.md` y se puede jugar una carrera completa desde el menú hasta la pantalla de resultados, sin errores críticos.
