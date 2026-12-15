# Introducción
---
Alejandro Garcés Ruiz

## Los sistemas eléctricos modernos

La arquitectura de los sistemas eléctricos de potencia contemporáneos es el resultado de una evolución tecnológica iniciada a finales del siglo XIX con la célebre "guerra de las corrientes" entre Thomas Alva Edison y George Westinghouse. Mientras Edison promovía la generación y distribución en corriente continua (DC), Westinghouse —apoyado en las patentes de Nikola Tesla— impulsó la corriente alterna (AC). El triunfo técnico de la corriente alterna se consolidó gracias a dos dispositivos electrotécnicos fundamentales:

1. **La Máquina Síncrona**: Permite la conversión eficiente de energía mecánica en eléctrica a gran escala, estableciendo una frecuencia de operación síncrona unificada (50 Hz o 60 Hz según la región geográfica).
2. **El Transformador Eléctrico**: Posibilita elevar los niveles de tensión para la transmisión a largas distancias, reduciendo drásticamente las pérdidas por efecto Joule al minimizar la corriente circulante en las líneas.

Sin embargo, el sistema eléctrico moderno no es puramente alterno. La incorporación masiva de recursos energéticos distribuidosinherentemente continuos —como los paneles solares fotovoltaicos y los sistemas de almacenamiento por baterías—, junto con el despliegue de enlaces de transmisión en corriente continua de alta tensión (HVDC) y dispositivos de compensación basados en electrónica de potencia (FACTS), ha transformado la red en una infraestructura híbrida AC/DC.

A diferencia de los componentes DC del siglo XIX basados en máquinas rotativas, los elementos modernos emplean **convertidores electrónicos de potencia**. Por esta razón, el sistema eléctrico actual se define técnicamente como un **sistema dominado por inversores**.

---

## El inversor de potencia

El desarrollo de los inversores de potencia ha estado determinado por la evolución de los dispositivos semiconductores de conmutación. Históricamente, se transitó desde las válvulas de arco de mercurio hacia los semiconductores de estado sólido, los cuales incrementaron exponencialmente la eficiencia, velocidad y confiabilidad de los equipos.

### Clasificación y topologías de convertidores

#### Rectificadores no controlados (puentes de diodos)

El puente de diodos trifásico es la topología más elemental. Transforma una tensión trifásica AC en un voltaje continuo no regulado, con un valor promedio de $$v_{dc} = 1.35 v_{LL}$$ Este convertidor requiere de filtros capacitivos para atenuar el rizado de tensión.

![Figura 1.1: Configuración de un puente de diodos trifásico y forma de onda de tensión rectificada en el lado DC](figures/figura_1_1.png)

#### Convertidores conmutados por línea (LCC)

Basados en tiristores, permiten controlar el valor promedio de la tensión de salida mediante la regulación del ángulo de disparo. Aunque son ampliamente utilizados en transmisión HVDC tradicional y variadores de velocidad, presentan tres limitaciones críticas:
* **Fallas de Conmutación (*Commutation Failure*)**: Al depender de la red AC para apagar el tiristor (paso por cero), depresiones bruscas de voltaje provocan cortocircuitos internos.
* **Alto Consumo de Potencia Reactiva**: Los tiristores operan con retraso de corriente, demandando entre el 50% y 60% de su potencia activa en reactivos.
* **Inyección de Armónicos**: La conmutación brusca genera alta distorsión armónica, requiriendo extensos patios de filtros.

![Figura 1.2: Configuración del convertidor LCC con tiristores y recorte de onda por ángulo de disparo](figures/figura_1_2.png)

#### Convertidores de fuente de tensión (VSC)

Basados en semiconductores de conmutación forzada (IGBTs y MOSFETs), los VSC ejercen control total tanto en el encendido como en el apagado. Operan mediante **Modulación por Ancho de Pulsos (PWM)** a frecuencias de kilohercios (kHz), sintetizando ondas senoidales limpias y permitiendo operación bidireccional (inversor o rectificador).

![Figura 1.3: Configuración circuital del convertidor VSC trifásico con IGBTs y señal de salida PWM](figures/figura_1_3.png)

---

## Sistemas dominados por inversores

Los inversores VSC actúan como la interfaz universal entre los recursos energéticos primarios y la red eléctrica trifásica.

### Sistemas solares fotovoltaicos

Un sistema fotovoltaico se estructura en dos etapas de conversión:
* **Etapa DC/DC**: Ejecuta el algoritmo de Seguimiento del Punto de Máxima Potencia (**MPPT**), ajustando continuamente la impedancia para maximizar la extracción de energía ante variaciones de irradiancia y temperatura (incrementando la producción entre un 15% y 30%).
* **Etapa DC/AC (VSC)**: Transforma la potencia DC estabilizada e inyecta corriente alterna síncrona a la red.

