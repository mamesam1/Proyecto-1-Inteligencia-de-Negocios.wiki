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
* Tokenizacion: se aplico una eliminacion de contracciones del idioma, y un proceso de tokenizacion para transformar el string completo del mensaje a una lista de strings separados que contiene todas las palabras individuales del mensaje.
* Eliminacion de nulos y vacios: Se eliminaron todas las filas que contuvieran una lista de palabras vacia, es decir, que no tuvieran mensaje.
* Preprocesamiento: se realizo un preprocesamiento de los datos que incluyo la eliminacion de palabras no-ASCII, eliminacion de signos de puntuacion y transformacion de todas las letras a minuscula. 
* Normalizacion: haciendo uso del *stemmer* se eliminaron prefijos y sufijos de todas las palabras, y gracias al *lemmatizer* se transformaron todos los verbos a su raiz en infinitivo.

Finalmente, antes de pasar a la etapa de modelado, se hizo un analisis de calidad de los datos y se obtuvieron las siguientes observaciones:
* Completitud: No existen filas con valores vacios, ni para mensaje ni como para ods respectivo.
* Duplicidad: No existen filas duplicadas.
* Consistencia: Dado que solo contamos con dos columnas (mensaje y ods respectivo) asumimos que las etiquetas estan bien puestas y por lo tanto son consistentes.
* Validez: Todas las columnas son relevantes para los objetivos del negocio.

Teniendo en cuenta estas consideraciones, se prosiguio a la etapa de modelado.
# 3. Modelado y evaluacion. Aplicacion de algoritmos:
El desarrollo de esta etapa se puede visualizar a detalle en el notebook adjunto. Sin embargo, a continuacion se describe de forma general cuales fueron los pasos del proceso de decision de los algoritmos, y los ajustes realizados a los parametros de entrada para finalmente obtener el modelo optimo que tiene mejores estadisticas de salida.
 
## 3.1. Arbol de decision:
1. Se realizo un primer modelo del arbol con el criterio de pureza del coeficiente de gini, una profundidad maxima de 4, y con **todas las palabras del dataframe**. Se obtuvieron los siguiente resultados.
![image](https://github.com/user-attachments/assets/bcea1c25-cdde-4377-9bc5-1185cc2d546b)
![image](https://github.com/user-attachments/assets/84402998-3638-4dcd-8355-514c4d114b4a)
Gracias a este primer modelo fue posible determinar cuales son las palabras mas significativas, es decir, las variables que mayor peso tienen sobre el proceso de decision dentro del arbol. Se encontraron las siguientes palabras, organizadas de mayor a menor segun el valor de importancia:
![image](https://github.com/user-attachments/assets/a933387f-9fde-41c6-8b77-218ca434b194)

2. Despues de realizar los respectivos ajustes a los diferentes parametros de entrada del modelo, con una profundidad maxima de 25 y teniendo en cuenta **solamente las palabras mas significativas**, se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/57b120ba-cb69-4ba1-8d15-ef6cf2cdca8a)
![image](https://github.com/user-attachments/assets/fe4133e1-866a-4346-b328-2a8322a54c33)


## 3.2. K-Nearest Neighbors:
## 3.3. Ada Boost Classifier:
 
# 4. Resultados obtenidos:

# 5. Mapa de actores relacionados con el producto de datos creado:

# 6. Trabajo en equipo:
