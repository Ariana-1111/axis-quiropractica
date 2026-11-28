# Axis Quiropráctica — Sistema de Gestión Clínica

Sistema web local desarrollado en **Python** y **SQLite** bajo la arquitectura **MVC (Modelo-Vista-Controlador)** para la gestión de pacientes, citas, tarifas, reportes en PDF y visualización clínica del consultorio **Axis Quiropráctica**.

## Equipo de desarrollo y módulos

| Integrante | Rama en GitHub | Responsabilidad principal |
| :--- | :--- | :--- |
| **Ariana Cholan Rojas** | `feature/core-seguridad-ariana` | Arquitectura base MVC (`main.py`), entidades encapsuladas (`models/`) y validaciones de seguridad con hash SHA-256 (`services/validaciones.py`). |
| **Mateo Diaz Esquebiel** | `feature/datos-algoritmos-mateo` | Persistencia en SQLite parametrizado con restricciones `CHECK` (`data/`), algoritmos de ordenamiento (Burbuja y Selección), recursividad (`services/algoritmos.py`) y consumo de API de clima con caché local (`services/clima_api.py`). |
| **Jhon Sánchez Bautista** | `feature/vista-holograma-jhon` | Servidor HTTP multihilo y endpoints REST/PDF (`controllers/`), interfaz web local con cálculo de tarifas, autollenado de citas y motor de holograma 3D (`views/`, `assets/`). |

## Estructura del proyecto

```text
axis-quiropractica/
├── main.py                  # Punto de entrada del servidor local
├── models/                  # Entidades del dominio encapsuladas
├── data/                    # Conexión y esquema SQLite parametrizado
├── services/                # Validaciones SHA-256, algoritmos y API de clima
├── controllers/             # Servidor HTTP multihilo, endpoints REST y PDF
├── views/                   # Interfaz web local e interacción con canvas 3D
└── assets/                  # Recursos gráficos y plantillas institucionales
```

## Requisitos y ejecución

* **Python 3.10 o superior** (utiliza únicamente módulos de la biblioteca estándar de Python).

1. Clona el repositorio o descarga la carpeta del proyecto:
   ```bash
   git clone [https://github.com/Ariana-1111/axis-quiropractica.git](https://github.com/Ariana-1111/axis-quiropractica.git)
   cd axis-quiropractica
   ```
2. Inicia el servidor local:
   ```bash
   python main.py
   ```
3. Abre tu navegador e ingresa a:
   ```text
   [http://127.0.0.1:5050](http://127.0.0.1:5050)
   ```
