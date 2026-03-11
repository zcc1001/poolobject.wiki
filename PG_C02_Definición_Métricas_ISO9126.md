| Nombre medida 1      | Lenguajes de programación                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------- |
| Propósito            | Determinar la compatibilidad de la herramienta con los lenguajes utilizados en el proyecto. |
| Método de aplicación | Revisión de la documentación oficial y pruebas con código de diferentes lenguajes.          |
| Medición fórmula     | X = A, A = Número de lenguajes soportados                                                   |
| Interpretación       | X ≥ 0 Cuanto mayor sea el valor de X, mayor compatibilidad                                  |
| Tipo escala          | Absoluta                                                                                    |
| Tipo medida          | X = count, A = count                                                                        |
| Fuente de medición   | Documentación del proveedor.                                                                |



| Nombre medida 2      | Herramienta accesible desde la nube                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Propósito            | Evaluar la flexibilidad de uso en entornos locales y en la nube.                                          |
| Método de aplicación | Análisis de la documentación del proveedor.                                                               |
| Medición fórmula     | X = 0 (solo cloud) X = 1 (independiente o híbrido)                                                        |
| Interpretación       | Las herramientas independientes ofrecen mayor control, mientras que las cloud facilitan la escalabilidad. |
| Tipo escala          | Binaria                                                                                                   |
| Tipo medida          | X = 0 o 1                                                                                                 |
| Fuente de medición   | Documentación del proveedor.                                                                              |


| Nombre medida 3      | Exportación de resultados                                                  |
| -------------------- | -------------------------------------------------------------------------- |
| Propósito            | Conocer el número de formatos a los que se pueden exportar los resultados. |
| Método de aplicación | Determinar el número de formatos a los que exporta la herramienta          |
| Medición fórmula     | NumFor = Numero de Formatos For = Formatos                                 |
| Interpretación       | 0 <= NumFor (Cuanto más Alto NumFor Mejor)                                 |
| Tipo escala          | Absoluta                                                                   |
| Tipo medida          | Count                                                                      |
| Fuente de medición   | Documentación del proveedor.                                               |


| Nombre medida 4      | Número de métricas de código que calcula                                     |
| -------------------- | ---------------------------------------------------------------------------- |
| Propósito            | Medir cuantas métricas de calidad de código son evaluadas por la herramienta |
| Método de aplicación | Contar el número de métricas evaluadas por la herramienta.                   |
| Medición fórmula     | X = A , A = Número total de métricas de código evaluadas.                    |
| Interpretación       | 0 <= X Cuanto mas grande mejor.                                              |
| Tipo escala          | Absoluta                                                                     |
| Tipo medida          | Count                                                                        |
| Fuente de medición   | Documentación del proveedor                                                  |


| Nombre medida 5      | Número de características ISO/IEC 25000                                                                                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Propósito            | Medir en qué grado la herramienta evalúa las características de calidad del software establecidas en la norma ISO/IEC 25000 (fiabilidad, seguridad, mantenibilidad, etc.). |
| Método de aplicación | Contar el número de características ISO/IEC 25000 analizadas por la herramienta y compararlas con el total definido en la norma.                                           |
| Medición fórmula     | X = A A = Número de características ISO/IEC 25000 soportadas                                                                                                               |
| Interpretación       | X ≥ 0Cuanto mayor sea X, mayor cobertura de la norma ISO/IEC 25000                                                                                                         |
| Tipo escala          | Absoluta                                                                                                                                                                   |
| Tipo medida          | X = count, A = count                                                                                                                                                       |
| Fuente de medición   | Documentación del proveedor , especificación de la norma ISO/IEC 25000.                                                                                                    |


| Nombre medida 6      | Configuración de reglas/issue/heurísticas de calidad                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Propósito            | Evaluar si la herramienta permite personalizar reglas de calidad, detección de issues y heurísticas de análisis de código. |
| Método de aplicación | Verificar si la herramienta permite personalización total, parcial o nula en las reglas de calidad.                        |
| Medición fórmula     | X = 0 (sin configuración), X = 1 (configuración total)                                                                     |
| Interpretación       | 0 = No se pueden modificar ni personalizar reglas, 1 = Se pueden configurar las reglas, issues y heurísticas               |
| Tipo escala          | Binaria                                                                                                                    |
| Tipo medida          | X = 0 o 1                                                                                                                  |
| Fuente de medición   | Documentación del proveedor                                                                                                |
|                      |                                                                                                                            |

| Nombre medida 7      | Tipo de licencia                                                 |
| -------------------- | ---------------------------------------------------------------- |
| Propósito            | Identificar de que tipo de licencia es la aplicación             |
| Método de aplicación | Verificar si la licencia es de tipo gratuita, limitada o de pago |
| Medición fórmula     | Gratuita, Limita, Pago                                           |
| Interpretación       | Es favorable si la licencia es de pago                           |
| Tipo escala          | Nominal                                                          |
| Tipo medida          | Gratis / Limitada / PAGO                                         |
| Fuente de medición   | Documentación del proveedor                                      |
|                      |                                                                  |
