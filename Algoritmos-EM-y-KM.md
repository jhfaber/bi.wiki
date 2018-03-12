# Algoritmos

## K-means EM

Tenemos entradas, los datos y un numero k esto corresponde a los grupos que van a ser encontrados, se hace una varianza para encontrar los cluster más cercanos (se debe buscar la combinación que disminuya la varianza). Se buscan centroides y se van cambiando, los centroides son la base del cluster, determinan la separación del cluster por distancia desde el centro hasta los demás puntos.

- Las entradas son, los centroides y el numero de cluster.
- Se llega al final cuando los centroides no se mueven
- Se analiza que está mal clasificado al final si se tiene una alta distancia.
- Está es una tecnica no jerarquica. 

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/09/ClusterAnalysis_Mouse.svg/450px-ClusterAnalysis_Mouse.svg.png)


## EM Expectation- maximization 
Es similar a k-means.

- Al igual que k-mean asume que se distribuye en k grupos
- Asume que estos grupos se organizan en distribuciones estadisticas.
    - Utiliza distribuciones gaussianas multivariadas en lugar de medias.
    - No conocemos las parametros de estas distribuciones
    - Comienza con parametros aleatorios
    - Iterativamente refina (descubre) cada modelo a partir de los datos
- Se considera un algoritmo de soft assigment / soft clustering
    - Probabilidad de que cada elemento pertenezca a cada cluster
    - No asume una pertenencia fija.

Algoritmos EM y KM

## Técnicas jerarquicas y no jerarquicas

### Jerarquico
- Es una tecnica de caracter exploratorio que permite estudiar el metodo de aglomeracion 
- No se necesita conocer el numero de cluster a priori
- Entre los inconvenientes,  puede estar la dificultad para discernir el numero de grupos
- Una vez que una observacion es asignada a un grupo  ya no se puede asignar a otro en iteracion posterior
### No jerarquico
- Optimizar con respecto a la variabilidad y la varianza entre grupos, optimizar luego de usar jerarquica.
- Las observaciones podrian ser reasignadas a otros grupos en distintas fases del metodo
- La dificultad es que el resultado obtenido depende de la eleccion inicial de centroides y puede no proporcionar una solucion optima globa.



