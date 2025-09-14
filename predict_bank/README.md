# Predicción con Modelo de Machine Learning – Dockerizado

## Presentado por
**Omar Torres**  
Estudiante de Ingeniería de Sistemas  
Proyecto Machine Learning: *Predictor en Actividades Bancarias*

## Entregado a
**Raul Ramos Pollan, Jonathan Granda**  
Facultad de Ingeniería  
Universidad de Antioquia

## Fecha de entrega
Octubre 2025

---

## Descripción del proyecto

Este proyecto implementa un modelo de Machine Learning en Python para predecir el resultado de ciertas actividades bancarias.  
El modelo y el flujo de predicción se ejecutan dentro de un contenedor Docker, lo cual garantiza un entorno limpio y reproducible.

---

## Requisitos previos

- Docker Desktop instalado y ejecutándose
- Sistema operativo Windows con acceso a terminal (CMD o PowerShell)
- Proyecto organizado con la siguiente estructura:

entrega-fase-2/
│── datos/
│   ├── modelo_entrenado.pkl
│   ├── train.csv
│   └── test.csv
│
│── predict_bank/
│   ├── app/
│   │   ├── predict.py
│   │   ├── train.py
│   │   ├── apirest.py
│   │   └── ...
│   ├── Dockerfile
│   ├── requirements.txt
│   └── README.md


---

## Construcción de la imagen Docker

Ubíquese en la raíz del proyecto. Por ejemplo:

```bash
cd C:\Users\OMAR TORRES\Desktop\entrega-fase-2\predict_bank

#Nota: Cambie la ruta según corresponda a su equipo.
Ejecute el siguiente comando para construir la imagen:

docker build -t predict-bank-app .

# Explicación de los parámetros:

docker build: instrucción para construir la imagen

-t predict-bank-app: etiqueta (nombre) asignada a la imagen

.: indica que el Dockerfile está en el directorio actual

#Ejecución del contenedor en modo interactivo
#Para ingresar al contenedor e interactuar con los archivos:
#docker run -it predict-bank-app /bin/bash

#El siguiente comando de consola muestra como ejecutar el docker en modo interactivo
#y forzando a buscar los datos en una carpeta externa

docker run -it --rm ^
  -v "C:\Users\OMAR TORRES\Desktop\entrega-fase-2\datos:/app/datos" ^
  predict-bank-app python app/predict.py
  
# El siguiente comando ejecuta el entrenamiento
docker run -it --rm ^
  -v "C:\Users\OMAR TORRES\Desktop\entrega-fase-2\datos:/app/datos" ^
  predict-bank-app python app/train.py

## Nota
El archivo del modelo entrenado generado tendra nombre
modelo_entrenado_v2.pkl

para usarlo en predicciones debe llamarse modelo_entrenado.pkl

#Una vez dentro del contenedor, la terminal se verá así:
root@<container_id>:/app#

# Desde ahí puede:

# Ver los archivos ejecutando:
root@<container_id>:/app# ls
root@<container_id>:/app# python predict.py

# Verificar que se generó el archivo predicciones.txt:

root@<container_id>:/app# ls

# Copiar archivo predicciones.txt del contenedor a su PC
1. Abra otra terminal (sin cerrar el contenedor)
2. Verifique el ID del contenedor en ejecución:

C:\cualquier ruta> docker ps

#Ejemplo de la salida
CONTAINER ID   IMAGE              COMMAND       CREATED         STATUS         PORTS     NAMES
fa8cf5feb909   predict-bank-app   "/bin/bash"   ...             Up ...         ...       ...

#Descargar el archivo de predicciones a tu ruta deseada
 C:\cualquier ruta> docker cp fa8cf5feb909:/app/predicciones.txt "C:\cualquier ruta\Downloads\predicciones.txt"

#Gerstion cierre de imagenes y docker
#Ver contenedores activos
 C:\cualquier ruta> doker ps

 #Ver contenedores activos y detenidos
 C:\cualquier ruta> doker ps -a

 #Elimna contenedores detenidos
 C:\cualquier ruta> docker container prune

 #Elimina todas las imagenes 
  C:\cualquier ruta>docker image prune -a




