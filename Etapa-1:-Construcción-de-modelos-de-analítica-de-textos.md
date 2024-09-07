Construcción de modelos de analítica de textos, donde el rol principal es el de un
científico de datos. El trabajo se centra en la construcción de modelos analíticos sin dejar de
lado el entendimiento del negocio, los datos y por supuesto la evaluación y utilidad de los
resultados obtenidos con el modelo seleccionado. Fecha máxima de entrega 7 de
septiembre 20:00

Objetivo: Aplicar la metodología de analítica de textos para la construcción de soluciones de
analítica alineadas con los objetivos de organizaciones en un contexto de aplicación.

# 1. Entendimiento del negocio y enfoque analítico:

| Aspecto | Descripcion           |
| ------------- |:-------------:|
| Oportunidad/problema negocio | El UNFPA necesita un método para analizar automáticamente grandes volúmenes de opiniones ciudadanas y relacionarlas con los Objetivos de Desarrollo Sostenible (ODS) 3, 4 y 5, reduciendo así la necesidad de análisis manual por expertos. |
| Objetivos y criterios de exito desde el punto de vista del negocio | - Desarrollar un modelo analítico que clasifique automáticamente las opiniones ciudadanas según su relación con los ODS 3, 4 y 5.<br>- Lograr una precisión de clasificación superior al 80%.<br>- Identificar palabras clave que indiquen la relación entre las opiniones y los ODS.<br> |
| Organizacion y rol dentro de ella que se beneficia con la oportunidad definida | - Organización: Fondo de Poblaciones de las Naciones Unidas (UNFPA)<br>- Roles beneficiados: Analistas de datos, Responsables de políticas públicas, Coordinadores de programas de desarrollo |
| Impacto que puede tener en Colombia este proyecto | - Mejora en la eficiencia del análisis de opiniones ciudadanas.<br>- Identificación más rápida y precisa de problemas relacionados con los ODS 3, 4 y 5.<br>- Diseño de políticas y programas más efectivos basados en las necesidades expresadas por los ciudadanos.<br>- Mayor participación ciudadana en temas de desarrollo sostenible. |
| Categoria de analisis, tarea de aprendizaje, tecnicas y algoritmos propuestos | - Categoría de análisis: Predictivo<br>- Tipo de aprendizaje: Supervisado<br>- Tarea de aprendizaje: Clasificación con variable objetivo categórica (discreta) |

# 2. Entendimiento y preparacion de los datos:
Los archivos entregados por la organizacion fueron ODScat_345.xlsx, el cual contiene todos los datos de entrenamiento y esta compuesto por una columna de **Textos_espanol**, que contiene un mensaje de texto, y otra columna de **sdg**, que contiene el objetivo de desarrollo sostenible asociado. Este archivo se va a dividir en dos secciones de entrenamiento y validacion, para poder desarrollar los modelos planteados y seleccionar el mejor. 

Tambien contamos con el archivo TestODScat_345.xlsx, que contiene todos los mensajes de texto que la organizacion quiere clasificar con el modelo desarrollado. 

La limpieza llevada a cabo para los datos de entrenamiento incluye:
* Tokenizacion: 
# 3. Modelado y evaluacion. Aplicacion de algoritmos:

# 4. Resultados obtenidos:

# 5. Mapa de actores relacionados con el producto de datos creado:

# 6. Trabajo en equipo:
