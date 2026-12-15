
# Transformaciones de Park y Clarke


Las **transformaciones de Clarke y Park** son herramientas matemáticas fundamentales en el control de motores eléctricos (como el control vectorial) y electrónica de potencia. Su objetivo es simplificar el análisis de sistemas trifásicos convirtiendo tres señales alternas (sinusoidales) en dos señales continuas (constantes en estado estable).   

Estas transformadas fueron formuladas para estudiar máquinas eléctricas.  No obstante, resultan clave para estudiar convertidores de potencia pues facilitan el diseño de los controladores en marcos de referencias estacionarios.

### Transformación de Clarke

Convierte un sistema trifásico estacionario (a, b, c) en un sistema bifásico estacionario ortogonal (alfa-beta), más una componente homopolar (0). Esto reduce la complejidad de 3 .

Ecuaciones directas $$abc \rightarrow \alpha\beta0$$
$$\left[\begin{array}{c} i_{\alpha } \\\\ i_{\beta } \\\\ i_{0} \end{array} \right] = \frac{2}{3}\left[\begin{array}{ccc} 1 & -\frac{1}{2} & -\frac{1}{2} \\\\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \\\\ \frac{1}{2} & \frac{1}{2} & \frac{1}{2}\end{array}\right]\left[\begin{array} i_{a} \\\\ i_{b} \\\\ i_{c} \end{array} \right]$$

Si el sistema está equilibrado, se simplifica asi:

$$i_a + i_b + i_c = 0$$

### Transformación de Park

Toma el sistema bifásico estacionario (alpha, beta) y lo proyecta sobre un sistema de referencia giratorio (d,q) que rota a la misma velocidad angular $$\theta = \omega t$$ que el campo magnético del rotor.

El resultado son **dos variables de corriente continua**, lo que permite usar controladores PID sencillos para controlar el flujo magnético (\(d\)) y el par motor (\(q\)) de forma independiente.

Ecuaciones directas (\(\alpha\beta \rightarrow dq\))

$$\left[\begin{matrix}i_{d}\\\\ i_{q}\end{matrix}\right]=\left[\begin{matrix}\cos (\theta )&\sin (\theta )\\\\ -\sin (\theta )&\cos (\theta )\end{matrix}\right]\left[\begin{matrix}i_{\alpha }\\\\ i_{\beta }\end{matrix}\right]$$

### Invarianza en potencia

Es clave anotar que existen varias transformaciones similares.  Por ejemplo, la matriz puede tener un término $$\sqrt{\frac{2}{3}}$$ en vez de 2/3.  Este aspecto cambia fundamental la invarianza de la transformación.  En el primer caso se trata de una transformación invariante en potencia mientras que en el segundo (con 2/3) se trata de una transformación invariante en amplitud de la tensión.  

> [!TIP]
> Ambas transformaciones están disponibles en PSCAD. Debemos ser muy cuidadosos en el tipo de transformación a utilizar, ya que cada transformación tiene propiedades geométricas diferentes. 

Veamos un ejemplo:

<iframe width="560" height="315" src="https://www.youtube.com/embed/K03DrQ46Zzs?si=iEF89eR4myj2-gEy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
[⬅️ Anterior](PAG2.md) | [Siguiente ➡️](PAG4.md)

>[!NOTE]
   **Grupo de investigación CAFE**
   CAMPOS ELECTROMAGNÉTICOS Y FENÓMENOS ENERGÉTICOS
   Alejandro Garcés Ruiz
   alejandro.garces@utp.edu.co
   