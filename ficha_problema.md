# Ficha de Problema: Predicción de Tensión Termoelástica Axial mediante ML

## 1. Pregunta e Hipótesis
* **Pregunta:** ¿Es posible predecir la tensión axial (σ) en un elemento tubular sometido a calentamiento uniforme a partir de sus propiedades geométricas, térmicas y condiciones de restricción mediante aprendizaje automático?
* **Hipótesis:** Un modelo de regresión supervisada entrenado con resultados verificados de PyMAPDL (`LINK180`) reproducirá con precisión la respuesta termoelástica del solver, manteniendo coherencia con la ley analítica dentro del rango elástico.

## 2. Dominio y Condiciones Fijas
* **Modelo físico:** Barra axial 1D (`LINK180`) sin flexión ni pandeo.
* **Hipótesis constitutivas:** Material isotrópico, elástico lineal, pequeñas deformaciones (`NLGEOM, OFF`).
* **Condiciones de borde fijas:** Nodo 1 empotrado (`UX=UY=UZ=0`); Nodo 2 restringido transversalmente (`UY=UZ=0`).
* **Sistema de unidades:** $\text{N} - \text{mm} - \text{MPa}$ ($1\text{ MPa} = 1\text{ N/mm}^2$).

## 3. Variables de Entrada y Salida
* **Entradas ($X$):**
  * `L_mm` [$\text{mm}$]: Longitud del elemento ($200$ a $1000\text{ mm}$).
  * `A_mm2` [$\text{mm}^2$]: Área de la sección transversal ($500$ a $3000\text{ mm}^2$).
  * `E_MPa` [$\text{MPa}$]: Módulo de Young ($70\,000$ a $210\,000\text{ MPa}$).
  * `alpha_K` [$\text{K}^{-1}$]: Coeficiente de expansión térmica ($1.0\times 10^{-5}$ a $2.5\times 10^{-5}\text{ K}^{-1}$).
  * `deltaT_K` [$\text{K}$]: Incremento térmico $T_f - T_0$ ($10$ a $100\text{ K}$).
  * `delta_mm` [$\text{mm}$]: Desplazamiento axial prescrito en el nodo 2 ($0$ a $\alpha \Delta T L\text{ mm}$).
* **Salida ($y$):**
  * `sigma_MPa` [$\text{MPa}$]: Tensión axial longitudinal del elemento. Físicamente representa el esfuerzo mecánico inducido al restringir total o parcialmente la dilatación térmica del material (valores negativos indican compresión).

## 4. Baseline Físico y Verificación de Datos
* **Baseline:** Ecuación analítica de termoelasticidad axial:
  $$\hat{\sigma}_0 = E \left(\frac{\delta}{L} - \alpha \Delta T\right)$$
* **Verificaciones de credibilidad del dato:**
  1. **Equilibrio global de reacciones:** Comprobar en postproceso (`PRRSOL`) que $R_1 + R_2 = 0$ en cada simulación ejecutada.
  2. **Consistencia en casos límite:** Verificar que cuando $\delta = 0$, el resultado coincida con $\sigma = -E\alpha\Delta T$, y cuando $\delta = \alpha\Delta T L$, la tensión sea $\sigma = 0\text{ MPa}$.

## 5. Estrategia de Partición (Grupos) y Uso Profesional
* **Unidad de grupo:** `pieza_id` (identificador único de cada combinación de geometría y material $L, A, E, \alpha$). Todas las variaciones de carga térmica ($\Delta T$) y restricción ($\delta$) de una misma pieza se asignarán íntegramente a `train`, `val` o `test` para evitar fuga de datos por propiedades compartidas.
* **Uso profesional:** Evaluación rápida de esfuerzos térmicos en tuberías industriales o juntas de dilatación de estructuras civiles durante etapas de predimensionamiento, evitando ejecutar simulaciones individuales en MAPDL para cada condición ambiental.

## 6. Limitaciones
* El modelo solo es válido mientras la tensión predicha se mantenga por debajo del límite de fluencia del material (ej. $|\sigma| < 250\text{ MPa}$ para acero).
* No considera efectos de pandeo por compresión térmica ni comportamiento no lineal del material.
* Los datos provienen de simulaciones numéricas idealizadas y no de ensayos experimentales en laboratorio.
