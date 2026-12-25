# METGO 3D Copiapó

**Plataforma de meteorología hiperlocalizada para la Región de Atacama, Chile.**

METGO 3D Copiapó integra datos meteorológicos por estación, mapas interactivos,
visualizaciones gráficas y un modelo de Machine Learning para estimar episodios de
contaminación atmosférica. El sitio se publica como una página web estática a través
de GitHub Pages.

> Proyecto desarrollado y mantenido por **METGO3D SpA**.

---

## Características

- **Mapa interactivo** con 12 estaciones meteorológicas geolocalizadas de la región
  (Folium / OpenStreetMap), con popups informativos y colores según la calidad del aire.
- **Gráficos meteorológicos** de temperatura, humedad relativa, velocidad del viento e
  Índice de Calidad del Aire (ICA).
- **Tablas de datos** con mediciones, pronósticos de temperatura a 3 días y predicciones
  del modelo de Machine Learning.
- **Modelo de Machine Learning** (Random Forest) para estimar episodios de contaminación
  atmosférica (ICA elevado) en la región.
- **Interfaz web responsiva** optimizada para escritorio y dispositivos móviles.

---

## Sitio web (GitHub Pages)

El sitio se sirve directamente desde la raíz del repositorio:

- `index.html` — página principal publicada en GitHub Pages.
- `.nojekyll` — indica a GitHub Pages que publique los archivos tal cual, sin procesar
  con Jekyll.

No modifiques la ubicación de `index.html` ni de `.nojekyll`: ambos son necesarios para
que la publicación en GitHub Pages siga funcionando.

---

## Estructura del repositorio

```
.
├── index.html                  # Sitio principal publicado en GitHub Pages
├── .nojekyll                   # Publicación sin procesamiento Jekyll
├── weatherlocal_completo.html  # Reporte HTML completo (mapa, gráficos y tablas)
├── weatherlocal_reporte.html   # Reporte HTML resumido
├── metgo3d_cop.ipynb           # Notebook principal del análisis
├── ejercicio_23.ipynb          # Notebook de análisis complementario
├── servidor_local.py           # Servidor HTTP local para previsualizar los reportes
├── requirements.txt            # Dependencias de Python
├── Ejercicio2/                 # Páginas HTML de ejercicio
├── Ejercicio3/                 # Página informativa con hoja de estilos
├── WeatherLocal_Copiapó/       # Material de referencia del proyecto
└── docs/                       # Guías de configuración y solución de problemas
```

---

## Requisitos

- Python 3.8 o superior
- Dependencias listadas en [`requirements.txt`](requirements.txt)

---

## Uso

### Ver el sitio publicado

El sitio está disponible a través de GitHub Pages (abre `index.html` del repositorio
publicado).

### Previsualizar los reportes en local

Para abrir los reportes HTML evitando restricciones del navegador con recursos locales,
usa el servidor incluido:

```bash
python servidor_local.py
```

El servidor abrirá automáticamente `weatherlocal_completo.html` en el navegador.

### Ejecutar el análisis

1. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

2. Abre el notebook principal:

   ```bash
   jupyter notebook metgo3d_cop.ipynb
   ```

3. Ejecuta las celdas en orden para regenerar el mapa, los gráficos y los reportes HTML.

---

## Tecnologías

| Tecnología   | Propósito                         |
|--------------|-----------------------------------|
| Python       | Lenguaje principal                |
| Jupyter      | Entorno de análisis interactivo   |
| Folium       | Mapas interactivos                |
| Pandas       | Análisis de datos                 |
| NumPy        | Computación numérica              |
| scikit-learn | Modelo de Machine Learning        |
| Matplotlib   | Visualizaciones gráficas          |
| HTML5 / CSS3 | Interfaz web                      |

---

## Documentación

Las guías de configuración de GitHub Pages y de solución de problemas se encuentran en
la carpeta [`docs/`](docs/). Consulta [`docs/README.md`](docs/README.md) para ver el
índice.

---

## Notas

- Los datos meteorológicos utilizados tienen fines de demostración y análisis.
- Las predicciones del modelo son estimaciones basadas en patrones de las variables de
  entrada.

---

## Licencia y propiedad

© METGO3D SpA. Todos los derechos reservados.
