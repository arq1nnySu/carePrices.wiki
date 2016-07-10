# Test de Stress

#### Cáda realizó las siguientes operaciones:

1. Productos, con una rampa de 5 a 10 usuarios durante 10 minutos
 * Lista los productos
 * Crea un producto
2. Shops, con una rampa de 5 a 10 usuarios durante 10 minutos
 * Lista los shops
 * Crea un shop
3. Precios, con una rampa de 10 a 200 usuarios durante 10 minutos
 * Lista los precios
 * Crea un precio

## I) Casos de prueba de stress:

#### [Caso 1A. Desempeño de un nodo virtual de aplicación con 1 CPU y 1 nodo de BD ](https://arq1nnysu.github.io/scenario1A/index.html)

La aplicación respondió sin problema a todos los request. <br/>
La mayoría de los request fueron respondidos en menos de 800 ms, aunque en el final se encolaron varios pedidos e hicieron que algunos request tarden bastante mas.

#### [Caso 1B Desempeño de un nodo virtual de aplicación con 2 CPU; y 1 nodo de BD ](https://arq1nnysu.github.io/scenario1B/index.html)

La aplicación respondió sin problema a todos los request. <br/>
Hubo una mejora en los tiempos de respuesta con respecto a la prueba anterior y la aplicación casi no encoló pedidos.

#### [Caso 2A. Desempeño de un nodo virtual de aplicación con 1 CPU; y 2 nodos de BD en réplica (1)](https://arq1nnysu.github.io/scenario2A/index.html)

La aplicación respondió sin problema a todos los request. <br/>
Hubo una mejora en los tiempos de respuesta con respecto a la prueba anterior
