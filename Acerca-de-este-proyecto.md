PetroMagical es un proyecto de software y hardware para la adquisición y análisis de datos magnéticos en muestras de rocas con óxidos magnéticos. El sistema combina un magnetómetro basado en el sensor LSM9DS1, técnicas de calibración y herramientas de visualización para generar mediciones confiables y comparativas entre muestras.

Objetivos:

Desarrollar una aplicación modular en Python para adquisición de datos magnéticos.

1. Implementar rutinas de calibración de sensores (offsets y ajuste elipsoidal), en este apartado queda pendiente la investigación de la mejor aplicacion de calibración.

2. Proporcionar herramientas de análisis offline para el cálculo de SIRM y comparaciones entre muestras.

3. Ofrecer una interfaz gráfica sencilla que permita interactuar con el sistema en tiempo real y generar reportes.

Estructura del Proyecto

El código está organizado en módulos, cada uno con responsabilidades claras:

PetroMagical/
│
├── core/                      # Funcionalidades principales del magnetómetro
│   ├── magnetometer.py        # Control del sensor LSM9DS1
│   ├── calibration.py         # Calibración (offset y elipsoidal)
│   ├── measurement.py         # Adquisición de datos y procesamiento
│   └── dipole_model.py        # Modelado dipolar y cálculo de momento magnético - este qudea pendiente
│
├── analysis/                  # Análisis y post-procesamiento de datos
│   ├── visualization.py       # Visualización 3D y gráficas
│   ├── sirm_processing.py     # Cálculo de SIRM y fracción másica
│   └── sample_comparison.py   # Comparación entre muestras
│
├── interface/                 # Interfaces de usuario
│   ├── main_gui.py            # Interfaz principal en Tkinter
│   ├── realtime_plot.py       # Gráficas en tiempo real
│   └── report_generator.py    # Generación de reportes
│
├── utils/                     # Utilidades generales
│   ├── file_io.py             # Manejo de archivos (CSV, NPZ)
│   ├── filters.py             # Filtros digitales (Butterworth)
│   └── helpers.py             # Funciones auxiliares
│
├── config.py                  # Parámetros de configuración
├── main.py                    # Punto de entrada del programa
└── requirements.txt           # Dependencias