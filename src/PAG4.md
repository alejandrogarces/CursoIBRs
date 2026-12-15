

# Controles PID

La sintonización de controladores Proporcional-Integral-Derivativo (PID) constituye un aspecto fundamental en la ingeniería de control aplicada a recursos basados en inversores y sistemas dinámicos industriales. La selección adecuada de los parámetros \\(K_c\\) (o \\(K_p\\)), \\(\tau_I\\) (o \\(K_i\\)) y \\(\tau_D\\) (o \\(K_d\\)) determina el balance entre velocidad de respuesta, amortiguamiento ante sobreimpulsos, capacidad de rechazo a perturbaciones y robustez frente a incertidumbres de modelado. A continuación se presenta una síntesis técnica y estructurada de las metodologías de sintonización desarrolladas en la literatura especializada del área.

---

## Modelizado por curva de reacción (FOPTD)

Para la aplicación de reglas empíricas y analíticas en lazo abierto, la respuesta temporal del sistema se aproxima mediante un modelo de primer orden con tiempo muerto (FOPTD, por sus siglas en inglés: *First-Order Plus Time-Delay*). Su función de transferencia en el dominio de Laplace se expresa mediante la ecuación:

$$G_p(s) = \frac{K_p e^{-t_m s}}{\tau s + 1}$$

En esta formulación, \\(K_p\\) representa la ganancia estática del proceso, \\(\tau\\) corresponde a la constante de tiempo dominante que caracteriza la velocidad del sistema para alcanzar el 63.2% de su cambio final, y \\(t_m\\) (también denotado como \\(\theta\\)) representa el tiempo muerto o retardo puro de transporte.

Para obtener los parámetros \\(K_p\\), \\(\tau\\) y \\(t_m\\) experimentalmente a partir de la curva de reacción ante un cambio escalón de magnitud \\(\Delta u\\) que genera una variación en la salida \\(\Delta y\\), se emplean los tiempos característicos \\(t_{28}\\) (tiempo al alcanzar el 28.3% de \\(\Delta y\\)) y \\(t_{63}\\) (tiempo al alcanzar el 63.2% de \\(\Delta y\\)), mediante las siguientes relaciones:

*   **Ganancia de la planta**: 
    $$K_p = \frac{\Delta y}{\Delta u}$$
*   **Constante de tiempo**: 
    $$\tau = 1.5 (t_{63} - t_{28})$$
*   **Tiempo muerto**: 
    $$t_m = t_{63} - \tau$$

---

## Curva de reacción

Las técnicas clásicas de sintonización en lazo abierto calculan los parámetros de control a partir de la razón entre la constante de tiempo y el retardo. Aunque son computacionalmente simples, están diseñadas principalmente para respuestas rápidas a costa de márgenes de estabilidad reducidos.

### Método de Ziegler-Nichols

La regla clásica de Ziegler-Nichols busca una respuesta con una razón de amortiguamiento de un cuarto de onda. Las fórmulas de cálculo para las ganancias según el tipo de controlador utilizado se estructuran del siguiente modo:

*   **Controlador Proporcional (P)**:
    $$K_c = \frac{1}{K_p \theta} \quad \text{o bien} \quad K_c = \frac{\tau_p}{K_p \theta}$$
*   **Controlador Proporcional-Integral (PI)**:
    $$K_c = \frac{0.9}{K_p \theta} \quad \text{o bien} \quad K_c = \frac{0.9 \tau_p}{K_p \theta}, \quad \tau_I = 3.3 \theta$$
*   **Controlador PID**:
    $$K_c = \frac{1.2}{K_p \theta} \quad \text{o bien} \quad K_c = \frac{1.2 \tau_p}{K_p \theta}, \quad \tau_I = 2 \theta, \quad \tau_D = 0.5 \theta$$

### Método de Cohen-Coon

El método de Cohen-Coon introduce correcciones analíticas orientadas a mejorar el desempeño en procesos donde el tiempo muerto representa una fracción significativa de la constante de tiempo (\\(\theta / \tau_p\\)). Sus ecuaciones de ajuste son:

| Tipo de Controlador | Ganancia Proporcional ($K_c$)                                                      | Tiempo Integral ($\tau_I$)                                                          | Tiempo Derivativo ($\tau_D$)                   |
| :------------------ | :--------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- | :--------------------------------------------- |
| **P-único**         | $$\frac{\tau_p}{K_p \theta} \left[ 1 + \frac{\theta}{3 \tau_p} \right]$$           | —                                                                                   | —                                              |
| **PI**              | $$\frac{\tau_p}{K_p \theta} \left[ 0.9 + \frac{\theta}{12 \tau_p} \right]$$        | $$\theta \left[ \frac{30 + 3 (\theta / \tau_p)}{9 + 20 (\theta / \tau_p)} \right]$$ | —                                              |
| **PID**             | $$\frac{\tau_p}{K_p \theta} \left[ \frac{4}{3} + \frac{\theta}{4 \tau_p} \right]$$ | $$\theta \left[ \frac{30 + 3 (\theta / \tau_p)}{13 + 8 (\theta / \tau_p)} \right]$$ | $$\frac{4 \theta}{11 + 20 (\theta / \tau_p)}$$ |

