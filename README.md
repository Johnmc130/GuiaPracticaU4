# Detección de Rostros — Guía rápida

Este proyecto detecta rostros en imágenes usando OpenCV y Streamlit.

Requisitos
- Python 3.8+ (se recomienda crear un entorno virtual)

Instalación (Windows - PowerShell)

```powershell
python -m venv venv
venv\Scripts\Activate.ps1  # o: venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

Descargar el clasificador Haar (si no está en el directorio):

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_frontalface_default.xml" -OutFile "haarcascade_frontalface_default.xml"
```

Ejecutar la aplicación:

```powershell
streamlit run rostro.py
```

Uso
- Abre la app en el navegador.
- Sube una imagen (jpg, jpeg, png).
- La aplicación mostrará la imagen original y la imagen con rectángulos sobre los rostros detectados.

Archivos relevantes
- [rostro.py](rostro.py): aplicación Streamlit principal.
- [haarcascade_frontalface_default.xml](haarcascade_frontalface_default.xml): clasificador Haar (descargar si falta).
- [requirements.txt](requirements.txt): dependencias.

Notas
- Si tienes problemas con OpenCV en Windows, revisa la versión de Python y considera instalar `opencv-python-headless` en entornos sin GUI.
