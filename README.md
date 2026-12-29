# Recomendador de películas con reglas de asociación

Autores: Noel Del Río González y Enrique González Gutiérrez

## Qué es

Cuaderno de Python que recomienda películas a partir de lo que ya le ha gustado a cada persona. Compara cuatro métodos
con las 100.000 valoraciones de MovieLens y los mide con las mismas condiciones: diez recomendaciones para cada uno de
los 934 usuarios evaluados.

## Resultados

| Método | Precisión | Usuarios con algún acierto |
| --- | --- | --- |
| Recomendar lo más popular (referencia) | 0,075 | 52,5 % |
| Reglas globales (el mejor caso, soporte 0,10) | 0,066 | 45,2 % |
| Reglas por usuario | 0,098 | 60,3 % |
| Reglas por pares | 0,105 | 64,9 % |

El método de pares es un 40 % más preciso que recomendar lo más popular. Los dos métodos personalizados están basados en
los artículos de Lin, Alvarez y Ruiz (2002) y Osadchiy et al. (2019), que se explican en el cuaderno.

## Contenido

| Archivo | Descripción |
| --- | --- |
| `Demo-ReglasAsociacion.ipynb` | El cuaderno, con el código, las explicaciones y los resultados |
| `resultados_demo.csv` | Las medidas de cada método |

## Cómo ejecutarlo

Hace falta Python 3. Los datos no se incluyen: hay que descargar `ml-100k.zip` de
[GroupLens](https://grouplens.org/datasets/movielens/100k/) y descomprimirlo en `datos/ml-100k`.

```bash
pip install -r requirements.txt
jupyter notebook Demo-ReglasAsociacion.ipynb
```

## Licencia

MIT