---

## Sintonización robusta AMIGO

Frente a la falta de robustez de los métodos clásicos como Ziegler-Nichols o Cohen-Coon, el método AMIGO (*Approximate M-constrained Integral Gain Optimization*) optimiza una métrica de rendimiento sujeto a restricciones explícitas de robustez y rechazo de ruido de medición.

### Algoritmo AMIGO-PI
Para plantas con modelo $$G(s) = \frac{K e^{-\theta s}}{\tau s + 1},$$ los parámetros de la estructura PI se calculan como:

$$K_c = \frac{0.15}{K} + \left(0.35 - \frac{\theta \tau}{(\theta + \tau)^2}\right) \frac{\tau}{K \theta}$$

$$\tau_I = 0.35 \theta + \frac{130 \theta \tau^2}{\tau^2 + 12 \theta \tau + 7 \theta^2}$$

Para sistemas integradores puros del tipo $$G(s) = \frac{K e^{-\theta s}}{s}$$los parámetros se simplifican a:

$$K_c = \frac{0.35}{K \theta}, \quad \tau_I = 13.4 \theta$$

### Algoritmo AMIGO-PID
Para la versión completa PID aplicada sobre $$G(s) = \frac{K e^{-\theta s}}{\tau s + 1},$$ las ecuaciones corresponden a:

$$K_c = \frac{1}{K} \left(0.2 + 0.45 \frac{\tau}{\theta}\right)$$

$$\tau_I = \left( \frac{0.40 \theta + 0.8 \tau}{\theta + 0.1 \tau} \right) \theta, \quad \tau_D = \frac{0.50 \theta \tau}{0.3 \theta + \tau}$$

Si la planta presenta comportamiento integrador $$G(s) = \frac{K e^{-\theta s}}{s}$$ la sintonización adopta la forma:

$$K_c = \frac{0.45}{K}, \quad \tau_I = 80 \theta, \quad \tau_D = 0.50 \theta$$

---

## Asignación de polos

La sintonización por asignación de polos establece que la ecuación característica del sistema en lazo cerrado coincida con un polinomio deseado. El uso de los polinomios óptimos ITAE (*Integral of Time-weighted Absolute Error*) asegura la minimización del error acumulado en el tiempo y un control riguroso del sobreimpulso, garantizando una respuesta rápida y adecuadamente amortiguada.

La siguiente familia de polinomios caracteriza la dinámica deseada en función de la frecuencia natural $\omega_n$:

*   **1.er orden**: 
    $$s + \omega_n$$
*   **2.º orden**: 
    $$s^2 + 1.4 \omega_n s + \omega_n^2$$
*   **3.er orden**: 
    $$s^3 + 1.75 \omega_n s^2 + 2.15 \omega_n^2 s + \omega_n^3$$
*   **4.º orden**: 
    $$s^4 + 2.1 \omega_n s^3 + 3.4 \omega_n^2 s^2 + 2.7 \omega_n^3 s + \omega_n^4$$
*   **5.º orden**: 
    $$s^5 + 2.8 \omega_n s^4 + 5 \omega_n^2 s^3 + 5.5 \omega_n^3 s^2 + 3.4 \omega_n^4 s + \omega_n^5$$
*   **6.º orden**: 
    $$s^6 + 3.25 \omega_n s^5 + 6.6 \omega_n^2 s^4 + 8.6 \omega_n^3 s^3 + 7.45 \omega_n^4 s^2 + 3.95 \omega_n^5 s + \omega_n^6$$

---

## Óptimos analíticos

Los métodos de sintonización analítica buscan satisfacer criterios explícitos de desempeño dinámico, optimizando índices de error integral o garantizando una estructura de control por modelo interno.

### Método ITAE por tabulación

El criterio ITAE permite ajustar los parámetros dependiendo de si el objetivo prioritario del bucle es el seguimiento de referencia (*Set point*) o el rechazo a perturbaciones en la carga (*Disturb.*).

