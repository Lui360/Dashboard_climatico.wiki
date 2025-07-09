Bienvenido/a a la wiki del proyecto *Dashboard_climatico*.

Esta guía te ayudará a preparar el entorno, descargar los datos y visualizar los gráficos interactivos con Streamlit.

---

## 1. Crear y activar entorno virtual

Abre una terminal y ejecuta:

bash
python -m venv venv


Si estás en Windows, activa el entorno con:

powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
venv\Scripts activate


Verás que el terminal ahora comienza con (venv) indicando que el entorno está activo.

---

## 2. Instalar dependencias

Una vez dentro del entorno virtual, instala las librerías necesarias:

bash
pip install -r requirements.txt


---

## 3. Descargar los datos

Descarga el archivo CSV desde la API ejecutando:

bash
python descargar_datos.py


---

## 4. Ejecutar la aplicación Streamlit

Por último, lanza la app con:

bash
streamlit run app.py


Esto abrirá automáticamente una ventana en tu navegador donde podrás visualizar los gráficos generados a partir de los datos descargados.