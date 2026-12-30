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

El método de pares es un 40 % más preciso que recomendar lo más popular.

## Cómo funciona

Una película «le gusta» a alguien si le ha puesto 4 o 5 estrellas. Con eso, cada método decide qué recomendar:

- **Lo más popular:** las películas que gustan a más gente y que esa persona no ha valorado.
- **Reglas globales:** busca reglas del tipo «a quien le gustan A y B también le gusta C» entre todos los usuarios a la vez.
- **Reglas por usuario:** busca personas con gustos parecidos a los tuyos y recomienda lo que les gustó. Ajusta solo el
  soporte mínimo hasta tener entre 10 y 100 reglas.
- **Reglas por pares:** cuenta cuántas veces gustan juntas cada dos películas y recomienda las que más suelen acompañar a
  las que ya te gustan.

## En qué se basa

El código es nuestro, pero las ideas de los métodos son de estos artículos:

| Parte del cuaderno | Artículo | Qué tomamos de él |
| --- | --- | --- |
| Lo más popular como referencia | Hsu, Chung y Huang (2004) | La idea de que es una referencia difícil de superar cuando los datos están muy concentrados |
| Reglas globales | Agrawal y Srikant (1994); Han, Pei y Yin (2000) | Las reglas de asociación y el algoritmo FP-Growth, con la implementación de [mlxtend](https://github.com/rasbt/mlxtend) |
| Reglas por usuario | Lin, Alvarez y Ruiz (2002) | El soporte adaptativo y la forma de puntuar, en una versión simplificada |
| Reglas por pares | Osadchiy et al. (2019) | Las fórmulas AR y PAR, y su ejemplo numérico para comprobar que nuestras funciones dan lo mismo |
| Comprobación de P-FARM | Doğan (2023) | Su ejemplo numérico de lógica difusa y de beneficio |
| Comentario de los resultados | Viktoratos, Tsadiras y Bassiliades (2018) | Sus resultados, para comparar |
| Datos | Harper y Konstan (2015) | El conjunto MovieLens 100K |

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

## Referencias

- Agrawal, R. y Srikant, R. (1994). *Fast Algorithms for Mining Association Rules*. VLDB, 487-499. [PDF](https://vldb.org/conf/1994/P487.PDF)
- Doğan, O. (2023). *A Recommendation System in E-Commerce with Profit-Support Fuzzy Association Rule Mining (P-FARM)*. Journal of Theoretical and Applied Electronic Commerce Research, 18(2), 831-847. [doi:10.3390/jtaer18020043](https://doi.org/10.3390/jtaer18020043)
- Han, J., Pei, J. y Yin, Y. (2000). *Mining Frequent Patterns without Candidate Generation*. ACM SIGMOD Record, 29(2), 1-12. [doi:10.1145/335191.335372](https://doi.org/10.1145/335191.335372)
- Harper, F. M. y Konstan, J. A. (2015). *The MovieLens Datasets: History and Context*. ACM Transactions on Interactive Intelligent Systems, 5(4), 19. [doi:10.1145/2827872](https://doi.org/10.1145/2827872)
- Hsu, C.-N., Chung, H.-H. y Huang, H.-S. (2004). *Mining Skewed and Sparse Transaction Data for Personalized Shopping Recommendation*. Machine Learning, 57, 35-59. [doi:10.1023/B:MACH.0000035471.28235.6d](https://doi.org/10.1023/B:MACH.0000035471.28235.6d)
- Lin, W., Alvarez, S. A. y Ruiz, C. (2002). *Efficient Adaptive-Support Association Rule Mining for Recommender Systems*. Data Mining and Knowledge Discovery, 6(1), 83-105. [doi:10.1023/A:1013284820704](https://doi.org/10.1023/A:1013284820704)
- Osadchiy, T., Poliakov, I., Olivier, P., Rowland, M. y Foster, E. (2019). *Recommender system based on pairwise association rules*. Expert Systems with Applications, 115, 535-542. [doi:10.1016/j.eswa.2018.07.077](https://doi.org/10.1016/j.eswa.2018.07.077)
- Viktoratos, I., Tsadiras, A. y Bassiliades, N. (2018). *Combining community-based knowledge with association rule mining to alleviate the cold start problem in context-aware recommender systems*. Expert Systems with Applications, 101, 78-90. [doi:10.1016/j.eswa.2018.01.044](https://doi.org/10.1016/j.eswa.2018.01.044)

## Licencia

MIT para el código de este repositorio. Los artículos y los datos de MovieLens pertenecen a sus autores.
