# Test de Stress

### Problemas encontrados:
Tuvimos varios problemas con docker, principalmente en OS X. Los primeros problemas era con la **docker-toolbox**(que levanta una VM en de linux para correr docker nativo de linux ). Con esta version tenia problemas con la comunicación entre aplicaciones que corrían en distintos contenedores. <br/>
Luego salió la version beta de docker nativo para este SO. Funciona bastante mejor pero tiene problemas cuando le metemos carga a los contenedores, docker mata a todos los contenedores corriendo.<br/>
Por esos motivos tuvimos que correr siempre las pruebas en una sola máquina con linux.

### En cada escenario se realizó las siguientes operaciones:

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

#### [Caso 1A. Desempeño de un nodo virtual de aplicación con 1 CPU y 1 nodo de BD ](https://arq1nnysu.github.io/scenario1A)

La aplicación respondió sin problema a todos los request. <br/>
La mayoría de los request fueron respondidos en menos de 800 ms, aunque en el final se encolaron varios pedidos e hicieron que algunos request tarden bastante mas.

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  20 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 40% pero con varios picos del 100%
##### RPM
tuvo un promedio de 8k rpm y en el pico de carga 17.5k rpm

##### Response Percentiles

[![Response Percentiles](https://arq1nnysu.github.io/scenario1A/images/request.png)](https://rpm.newrelic.com/public/charts/e4Ejp6HgJpW)

##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario1A/images/throughput.png)](https://rpm.newrelic.com/public/charts/7moqToRrFzb)

##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario1A/images/GC.png)](https://rpm.newrelic.com/public/charts/bLrvPeaqNIl)

##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario1A/images/memory.png)](https://rpm.newrelic.com/public/charts/gSbpBZkmfWe)


#### [Caso 1B Desempeño de un nodo virtual de aplicación con 2 CPU; y 1 nodo de BD ](https://arq1nnysu.github.io/scenario1B)

La aplicación respondió sin problema a todos los request. <br/>
Hubo una mejora en los tiempos de respuesta con respecto a la prueba anterior y la aplicación casi no encoló pedidos.

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  25 Mb/s
##### CPU usage

##### RPM
tuvo un promedio de 6.2k rpm y en el pico de carga 12k rpm
 
##### Response Percentiles

[![Response Percentiles](https://arq1nnysu.github.io/scenario1B/images/request.png)](https://rpm.newrelic.com/public/charts/jTAzcdiazTL)


##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario1B/images/throughput.png)](https://rpm.newrelic.com/public/charts/8m4Pa7nyas0)


##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario1B/images/GC.png)](https://rpm.newrelic.com/public/charts/5wQaSWdtq3F)

##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario1B/images/memory.png)](https://rpm.newrelic.com/public/charts/gEPZx7PQleI)


#### [Caso 2A. Desempeño de un nodo virtual de aplicación con 1 CPU; y 2 nodos de BD en réplica (1)](https://arq1nnysu.github.io/scenario2A)

La aplicación respondió sin problema a todos los request. <br/>
Hubo una mejora en los tiempos de respuesta con respecto a la prueba anterior

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  26 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 50% pero con varios picos del 100%

##### RPM
tuvo un promedio de 6k rpm y en el pico de carga 12k rpm
 
##### Response Percentiles

[![Response Percentiles](https://arq1nnysu.github.io/scenario2A/images/request.png)](https://rpm.newrelic.com/public/charts/6pfa9bDWVkY)

##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario2A/images/throughput.png)](https://rpm.newrelic.com/public/charts/teA05eMbQC)


##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario2A/images/GC.png)](https://rpm.newrelic.com/public/charts/4JO3x1p8rJV)


##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario2A/images/memory.png)](https://rpm.newrelic.com/public/charts/1LMupp0dPD0)


#### [Caso 2B. Desempeño de un nodo virtual de aplicación con 1 CPU; y 3 nodos de BD en réplica (2)](https://arq1nnysu.github.io/scenario2B)

La aplicación respondió sin problema a todos los request. <br/>
Pero un 15% de los request fueron respondidos en mas de 1200 ms. 

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  26 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 40% pero con varios picos del 100%

##### RPM
tuvo un promedio de 6k rpm y en el pico de carga 11k rpm
 
##### Response Percentiles

[![Response Percentiles](https://arq1nnysu.github.io/scenario2B/images/request.png)](https://rpm.newrelic.com/public/charts/5sM5A2RdsvJ)


##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario2B/images/throughput.png)](https://rpm.newrelic.com/public/charts/hSgwOi41mnA)


##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario2B/images/GC.png)](https://rpm.newrelic.com/public/charts/7qJEGtilan3)

##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario2B/images/memory.png)](https://rpm.newrelic.com/public/charts/1LMupp0dPD0)

## II) Casos de desempeño de Tolerancia a Fallos y Alta Disponibilidad:

#### [Caso 3A. Desempeño de un nodo virtual de aplicación con 1 CPU; y 3 nodos de BD en réplica (2), eliminando un nodo Slave durante el tope de carga](https://arq1nnysu.github.io/scenario3A)

Se elimino el nodo slave cuando el test de carga estaba al 80% (1:46). Aparentemente la aplicación no se vio perjudicada por eliminar el nodo, tuvo una performance bastante parecida al de la prueba anterior.

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  22 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 50% pero con varios picos del 110%
##### RPM
tuvo un promedio de 8k rpm y en el pico de carga 12k rpm

##### Response Percentiles
[![Response Percentiles](https://arq1nnysu.github.io/scenario3A/images/request.png)](https://rpm.newrelic.com/public/charts/eB1nLy1n8w0)

##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario3A/images/throughput.png)](https://rpm.newrelic.com/public/charts/cQpcvQiKRND)

##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario3A/images/GC.png)](https://rpm.newrelic.com/public/charts/f5IXcxfmBGE)

##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario3A/images/memory.png)](https://rpm.newrelic.com/public/charts/gSbpBZkmfWe)


#### [Caso 3B. Desempeño de un nodo virtual de aplicación con 1 CPU; y 3 nodos de BD en réplica (2), eliminando un nodo Master durante el tope de carga.](https://arq1nnysu.github.io/scenario3B)

Se elimino el nodo master cuando el test de carga estaba al 80% (2:07). 
Notamos que al desconectar el nodo master, la aplicación devolvió algunos request con errores (7 request en total) fueron muy pocos. <br/>
La aplicación tardó algunos segundos en responder cuando los nodos slaves votaban para ver quien era el nuevo master, después de alrededor de 15 seg, volvió a responder normalmente.


##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  28.5 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 50% pero con varios picos del 110%
##### RPM
tuvo un promedio de 6k rpm y en el pico de carga 39.360 rpm

##### Response Percentiles
[![Response Percentiles](https://arq1nnysu.github.io/scenario3B/images/request.png)](https://rpm.newrelic.com/public/charts/fV8RezntpLK)

##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario3B/images/throughput.png)](https://rpm.newrelic.com/public/charts/iq1fvSD5jHJ)

##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario3B/images/GC.png)](https://rpm.newrelic.com/public/charts/4Tg5Moplagj)

##### Memory

[![Throughput](https://arq1nnysu.github.io/scenario3B/images/memory.png)](https://rpm.newrelic.com/public/charts/gSbpBZkmfWe)



#### [Caso 3C. Desempeño de un nodo virtual de aplicación con 1 CPU; y 3 nodos de BD en réplica (2), eliminando un nodo Master durante el tope de carga y luego reintegrarlo al Cluster.](https://arq1nnysu.github.io/scenario3C)

Se elimino el nodo master cuando el test de carga estaba al 80% (17:32) y 30 seg después volvimos a levantar el ex nodo master, pero cuando se vuelve a unir al cluster, ya existe un nuevo master y el nodo se reincorpora como slave. <br/>
Después a grandes rasgos, la aplicación se comportó igual que la prueba anterior.

##### Network I/O (Mb/s)
Tuvo una curva creciente con un pico de  27.2 Mb/s
##### CPU usage
Con este escenario el uso del cpu fue casi del 50% pero con varios picos del 110%
##### RPM
tuvo un promedio de 6k rpm y en el pico de carga 12k rpm

##### Response Percentiles
[![Response Percentiles](https://arq1nnysu.github.io/scenario3C/images/request.png)](https://rpm.newrelic.com/public/charts/fld6zF7vIQ6)

##### Throughput

[![Throughput](https://arq1nnysu.github.io/scenario3C/images/throughput.png)](https://rpm.newrelic.com/public/charts/1fQ4gO6btxM)

##### Garbage collection

[![Throughput](https://arq1nnysu.github.io/scenario3B/images/GC.png)](https://rpm.newrelic.com/public/charts/4Tw6uNhkAp2)


##### Memory

![Throughput](https://arq1nnysu.github.io/scenario3C/images/memory.png)

## Conclusiones:

Si corremos varias veces los test, los tiempos de respuesta y la performance de la aplicación varia. <br/>
Otra cosa que nos pareció raro es que si seguimos el uso de cpu segundo a segundo vemos como varia de por ejemplo 35% a 80% o de 45% a 110% todo el tiempo.
Con respecto a la performance de la aplicación, notamos que la primer limitación que teníamos era por un error del sistema operativo: "Too many open files". Creíamos que si se tuneaba un poco el sistema operativo, se iba a llegar lograr mejores resultados, pero no fue nuestro caso. Le tiramos mas carga y llegaba un momento donde el server respondía con TimeOut. <br/>

En general parece ser que nuestra aplicación responde bien cuando tiene una carga de 10k rpm. Cuando el Test de carga superaba esa cantidad, los tiempos de respuesta se elevaban bastante.

Con respecto a las pruebas que hicimos en comparación con las pruebas de nuestros compañeros, nosotros solamente rampeamos usuarios en los 10 minutos.

Si nos enfocamos en la actividad del GC de cada prueba, a simple vista llama mucho la atencion que el porcentaje es bastante alto con respecto a los parámetros normales. Creemos que la actividad de GC afecta bastante al rendimiento de la app.

Luego de exponer nuestro informe y recibir el feedback, concluimos en no usar active en nuestra aplicación, osea que nuestra arquitectura elegida seria la misma que teníamos antes salvo active.



 



 


 


 