

# El PLL

## Definición

Un **PLL** (*Phase-Locked Loop* o Lazo de Seguimiento de Fase)*en convertidores electrónicos de potencia es un algoritmo de control que mide la onda de voltaje de la red eléctrica y rastrea su ángulo (fase) y frecuencia en tiempo real. El PLL es obligatorio por cuatro razones críticas: 

1. **Sincronización exacta antes de conectar (cerrar el interruptor):**  
    Antes de unir el convertidor a la red, el voltaje que genera el inversor debe tener exactamente la misma amplitud, frecuencia (ej. 50 Hz o 60 Hz) y ángulo de fase que la red. Si conectas el equipo fuera de fase, se produce un cortocircuito masivo que destruye los componentes electrónicos (IGBT o MOSFET) al instante. 
2. **Control independiente de potencia activa y reactiva**  
    En convertidores trifásicos, el control suele hacerse mediante una transformación Park que convierte ondas senoidales de controlar en valores constantes. Para que esa matemática funcione, el controlador necesita saber el ángulo exacto \\(\thete\\) de la red en cada microsegundo, dato que entrega exclusivamente el PLL. 
3. **Inyección de corriente con factor de potencia unitario:**  
    Para aprovechar al máximo la energía y cumplir con las normas eléctricas, la corriente que inyecta el convertidor debe ir perfectamente alineada con el voltaje de la red. El PLL garantiza que la onda de corriente suba y baje al mismo tiempo que la onda de voltaje. 
4. **Detección de fallas y estabilidad (Ride-Through):**  
    Si la red sufre un hueco de tensión, armónicos o un cambio brusco de frecuencia, el PLL detecta esa desviación de inmediato. Esto permite que el convertidor ajuste su comportamiento para mantenerse conectado ayudando a estabilizar la red, o se desconecte por seguridad si ocurre un apagón (protección anti-isla).


<iframe width="560" height="315" src="https://www.youtube.com/embed/c5KY6UXHXKY?si=WjLKES2wNPycZKkw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Sintonización

Un PLL básico (como el **SRF-PLL**, el más usado en sistemas trifásicos) consta de tres bloques que trabajan en un bucle cerrado: 
- **Detector de Fase (PD):** Compara el ángulo de la red con el ángulo estimado por el convertidor y calcula el error entre ambos.
- **Filtro de Lazo (LF):** Generalmente un controlador Proporcional-Integral (PI) que limpia el ruido y los armónicos de la señal de error, y calcula la frecuencia actual de la red
- **Oscilador Controlado por Voltaje (VCO):** Es un integrador matemático que toma esa frecuencia y la convierte en el ángulo de fase actualizado, devolviéndolo al inicio del ciclo para seguir corrigiendo el error continuamente.

La sintonización del PLL es clave para garantizar estabilidad.  Veamos un ejemplo.

<iframe width="560" height="315" src="https://www.youtube.com/embed/co1QjJ0NAn4?si=nWyYa_5EbDEUKtNK" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
[⬅️ Anterior](PAG4.md) | [Siguiente ➡️](PAG6.md)


>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   