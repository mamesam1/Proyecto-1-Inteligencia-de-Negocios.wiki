# 1. Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API. 

## Endpoints:
* Recibir mediante el body una o más instancias de datos con la totalidad de las características requeridas para las que se desea realizar la predicción. Debe devolver una lista con la misma cardinalidad de las instancias recibidas, y en el mismo orden, que contenga las predicciones realizadas por el modelo para cada instancia de datos recibida y la probabilidad de esa predicción.
* Enviar una cantidad relevante de instancias de datos para reentrenar el modelo. Debe contener las características y la variable objetivo. Debe retornar métricas como Precision, Recall, F1 score, y el archivo binario será el nuevo modelo. Realizar 3 opciones de reentrenamiento.

Los datos tanto de la solicitud como de la respuesta deben estar en formato JSON.

# 2. Desarrollo de la aplicación y justificación:

Describir el usuario o rol de la organización que va a usar la aplicación, la conexión entre esa aplicación y el proceso de negocio que va a apoyar, y la importancia que tiene para ese rol la existencia de la aplicación.

Desarrolle una aplicación web para interactuar con el resultado del modelo analítico a partir de textos dados por el usuario. Debe retornar la predicción como la probabilidad asociada a la misma. 

# 3. Resultados: 

Video de 5 minutos con la descripción y visualización de la aplicación y los resultados del modelo analítico. Describir dos acciones que puede realizar como resultado de dicha interaccion, haciendo énfasis en cómo el resultado del modelo aporta en esas acciones.