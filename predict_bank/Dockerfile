#FROM python:3.11-slim

# Establece el directorio de trabajo dentro del contenedor
#WORKDIR /app
#arreglando
#COPY app/ /app/
# Copia el requirements.txt e instala dependencias
#COPY requirements.txt .
# se hace la instalacion de liberías y dependencias y evita que se almacenen archivos temporales
#RUN pip install --no-cache-dir -r requirements.txt

# Copia todo el contenido del proyecto al contenedor
#COPY . .

# Comando para que se ejecute main.py de python de manera automatica
# Por defecto ejecuta: python predict.py
#ENTRYPOINT ["python"]
#CMD ["predict.py"]
#CMD ["python", "predict.py"]
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app
CMD ["python", "app/predict.py"]

