# Introducción al aprendizaje automático

Un curso práctico e introductorio en español. Aprenderás a formular problemas, preparar datos, construir modelos clásicos (*shallow learning*) y comprobar si generalizan. Termina con una red neuronal de una capa oculta como puente al aprendizaje profundo.

**Puedes empezar sin haber programado antes y sin instalar nada si prefieres usar Google Colab.** La lección 00 enseña a ejecutar un notebook, usar variables, listas, funciones y bucles, y leer una tabla. Las siguientes introducen machine learning con situaciones cotidianas y ejemplos pequeños antes de presentar los algoritmos. No se presupone cálculo avanzado; las fórmulas tienen explicaciones y pueden leerse en una segunda pasada. El curso se puede completar con CPU o en Google Colab gratuito, sin GPU ni servicios de pago. Los ejemplos cotidianos de tiendas, entregas, café y bibliotecas son situaciones hipotéticas: los datos utilizados son conjuntos educativos o sintéticos.

Si es tu primer contacto con estas herramientas, revisa la sección [Cómo empezar](#cómo-empezar): puedes abrir cualquier lección en **Google Colab** con un clic o instalar Python y Jupyter paso a paso en tu computadora.

## Ruta de aprendizaje

Sigue la numeración. Primero aprenderás a leer y modificar instrucciones; después distinguirás **regresión** (predecir una cantidad), **clasificación** (predecir una categoría) y **clustering** (explorar grupos sin respuestas conocidas). El recorrido continúa hacia preparación de datos, comparación de modelos y entrenamiento iterativo. Clustering introduce la geometría de distancias que reaparece en SVM y reducción de dimensionalidad. Las duraciones son orientativas e incluyen lectura y ejercicios, sin instalación ni videos: aproximadamente **33–42 horas** en total. Puedes necesitar más tiempo al programar por primera vez.

| Orden | Notebook | Pregunta central | Tiempo | Colab |
|---|---|---|---|---|
| 00 | [Python y Jupyter desde cero](00_Python_y_Jupyter_desde_cero.ipynb) | ¿Cómo doy instrucciones y leo una tabla? | 180–270 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/00_Python_y_Jupyter_desde_cero.ipynb) |
| 01 | [Fundamentos y primer modelo](01_Fundamentos_y_primer_modelo.ipynb) | ¿Qué significa aprender y generalizar? | 150–210 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/01_Fundamentos_y_primer_modelo.ipynb) |
| 02 | [Regresión](02_Regresion.ipynb) | ¿Cómo predecir una cantidad y medir su error? | 180–240 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/02_Regresion.ipynb) |
| 03 | [Clasificación y preprocesamiento](03_Clasificacion_y_preprocesamiento.ipynb) | ¿Cómo trabajar con categorías y datos ausentes? | 240–300 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/03_Clasificacion_y_preprocesamiento.ipynb) |
| 04 | [Clustering](04_Clustering.ipynb) | ¿Cómo agrupar sin etiquetas conocidas? | 210–270 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/04_Clustering.ipynb) |
| 05 | [Ensambles](05_Ensambles.ipynb) | ¿Cómo combinar modelos y comparar configuraciones? | 240–300 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/05_Ensambles.ipynb) |
| 06 | [Máquinas de vectores de soporte](06_Maquinas_de_vectores_de_soporte.ipynb) | ¿Cómo construir fronteras mediante márgenes y kernels? | 240–300 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/06_Maquinas_de_vectores_de_soporte.ipynb) |
| 07 | [PCA y UMAP](07_Reduccion_de_dimensionalidad.ipynb) | ¿Qué conservamos al comprimir variables? | 240–300 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/07_Reduccion_de_dimensionalidad.ipynb) |
| 08 | [Redes neuronales poco profundas](08_Redes_neuronales_poco_profundas.ipynb) | ¿Qué aporta una capa oculta? | 270–330 min | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nicaragua-AI/shallow-learning-course/blob/main/08_Redes_neuronales_poco_profundas.ipynb) |

Para un grupo de estudio, divide cada notebook en sesiones de 60–90 minutos y practica en parejas. **00–03 forman la base**: dedica tiempo a explicarlos con tus palabras antes de pasar a **04–08**, que amplían las herramientas. Cada notebook es autónomo en código, pero usa conceptos de los anteriores. El curso incluye **50 actividades**: seis de programación inicial, dos prácticas acompañadas en cada lección de ML y 28 retos de consolidación, con pistas y soluciones.

