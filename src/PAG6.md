
# Control vectorial clásico
---
El **control vectorial clásico** (_Vector Control_) es la estrategia más común para controlar convertidores electrónicos de potencia tipo VSC. Este control transforma las variables eléctricas trifásicas a un sistema de referencia síncrono \\(dq\\) y desacopla las dinámicas d y q para regular independientemente la potencia activa y reactiva (o bien, la tensión en el dc-link y la potencia reactiva).  
## Arquitectura del control 

La arquitectura clásica de control está compuesta por cinco elementos principales:

1. **Phase-Locked Loop (PLL):** sincroniza el sistema de control con la tensión de la red.
    
2. **Control externo de tensión del bus DC:** regula la tensión del condensador electrolítico del enlace DC y determina la referencia de corriente activa.
    
3. **Control externo de potencia reactiva:** determina la referencia de corriente reactiva.
    
4. **Control interno de corriente:** regula las corrientes del convertidor en el marco de referencia \(dq\).
    
5. **Modulación PWM:** transforma las señales de control en pulsos de disparo para los interruptores semiconductores.

Esta arquitéctura corresponde a los convertidores seguidores de red o Grid Following (GFL)*
## Inner loop


<iframe width="560" height="315" src="https://www.youtube.com/embed/598PfI8kb5s?si=tAC0MbMR_NX-4kIO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Outer loop

<iframe width="560" height="315" src="https://www.youtube.com/embed/wfVUd9G91LQ?si=usqez5_Vp1bwnEH4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Calibración en detalle

<iframe width="560" height="315" src="https://www.youtube.com/embed/sFjJnGdM9v0?si=20FdBMgEk_cl-yJe" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
[⬅️ Anterior](PAG5.md) | [Siguiente ➡️](PAG7.md)


>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   