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


Finalmente, es importante aclarar que se realizo una vectorizacion del mensaje, es decir, se pasaron todos los mensajes a una matriz binaria, en la que cada celda representa con 1 si se encuentra la palabra en el mensaje, y 0 si no se encuentra. Esta matriz posteriormente se paso al dataframe creando una nueva columna para cada palabra. En total se crearon mas de 16000 columnas nuevas. Sin esta representacion del mensaje no es posible obtener buenos resultados con el entrenamiento de los algoritmos. 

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
1. Se realizo un primer modelamiento con el parametro n_neighbors=3. Y se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/5a7c5ca4-f53d-4e39-a306-2aeff1a8be52)
![image](https://github.com/user-attachments/assets/d1a2a87e-88ba-4eea-8626-cb97e525c86f)
2. Se realizo un calculo de los hiperparametros del algoritmo siguiendo el proceso descrito en los notebooks del curso. Se obtuvieron los siguientes valores optimos para los parametros:
* Best p: 1
* Best n_neighbors: 9
Finalmente se realizo una ejecucion del KNN final con estos valores, y con las variables mas significativas otorgadas por el arbol de decision, y se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/96e42c91-afcc-4853-8b2c-c2b1fa0c282a)
![image](https://github.com/user-attachments/assets/b50e40dd-2e8e-4293-bc19-74c7537421f3)
## 3.3. Ada Boost Classifier:
1.Para la primera ejecucion del modelo, se utilizaron todas las variables del dataframe, no solamente las mas significativas. Y se obtuvo un resultado superior al de todos los demas algoritmos. Los parametros del modelo fueron los siguientes:
* n_estimators = 100
* algorithm = "SAMME"
![image](https://github.com/user-attachments/assets/8922e945-b86e-420b-8ada-e0c3cef26741)
![image](https://github.com/user-attachments/assets/19284844-7c89-4a06-8fe8-43a787f07efe)
2. Se realizaron varias instancias del modelo con parametros entre 1 y 200, y se comprobo que el valor mas acertado es el de 100. Del mismo modo, se realizo una ejecucion con las columnas mas significativas otorgadas por el modelo de arbol de decision, sin embargo, no se obtuvo un mejor resultado.
![image](https://github.com/user-attachments/assets/62f99a27-65b4-4ab4-b25b-92ba7baa969c)
![image](https://github.com/user-attachments/assets/a0ffda18-6cd8-4987-8f29-d10a7d10b299)

# 4. Resultados obtenidos:
Video:


Se obtuvieron dos resultados importantes despues del desarrollo de la etapa anterior. 
1. En primer lugar, el modelo que sin lugar a dudas tuvo un mejor resultado de ejecucion, fue el del algoritmo AdaBoostClassifier con parametros de entrada **n_estimators=100** y teniendo en cuenta **TODAS las palabras de entrada**. 
![image](https://github.com/user-attachments/assets/8d789d67-ac86-4bb2-ba41-c7a5354bfc10)

2. En segundo lugar, si bien los demas modelos no fueron seleccionados, despues de haber realizado los ajustes de los hiperparametros de todas maneras se obtuvieron resultados bastante buenos, y por eso mismo no deben ser descartados. Ademas, el modelo del arbol de clasificacion nos permitio obtener un hallazgo muy significativo para el negocio, que fue determinar las palabras mas importantes. 

![image](https://github.com/user-attachments/assets/720a4fe5-a5ca-4a6a-a9f7-d4fd15fe77f5)

Se obtuvieron 13 palabras mas significativas, de entre mas de 16.000. Esto es sin lugar a dudas un aporte muy valioso que se pudo obtener gracias al algoritmo de Arbol de Decision. Esta informacion es bastante util para el negocio porque a traves de la implementacion de otros algoritmos y programas se puede llegar a filtrar los mensajes a traves de estas 13 palabras, y de esta manera poder clasificar de una manera mas efectiva cada mensaje a su ODS respectivo. 

# 5. Mapa de actores relacionados con el producto de datos creado:
En este caso la organizacion serian las Naciones Unidas, y el modelo seria el establecido para el proyecto: recolectar mensajes de una comunidad o un grupo de stakeholders, y asociarlos a su ODS respectivo para poder concentrar mejor los esfuerzos de la organizacion.
| Rol dentro de la empresa | Tipo de actor           | Beneficio | Riesgo |
| ------------- |:-------------:|:-------------:|:-------------:|
| Comite central de las Naciones Unidas| Proveedor | Gracias a los hallazgos de los modelos, es posible concentrar los esfuerzos y los recursos de la organizacion de mejor manera. De tal modo que se genere un ahorro en los recursos economicos y materiales que la organizacion destina al cumplimiento de los ODS dentro de la comunidad objetivo. | El modelo escogido de AdaBoostClassifier no llego a obtener resultados precisos en el 100% de los casos, por lo que existe un muy pequeño riesgo de que el ODS no este correctamente asociado al mensaje. |
|Comunidad de personas|Beneficiado|Gracias a los hallazgos de los modelos, es muy probable que la comunidad pueda resolver sus necesidades asociadas al Objetivo de desarrollo sostenible. Permitiendo en un marco de tiempo muy eficaz poder sentir una mejoria en sus condiciones de vida. | El riesgo, como se menciono anteriormente, es que el modelo no fue preciso en el 100% de los casos, entonces existe un pequeño riesgo de que los esfuerzos de la organizacion no lleguen a satisfacer el ODS de manera correcta.|

# 6. Trabajo en equipo:

El equipo inicialmente estuvo compuesto por 3 integrantes del salon. Sin embargo debido a atrasos en los avances por parte de Milton Andres Mesa, varios dias antes de la entrega este voluntariamente decidio retirarse del grupo con el objetivo de no representar una carga para el grupo, y dedicarse a sacar esta entrega del proyecto por su cuenta. Sin embargo, los involucrados quedaron en buenos terminos, y se prevee que para las siguientes entregas podamos volver a trabajar en el grupo los 3 sin inconvenientes.
