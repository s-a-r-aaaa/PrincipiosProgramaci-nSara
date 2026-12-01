# Informe de análisis del experimento de agroecología

## Alcance

Este informe resume el libro **Experimentos_Maiz_Agave.xlsx** y sus hojas exportadas a CSV. Para los análisis de crecimiento se consideraron **únicamente las plantas de maíz**, como se acordó. El libro contiene información administrativa, tratamientos, preparación de suelos y mediciones del maíz.

## Contenido de las hojas

- **Agroecología:** lista administrativa de integrantes y equipos; no contiene resultados experimentales.
- **Meta:** explica el método de medición de altura y proporciona referencias bibliográficas.
- **01_Tratamientos:** describe tratamientos, concentraciones, cantidades de mezcla, ubicación en charolas y códigos para seis réplicas. Contiene 84 filas de maíz. Las 84 filas de agave se excluyeron de este análisis.
- **02_Suelos:** presenta cinco proporciones de suelo donante (0, 2.5, 5, 10 y 20%) y la proporción complementaria de suelo degradado, junto con cantidades de preparación. Incluye filas de resumen.
- **03_Maiz_Growth:** seguimiento de 504 plantas de maíz, con alturas, hojas y registro de hongos en varias mediciones. M1–M5 tienen datos; M6 está vacío. En M5 hay 463 alturas registradas de 504 plantas.
- **04_Maiz_Development_SPAD:** etapas de desarrollo y lecturas SPAD. La hoja 2 contiene promedios SPAD para 459 plantas; las columnas de lecturas de la hoja 3 están vacías. Hay dos filas finales que son notas, no plantas.
- **05_Maiz_Harvest:** plantilla para 504 plantas. Tiene 463 fechas asignadas, pero las variables de cosecha —por ejemplo, masa, área foliar y longitud de raíces— no tienen mediciones.

## Gráfica comparativa de crecimiento

La gráfica muestra mapas de calor de altura en centímetros para las mediciones M1–M5.

- Cada panel corresponde a una medición.
- El eje horizontal muestra la concentración de suelo donante.
- El eje vertical muestra el control o la combinación de tipo y concentración de composta.
- El color y el número dentro de cada celda representan la altura media observada para esa combinación.
- Las celdas vacías corresponden a combinaciones ausentes del diseño. Los valores faltantes no se incluyeron en los promedios.
- La gráfica es descriptiva: permite localizar patrones, pero no determina por sí sola si las diferencias son estadísticamente significativas.

En M5 se observan valores altos en algunas combinaciones de composta seca y autoclavada, especialmente en dosis de 5–20%. La comparación estadística que sigue evalúa esas diferencias contra los controles correspondientes.

## Comparación de altura en M5 con el control

Se comparó cada tratamiento de composta con el control que tenía **la misma concentración de suelo donante**. Las plantas se emparejaron por réplica (R1–R6), usando una comparación pareada. Se analizaron 75 contrastes: cinco concentraciones de suelo donante (0, 2.5, 5, 10 y 20%), tres tipos de composta y cinco dosis (1, 2, 5, 10 y 20%). Los valores p se ajustaron con el método de Holm para considerar las comparaciones múltiples.

La tabla presenta únicamente los 14 tratamientos cuya altura M5 fue mayor que la de su control correspondiente y cuya diferencia permaneció significativa después del ajuste (p ajustado < 0.05). Las medias y diferencias se calculan sobre las réplicas disponibles para cada par.

| Suelo donante | Composta | Media con tratamiento (cm) | Media del control (cm) | Diferencia (cm) | Réplicas emparejadas | p ajustado |
|---:|---|---:|---:|---:|---:|---:|
| 0% | Seca 20% | 50.42 | 23.38 | +27.04 | 5 | 0.028 |
| 0% | Autoclavada 20% | 50.78 | 23.38 | +27.40 | 5 | 0.045 |
| 2.5% | Seca 5% | 52.20 | 20.92 | +31.28 | 5 | 0.008 |
| 2.5% | Seca 10% | 47.07 | 21.88 | +25.18 | 6 | 0.006 |
| 2.5% | Seca 20% | 48.38 | 21.88 | +26.50 | 6 | 0.027 |
| 2.5% | Autoclavada 5% | 44.73 | 21.88 | +22.85 | 6 | 0.048 |
| 2.5% | Autoclavada 10% | 47.36 | 21.40 | +25.96 | 5 | 0.005 |
| 5% | Seca 5% | 47.02 | 20.88 | +26.14 | 5 | 0.028 |
| 5% | Autoclavada 20% | 48.04 | 20.88 | +27.16 | 5 | 0.017 |
| 10% | Seca 2% | 35.07 | 19.15 | +15.92 | 6 | 0.038 |
| 10% | Seca 10% | 44.50 | 19.18 | +25.32 | 5 | 0.004 |
| 10% | Autoclavada 10% | 40.48 | 19.15 | +21.33 | 6 | 0.017 |
| 10% | Autoclavada 20% | 44.83 | 19.15 | +25.68 | 6 | 0.006 |
| 20% | Autoclavada 20% | 52.50 | 20.76 | +31.74 | 5 | 0.045 |

