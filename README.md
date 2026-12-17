# Juego Serio de Rehabilitación por Visión Artificial

## Visión general del Proyecto

Este proyecto desarrolla un Videojuego Serio (Serious Game) enfocado en la rehabilitación física y la estimación de la fragilidad mediante la Interacción Persona-Máquina (IPM) basada en visión por computador.
Inspirado en la dinámica de movimientos rápidos del minijuego Reflex Ridge (Kinect Adventures), el juego utiliza la librería MediaPipe (Pose Landmarker) para detectar los puntos articulares del cuerpo del usuario en tiempo real (esqueleto). El objetivo del jugador es replicar una postura objetivo (previamente capturada por un experto) en un tiempo límite para obtener la mayor puntuación posible.


## Utilidad práctica

1. **Rehabilitación:** Ofrece un entorno gamificado para realizar ejercicios prescritos por fisioterapeutas, mejorando la motivación y la adherencia al tratamiento.
2. **Monitorización:** El sistema mide la precisión y la velocidad de reacción del usuario, proporcionando datos objetivos para que los profesionales sanitarios puedan evaluar el progreso o el riesgo de deterioro físico.

---

## Instalación y Ejecución

Sigue estos pasos para configurar y ejecutar el proyecto en un entorno limpio. Se recomienda encarecidamente el uso de un entorno virtual (venv).

### 1. Requisitos
- Python **3.12**  
- Cámara web funcional  
- Sistema operativo macOS o Linux  

### 2. Crear entorno virtual
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 4. Descargar modelos de MediaPipe
El programa necesita descargar los archivos de modelos de MediaPipe para la detección de poses. Ejecuta el script `download_models.py`

```bash
python3 download_models.py
```

### 5. Ejecución del juego

Una vez que el entorno y los modelos estén listos, puedes iniciar la aplicación principal:

```bash
python3 juego.py
```

---

## Instrucciones del juego y edición

1. Tecla '1', '2' y '3' para seleccionar la dificultad: 1 (Fácil, 8.0s), 2 (Medio, 5.5s), 3 (Difícil, 3.5s).
2. Tecla 'c' para agregar o capturar nuevas posturas: Captura la postura actual del usuario y la guarda en el archivo `custom_figures.json` para añadir nuevos ejercicios al juego.
3. Tecla 'Esc' para salir del juego.

---

## Estructura del proyecto
```bash
pract5_juego/
├── README.md
├── juego.py            # Script principal del juego
├── requirements.txt    # Dependencias del proyecto
├── config.py    
├── custom_figures.json
└── download_models.py
```
