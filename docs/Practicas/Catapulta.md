# Reporte de Proyecto Final: Catapulta de Precisión y Escaneo 3D

**Institución:** IBERO Puebla  
**Clase:** Proyecto de Ingeniería I  
**Laboratorio:** Fab Lab Puebla / IDIT  

---

## 1. Descripción del Diseño Principal: Catapulta de Precisión

El diseño principal se concibió como una **catapulta enfocada en la precisión**, priorizando la repetibilidad del disparo, el control del ángulo de salida y la estabilidad estructural sobre la simple distancia máxima.

- **Enfoque de precisión:** Consistencia en el lanzamiento y baja dispersión hacia el objetivo mediante un seguro de liberación y un marco rígido.
- **Arquitectura modular:** Ensamble modelado en SolidWorks y exportado a `.stl` con piezas separadas (incluyendo cucharón, seguro y soportes), permitiendo imprimir cada componente en su orientación óptima y reemplazar solo la pieza afectada si ocurre un fallo.
- **Almacenamiento de energía y refuerzos:** Uso de ligas de tensión para impulsar el cucharón, ejes metálicos/de aluminio en puntos de giro críticos para mayor resistencia que el plástico impreso, relleno giroide (por ejemplo, al $30\%$) para soportar esfuerzos multidireccionales y refuerzo estructural frontal para evitar deformaciones de la base bajo tensión.
- **Fabricación aditiva (FDM):** Impresión de las piezas estructurales en filamento PLA (por ejemplo, en equipos tipo Prusa Core One) con laminado previo en *slicer*.

---

## 2. Propuesta de Modificación: Base Giratoria y Niveles de Fuerza

Para llevar el diseño principal de la catapulta de precisión a un mayor nivel de control y puntería sin mover ni reconstruir todo el conjunto, se planteó modificar esa misma base con dos mejoras clave:

1. **Base giratoria (ajuste direccional):** Incorporar un mecanismo de rotación controlada sobre el eje vertical de la base para afinar la puntería lateral hacia el objetivo con precisión angular.
2. **Niveles regulables de fuerza:** Añadir puntos de anclaje, tensión o tope escalonados para cambiar los niveles de fuerza del disparo y regular el alcance de forma repetible según la distancia al blanco.

### Limitaciones: Problemas de Equipo y Falta de Tiempo
La implementación completa de esta modificación sobre el diseño principal no pudo concretarse debido a:
- **Problemas de equipo:** Inconvenientes operativos y técnicos con el equipo y las herramientas disponibles en el taller durante la fabricación y las pruebas, lo que retrasó el avance mecánico.
- **Falta de tiempo:** El margen de tiempo disponible para fabricar, ajustar, montar y calibrar con precisión tanto el giro de la base como los distintos niveles de fuerza resultó insuficiente, obligando a priorizar la operatividad de la catapulta base.

---

## 3. Parte 2: Escaneo 3D y Figuras del Equipo

Como parte complementaria del proyecto final, se realizó la captura y fabricación de figuras del equipo mediante escaneo 3D e impresión aditiva:

1. **Escaneo 3D:** Captura de los rostros de los integrantes utilizando un escáner 3D portátil (como Creality Ferret).
2. **Edición y cierre de malla:** Corrección de geometría, cierre de huecos en zonas de sombra (como bajo la barbilla, detrás de las orejas o en el cabello) y preparación del modelo para convertirlo en un sólido imprimible.
3. **Integración y laminado:** Ensamble con el cuerpo 3D o figura base y configuración de parámetros en el *slicer* (por ejemplo, PrusaSlicer).
4. **Impresión 3D:** Fabricación de las figuras del equipo en impresora FDM (por ejemplo, Prusa MK4) en PLA, cuidando escalas y tolerancias de impresión.

---

## 4. Bitácora de Incidencias y Lecciones Aprendidas

| Componente / Etapa | Situación Presentada | Impacto | Aprendizaje / Mejora Futura |
| :--- | :--- | :--- | :--- |
| **Base giratoria y niveles de fuerza** | No se completó su montaje y calibración por problemas de equipo y falta de tiempo. | La orientación lateral y los escalones de potencia quedaron limitados al diseño base. | Diseñar interfaces modulares de giro y ajuste rápido desde las primeras iteraciones CAD. |
| **Deformación bajo tensión** | La tensión de las ligas exige rigidez en la base y los puntos de pivote. | Riesgo de flexión o desgaste prematuro en uniones plásticas. | Combinar refuerzos rígidos, ejes metálicos y rellenos resistentes (como giroide). |
| **Mallas de escaneo 3D** | Los escaneos faciales presentan huecos o superficies incompletas. | Un laminador no puede definir correctamente volumen si la malla está abierta. | Dedicar tiempo suficiente al cierre de huecos y reparación de mallas antes de laminar. |

---

## 5. Conclusión

El proyecto final integró el diseño mecánico de una **catapulta de precisión**, la manufactura aditiva y el escaneo 3D del equipo. El diseño principal estableció una base funcional y modular para lograr tiros controlados, mientras que la propuesta de incorporar **base giratoria** y **niveles de fuerza** definió un camino claro para mejorar la puntería y el alcance escalonado; aunque los problemas de equipo y la falta de tiempo impidieron completarla, el proceso dejó aprendizajes clave sobre planeación, diseño mecánico y flujo CAD/CAM.

---

## 6. Galería Fotográfica y Evidencia

### 6.1. Catapulta de Precisión (Diseño y Ensamble)
<img src="../../imVS/catapulta_principal.jpg" alt="Catapulta de precisión principal" width="70%">  
*Figura 1: Prototipo y ensamble principal de la catapulta de precisión.*

---

### 6.2. Detalles de Fabricación, Refuerzos y Pruebas
<img src="../../imVS/catapulta_detalles.jpg" alt="Detalles de fabricación y pruebas de la catapulta" width="70%">  
*Figura 2: Componentes impresos, sistema de tensión/disparo y pruebas en el taller.*

---

### 6.3. Escaneo 3D y Figuras del Equipo
<img src="../../imVS/escaneo_figuras_equipo.jpg" alt="Escaneo 3D y figuras impresas del equipo" width="70%">  
*Figura 3: Proceso de escaneo 3D, reparación de malla e impresión de las figuras del equipo.*

---

## Descargas

- 📦 [Descargar Archivos CAD (.SLDPRT / .SLDASM) y Modelos STL (.zip)](../../descargas/Proyecto_Final_Catapulta.zip)