# Simulaciones RMS vs. EMT

El estudio de estabilidad en redes con alta penetración de inversores requiere herramientas de simulación adaptadas a la escala temporal de los fenómenos observados:

* **Simulaciones RMS (Root Mean Square / Fasoriales)**: Promedian las dinámicas rápidas mediante fasores en la frecuencia fundamental, empleando ecuaciones algebraicas con pasos de integración en milisegundos. Son computacionalmente eficientes e ideales para estudios de gran extensión geográfica a baja frecuencia (<10 Hz). No obstante, pierden precisión ante transitorios rápidos e interacciones de control como las del PLL.
* **Simulaciones EMT (Electromagnetic Transients)**: Resuelven ecuaciones diferenciales detalladas en el dominio del tiempo con pasos de microsegundos ($$2\,\mu\text{s} - 50\,\mu\text{s}$$). Capturan conmutaciones PWM, sobretensiones, fallas severas e interacciones armónicas complejas, a costa de un elevado requerimiento computacional.

Ambos enfoques son complementarios: el análisis RMS otorga la visión sistémica global, mientras que el análisis EMT permite inspeccionar en detalle las zonas críticas del sistema.

![Figura 1.11: Comparación gráfica entre la respuesta dinámica promediada RMS y la respuesta detallada EMT](figures/figura_1_11.png)


## Simulaciones EMT en PSCAD

---
**[PSCAD / EMTDC](https://www.pscad.com/):** Es considerado el estándar mundial de la industria para estudios EMT. Desarrollado por Manitoba Hydro International, destaca por su interfaz gráfica intuitiva y su alta precisión para modelizar electrónica de potencia, enlaces HVDC y parques de energías renovables (inversores).  

A continuación mostramos el paso a paso para instalar PSCAD 

<iframe width="560" height="315" src="https://www.youtube.com/embed/Q4txqdd7e64?si=mnAEI1EZkETX7vnC" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
*Video creado por: Sebastian Restrepo*   
### Un primer programa en PSCAD

En este ejemplo realizamos las configuraciones iniciales.  
* Simulación de un circuito RLC básico.
* Uso de medidores
* Gráficas

<iframe width="560" height="315" src="https://www.youtube.com/embed/eAy9VM3BYnw?si=U7tf9r2rtlwyb-V2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Simulación de un puente de diodos

Anteriormente vimos que el regulador no controlado (puente de diodos), es el convertidor más simple que podemos implementar para convertir un voltaje trifásico AC en un voltaje DC.   Veamos ahora su implementación usando PSCAD.

<iframe width="560" height="315" src="https://www.youtube.com/embed/JDtgxuBJx6E?si=SRUiGYN6GPeolG_w" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## Conmutación forzada y PWM

La **conmutación forzada y la modulación por ancho de pulso (PWM)** son los pilares que permiten a los convertidores trifásicos modernos transformar una fuente de corriente continua en tensiones alternas completamente controlables. A diferencia de los rectificadores convencionales, la conmutación forzada emplea semiconductores de potencia totalmente controlables (como transistores IGBT o MOSFET) que se encienden y apagan a altas frecuencias mediante señales de compuerta, sin depender del cruce por cero de la red eléctrica. Al aplicar técnicas de PWM —como la modulación senoidal (SPWM) o vectorial (SVPWM)—, el inversor regula el ancho de estos pulsos de voltaje en cada ciclo de conmutación para sintetizar ondas trifásicas con amplitud y frecuencia variables, minimizando el contenido armónico y permitiendo un control dinámico preciso sobre motores eléctricos o sistemas conectados a red.

<iframe width="560" height="315" src="https://www.youtube.com/embed/fNqj_uXaP-Y?si=a4uWZJAKzFSX_o8i" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
 [⬅️ Anterior](PAG1.md) | [Siguiente ➡️](PAG3.md)

>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   
