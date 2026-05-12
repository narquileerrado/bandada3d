# BANDADA 3D: Simulación de Comportamiento Emergente Volumétrico

Este proyecto es la evolución a tres dimensiones del algoritmo **Boids**, diseñado originalmente por Craig Reynolds. Utiliza **Three.js** para renderizar cientos de agentes inteligentes en un espacio 3D, simulando comportamientos colectivos complejos mediante reglas individuales simples.

## 🌌 Visión Volumétrica

A diferencia de la versión 2D, **Bandada 3D** añade profundidad a la simulación, permitiendo observar patrones de formación en un volumen cúbico. La emergencia se manifiesta de forma más rica al permitir que los boids se muevan en todas las direcciones del espacio.

## ⚙️ Reglas de Reynolds en 3D

La simulación aplica los tres vectores de fuerza clásicos extendidos al eje Z:

1.  **Separación:** Evita colisiones manteniendo una distancia mínima radial.
2.  **Alineación:** Sincroniza la dirección de vuelo con los vecinos cercanos.
3.  **Cohesión:** Atrae a los individuos hacia el centro de masa del grupo local.

## 🛠️ Tecnologías y Optimización

-   **Three.js (WebGL):** Aceleración por hardware para el renderizado 3D.
-   **InstancedMesh:** Técnica de optimización que permite dibujar miles de boids en una sola llamada de dibujo (draw call).
-   **Vectores 3D:** Cálculos matemáticos precisos para posición, velocidad y aceleración en el espacio.
-   **Interfaz High-Tech:** Panel de control translúcido con estética cyberpunk para ajuste de parámetros en tiempo real.

## 🚀 Ejecución

Simplemente abre el archivo `index.html` en un navegador moderno con soporte para WebGL.

---
*"El espacio añade una nueva dimensión a la danza de la emergencia."*
