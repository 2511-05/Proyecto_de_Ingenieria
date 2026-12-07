# Reporte de Práctica: Moldeo y Vaciado (Molding and Casting)

**Institución:** IBERO Puebla  
**Clase:** Proyecto de Ingeniería I  
**Fecha:** 30 de Octubre de 2026  

---

## 1. Fundamentos: Moldear y Vaciar

Aunque suelen confundirse, el moldeo y el vaciado son procesos distintos que dan forma a un material dentro de una cavidad:

- **Moldeo (*Molding*):** Un material líquido o maleable entra a una cavidad y allí se enfría o cura hasta adoptar su geometría. Es fundamental para la producción en serie de polímeros, cerámicas y metales.
- **Vaciado (*Casting*):** Consiste en verter un material líquido (como resina, caucho o metal fundido) dentro de un molde ya preparado (de silicona, resina, arena o metal). El molde puede ser permanente o de un solo uso.

En esta práctica se fabricó un contramolde impreso en resina UV para generar un molde flexible de silicona y, posteriormente, realizar el vaciado en resina cristal pigmentada.

---

## 2. Comparativa de Fabricación del Contramolde: Cera CNC vs. Resina SLA

El contramolde puede obtenerse mediante maquinado sustractivo en cera o impresión aditiva en resina UV[cite: 1]:

| Criterio | Maquinado CNC (Cera Ferris) | Impresión 3D SLA (Resina UV) |
| :--- | :--- | :--- |
| **Equipo / Proceso** | Router CNC (ej. Asia Robótica Shop-1325 / 4 HP a $24,000\text{ RPM}$, $220\text{ V}$, $2\text{F}$, $3.5\text{ kW}$)[cite: 1] | Impresora 3D de resina UV (ej. Elegoo SLA) + estación de lavado y curado (Elegoo Mercury Plus 2.0)[cite: 1] |
| **Software** | CAM: VCarve 3D[cite: 1] | Slicer: Chitubox[cite: 1] |
| **Tiempo de referencia** | $1\text{ h } 54\text{ min}$[cite: 1] | $1\text{ h } 43\text{ min}$[cite: 1] |
| **Ventajas / Limitaciones** | La cera se puede reutilizar y no requiere desmoldante, pero es más frágil ante esfuerzos mecánicos. | Resuelve mejor geometrías orgánicas y detalles finos, aunque su volumen de impresión es limitado[cite: 1]. |

---

## 3. Parte 1: Diseño y Fabricación del Contramolde en Resina

### 3.1. Diseño CAD en SolidWorks
El contramolde se modeló en **SolidWorks** dividido en dos mitades abiertas (Mitad A y Mitad B), cada una alojando la mitad de la geometría del modelo base y exportada en formato `.stl`[cite: 1]. Al rellenar cada cavidad con silicona se obtiene cada mitad del molde final[cite: 1].

### 3.2. Laminado, Impresión y Posprocesado
1. **Laminado en Chitubox:** Configuración de soportes y orientación de ambas mitades para evitar succión excesiva en la película FEP.
2. **Impresión en Elegoo SLA:** Parámetros de laminado de referencia:
   - Altura de capa: $0.05\text{ mm}$[cite: 1]
   - Tiempo de exposición por capa: $2\text{ s}$[cite: 1]
   - Capas base: $6 \times 23\text{ s}$[cite: 1]
   - Total de capas: $1,303$ capas (Mitad A) y $1,227$ capas (Mitad B)[cite: 1]
3. **Retiro y lavado:** Desprendimiento de la plataforma con espátula y lavado con alcohol isopropílico (IPA)[cite: 1].
4. **Curado UV:** $20\text{ minutos}$ de curado ultravioleta en la estación para estabilizar mecánicamente la resina antes de recibir la silicona[cite: 1].

---

## 4. Parte 2: Elaboración del Molde de Silicona

Para copiar con fidelidad los detalles del contramolde, se preparó una mezcla de **250 g** totales empleando silicona **P48** rebajada con diluyente para reducir su viscosidad y facilitar el llenado de cavidades[cite: 1]:

