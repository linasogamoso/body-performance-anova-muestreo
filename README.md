# Rendimiento físico (Body Performance): muestreo estratificado y ANOVA factorial

**Autoras:** Lina Sogamoso y Paula Martínez · Estadística, Universidad Santo Tomás · Multivariado y Modelos
**Herramientas:** R · `survey` · `car` · `dplyr` · `ggplot2` · `plotly` · R Markdown

---

## 🎯 Pregunta
¿Hay diferencias significativas en el rendimiento físico (**salto largo sin impulso**, en cm) según el **género** y el **grupo de edad**? ¿Los dos factores interactúan?

- **Datos:** *Body Performance*, con **13.393 adultos** de 21 a 64 años y 12 variables antropométricas, fisiológicas y de desempeño.

## 🛠️ Qué hicimos
1. **Muestreo estratificado** por género × edad, con pesos de diseño y comparación del estimador de **Horvitz-Thompson** contra la media simple (efecto de diseño).
2. **Diseño factorial 2×2:** género (M/F) × edad (21-35 / 36-64), con el salto largo como respuesta.
3. **ANOVA factorial** y **verificación de supuestos**: normalidad, homogeneidad de varianzas y residuos.
4. Visualizaciones interactivas y un informe reproducible en R Markdown (`set.seed(2024)`).

## 📊 Resultados
| Fuente | F | p-valor | η² |
|---|---|---|---|
| Género | 87,42 | < 0,0001 | 0,220 |
| Edad | 50,38 | < 0,0001 | 0,127 |
| Género × Edad | 3,32 | 0,0695 | 0,008 |

- El **género** y la **edad** tienen efectos **significativos y grandes** en el salto largo. El género explica cerca del 22 % de la variabilidad.
- La **interacción no es significativa** al 5 %: el efecto de la edad es parecido en hombres y mujeres.

## 📁 Estructura
```
R/informe_body_performance.Rmd        análisis completo (muestreo, ANOVA, supuestos, gráficos)
datos/bodyPerformance.csv             datos (13.393 registros)
docs/informe_body_performance.html    informe interactivo (descargar y abrir en el navegador)
```

## ▶️ Cómo ejecutarlo
Abrir el `.Rmd` en RStudio desde la carpeta del proyecto y presionar **Knit**.
