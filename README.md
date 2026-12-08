#  Simulador de altitud de un drone con una RNA

Red neuronal (Keras → TensorFlow.js) que estima la altitud de un drone a partir de la **temperatura** y la **presión atmosférica**.

## Contenido
| Archivo | Qué es |
|---|---|
| `index.html` | Simulador web (entradas T y P, altitud msnm, altura sobre el despegue, vuelo simulado) |
| `model/` | Red ya entrenada y convertida a TensorFlow.js (`model.json`, pesos `.bin`, `info.json`) |
| `rna_altura_drone.ipynb` | Notebook de Colab: genera los datos, entrena, evalúa y exporta el modelo |
| `datos_drone.csv` | Los 5.000 ejemplos de entrenamiento |

## Probar en local
```
cd drone-rna
python -m http.server 8000
```
Abrir http://localhost:8000

## Publicar
Sube `index.html` y la carpeta `model/` a un repositorio público de GitHub y activa **Settings → Pages → main / root**.

## Reentrenar (opcional)
Abre el notebook en Colab, ejecuta todo y reemplaza el contenido de `model/` por el de `modelo_web.zip`.
