# TURBO CIRCUIT — GDD breve

**Versión:** 0.1  
**Motor:** Godot 4.7.2  
**Género:** carreras arcade 3D con poderes  
**Plataforma objetivo:** PC (Windows)  
**Modo:** un jugador contra 3 corredores controlados por IA  
**Nombre provisional:** Turbo Circuit

## 1. Visión

Un juego de carreras arcade 3D, rápido y fácil de entender, inspirado en la sensación de carreras con poderes de juegos como Blur, pero con identidad, recursos y contenido propios.

El objetivo es completar una carrera corta en un circuito cerrado, adelantar a tres rivales y usar unos pocos poderes recogidos durante la carrera.

La prioridad es conseguir primero una carrera completa, estable y divertida. No se busca un simulador realista ni un juego de gran escala.

## 2. Bucle principal

1. Entrar al menú y comenzar la carrera.
2. Correr en un circuito cerrado de tres vueltas.
3. Recoger cajas de poder.
4. Usar los poderes para ganar ventaja o defenderse.
5. Cruzar la meta y mostrar la posición final.
6. Poder volver a correr o regresar al menú.

## 3. Alcance obligatorio del prototipo

- Una pista cerrada y jugable.
- Un vehículo controlable por el jugador.
- Tres vehículos rivales con IA básica que sigan el recorrido.
- Tres vueltas por carrera.
- Sistema de posición, vueltas y cronómetro.
- Tres tipos de poderes.
- Cajas de recogida colocadas en la pista.
- HUD con posición, vuelta, tiempo y poder equipado.
- Menú sencillo, pantalla de resultados y opción de reiniciar.
- Cámara en tercera persona que siga al vehículo.
- Efectos básicos de velocidad, recogida y activación de poderes.
- Sonidos básicos si hay recursos disponibles; el juego debe funcionar sin depender de archivos externos.

## 4. Poderes

Mantener solo estos tres poderes para la primera versión:

| Poder | Funcionamiento simplificado |
|---|---|
| Turbo | Aumenta la velocidad máxima/aceleración durante unos segundos. |
| Escudo | Evita un impacto o protege durante un periodo corto. |
| Pulso | Onda frontal de corto alcance que ralentiza brevemente a un rival cercano. |

Reglas:
- El jugador solo puede llevar un poder a la vez.
- Al tocar una caja, recibe un poder aleatorio.
- La activación usa una sola tecla.
- Los efectos deben ser claros visualmente, pero sencillos de implementar.
- No añadir minas, misiles teledirigidos, inventarios ni árboles de mejoras en esta versión.

## 5. Conducción

La conducción debe sentirse arcade y accesible:
- Aceleración y frenado.
- Dirección progresiva según la velocidad.
- Velocidad máxima limitada.
- Derrape visual/sencillo opcional, solo si no retrasa el prototipo.
- Recuperación si el coche sale de la pista o queda atascado.
- Cámara estable con seguimiento suave.

No implementar simulación compleja de neumáticos, transmisión, suspensión realista ni daños detallados.

**Enfoque técnico recomendado:** movimiento arcade controlado por código con `CharacterBody3D` o una solución equivalente sencilla y estable. No usar un sistema físico de vehículo complejo salvo que exista una razón demostrable.

## 6. Circuito y arte

- Un solo circuito cerrado, de tamaño pequeño o mediano.
- Tema visual: circuito urbano nocturno estilizado, con luces de color y señalización.
- Usar geometría sencilla, materiales, iluminación y formas repetibles.
- Los límites de pista deben ser claros.
- Colocar cajas de poder en puntos fáciles de alcanzar.
- No construir una ciudad explorable ni escenarios fuera de la pista.
- No depender de modelos, texturas o plugins descargados. Crear primero con primitivas y recursos propios del proyecto.

La presentación visual debe ser coherente y limpia, pero nunca a costa de la jugabilidad o estabilidad.

## 7. Controles iniciales

| Acción | Tecla |
|---|---|
| Acelerar | W / Flecha arriba |
| Frenar / reversa | S / Flecha abajo |
| Girar | A-D / Flechas izquierda-derecha |
| Usar poder | Espacio |
| Pausa | Esc |
| Reiniciar (en resultados) | R |

## 8. Interfaz

Durante la carrera:
- Posición: `1/4`.
- Vuelta: `1/3`.
- Cronómetro.
- Velocidad.
- Poder equipado y tecla de activación.

Pantallas:
- Menú principal con botón Jugar y Salir.
- Pantalla de resultados con posición/tiempo y botones Reintentar y Menú.
- Pausa sencilla opcional, si se implementa sin complicaciones.

## 9. IA rival

La IA debe ser deliberadamente simple:
- Seguir una ruta cerrada mediante puntos de referencia.
- Mantener velocidad razonable.
- Evitar salirse de la pista en condiciones normales.
- Tener pequeñas diferencias de velocidad entre rivales.
- No necesita tácticas avanzadas ni usar poderes en la primera versión.

## 10. Criterios de aceptación

El prototipo se considera presentable cuando:
1. El proyecto abre sin errores en Godot 4.7.2.
2. Se puede iniciar una carrera desde el menú.
3. El coche del jugador acelera, frena y gira de forma consistente.
4. La cámara sigue al jugador sin vibraciones molestas.
5. Los tres rivales recorren el circuito.
6. Las vueltas y posiciones se actualizan correctamente.
7. Las cajas entregan un poder y el poder se puede activar.
8. La carrera termina y muestra resultados.
9. Se puede reiniciar sin cerrar el juego.
10. No hay errores críticos ni bloqueos durante una carrera completa.

## 11. Fuera de alcance

No desarrollar en esta entrega:
- Multijugador local u online.
- Mundo abierto.
- Campaña, historia o diálogos.
- Garaje, tienda, economía o desbloqueos.
- Personalización profunda de vehículos.
- Más circuitos.
- Más poderes.
- Daños realistas o simulación avanzada.
- Sistemas de progresión, logros o guardado complejo.

## 12. Orden de construcción

1. Proyecto limpio, escena de prueba, coche y cámara.
2. Conducción y límites de pista.
3. Circuito completo.
4. Vueltas, cronómetro y final de carrera.
5. IA de tres rivales y posiciones.
6. Cajas y tres poderes.
7. Menú, HUD, resultados y pulido visual.
8. Pruebas de una carrera completa y correcciones.

No avanzar a la siguiente etapa si la anterior no funciona de manera verificable.
