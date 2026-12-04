# 📌 Análisis multivariado del café arábica · Coffee Quality Institute

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Aplicación integral de los métodos de analítica multivariada del curso sobre un dataset real de calidad de café arábica: 1.070 lotes del [Coffee Quality Institute (CQI)](https://www.coffeeinstitute.org/). Cada módulo corresponde a un bloque temático del programa y reutiliza el mismo pipeline de preprocesamiento.

---

## 👥 Autores

- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)
- ESTEBAN VALENTE
- DIEGO NOCUA

Analítica y Métodos Multivariados (AMMV)
Docente → Jaime Roberto Muñoz Luque, Ph.D.
Ingeniería de Sistemas e Ingeniería Estadística
Escuela Colombiana de Ingeniería Julio Garavito
2026-2

## 🧠 Índice

- 📌 [Análisis multivariado del café arábica](#-análisis-multivariado-del-café-arábica--coffee-quality-institute)
- 👥 [Autores](#-autores)
- 🚀 [Características](#-características)
- ⚙️ [Tecnologías](#️-tecnologías)
- 📦 [Instalación y Requisitos](#-instalación-y-requisitos)
- ▶️ [Uso](#️-uso)
- 🧪 [Pruebas](#-pruebas)
- 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
- 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
- 📊 [Estadísticas del Repositorio](#-estadísticas-del-repositorio)
- 📄 [Licencia](#-licencia)
---

## 🚀 Características

- ✅ Análisis exploratorio (EDA) y depuración de la matriz: 1.070 → 970 lotes
- ✅ Reducción de dimensión: PCA, Kernel PCA (10 núcleos), t-SNE, UMAP y MDS
- ✅ Análisis factorial y de correspondencias
- ✅ Agrupamiento: K-means, Ward.D2 y HDBSCAN
- ✅ Clasificación (LDA, QDA, SVM, Random Forest) y regresión lineal multivariada
- ✅ Explorador interactivo del PCA en Shiny
- ✅ Informes reproducibles en R Markdown publicados con GitHub Pages

### Ruta de consulta de los módulos

| Módulo | Guía de navegación | Informe publicado |
|---|---|---|
| **Análisis exploratorio (EDA)** | [00-eda/README.md](./00-eda/README.md) | [Abrir EDA](https://juanguayazanc.github.io/analisis-multivariado-cafe-AMMV/00-eda/eda.html) |
| **Componentes principales (PCA)** | [01-pca/README.md](./01-pca/README.md) | [Abrir PCA final](https://juanguayazanc.github.io/analisis-multivariado-cafe-AMMV/01-pca/pca_final.html) |
| **Explorador interactivo** | [shiny/README.md](./shiny/README.md) | [Consultar código de la aplicación](./shiny/app.R) |

**Orden recomendado para la sustentación:** EDA → depuración de la matriz → PCA final → exploraciones complementarias → aplicación Shiny.

### Selección del dataset

Antes de empezar se analizaron tres candidatos con Python/pandas (dimensiones, tipos de variable, valores faltantes, correlaciones, balance de clases y outliers). Luego se consultó a cinco agentes de IA con enfoques distintos (LLM Council: Contrarian, First Principles, Expansionist, Outsider y Executor). Cada agente respondió sin ver a los demás, después revisó anónimamente las cinco respuestas, y un agente sintetizó el veredicto final.

| Dataset | Tamaño | Hallazgo clave (verificado) | Decisión |
|---|---|---|---|
| Coffee Quality Institute (`arabica_data_cleaned.csv`) | 1.311 filas × 44 columnas | Variables de catación correlacionadas de forma natural (r ≈ 0,8–0,9) | **Elegido** |
| AI vs Human Academic Writing | 10.200 filas × 20 columnas | Dos variables (Typing_Speed r = 0,81; Revision_Count r = −0,87) casi resuelven la clasificación solas; desbalance 85/15 | Descartado: riesgo de resultados engañosos y poca exigencia multivariada |
| Smart City Traffic (CityFlow) | 204.000 filas × 47 columnas | Pares con r = 1,00 y 0,99: identidades algebraicas, no estructura latente. 94 vías repetidas miles de veces (pseudo-replicación) | Descartado: invalida la independencia de las observaciones |

**Puntos ciegos detectados en la revisión cruzada**
- `Processing.Method` tiene grupos pequeños (56, 26 y 14 filas). El análisis discriminante puede fallar por matrices de covarianza casi singulares; se decidió colapsar las categorías de procesamiento.
- `Total.Cup.Points` es prácticamente la suma de los atributos de catación. Usarla como respuesta en la regresión, después de usar esos mismos atributos en el análisis factorial, es una fuga de información; por eso la regresión usa `Puntaje.Total` solo como referencia.
- `Country.of.Origin` tiene 36 niveles. Si se usa en discriminante, debe colapsarse a un grupo de países fijado de antemano.
- Con 1.311 filas repartidas entre PCA, factorial, conglomerados, discriminante y regresión, cada técnica declara si parte de las variables originales o reutiliza resultados previos.

---

## ⚙️ Tecnologías

- Lenguaje(s): `R`, `Python` (complementario, para HDBSCAN y scraping)
- Herramientas: `RStudio`, `R Markdown`, `Shiny`, `GitHub Pages`
- Dependencias: `prcomp`, `car`, `factoextra`, `dbscan`, `MASS`, `kernlab`, `Rtsne`, `uwot`; en Python, `hdbscan` y `pandas`

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/analisis-multivariado-cafe-AMMV.git
```

### Requisitos

* R y RStudio con los paquetes de la sección de tecnologías
* Python 3 para el módulo HDBSCAN
* Abrir el proyecto con `coffee-quality-database.Rproj`

### Instalación

1. Instalar los paquetes de R que pide cada `.Rmd`.
2. Instalar las dependencias de HDBSCAN:
   ```powershell
   py -3.14 -m pip install -r 04-clustering/requirements-hdbscan.txt
   ```

---

## ▶️ Uso

Abrir el `.Rmd` de cada módulo y hacer **Knit**. El HTML generado es el anexo de ese tema.

HDBSCAN se ejecuta por separado con Python. El script lee el CSV, prepara su propia matriz y guarda etiquetas, tamaños y gráfico en `04-clustering/`:

```powershell
py 04-clustering/hdbscan_python.py
```

> [!NOTE]
> Los scripts de `01-pca/` se ejecutan con `01-pca/` como directorio de trabajo, porque leen y escriben rutas relativas a esa carpeta.

> [!IMPORTANT]
> El PCA oficial es `01-pca/pca_final.Rmd`: 970 lotes y 8 variables. Lo que está en `01-pca/historico/` corresponde al método anterior.

> [!WARNING]
> GitHub Pages no ejecuta el servidor Shiny. `shiny/app.html` es solo una representación estática; la app interactiva se ejecuta localmente con `shiny::runApp("shiny")` o en un servicio compatible.

> [!CAUTION]
> No vuelvas a tejer `02-factorial-correspondencias/factorial_correspondencias.Rmd` ni `04-clustering/clustering_HDBSCAN.Rmd`: los HTML publicados son la versión final (19-nov) y los `.Rmd` son una versión anterior.

---

## 🧪 Pruebas

El proyecto no tiene pruebas unitarias. La validación es estadística y está dentro de cada informe:

- `01-pca/depuracion.Rmd` reconstruye y verifica `datos/datos_final_970.rds`
- Pruebas de simetría, intervalos de confianza de la varianza explicada y revisión de cargas
- Comparación de modelos de clasificación y regresión en `07-proyecto-final/`

---

## 📁 Estructura del Proyecto

```bash
📦 analisis-multivariado-cafe-AMMV
 ┣ 📂 data/                          # CSV original (no modificar)
 ┣ 📂 datos/                         # .rds intermedios compartidos
 ┣ 📂 00-eda/                        # EDA: README de navegación, eda.Rmd y HTML
 ┣ 📂 01-pca/                        # PCA, Kernel PCA, t-SNE, UMAP y MDS
 ┃ ┣ 📂 figuras/                     # Figuras por tema
 ┃ ┣ 📂 historico/                   # Método anterior; no es el oficial
 ┃ ┣ 📜 pca_final.Rmd                # PCA final oficial
 ┃ ┣ 📜 depuracion.Rmd               # Depuración 1.070 → 970
 ┃ ┣ 📜 metodos_exploratorios.Rmd
 ┃ ┗ 📜 guia_teorica_reduccion_dimensional.Rmd
 ┣ 📂 02-factorial-correspondencias/ # Análisis factorial y de correspondencias
 ┣ 📂 03-escalamiento/               # MDS y proximidades
 ┣ 📂 04-clustering/                 # K-means, Ward.D2 y HDBSCAN (R y Python)
 ┣ 📂 05-clasificacion/              # LDA, QDA, SVM y Random Forest
 ┣ 📂 06-regresion/                  # Regresión lineal multivariada
 ┣ 📂 07-proyecto-final/             # Comparación integrada
 ┣ 📂 scraper/                       # Scripts Python de extracción
 ┣ 📂 shiny/                         # App Shiny (app.R) y versión estática
 ┣ 📂 presentacion/                  # Guion de la presentación
 ┣ 📂 imagenes_presentacion/
 ┣ 📜 clean_coffee_data.R            # Limpieza inicial del CSV
 ┣ 📜 coffee-quality-database.Rproj
 ┣ 📜 README.md
 ┗ 📜 LICENSE
```

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Desplegar la app Shiny en un servicio compatible (por ejemplo, shinyapps.io)
* [ ] Publicar en GitHub Pages los informes de los módulos 02 a 07
* [ ] Unificar las versiones de los `.Rmd` con los HTML finales de factorial y HDBSCAN

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/analisis-multivariado-cafe-AMMV?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/analisis-multivariado-cafe-AMMV?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/analisis-multivariado-cafe-AMMV?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/analisis-multivariado-cafe-AMMV?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/analisis-multivariado-cafe-AMMV?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Parte de un fork de [jldbc/coffee-quality-database](https://github.com/jldbc/coffee-quality-database) (James LeDoux), publicado bajo licencia MIT. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---