| Componente | Porcentaje en Peso | Masa para $250\text{ g}$ | Función en la Mezcla |
| :--- | :---: | :---: | :--- |
| **Caucho de silicona P48** | $70\%$ | $175\text{ g}$ | Base elastomérica del molde[cite: 1]. |
| **Diluyente** | $28\%$ | $70\text{ g}$ | Reduce la viscosidad para mejorar el flujo y liberar burbujas[cite: 1]. |
| **Catalizador** | $2\%$ | $5\text{ g}$ | Inicia el curado y solidificación de la silicona[cite: 1]. |

- **Dosificación y mezclado:** Cada componente se pesó en báscula de precisión y se mezcló de forma homogénea evitando incorporar aire en exceso[cite: 1].
- **Vertido y curado:** Vertido lento y controlado sobre el contramolde, seguido de reposo hasta lograr un elastómero firme y flexible para el desmolde[cite: 1].

---

## 5. Parte 3: Vaciado en Resina Cristal y Seguridad

En el molde de silicona se realizó el vaciado de resina cristal con pigmento azul, dosificando el catalizador en peso[cite: 1]:

- **Prueba al $1\%$ de catalizador:** La resina no curó por completo y permaneció viscosa[cite: 1].
- **Prueba al $2\%$ de catalizador:** Curado adecuado, obteniendo una pieza sólida, transparente y con acabado brillante en color azul[cite: 1].

### Medidas de Seguridad en el Manejo de Resina
- **Reacción exotérmica:** Durante el curado se libera calor; no tocar la mezcla ni la pieza en reacción con la piel para evitar quemaduras[cite: 1].
- **Vapores y ventilación:** La resina emite vapores irritantes; es obligatorio trabajar en áreas ventiladas y utilizar mascarilla con filtros para vapores orgánicos[cite: 1].

---

## 6. Bitácora de Pruebas y Observaciones

| Etapa | Incidencia / Prueba | Causa / Observación | Solución / Aprendizaje |
| :--- | :--- | :--- | :--- |
| **Vaciado de resina ($1\%$)** | La pieza quedó pegajosa y sin fraguar. | Proporción insuficiente de catalizador respecto a la masa de resina. | Ajustar la dosificación al $2\%$ en peso para lograr un curado completo[cite: 1]. |
| **Mezcla de silicona** | Riesgo de burbujas atrapadas en zonas profundas. | Alta viscosidad inicial del caucho P48 o agitación brusca. | Incorporar diluyente al $28\%$ y verter en hilo continuo y lento[cite: 1]. |

---

## 7. Conclusión

Esta práctica permitió integrar el diseño CAD en SolidWorks, la manufactura aditiva en resina UV, la generación de moldes flexibles de silicona y el vaciado en resina cristal. Se comprobó que la proporción exacta del catalizador es determinante para el curado final de la resina, que el ajuste de viscosidad en la silicona mejora la reproducción de detalles y que el cumplimiento de las normas de ventilación y protección personal es indispensable al trabajar con polímeros reactivos[cite: 1].

---

## 8. Galería Fotográfica y Evidencia de Práctica

### 8.1. Contramolde en Resina UV (Elegoo SLA y Curado)
<img src="../../imVS/molde_sla_impresion.jpg" alt="Impresión SLA del contramolde" width="70%">  
*Figura 1: Impresión en resina UV de las mitades del contramolde y posprocesado de lavado y curado.*

---

### 8.2. Preparación del Molde de Silicona P48
<img src="../../imVS/molde_silicona_mezcla.jpg" alt="Mezcla de silicona P48 en báscula" width="70%">  
*Figura 2: Dosificación en báscula y vertido de la mezcla de silicona P48 con diluyente y catalizador sobre el contramolde.*

---

### 8.3. Vaciado y Pieza Final en Resina Cristal Azul
<img src="../../imVS/molde_resina_resultado.jpg" alt="Pieza final vaciada en resina cristal azul" width="70%">  
*Figura 3: Pieza terminada tras el vaciado en resina cristal pigmentada en azul con catalización al $2\%$[cite: 1].*

---

## Descargas

- 📦 [Descargar Archivos CAD (.SLDPRT / .STL) y Laminado Chitubox (.zip)](../../descargas/Contramolde_Resina_Moldeo.zip)