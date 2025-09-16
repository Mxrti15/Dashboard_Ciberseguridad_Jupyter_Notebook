📊 Cybersecurity Attacks Dashboard

Este proyecto consiste en la construcción de un dashboard exploratorio de ciberseguridad utilizando Python y Jupyter Notebook. El objetivo es analizar registros de ataques, visualizar patrones y entender mejor la distribución de incidentes por tipo, severidad y evolución temporal.

🛠️ Tecnologías utilizadas

Python 3

Pandas → carga y manipulación de datos

Matplotlib & Seaborn → visualizaciones estáticas

Plotly → visualizaciones interactivas (dashboard)

Jupyter Notebook

📂 Dataset

Se utilizó un dataset público de Kaggle:
👉 Cybersecurity Attacks – teamincribo

Este dataset contiene información sobre diferentes tipos de ataques, severidad, países de origen y otros atributos relevantes.

📑 Estructura del proyecto

cyber_dashboard.ipynb → Notebook principal con todo el análisis y visualizaciones

cybersecurity_attacks.csv → dataset (no incluido en este repo por peso/licencia; descargar desde Kaggle)

📊 Visualizaciones incluidas

Distribución de tipos de ataques

Severidad de ataques

Evolución temporal de incidentes

Dashboard interactivo con gráficos de barras y pasteles

Ejemplo:

🚀 Cómo ejecutar el proyecto

Clona este repositorio:

git clone https://github.com/Mxrti15/Dashboard_Ciberseguridad_Jupyter_Notebook.git
cd Dashboard_Ciberseguridad_Jupyter_Notebook


Crea un entorno virtual (opcional pero recomendado):

python -m venv venv
source venv/bin/activate   # en Linux/Mac
venv\Scripts\activate      # en Windows


Instala las dependencias:

pip install -r requirements.txt


Abre Jupyter Notebook:

jupyter notebook


Ejecuta el archivo cyber_dashboard.ipynb.