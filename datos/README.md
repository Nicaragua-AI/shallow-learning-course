# Datos del curso

## Titanic: copia local para la lección 03

- Fuente inmediata: [seaborn-data, de Michael Waskom](https://github.com/mwaskom/seaborn-data).
- Revisión fijada: `71e2436a092d714350de0fc409ca8a8714e7e78f`.
- [CSV exacto descargado](https://raw.githubusercontent.com/mwaskom/seaborn-data/71e2436a092d714350de0fc409ca8a8714e7e78f/titanic.csv).
- Fuente indicada por seaborn: [Titanic, datos de Kaggle](https://www.kaggle.com/c/titanic/data).
- Incorporado al curso el 16 de octubre de 2026, sin modificar los bytes del CSV.
- Tamaño: 891 filas, 15 columnas; se seleccionan siete entradas y un objetivo en el notebook.
- SHA-256: `81787d320d7f7b03df935e91de8bd19e11d45c5bbcab86ef4d4a76dc91b7d4f2`.

La copia local evita depender de una descarga al estudiar en computadora. Si el cuaderno se ejecuta en **Google Colab** (u otro entorno sin la carpeta `datos/`), la lección 03 intenta primero abrir la copia local y, si no existe, carga automáticamente la misma revisión fijada desde la URL de arriba. Seaborn advierte que sus ejemplos pueden cambiar o desaparecer; por eso se identifica la revisión y la huella del archivo utilizado. Se conservan las condiciones de los proveedores originales y no se atribuye al curso la autoría de los datos.

`survived` es el objetivo; `alive` expresa ese mismo resultado y se excluye explícitamente de las entradas. El notebook también descarta otras columnas derivadas para mantener una selección de variables fácil de revisar. Las categorías son las del archivo histórico y no deben interpretarse como una descripción general de identidades o poblaciones actuales.

## Conjuntos incluidos en scikit-learn

La [documentación de conjuntos educativos](https://scikit-learn.org/stable/datasets/toy_dataset.html) describe sus fuentes y limitaciones. Cada cargador ofrece `DESCR` para consultar la descripción original y las referencias:

| Lección | Conjunto | Uso |
|---|---|---|
| 01 | `load_iris` | 150 flores, cuatro medidas, tres especies |
| 02 | `load_diabetes(scaled=False)` | 442 observaciones, diez entradas, objetivo continuo |
| 06 | `load_breast_cancer` | 569 observaciones; solo dos de las treinta entradas para visualizar |
| 07–08 | `load_digits` | 1,797 imágenes de 8 × 8; intensidades 0–16 |

Estos datos se distribuyen con la biblioteca: los notebooks no vuelven a descargarlos. Los ejemplos clínicos se utilizan únicamente para estudiar algoritmos y evaluación, sin inferir utilidad clínica.

## Datos sintéticos

`make_blobs` y `make_moons` generan los ejemplos de clustering y ensambles. Las semillas están fijadas en el código. No representan mediciones reales de personas ni organizaciones.

## MNIST opcional

La ampliación final usa [MNIST en OpenML, versión 1](https://www.openml.org/d/554), mediante `fetch_openml("mnist_784", version=1)`. Contiene 70,000 imágenes de 28 × 28, con intensidades 0–255. Se descarga completo antes de tomar una muestra estratificada de 10,000 filas. La descarga solo ocurre al activar explícitamente `RUN_MNIST`. Su caché local `datos/cache_openml/` está excluida del repositorio.
