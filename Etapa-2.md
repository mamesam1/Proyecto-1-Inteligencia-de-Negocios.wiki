1. Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API. 
Endpoints:
* Recibir mediante el body una o más instancias de datos con la totalidad de las características requeridas para las que se desea realizar la predicción. Debe devolver una lista con la misma cardinalidad de las instancias recibidas, y en el mismo orden, que contenga las predicciones realizadas por el modelo para cada instancia de datos recibida y la probabilidad de esa predicción.
* Enviar una cantidad relevante de instancias de datos para reentrenar el modelo. Debe contener las características y la variable objetivo. Debe retornar métricas como Precision, Recall, F1 score, y el archivo binario será el nuevo modelo. Realizar 3 opciones de reentrenamiento.