![Figura 1.4: Secuencia de conversión DC/DC y DC/AC en un sistema solar fotovoltaico](figures/figura_1_4.png)

![Figura 1.5: Curvas caracterísiticas P-V y punto de operación óptimo MPPT (Punto B)](figures/figura_1_5.png)

### Almacenadores de energía

Todos los sistemas de almacenamiento requieren una interfaz VSC para su acoplamiento a la red AC. Las principales tecnologías incluyen:
* **Baterías químicas**: Requieren convertidor DC/DC bidireccional para gestionar la carga/descarga y VSC DC/AC para acoplamiento a red.
* **Supercapacitores**: Almacenan energía en campo eléctrico 

$$E = \frac{1}{2} C v^2$$
* **SMES (Almacenamiento Magnético Superconductor)**: Almacenan energía en campo magnético 
$$E = \frac{1}{2} L i^2$$

* **Volantes de Inercia**: Almacenan energía cinética rotacional 

$$E = \frac{1}{2} J \omega^2$$ operando a velocidad variable mediante convertidores AC/DC/AC.

![Figura 1.6: Integración de sistemas de almacenamiento a la red eléctrica mediante VSC](figures/figura_1_6.png)

### Turbinas eólicas

El aprovechamiento eólico requiere desacoplar la velocidad variable del viento de la frecuencia fija de la red (60 Hz):
* **PMSG (Generador Síncrono de Imanes Permanentes - Tipo 4)**: Emplea un convertidor VSC de escala completa (100% de la potencia nominal del generador).
* **DFIG (Generador de Inducción Doblemente Alimentado - Tipo 3)**: Conecta el estator directamente a la red y el rotor mediante un convertidor VSC dimensionado al ~30% de la potencia nominal.

![Figura 1.7: Configuraciones tecnológicas para turbinas eólicas PMSG y DFIG](figures/figura_1_7.png)

La potencia extraída responde a la ecuación aerodinámica

$$p = \frac{1}{2} \rho A C_p(\lambda, \beta) v^3$$

Entre la velocidad de arranque y la nominal, el control busca la relación de velocidad de punta de pala óptima. Entre la velocidad nomial y hasta la velocidad de corte, se actúa sobre el ángulo de ataque  (*pitch control*) para limitar la potencia a su valor nominal.

![Figura 1.8: Curva característica de potencia eólica para una turbina de 2 MW](figures/figura_1_8.png)

### Sistemas HVDC y dispositivos FACTS

* **Transmisión HVDC**: Tecnología óptima para transportar grandes bloques de potencia a largas distancias o mediante cables submarinos, eliminando las pérdidas inductivas de línea y permitiendo un control directo del flujo de potencia activa.
* **Dispositivos FACTS**: Sistemas como el **STATCOM** (compensador de potencia reactiva conectado en paralelo) y el **SSSC** (compensador de flujo de potencia conectado en serie) incrementan la flexibilidad operacional de los sistemas de corriente alterna.
![Figura 1.9: Esquema de la línea HVDC Colectora - Cerromatoso en la zona norte de Colombia](figures/figura_1_9.png)

![Figura 1.10: Esquemas de conexión de dispositivos FACTS: STATCOM (paralelo) y SSSC (serie)](figures/figura_1_10.png)

---

## Formadores y seguidores de red

Los sistemas eléctricos constituyen un caso de un oscilador de Kuramoto de segundo orden, operando de forma similar a al experimento clásico de sincronización de metrónomos.  Cada metrónomo es análogo a una máquina síncrona, mientras que la base representa las líneas de transmisión.  

<iframe width="560" height="315" src="https://www.youtube.com/embed/T58lGKREubo?si=sbi9X-k9WXmZqnBA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

La sustitución masiva de generadores síncronos por convertidores de potencia altera la dinámica global de la red, pasando de una respuesta gobernada por la inercia electromecánica a una dominada por la respuesta de los controles electrónicos. La sincronización se divide en dos estrategias principales:

| Característica                    | Convertidores Seguidores de Red (Grid-Following - GFL)                  | Convertidores Formadores de Red (Grid-Forming - GFM)                     |
| :-------------------------------- | :---------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **Mecanismo de Sincronización**   | Lazo de seguimiento de fase (**PLL**) que mide el voltaje de la red.    | Fuente interna de tensión que emula la dinámica de la máquina síncrona.  |
| **Representación Circuital**      | Fuente de Corriente.                                                    | Fuente de Tensión.                                                       |
| **Respuesta ante Perturbaciones** | Requiere una red fuerte existente para mantener la estabilidad del PLL. | Capacidad inherente de soporte de tensión e inercia virtual instantánea. |
| **Servicios Auxiliares**          | Inyección de corriente activa/reactiva predeterminada.                  | Arranque en negro (*Black-start*) y alto soporte de cortocircuito.       |


---
 [⬅️ Anterior](intro.md) | [Siguiente ➡️](PAG2.md)

>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   





