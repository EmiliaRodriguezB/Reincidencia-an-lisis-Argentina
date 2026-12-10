# Reincidencia registrada en Argentina · SNEEP 2024

**Ciencia de Datos | Ingeniería en Sistemas de Información | UTN Facultad Regional Córdoba | 2026**

¿Puede un clasificador acertar el 80,7 % de las veces y pasar por alto todos los casos positivos? En nuestra muestra, sí. Solo el 19,3 % tenía reincidencia registrada según la categoría del artículo 50. Por eso comparamos cuatro clasificadores con métricas que permiten evaluar cómo ordenan los casos y qué ocurre al variar el umbral.

## Datos y método

Partimos de 67.973 registros del [SNEEP](https://www.argentina.gob.ar/justicia/politicacriminal/estadisticas/sneep). Tras depurar duplicados y faltantes, trabajamos con 66.899 registros de personas condenadas y 82 predictores. Incorporamos indicadores del INDEC y excluimos campos que revelaban directamente la categoría objetivo.

Reservamos el 20 % para la prueba. Con el 80 % restante comparamos modelos mediante validación cruzada estratificada de cinco particiones. Elegimos Gradient Boosting por sus resultados medios de validación. Random Forest obtuvo valores muy cercanos.

| Modelo | ROC-AUC validación | AP validación | ROC-AUC prueba | AP prueba |
|---|---:|---:|---:|---:|
| Regresión logística | 0,736 | 0,390 | 0,735 | 0,395 |
| Árbol de decisión | 0,750 | 0,434 | 0,751 | 0,448 |
| Random Forest | 0,804 | 0,525 | 0,809 | 0,535 |
| Gradient Boosting | 0,805 | 0,528 | 0,808 | 0,535 |

Resultados del informe final, redondeados a tres decimales. AP es la precisión promedio calculada con `average_precision_score`, indicada como PR-AUC en el trabajo. La proporción positiva de referencia es 0,193. Un ROC-AUC de 0,808 describe la capacidad de ordenar pares de casos de distintas clases y no equivale al porcentaje de aciertos.

## Interpretación y límites

En Gradient Boosting, permutar el delito principal, la edad y la provincia de alojamiento produjo las mayores caídas de ROC-AUC. La importancia depende del modelo y de las demás variables disponibles.

El censo mide una condición ya registrada. Algunas variables describen la condena en curso y pueden ser posteriores a los hechos. Los resultados no permiten inferir causalidad, anticipar conductas futuras ni fundamentar decisiones sobre personas. Para evaluar generalización sería útil repetir las transformaciones aprendidas dentro de cada partición y validar con otro año.

## Código

1. [Preparación de datos](01_preparacion.ipynb) incluye limpieza, integración, transformación y controles.
2. [Modelado](02_modelos.ipynb) incluye ajuste, comparación, importancia por permutación y análisis de subgrupos.

Las copias de portafolio omiten las salidas guardadas y los microdatos. Se ajustaron las rutas de entrada para conectar ambos pasos. Las cifras de las notas corresponden a la entrega académica original.

### Ejecución local

Desde esta carpeta, en un entorno virtual de Python 3.11, ejecutar:

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

1. Abrir el primer notebook y ejecutar todas las celdas. Para usar la misma versión del censo que el grupo, colocar previamente el archivo fuente en esta carpeta con el nombre `sneep-2024.csv` o `sneep-2024.ods`. Sin archivo local se intenta descargar la versión oficial. Esta puede diferir en filas o esquema. Verificar las dimensiones y las categorías antes de comparar cifras.
2. Abrir el segundo notebook desde la misma carpeta y ejecutarlo. Lee `salidas/sneep2024_modelado.csv` y escribe los resultados en `salidas_modelado/`.
3. Mantener los archivos de datos y las salidas de ejecución fuera del repositorio. Revisar y borrar las salidas de las celdas antes de compartir cambios.

La ejecución completa de esta edición de portafolio está pendiente de verificación con el archivo original.

## Equipo · Grupo 13

Micaela Sol Acuña, Magali Bruno, Diego Felipe Gutiérrez, Santiago Perez y Maria Emilia Rodriguez Brizuela.

Docentes de la cátedra según el informe final: Marisa del Carmen Callejas, Calixto Alejandro Maldonado y Sebastian Federico Oliva.