<details>
<summary><strong>Calendario sugerido para club de estudio (12 sesiones de 90 min)</strong></summary>

| Sesiones | Contenido sugerido | Punto de pausa natural |
|---|---|---|
| 1–2 | Lección 00 (Python y Jupyter) | Sesión 1: Pasos 1–9; Sesión 2: Pasos 10–16 y ejercicios |
| 3 | Lección 01 (Fundamentos y primer modelo) | Completa en una sesión; retos opcionales en casa |
| 4 | Lección 02 (Regresión) | Parte A + Pasos 1–5; retos en pareja al cierre |
| 5–6 | Lección 03 (Clasificación y preprocesamiento) | Sesión 5: Parte A + Pasos 1–2; Sesión 6: Pasos 3–5 y retos |
| 7 | Lección 04 (Clustering) | Completa en una sesión |
| 8 | Lección 05 (Ensambles y CV) | Parte A + Pasos 1–5; retos en casa |
| 9 | Lección 06 (SVM) | Completa en una sesión |
| 10 | Lección 07 (PCA y UMAP) | Parte A + Pasos 1–5 (UMAP en vivo o como tarea) |
| 11 | Lección 08 (Redes neuronales) | Parte A + Pasos 1–6 (MNIST como extensión opcional) |
| 12 | Proyecto de cierre | Presentación breve de un experimento propio (5–10 min por persona) |

</details>

## Cómo empezar

### Opción A · Google Colab (recomendada para empezar rápido, sin instalar nada)

1. Haz clic en el botón **Open in Colab** de la lección en la tabla superior (empieza por la `00`).
2. Inicia sesión con tu cuenta de Google si te lo solicita.
3. **Guarda tu copia:** en el menú superior elige **Archivo → Guardar una copia en Drive** (*File → Save a copy in Drive*) para no perder tus respuestas ni ejercicios al cerrar la pestaña.
4. Haz clic en la primera celda de código y presiona **`Shift + Enter`** (si aparece un aviso indicando que el cuaderno no fue creado por Google, selecciona **Ejecutar de todos modos**).

- **Todo viene preinstalado:** `numpy`, `pandas`, `matplotlib`, `scipy` y `scikit-learn` ya están listos en Colab.
- **Lección 03 (Titanic):** si no existe `datos/titanic.csv` en disco, el cuaderno descarga automáticamente la misma copia fijada desde GitHub.
- **Lección 07 (UMAP opcional):** suele estar disponible en Colab; si faltara, ejecuta `!pip install -q umap-learn` en una celda temporal y reinicia el entorno.
- **Si vuelves otro día:** abre tu copia en Google Drive y usa **Entorno de ejecución → Ejecutar todas** (*Runtime → Run all*) para restaurar las variables en memoria.

### Opción B · Instalación local en tu computadora

Trabajar en local permite estudiar **sin internet** una vez instaladas las bibliotecas (los videos y enlaces de consulta siguen necesitando conexión). Se recomienda **Python 3.11 o 3.12** para contar con ruedas binarias de las versiones fijadas.

<details>
<summary><strong>1. Instalar Python y descargar el curso</strong></summary>

