# BI26_LAICORM — Procesamiento de Imágenes Biomédicas

**Laisha Nicole Cortes — A01253758**  
Procesamiento de Imágenes Biomédicas · Semestre 2026

---

## Descripción

Repositorio de actividades del curso de Procesamiento de Imágenes Biomédicas. Cada carpeta corresponde a un módulo y dentro de ella a una actividad específica.

---

## Estructura

```
BI26_LAICORM/
└── M3/                   # Módulo 3
    └── A1_Noise/         # Actividad 1 – Tipos de ruido en imágenes
        ├── M3_A1_Noise.ipynb
        └── images/       # Imágenes generadas al ejecutar el notebook
```

> Las carpetas de módulos futuros se agregarán conforme avance el curso.

---

## Actividades

| Módulo | Actividad | Descripción |
|--------|-----------|-------------|
| M3 | [A1 – Noise](M3/A1_Noise/M3_A1_Noise.ipynb) | Aplicación de ruido Salt-and-Pepper, Gaussiano, Speckle, Poisson y un ruido personalizado de Movimiento Involuntario sobre una radiografía de tórax (NIH Chest X-Ray). |

---

## Requisitos

```bash
pip install numpy matplotlib pillow
```

---

## Uso

1. Abre el notebook de la actividad deseada en Jupyter o VS Code.
2. Ejecuta todas las celdas de arriba hacia abajo.
3. Las imágenes de salida se guardan en la carpeta `images/` de cada actividad.

---

## Fuente de imágenes

- **NIH Chest X-Ray Dataset** · [ieee8023/covid-chestxray-dataset](https://github.com/ieee8023/covid-chestxray-dataset) — Dominio público, uso clínico/de investigación.