### Interpretación

Las diferencias significativas se concentraron en las compostas **seca** y **autoclavada**. Ninguna dosis de composta húmeda mostró una altura M5 significativamente mayor que su control tras el ajuste por comparaciones múltiples.

Las mayores diferencias estimadas fueron:
- **Autoclavada al 20% con 20% de suelo donante:** +31.74 cm.
- **Seca al 5% con 2.5% de suelo donante:** +31.28 cm.

Estas asociaciones se basan en solo cinco o seis pares de réplicas por comparación. Las dosis de composta al 100% no se incluyeron en los 75 contrastes porque sus mediciones M5 son insuficientes para una comparación pareada estable. Además, M5 no equivale a la cosecha: la hoja de cosecha todavía no tiene resultados. Por tanto, estos resultados describen el crecimiento del maíz hasta M5 y no demuestran por sí solos efectos en agaves ni productividad final.



## Análisis complementario de mediciones del maíz

### Criterios de comparación

Para las mediciones complementarias se usaron los 480 registros del diseño estándar: cinco concentraciones de suelo donante (0–20%) y, para cada una, el control y las compostas húmeda, seca y autoclavada a 1, 2, 5, 10 y 20%. Se excluyeron las condiciones especiales de 100% de suelo donante y 100% de composta, que no forman parte de ese cruce comparable.

Cada composta se comparó con el control de igual concentración de suelo donante, emparejando R1–R6. Para variables numéricas se usaron pruebas t pareadas; para hongos y disponibilidad de datos, pruebas exactas pareadas. Se ajustaron los valores p con Holm dentro de cada conjunto de 75 contrastes. Los tamaños de muestra por contraste fueron generalmente de 4–6 réplicas.

### Altura a través del tiempo

El número de contrastes con altura mayor que el control y p ajustado < 0.05 aumentó en las mediciones tardías:

| Medición | Contrastes con mayor altura |
|---|---:|
| M1 | 0 |
| M2 | 0 |
| M3 | 1 |
| M4 | 3 |
| M5 | 14 |

En M3 destacó composta autoclavada al 10% con 10% de suelo donante (+10.50 cm frente al control). En M4 destacaron composta autoclavada al 20% con 10% de suelo donante (+16.85 cm), seca al 10% con 10% de suelo donante (+15.92 cm) y seca al 10% con 2.5% de suelo donante (+17.23 cm). Los resultados de M5 aparecen en la tabla anterior.

### Número de hojas de collar

No se encontró un aumento consistente frente al control en M1–M5 después de considerar las réplicas y las comparaciones múltiples. En M4, la composta seca al 10% con 0% de suelo donante mostró una diferencia descriptiva de +1 hoja en cinco pares; como los cinco pares tuvieron exactamente esa misma diferencia, la prueba t pareada no es válida para ese contraste y una prueba exacta de signos no alcanza significancia. En M5 tampoco hubo contrastes significativos.

### Registro de hongos

La variable está codificada como 0/1; la interpretación siguiente asume que 1 significa registro de hongos. En el conjunto completo de 504 plantas, la proporción con valor 1 fue 85.9% en M1, 80.2% en M2, 74.8% en M3, 71.0% en M4 y 62.5% en M5. Es una tendencia descriptiva a la baja. Ninguna de las 75 comparaciones de M5 contra su control fue significativa con la prueba exacta pareada y el ajuste de Holm. Conviene confirmar en el protocolo qué representa exactamente el código.

### SPAD de la hoja 2

Se analizaron los promedios registrados para la hoja 2 (453 valores disponibles de 480 plantas del diseño estándar). Siete comparaciones fueron mayores que su control con p ajustado < 0.05:

| Suelo donante | Composta | Media con tratamiento | Media del control | Diferencia | n | p ajustado |
|---:|---|---:|---:|---:|---:|---:|
| 0% | Seca 5% | 9.32 | 4.30 | +5.02 | 5 | 0.0024 |
| 20% | Seca 20% | 19.80 | 4.56 | +15.24 | 5 | 0.0032 |
| 2.5% | Seca 20% | 15.60 | 4.58 | +11.02 | 6 | 0.0033 |
| 2.5% | Seca 1% | 7.10 | 4.58 | +2.52 | 6 | 0.0106 |
| 20% | Autoclavada 20% | 17.02 | 4.56 | +12.46 | 5 | 0.0154 |
| 2.5% | Seca 10% | 12.45 | 4.58 | +7.87 | 6 | 0.0198 |
| 2.5% | Seca 5% | 9.62 | 4.58 | +5.04 | 5 | 0.0204 |

El patrón se concentra en composta seca. Los valores se presentan en la escala de la hoja; conviene confirmar las unidades y el protocolo del medidor antes de darles una interpretación fisiológica.

### Desarrollo fenológico

