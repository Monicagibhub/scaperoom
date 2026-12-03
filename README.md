# La Cámara de las Cerraduras — Escape Room Interactivo

Esta es una aplicación web interactiva tipo Escape Room en la que el jugador debe explorar una habitación cerrada, recolectar objetos e inspeccionar pistas ocultas para abrir tres cerraduras distintas antes de que se agote el tiempo: un candado numérico en la caja fuerte, una secuencia de colores en el vitral y un sintonizador de frecuencias en la radio de válvulas.

Para desarrollarlo, utilizamos HTML5, CSS3 y JavaScript vanilla (sin frameworks externos), apoyándonos en Claude Code desde la terminal de Visual Studio Code conectado mediante API a DeepSeek. Separamos el código por responsabilidades —generación procedural de acertijos, lógica de estado/inventario e interfaz visual interactiva— para que sea fácil de leer, probar y mantener, garantizando además que las soluciones cambien en cada partida sin perder consistencia lógica.

El objetivo principal del proyecto es ofrecer un juego web fluido, visualmente atractivo y rejugable, documentando tanto la arquitectura modular como los retos técnicos encontrados durante su desarrollo y pruebas.

Introducción

Problema

Desarrollar un juego tipo Escape Room en el navegador presenta varios retos técnicos y de diseño:

Soluciones fijas y pérdida de rejugabilidad: Si las combinaciones de los candados se escriben directamente en el código (hardcoded), cualquier persona puede memorizar las respuestas después del primer intento o inspeccionarlas fácilmente.

Inconsistencia entre pistas y acertijos: Al generar códigos aleatorios en cada partida, existe el riesgo de que las pistas mostradas en el cuaderno, las notas o los objetos del cuarto no coincidan con la solución real del candado.

Sincronización de estado en la interfaz: El juego debe coordinar en tiempo real múltiples elementos (temporizador de cuenta regresiva, penalización al pedir pistas, inventario de objetos, progreso de 1/3 a 3/3 cerraduras abiertas y apertura de la puerta final) sin que queden estados bloqueados o desactualizados.

Dependencia de recursos externos: Cargar imágenes o audios pesados desde servidores externos puede provocar fallos de carga o lentitud al presentar el proyecto en distintos equipos.

Para resolverlo, diseñamos un motor generador de acertijos (puzzleGen.js) que crea valores aleatorios pero matemáticamente/lógicamente vinculados con sus pistas, acompañado de una interfaz vectorizada (SVG y CSS) ligera y autocontenida.

Objetivo general

Crear un videojuego web interactivo tipo Escape Room ("La Cámara de las Cerraduras") con HTML, CSS y JavaScript vanilla, asistido mediante Claude Code conectado a la API de DeepSeek en VS Code, capaz de generar acertijos dinámicos consistentes en cada partida y gestionar inventario, pistas y tiempo en tiempo real.

Objetivos particulares

Implementar un generador procedural (puzzleGen.js) que cree en cada partida un código numérico de 4 dígitos, una secuencia de colores para el vitral y una frecuencia de radio junto con sus pistas correspondientes.

Diseñar una interfaz visual oscura e inmersiva con elementos interactivos en la habitación (cuadro, reloj, estantería, caja fuerte, vitral, radio de válvulas y puerta), barra de inventario y panel de estado de cerraduras.

Incorporar un sistema de temporizador, botón de ayuda con penalización de tiempo (-15 s) y reinicio limpio de partida.

Documentar el flujo de desarrollo asistido por IA en terminal y mantener buenas prácticas de seguridad al no exponer claves de API en el repositorio.


Dividimos el proyecto en tres capas principales para que cada archivo tenga una función clara:

Motor de generación de acertijos (js/puzzleGen.js): Genera de forma aleatoria, pero verificable, las soluciones de cada partida (código de la caja fuerte, orden de colores del vitral y frecuencia de la radio) y construye dinámicamente los textos de las pistas del cuaderno y las notas del escenario.

Lógica de juego y control de estado (js/main.js / js/gameState.js): Administra el reloj de cuenta regresiva, el descuento de segundos al solicitar pistas, el almacenamiento e inspección de objetos en el inventario (como el Cuaderno), la validación de cada cerradura y el desbloqueo de la puerta final al completar 3/3.

Interfaz visual y estilos (index.html y css/styles.css): Presenta la escena de la habitación con gráficos vectoriales (SVG), iluminación ambiental, indicadores visuales de progreso (C · V · F sobre la puerta), modales interactivos para cada acertijo y diseño adaptable.


Conclusion

Este proyecto demostró que es posible construir un videojuego web completo, modular y rejugable utilizando únicamente tecnologías estándar del navegador (HTML, CSS y JavaScript vanilla), logrando una experiencia fluida sin depender de motores pesados ni recursos externos. Asimismo, evidenció la importancia de separar la lógica de generación de datos de la capa visual para evitar errores de estado. 