- **Windows:** descarga Python 3.12 desde [python.org/downloads](https://www.python.org/downloads/) y **marca «Add python.exe to PATH»** en la primera pantalla del instalador.
- **macOS:** descarga Python 3.12 desde [python.org/downloads](https://www.python.org/downloads/) o instala con Homebrew (`brew install python@3.12`).
- **Linux (Ubuntu/Debian):** `sudo apt update && sudo apt install python3 python3-venv python3-pip`.

Para descargar el curso, clona el repositorio con Git:

```bash
git clone https://github.com/Nicaragua-AI/shallow-learning-course.git
cd shallow-learning-course
```

Si no usas Git, abre [github.com/Nicaragua-AI/shallow-learning-course](https://github.com/Nicaragua-AI/shallow-learning-course), haz clic en **Code → Download ZIP**, descomprime la carpeta y abre la terminal dentro de ella. *(Si el repositorio contiene una subcarpeta `Shallow Learning`, entra primero con `cd "Shallow Learning"`).*

</details>

<details>
<summary><strong>2. Crear entorno virtual e iniciar JupyterLab (macOS y Linux)</strong></summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name curso-ml --display-name "Python (curso ML)"
python -m jupyterlab
```

</details>

<details>
<summary><strong>3. Crear entorno virtual e iniciar JupyterLab (Windows PowerShell)</strong></summary>

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name curso-ml --display-name "Python (curso ML)"
python -m jupyterlab
```

**Si PowerShell bloquea `Activate.ps1`** (error de permisos / *execution policy*), no necesitas cambiar políticas del sistema; llama directamente al ejecutable dentro de `.venv`:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name curso-ml --display-name "Python (curso ML)"
.venv\Scripts\python.exe -m jupyterlab
```

</details>

<details>
<summary><strong>4. Usar VS Code o añadir UMAP opcional (Lección 07)</strong></summary>

- **VS Code:** instala las extensiones **Python** y **Jupyter**, abre la carpeta del curso, abre `00_Python_y_Jupyter_desde_cero.ipynb` y elige el intérprete `.venv` arriba a la derecha en **Select Kernel**.
- **Abrir en JupyterLab:** haz doble clic en `00_Python_y_Jupyter_desde_cero.ipynb` y verifica que el kernel seleccionado sea **Python (curso ML)**.
- **UMAP opcional (Lección 07):** antes de abrir Jupyter, con el entorno activo ejecuta:

```bash
python -m pip install -r requirements-opcional.txt
```

Sin UMAP, las nueve lecciones funcionan con normalidad (la lección 07 ejecuta PCA y clasificación y muestra un aviso en las celdas opcionales). Con UMAP instalado, la primera ejecución puede tardar por compilación de Numba. MNIST en la lección 08 permanece desactivado por defecto y requiere descargar el conjunto completo antes de tomar una muestra.

</details>

## Cómo estudiar cada notebook

1. **Parte A · Conceptos:** una pregunta cotidiana, vocabulario explicado y ejemplos mínimos que puedes seguir a mano; después, una segunda lectura con los términos y fórmulas del tema. Hay recursos audiovisuales para reforzar cada idea.
2. **Parte B · Recorrido guiado:** código dividido en pasos, explicaciones de las instrucciones, resultados que debes observar y pausas para comprobar comprensión.
3. **Parte C · Ejercicios:** primero anticipar una respuesta y cambiar un dato; después completar y combinar operaciones en los retos. Hay pistas y espacio para escribir tus respuestas.
4. **Soluciones de referencia:** código etiquetado como `solution` y respuestas conceptuales desplegables. Intenta primero los ejercicios.
5. **Antes de avanzar:** comprobaciones de comprensión y navegación a la siguiente lección.

Ejecuta con `Shift + Enter`. Para comprobar que no dependes del orden de ejecución anterior, usa **Restart Kernel and Run All Cells / Reiniciar kernel y ejecutar todo**. Las celdas de ejercicios vacías no causan errores. Las soluciones se ejecutan también al ejecutar todo, aunque algunos editores las muestren plegadas. Los notebooks se distribuyen sin salidas guardadas para mantener un repositorio ligero y reproducible.

No hay entregas en foros ni generación de reportes. La práctica, las tablas, las figuras y las respuestas breves permanecen en el notebook; el código del curso no exporta documentos ni resultados a archivos. La única escritura adicional opcional es la caché de la descarga de MNIST.

Los videos se enlazan con autor, idioma y propósito. Se incluyen materiales en español y recursos de StatQuest en inglés. Los subtítulos y traducciones automáticas dependen de YouTube; **no necesitas entender inglés para seguir las explicaciones del curso**. Las descripciones y el Markdown están en español; todo el código —identificadores, funciones, comentarios, mensajes y etiquetas de gráficos— está en inglés. Las referencias técnicas usan los mismos nombres que el código.

## Mini glosario inglés → español (código y gráficos)

Todo el código y las etiquetas de gráficos del curso están en inglés para coincidir con la documentación oficial. Puedes tener esta tabla a mano mientras estudias:

| Inglés en el código | Significado en el curso | Inglés en el código | Significado en el curso |
|---|---|---|---|
| `fit` / `predict` | Entrenar (ajustar) / predecir | `feature` / `target` | Característica (entrada) / objetivo (`y`) |
| `train` / `val` / `test` | Entrenamiento / validación / prueba | `split` / `stratify` | Separar filas / conservar proporción de clases |
| `score` / `accuracy` | Puntuación / exactitud (fracción de aciertos) | `precision` / `recall` | Precisión / sensibilidad |
| `baseline` / `dummy` | Modelo sencillo de referencia | `residual` / `loss` | Residuo ($y - \hat{y}$) / función de pérdida |
| `shape` / `sample` | Dimensiones `(filas, columnas)` / observación | `missing` / `imputer` | Valor ausente / regla para imputar ausencias |
| `scaler` / `pipeline` | Escalador / cadena de pasos encadenados | `epoch` / `batch` | Época (vuelta completa) / lote de ejemplos |

## Hábitos que repetiremos

- Formular el objetivo y comprobar que las entradas existen al predecir.
- Reservar prueba antes de explorar relaciones y elegir modelos.
- Aprender imputación, escalado y reducción dentro del entrenamiento; en CV, dentro de cada bloque.
- Comparar con referencias sencillas y seleccionar la métrica antes de ver resultados.
- Interpretar errores, variación entre particiones y limitaciones de los datos.
- Separar asociación de causalidad y resultados educativos de aplicaciones reales.

En datos temporales se evalúa el futuro; si hay varias filas de una persona o entidad, se separan grupos. Las particiones aleatorias de este curso son decisiones para sus conjuntos educativos, no una plantilla universal.

## Datos y procedencia

Consulta [datos/README.md](datos/README.md) para fuentes y verificación del CSV. No hay archivos privados ni credenciales. Iris, diabetes, Wisconsin y dígitos pequeños vienen con scikit-learn; medias lunas y nubes de puntos se generan con semillas fijas.

Los contenidos reorganizan los ocho notebooks aportados para el curso y añaden una lección 00 de programación desde cero. Los recursos externos se atribuyen mediante enlaces a sus autores y documentación; no se reproducen videos ni transcripciones. El material conserva las familias de algoritmos originales, añade bagging explícito y corrige preparación, evaluación y explicaciones. La decisión de licencia del material del curso corresponde al repositorio; los conjuntos y recursos externos mantienen sus condiciones de origen.

| Archivo original | Lección resultante |
|---|---|
| `1.Intro.ipynb` | 01 · Fundamentos |
| `1.1.Regression.ipynb` | 02 · Regresión |
| `1.2.Classification.ipynb` | 03 · Clasificación |
| `5.Clustering.ipynb` | 04 · Clustering |
| `2.1.Bagging_and_Boosting.ipynb` | 05 · Ensambles |
| `2.2_SVMs.ipynb` | 06 · SVM |
| `4.Dimensionality_Reduction.ipynb` | 07 · Reducción de dimensionalidad |
| `3.NeuralNet.ipynb` | 08 · Redes neuronales |

## Proyecto de cierre opcional

Elige un problema pequeño de tu interés: estimar demanda de libros con datos sintéticos, clasificar mensajes públicos con permiso de uso o explorar temas en documentos abiertos. El resultado puede ser otro notebook que contenga:

1. Una pregunta, procedencia de datos y columnas disponibles al predecir.
2. Una separación que respete personas o tiempo, cuando corresponda.
3. Un modelo sencillo de referencia y una alternativa del curso.
4. Comparación en validación y una evaluación final reservada.
5. Ejemplos de errores y límites de uso, explicados junto a las celdas.

Prioriza un experimento que puedas explicar y reproducir. No hace falta utilizar todos los algoritmos.

## Resolver problemas frecuentes

| Síntoma | Qué revisar |
|---|---|
| `python` o `py` no se reconoce en Windows | Reinstala Python marcando **Add python.exe to PATH** y abre una nueva ventana de PowerShell, o usa Google Colab. |
| PowerShell bloquea `Activate.ps1` | Usa la alternativa sin activación (`.venv\Scripts\python.exe -m ...`) en la sección **Cómo empezar**. |
| `ModuleNotFoundError` | El kernel debe usar el mismo entorno donde instalaste `requirements.txt` (**Python (curso ML)**). Reinicia el kernel después de instalar. |
| No aparece `titanic.csv` | Abre Jupyter desde esta carpeta o su carpeta superior y conserva `datos/titanic.csv`; en Google Colab el cuaderno descarga automáticamente la copia fijada desde GitHub. |
| `NameError` después de editar | Reinicia el kernel y ejecuta todas las celdas desde la primera. |
| UMAP tarda al empezar | La compilación inicial puede ser lenta; usa el recorrido PCA mientras tanto si no necesitas la ampliación. |
| `ConvergenceWarning` | Revisa la curva, escalas y límite de iteraciones; no la ocultes ni cambies el modelo mirando prueba. |
| Las cifras no son idénticas | Comprueba versiones, semilla y particiones; las operaciones numéricas pueden variar entre plataformas. |
