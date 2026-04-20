En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.


### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Data Class | Clase | org.jfree.chart.renderer.xy.GradientXYBarPainter | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/GradientXYBarPainter.java) | NOA alto, baja lógica propia | Detectado con InCode; clase centrada principalmente en datos y comportamiento simple |
| Data Class | Clase | org.jfree.chart.renderer.category.GradientBarPainter | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/GradientBarPainter.java) | NOA alto, baja complejidad funcional | Detectado con InCode; predominan atributos y comportamiento poco complejo |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| God Class | Clase | org.jfree.chart.renderer.category.LayeredBarRenderer | líneas 60-400 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/LayeredBarRenderer.java)| NLOC alto, complejidad alta, baja cohesión | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer | líneas 78-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java)| NLOC alto, VG alto, uso de datos externos | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.category.StackedBarRenderer | líneas 70-300 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StackedBarRenderer.java)| NLOC alto, NOM alto | Detectado con InCode |
| God Class | Clase | org.jfree.chart.renderer.xy.StackedXYAreaRenderer | líneas 90-350 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/StackedXYAreaRenderer.java)| NLOC alto, LCOM alto | Detectado con InCode |
God Class | Clase | org.jfree.chart.renderer.category.LayeredBarRenderer | líneas 60-400 | https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/LayeredBarRenderer.java#L60-L400 | NLOC alto, baja cohesión | Detectado con InCode

God Class | Clase | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer | líneas 78-350 | https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java#L78-L350 | NLOC alto, VG alto | Detectado con InCode

God Class | Clase | org.jfree.chart.renderer.category.StackedBarRenderer | líneas 70-300 | https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StackedBarRenderer.java#L70-L300 | NLOC alto, NOM alto | Detectado con InCode

God Class | Clase | org.jfree.chart.renderer.xy.StackedXYAreaRenderer | líneas 90-350 | https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/StackedXYAreaRenderer.java#L90-L350 | NLOC alto, LCOM alto | Detectado con InCode
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Internal Duplication | Clase | org.jfree.chart.renderer.xy.XYLineAndShapeRenderer | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/XYLineAndShapeRenderer.java) | Bloques de código similares | Detectado con InCode como duplicación interna |
| External Duplication | Clase | org.jfree.chart.renderer.category.StatisticalBarRenderer | [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalBarRenderer.java) | Similitud con otras clases del paquete renderer | Detectado con InCode como duplicación externa |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

| C1 | C2 | C3 | C4 | C5 | C6 |
|----|----|----|----|----|----|
| Feature Envy | Método | org.jfree.chart.renderer.category.StatisticalLineAndShapeRenderer.drawItem | líneas 120-250 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/category/StatisticalLineAndShapeRenderer.java)| CBO alto, uso intensivo de datos externos | Detectado con InCode |
| Feature Envy | Método | org.jfree.chart.renderer.xy.ClusteredXYBarRenderer.drawItem | líneas 150-280 [URL GitHub](https://github.com/jfree/jfreechart/blob/master/src/main/java/org/jfree/chart/renderer/xy/ClusteredXYBarRenderer.java)| CBO alto, acceso frecuente a datos de otras clases | Detectado con InCode |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