| Tipo de Controlador | Tipo de Respuesta | Ganancia Proporcional ($K_c$)                                | Tiempo Integral ($\tau_I$)                                      | Tiempo Derivativo ($\tau_D$)                            |
| :------------------ | :---------------- | :----------------------------------------------------------- | :-------------------------------------------------------------- | :------------------------------------------------------ |
| **P**               | Perturbación      | $$\frac{0.49}{K} \left(\frac{\theta}{\tau}\right)^{1.084}$$  | —                                                               | —                                                       |
| **PI**              | Set point         | $$\frac{0.586}{K} \left(\frac{\theta}{\tau}\right)^{0.916}$$ | $$\frac{\tau}{1.03 - 0.165 (\theta / \tau)}$$                   | —                                                       |
| **PI**              | Perturbación      | $$\frac{0.859}{K} \left(\frac{\theta}{\tau}\right)^{0.977}$$ | $$\frac{\tau}{0.674} \left(\frac{\theta}{\tau}\right)^{0.680}$$ | —                                                       |
| **PID**             | Set point         | $$\frac{0.965}{K} \left(\frac{\theta}{\tau}\right)^{0.855}$$ | $$\frac{\tau}{0.796 - 0.147 (\theta / \tau)}$$                  | $$0.308 \tau \left(\frac{\theta}{\tau}\right)^{0.929}$$ |
| **PID**             | Perturbación      | $$\frac{1.357}{K} \left(\frac{\theta}{\tau}\right)^{0.947}$$ | $$\frac{\tau}{0.842} \left(\frac{\theta}{\tau}\right)^{0.738}$$ | $$0.381 \tau \left(\frac{\theta}{\tau}\right)^{0.995}$$ |

### Control por modelo interno (IMC)

El método IMC simplifica el diseño al reducir la sintonización a la manipulación de un único parámetro elegible por el usuario, \\(\lambda\\), el cual representa la constante de tiempo en lazo cerrado deseada. La selección de \\(\lambda\\) establece un compromiso entre velocidad y agresividad del control: un valor menor de \\(\lambda\\) genera una respuesta más rápida pero una acción de control más agresiva.

La función de transferencia del controlador ajustado mediante IMC adopta la forma general:

$$g_c(s) = K_c \left[ \frac{\tau_I \tau_D s^2 + \tau_I s + 1}{\tau_I s} \right] \left[ \frac{1}{\tau_F s + 1} \right]$$

Las pautas de diseño para la selección de \\(\lambda\\) sugieren los siguientes umbrales:

*   **Factorización pasa-todo y \\(q(s)\\) semipropia**: Se recomienda seleccionar \\(\lambda > 0.25 \theta\\).
*   **Sin factorización pasa-todo y \\(q(s)\\) impropia**: Se recomienda seleccionar \\(\lambda > 0.80 \theta\\).
*   **Sistemas donde se desprecia el tiempo muerto**: Se sugiere elegir \\(\lambda > 1.70 \theta\\).

---

## Estructuras de controladores PID

En la práctica industrial y de simulación existen dos formulaciones estándar para los controladores PID: la estructura paralela y la estructura ideal (o de serie). La equivalencia de parámetros entre ambas representaciones es indispensable para trasladar los cálculos teóricos a las plataformas de implementación.

### Formulaciones matemáticas

*   **Estructura Paralela**:
    $$U(s) = \left( K_p + \frac{K_i}{s} + K_d s \right) E(s)$$
*   **Estructura Ideal**:
    $$U(s) = K_p \left( 1 + \frac{1}{T_i s} + T_d s \right) E(s)$$

### Conversión de parámetros

Para transformar los parámetros calculados en formato Ideal (\\(K_p, T_i, T_d\\)) hacia el formato Paralelo (\\(K_p, K_i, K_d\\)), se emplean las relaciones:

$$K_i = \frac{K_p}{T_i} \implies T_i = \frac{K_p}{K_i}$$

$$K_d = K_p T_d \implies T_d = \frac{K_d}{K_p}$$

---

## Comparativa del desempeño

El comportamiento de los bucles de control ajustados mediante las diferentes metodologías presenta marcadas variaciones operativas ante entradas escalón y perturbaciones externas:

1.  **Ziegler-Nichols**: Exhibe la respuesta más rápida en el tiempo de subida, pero genera sobreimpulsos elevados (superiores al 25%-50%) y oscilaciones sostenidas, lo que puede comprometer el margen de estabilidad y desgastar los elementos finales de control.
2.  **Cohen-Coon**: Mejora la respuesta frente a transitorios cuando el retardo \\(t_m\\) es pronunciado, reduciendo las oscilaciones pero manteniendo cierto nivel de sobreimpulso.
3.  **AMIGO y SIMC**: Proveen una respuesta marcadamente equilibrada. Minimizan la amplificación del ruido de medición en alta frecuencia y garantizan robustez ante desviaciones en los parámetros de la planta.
4.  **IMC**: Permite una respuesta monotónicamente creciente o con sobreimpulso prácticamente nulo ante cambios en el valor de consigna, ofreciendo un control de suavidad ajustable mediante el parámetro \\(\lambda\\) y una recuperación limpia ante perturbaciones.


<iframe width="560" height="315" src="https://www.youtube.com/embed/4IvfZRGKmyY?si=t4P9RFZDeD92ONMV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
[⬅️ Anterior](PAG3.md) | [Siguiente ➡️](PAG5.md)


>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   