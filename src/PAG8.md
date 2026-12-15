
# Conceptos avanzados
---



## Seguidores vs formadores

Hasta ahora hemos estudiado exclusivamente los convertidores seguidores de red.  No obstante, existe otra tecnología llamada formador de red que permite controlar la tensión en terminales del convertidor así como la frecuencia de la red.  Veamos un ejemplo de aplicación:


  VIDEO GRID FORMING

## Inercia y amortiguamiento

Existe una preocupación creciente en torno a los problemas de inercia en sistemas eléctricos dominados por inversores. Sin embargo, la inercia por sí sola no es suficiente; el amortiguamiento desempeña un papel igualmente crítico.  

![dam](figures/dam.gif))

Un aumento en la inercia permite controlar el pico de la desviación de frecuencia. Además, la frecuencia natural disminuye, lo cual se observa en el desplazamiento vertical de los autovalores. No obstante, también se produce un desplazamiento de dichos autovalores hacia la derecha, lo que puede derivar en nuevos problemas de estabilidad.  
  
Por otro lado, un incremento en el amortiguamiento desplaza los autovalores hacia la izquierda, manteniendo al mismo tiempo la frecuencia natural. La solución óptima se obtiene mediante una combinación de inercia y amortiguamiento.  
  
Tanto los convertidores formadores de red (*grid-forming*) como los seguidores de red (*grid-following*) pueden aumentar el amortiguamiento mediante sus sistemas de control o mediante el uso de estabilizadores de oscilaciones de potencia (POD, por sus siglas en inglés).
## Controlador de planta

El controlador de planta (*Plant Power Controller*, o simplemente PPC) es un sistema de control de nivel superior que coordina el funcionamiento de múltiples convertidores de una planta de generación, como un parque eólico o solar. Su función es regular variables globales de la planta, como la potencia activa, la potencia reactiva y la tensión en el punto de conexión, distribuyendo las consignas entre los diferentes convertidores. Debido a que estas acciones de control requieren el intercambio de información entre el controlador de planta y los convertidores individuales, es importante considerar los retrasos en las comunicaciones, ya que pueden afectar el seguimiento de las referencias, reducir los márgenes de estabilidad e incluso provocar interacciones dinámicas no deseadas, especialmente cuando se implementan estrategias de control coordinado o de área amplia.


<iframe width="560" height="315" src="https://www.youtube.com/embed/f42iKrLROJU?si=23i0VOmqSCXZLBue" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## Sistemas HVDC

Los sistemas de transmisión HVDC (*High-Voltage Direct current*) son escenciales para acelerar la transición energética y fortalecer la seguridad eléctrica del país, ya que permiten transportar grandes bloques de energía a largas distancias con pérdidas mínimas y un control preciso del flujo. Esta tecnología resulta indispensable para evacuar la energía limpia generada en los parques eólicos y solares de La Guajira hacia los centros de consumo del interior del país, además de habilitar la interconexión eléctrica internacional con Panamá al unir redes con distintas condiciones operativas, aumentando así la estabilidad y resiliencia del Sistema Interconectado Nacional.

<iframe width="560" height="315" src="https://www.youtube.com/embed/AR7Nt5PsGGw?si=5GyO-KLNgljFrIVI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## Dispositivos FACTs

Los dispositivos FACTs más comunes en Colombia son el STATCOM y el SSSC.

El primero, es un dispositivo que se conecta en paralelo cuya principal función es dar soporte de voltaje y potencia reactiva.  Se suele llamar E-STATCOM  Cuando se integra en conjunto con un sistema de almacenamiento por baterias.  

El segundo, se conecta en serie con las líneas de transmisión y permite el control del flujo de potencia activa entre zonas.    Veamos un ejemplo de aplicación de cada una de estas tecnologías,

  VIDEO STATCOM y SSSC


## Filtros activos

Los inversores de potencia constituyen una fuente de armónicos para el sistemas.  Sin embargo, también pueden hacer parte de la solución.  Mediante un control adecuado, el convertidor puede generar formas de onda en contrafase para comensar el contenido armónico de una carga no lineal como se muestra en la figura.

![filtro](figures/FILTROACTIVO.png)


Con la configuración adecuada del convertidor y un esquema lo suficiente rápido de control de corriente, es posible incluso compensar corrientes por el neutro como se muestra a continuación

![Neutro](figures/RES.png)

Veamos la implementación de este ejemplo:


  VIDEO FILTRO ACTIVO



---
[⬅️ Anterior](PAG7.md) | [Siguiente ➡️](PAG9.md)


>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   