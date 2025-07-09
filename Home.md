Welcome to the Dashboard_climatico wiki!

En primer lugar, creamos el entorno, para ello en el terminal escribimos:
`python -m venv venv`
y lo activamos (para Windows):
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` y a continuación `venv\Scripts\activate`.

Una vez activo (el terminal empieza por (venv)), instalamos las librerías necesarias `pip install -r requirements.txt`
y nos bajamos el csv desde la api, para ello colocamos `python descargar_datos.py`

Cuando tenemos el csv, ejecutamos streamlit para ver los gráficos, en el terminal colocamos: `streamlit run app.py` y
se abrirá una ventana en el navegador donde mostrarán los gráficos.
