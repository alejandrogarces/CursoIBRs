
# Operación de sistemas dominados por IBRs
---


Debido al lazo externo del convertidor, este puede trabar en diferentes modos de operación.  Esto es especialmente relevante en el caso de la potencia reactiva.  Nótese que las corrientes \\(i_d\\) e \\(i_q\\) tienen un control independiente.  Por tanto, el convertidor podría generar o consumir potencia reactiva, siendo limitado únicamente por la capacidad de corriente de los IBTS.  

Así pues, el convertidor podría  prestar servicios auxiliares asociados a la potencia reactiva incluso en la noche (*Q at night*)

## La potencia reactiva

No existe consenso academico sobre la definición de potencia reactiva en régimen transitorio y desequilibrado.  No obstante, en la practica (especialmente en el caso de filtros activos), se suele usar la definición de Akagui-Aredes:

$$ q(t) = v_di_q - v_qi_d$$


Algunos investigadores como Czarnecki critican esta definición, argumentando que son meras construcciones matemáticas sin significado físico real en sistemas desequilibrados o con alto contenido armónico. Sin embargo, esta es la definición más utilizada y suele ser muy útil en la practica industrial.
## Flujo de carga cuasi-dinámico

Una practica común en aplicaciones de pequeña escala es operar el convertidor a factor de potencia unitario.  No obstante, esta no es la mejor forma de operar el sistema, pues desaprovecha la flexibilidad que aporta el convertidor.  Al contrario, el convertidor puede generar y consumir reactivos en horas especificas, para contribuir a una operación óptima de la red. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/f2yMY8sK1Zw?si=1LCGwzSlkaglmr0D" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Low-Voltage Ride-Through

Durante un fallo o una reducción de tensión, el convertidor debe mantenerse conectado a la red.  Para esto se suele usar una estrategia de control en donde el valor de \\(i_d\\) va a cero, mientras que el valor \\(i_q\\) aumenta hasta su tope máximo.  Las curvas de LVRT que en donde deben mantenerse el convertidor estan determinadas por los códigos de red de cada país.

<iframe width="560" height="315" src="https://www.youtube.com/embed/L9z_0H8mCmI?si=IudT9w2Kzh2tVkD5" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
[⬅️ Anterior](PAG6.md) | [Siguiente ➡️](PAG8.md)


>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   