Se calcularon días desde la siembra hasta las etapas V1, V2 y V3. Las medianas del conjunto estándar fueron 14, 21 y 29 días, respectivamente.

- **V1:** ninguna comparación con el control fue significativa.
- **V2:** composta seca al 10% alcanzó la etapa antes que el control con 0% de suelo donante (17.4 frente a 21.8 días; diferencia −4.40; n=5; p ajustado=0.0291) y con 2.5% de suelo donante (17.0 frente a 21.7 días; diferencia −4.67; n=6; p ajustado=0.0295).
- **V3:** se observó una transición más temprana con composta seca al 20% y 10% de suelo donante (24.0 frente a 35.25 días; diferencia −11.25; n=4; p ajustado=0.0098), autoclavada al 20% y 10% de suelo donante (24.8 frente a 34.8 días; diferencia −10.00; n=5; p ajustado=0.0320), y seca al 5% sin suelo donante (26.8 frente a 34.8 días; diferencia −8.00; n=5; p ajustado=0.0374).

Una etapa alcanzada antes describe precocidad; por sí sola no significa mayor biomasa ni mejor rendimiento.

**Control de calidad de fechas:** dos registros de V2 tienen fecha 2025-11-15, aunque la siembra está registrada como 2026-10-23. Se excluyeron como fechas inválidas para calcular días; no se corrigieron sin consultar el registro original.

### Datos faltantes y supervivencia

Dentro del diseño estándar faltan 24 alturas M5, 27 promedios SPAD, 27 fechas V1, 29 fechas V2 (incluidas las dos fechas inválidas) y 50 fechas V3. Las pruebas pareadas de faltantes no detectaron diferencias significativas entre tratamientos y sus controles después del ajuste de Holm.

No existe una variable explícita de supervivencia. Además, entre las 41 plantas del conjunto completo sin altura M5, las 41 sí tienen un registro M5 de hongos. Por ello, una altura faltante no debe clasificarse automáticamente como planta muerta; puede representar una medición omitida u otra causa que requiere verificación.

### Mediciones que todavía no permiten análisis

Las columnas de lecturas SPAD de la hoja 3 están vacías, al igual que las variables de cosecha (masas frescas y secas, área foliar y medidas de raíz). M6 también está vacío. Se podrán analizar cuando se registren esos resultados.



## Conclusión general

Hasta M5, los resultados de maíz muestran que **algunas combinaciones específicas de composta seca o autoclavada y suelo donante se asocian con mayor altura** frente al control correspondiente. También se observaron diferencias en el promedio SPAD de la hoja 2 y una llegada más temprana a V2 o V3 con ciertas combinaciones de composta seca. Estos patrones no son uniformes entre dosis y concentraciones de suelo donante: no indican que cualquier tratamiento de composta mejore el crecimiento.

No se detectaron diferencias consistentes frente a los controles en número de hojas de collar ni en el registro de hongos. La asociación con etapas más tempranas describe precocidad, pero no demuestra por sí misma mayor biomasa o productividad. Las comparaciones se basan en cinco o seis pares de réplicas por condición y deben considerarse resultados preliminares.

Por ahora, la evidencia permite identificar tratamientos candidatos para seguimiento en maíz bajo invernadero, pero **no permite concluir que haya aumentado la productividad final ni extrapolar el efecto a agaves**. Las mediciones de cosecha están vacías, M6 aún no está registrado y hay dos fechas de V2 que deben verificarse contra los registros originales. La evaluación de productividad y de la hipótesis agroecológica requerirá completar la cosecha y, posteriormente, validar los tratamientos en agave y en suelo.

Al realizar esta actividad con la inteligencia artificial, algunas ideas me han surgido respecto a: si el análisis de datos se realiza con este tipo de herramientas hasta qué punto es permisible para la comunidad científica, puede manipular los datos para llegar a la conclusión que yo deseo obtener, yo estoy realizando el trabajo o el crédito es de la IA. Me parece increíble que el trabajo que comúnmente tardaría horas se realiza en cuestión de minutos o incluso segundos. Una recomendación es revisar la script línea por línea para asegurarse de que el desarrollo de las instrucciones es el adecuado. Al final quien presenta el trabajo como suyo tiene que hacerse responsable de lo que la IA proporcionó, si existe alguna duda, problema o algo de esta índole, es responsabilidad de quien presenta asumir las respectivas consecuencias, también se debe declarar desde el comienzo que si se usaron estas herramientas.

En cuanto al proyecto, realizar estos análisis exploratorios es importante para ir definiendo las tendencias que han tomado los resultados y posibles rutas futuras que tomará el trabajo, sin embargo, las gráficas desarrolladas por la IA no son argumento suficiente para tomar la decisión, se necesitaria de estadística, información, más contexto y corrección.

Buscar soluciones a problemáticas actuales que se puedan usar directamente en el campo, de la mano de los productores es justo mi pasión y lo que yo quiero desarrollar a lo largo de mi vida, por lo que esta actividad me sirvió para ver que caminos puedo tomar en el futuro.
