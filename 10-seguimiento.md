---
titulo: "Seguimiento de objetos"
curso: "Visión por computador"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/vision-por-computador/10-seguimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguimiento de objetos

*La sustracción de fondo del capítulo anterior entrega, cuadro por cuadro, cajas anónimas: no sabe si la caja de ahora es la ficha de hace un instante. Este capítulo les pone identidad. Parte de los seguidores clásicos (plantillas, mean shift, KLT), construye el seguimiento por detección, deduce el filtro de Kalman de velocidad constante con números reales, asocia detecciones con IoU y el método húngaro (*Hungarian method*), compara SORT, DeepSORT y ByteTrack, mide qué pasa cuando dos fichas se tapan y cómo se evalúa un seguidor, y termina con lo que pedía la app desde el principio: contar cuántos objetos cruzan una línea dibujada sobre la cámara, en cada sentido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/10-seguimiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Seguir un objeto: plantillas, *mean shift* y KLT

> **Imagínalo así.** Estás en una estación de tren y una amiga te espera con un abrigo rojo. No necesitas reconocerla de nuevo en cada instante: sabes dónde estaba hace un segundo, sabes que camina a paso normal y buscas el abrigo rojo cerca de donde debería estar. Seguir es eso: **no** volver a buscar en toda la imagen, sino buscar cerca de donde la predicción dice que estará, y quedarte con la misma identidad.

**Detectar** responde «¿qué hay en este cuadro?». **Seguir** (*tracking*) responde otra cosa: «¿cuál de lo que hay es el que ya conocía?». Detectar da cajas sin nombre; seguir les da una **identidad** (un número, *ID*) que se conserva a lo largo del video, y de la identidad salen la trayectoria, la velocidad y la cuenta de objetos distintos. Contar cuántas fichas cruzan una línea no es lo mismo que contar cuántas cajas aparecen sobre ella: una ficha puede estar en 20 cuadros seguidos y ser una sola.

Antes de las redes de detección había tres familias de seguidores de un objeto que se escoge a mano en el primer cuadro:

- **Seguimiento por plantilla** (*template matching*): se recorta el objeto del primer cuadro y en el siguiente se busca la posición donde la imagen más se le parece, por la correlación o por la suma de diferencias cuadradas. Es simple y falla si el objeto rota, cambia de tamaño o de brillo.
- ***Mean shift*** (Comaniciu, Ramesh y Meer, 2000): el objeto se describe por el histograma de color de su región (el del [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html)) y en cada cuadro la ventana se mueve hacia donde el histograma se parece más, subiendo por el «mapa de probabilidad» del color con pasos hacia el centro de masa, hasta que deja de moverse. **CamShift** (*Continuously Adaptive Mean Shift*, Bradski, 1998) lo adapta para que la ventana cambie de tamaño y orientación. Tolera rotaciones y deformaciones, pero se confunde si el fondo tiene el mismo color.
- **KLT** (Kanade-Lucas-Tomasi): el flujo óptico del [capítulo 9](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html) aplicado a unas cuantas esquinas del objeto, que se siguen de cuadro en cuadro. Es preciso y rápido, pero cada punto es independiente: los puntos se pierden con las **oclusiones** (*occlusions*, cuando otro objeto tapa al que se sigue) y no hay noción de «el objeto» como un todo.

Los tres comparten una limitación: seguir lo que **tú** escogiste en el primer cuadro. No saben cuándo aparece un objeto nuevo ni cuándo uno sale, y si lo pierden no se recuperan. Para un sistema que debe contar lo que cruza una línea, con objetos que entran y salen, hace falta otra estructura.

## Seguimiento por detección: detectar en cada cuadro y asociar

La estructura que dominó el área en la última década se llama **seguimiento por detección** (*tracking by detection*) y separa el problema en dos:

1. **Un detector** produce, en cada cuadro, una lista de cajas. Puede ser la sustracción de fondo del capítulo 9, un detector clásico o una red como las del [capítulo 8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html). Al seguidor le da lo mismo cómo se obtuvieron: solo ve cajas.
2. **Un seguidor** mantiene una lista de **pistas** (*tracks*), cada una con su identidad y su estado (posición, velocidad), y en cada cuadro decide qué caja nueva corresponde a qué pista.

Cada cuadro repite el ciclo que muestra la figura: **predecir** dónde debería estar cada pista, **asociar** las cajas detectadas con las predicciones y **actualizar** las pistas con lo que se vio. Los casos que no encajan tienen su regla: una caja sin pista crea una **pista nueva** (tentativa, porque puede ser un falso positivo), una pista sin caja sigue **a ciegas** con su predicción un número limitado de cuadros, y una pista que lleva demasiado a ciegas se borra.

*Diagrama: **El ciclo de cada cuadro.** Las pistas vivas se predicen con el filtro de Kalman (Δt = 1/15 s); las detecciones del cuadro se asocian con las predicciones usando IoU y el método húngaro (IoU mínimo 0,3). Los pares actualizan el filtro con la medición. Una detección sin pista crea una pista tentativa, que se confirma con 3 aciertos seguidos; una pista sin detección sigue a ciegas con la predicción y se borra si pasa más de 10 cuadros sin ver nada. Al final, las pistas confirmadas que cruzan la línea de conteo suben el contador.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-1))

Los parámetros de partida del curso, que usan los laboratorios y la práctica, son: **IoU mínimo 0,3**, **3 aciertos** para confirmar una pista, **10 cuadros** a ciegas como máximo y un filtro de Kalman de velocidad constante con **Δt = 1/15 s**. El filtro es el tema de la sección siguiente.

## Predecir la posición siguiente: el filtro de Kalman a fondo está en Robótica

> **Imagínalo así.** Sabes que tu amiga camina a 1,4 m/s hacia la salida y la perdiste de vista dos segundos detrás de una columna. No dices «no sé dónde está»: dices «a unos 3 metros más allá». Cuando reaparece, no la crees ciegamente en el lugar donde la ves (podrías haberla confundido con otra persona): mezclas lo que predijiste con lo que ves, y confías más en uno u otro según cuánto te fíes de cada uno. Eso es el filtro de Kalman.

El **filtro de Kalman** (Rudolf Kalman, 1960) es la forma óptima de mezclar una predicción con una medición ruidosa cuando todo es lineal y el ruido es gaussiano. Se trata a fondo en [Robótica, cap. 8 «Estimación bayesiana y el filtro de Kalman»](https://aaramirez.github.io/robotica/08-filtro-de-kalman.html), y el mapeo y localización simultáneos (*SLAM*) en [Robótica, cap. 10 «Mapeo y SLAM»](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html); aquí se deduce lo que el seguimiento necesita, con los números del video de muestra.

**El modelo.** Cada eje (x e y) se trata por separado. El estado es la posición y la velocidad, $\mathbf{x} = (p, v)^\top$, y se supone que la velocidad es **constante** salvo pequeñas sacudidas al azar (una aceleración desconocida $a$ de varianza $\sigma_a^2$). En un intervalo $\Delta t$:

$$
\mathbf{x}_k = F\,\mathbf{x}_{k-1} + \mathbf{w}_k, \qquad F = \begin{pmatrix} 1 & \Delta t \\ 0 & 1 \end{pmatrix}, \qquad \mathbf{w}_k \sim \mathcal{N}(0, Q)
$$

La aceleración $a$ mueve la posición $\tfrac12 a\,\Delta t^2$ y la velocidad $a\,\Delta t$, es decir, $\mathbf{w} = a\,(\Delta t^2/2,\ \Delta t)^\top$, y su covarianza es el producto exterior:

$$
Q = \sigma_a^2 \begin{pmatrix} \Delta t^4/4 & \Delta t^3/2 \\ \Delta t^3/2 & \Delta t^2 \end{pmatrix}
$$

La **medición** es la posición de la caja detectada con ruido, $z_k = H\mathbf{x}_k + v_k$ con $H = (1\ \ 0)$ y $v_k \sim \mathcal{N}(0, R)$, $R = \sigma^2$. Con σ = 1,5 px, $R = 2{,}25$ px². El estado se describe con una media $\hat{\mathbf{x}}$ y una covarianza $P$ (la incertidumbre).

**Predecir.** Si el estado era $\hat{\mathbf{x}}$ con covarianza $P$, la predicción corre el estado con $F$ y **agranda** la incertidumbre porque pasó el tiempo y hubo una sacudida posible:

$$
\hat{\mathbf{x}}^- = F\hat{\mathbf{x}}, \qquad P^- = F P F^\top + Q
$$

**Actualizar.** Llega la medición $z$. La predicción dice «la posición es $\hat p^-$ con varianza $P^-_{11}$» y la medición dice «es $z$ con varianza $R$». Son dos estimaciones gaussianas de lo mismo; la mejor combinación pondera cada una por el inverso de su varianza:

$$
\hat p = \frac{R\,\hat p^- + P^-_{11}\,z}{P^-_{11} + R} = \hat p^- + K\,(z - \hat p^-), \qquad K = \frac{P^-_{11}}{P^-_{11} + R}
$$

y la varianza resultante es $P_{11} = (1 - K)\,P^-_{11}$, siempre menor que las dos de partida. Esa $K$ es la **ganancia de Kalman** (*Kalman gain*): cerca de 0 si la medición es ruidosa (confía en la predicción), cerca de 1 si la predicción es incierta (confía en la medición). En forma matricial, con la **innovación** (*innovation*) $y = z - H\hat{\mathbf{x}}^-$ y su covarianza $S = H P^- H^\top + R$:

$$
K = P^- H^\top S^{-1}, \qquad \hat{\mathbf{x}} = \hat{\mathbf{x}}^- + K\,y, \qquad P = (I - K H)\,P^-
$$

Lo importante es que $K$ tiene **dos** componentes: una para la posición y otra para la **velocidad**. El filtro no mide la velocidad; la deduce de que la posición medida difiere de la predicha y de que $P^-_{12}$, la correlación entre posición y velocidad, es grande (si la ficha está más adelante de lo esperado, quizás va más rápido de lo supuesto).

**Con números.** Una pista nace en una detección en $p = 100$ con velocidad desconocida: $\hat v = 0$, $P = \operatorname{diag}(2{,}25;\ 3600)$ (desviación de 60 px/s). Con $\Delta t = 1/15$ s y $\sigma_a = 30$ px/s²:

$$
P^- = FPF^\top + Q = \begin{pmatrix} 2{,}25 + 3600/225 + 0{,}004 & 3600/15 + 0{,}13 \\ 240{,}13 & 3600 + 4 \end{pmatrix} = \begin{pmatrix} 18{,}25 & 240{,}13 \\ 240{,}13 & 3604 \end{pmatrix}
$$

La predicción tiene varianza 18,25 en la posición (σ = 4,3 px): la velocidad desconocida ya la ensanchó. En el siguiente cuadro llega una medición $z = 103{,}5$:

$$
K = \frac{1}{20{,}5}\begin{pmatrix} 18{,}25 \\ 240{,}13 \end{pmatrix} = \begin{pmatrix} 0{,}890 \\ 11{,}71\ \text{s}^{-1} \end{pmatrix}, \qquad \hat p = 100 + 0{,}890 \cdot 3{,}5 = 103{,}12, \qquad \hat v = 0 + 11{,}71 \cdot 3{,}5 = 41{,}0\ \text{px/s}
$$

La varianza de la posición baja de 18,25 a 2,00 y la de la velocidad de 3604 a 792. En un solo paso el filtro aprendió que la ficha se mueve a unos 41 px/s (la real es 50): con unos pocos cuadros más converge. El diagrama muestra la fusión de las dos gaussianas.

*Diagrama: **Fusión de predicción y medición.** La predicción (curva ancha, media 100 y varianza 18,25) y la medición (media 103,5 y varianza 2,25) se combinan en una estimación más estrecha que ambas (media 103,12 y varianza 2,00), cerca de la medición porque es la más confiable. Al lado, las cuentas del ejemplo: ganancia de posición 0,890, de velocidad 11,7 s⁻¹, velocidad estimada 41,0 px/s y varianza de la velocidad de 3604 a 792.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-2))

Qué hace el filtro cuando **no hay medición** (la pista va a ciegas) es solo el paso de predecir: la posición avanza con la velocidad que ya aprendió y la incertidumbre crece cuadro a cuadro. Esa es la ventaja frente a un seguidor sin predicción, que deja la caja donde la vio por última vez.

> **Laboratorio interactivo: Fichas que se mueven y se cruzan: la predicción, la asociación y las identidades**
>
> El laboratorio corre el seguimiento sobre las **detecciones simuladas** de las tres fichas del video de muestra: la posición verdadera más un ruido normal de σ = 1,5 px y un 5 % de pérdidas, con semilla fija (42), así que verás lo mismo que cualquier lector. En el cuadro principal, las detecciones, la predicción de Kalman y las pistas con su identidad; abajo, la tabla de IoU entre pistas y detecciones con los pares que escogió el método húngaro, y una línea de tiempo de identidades en la que puedes hacer clic para saltar a un cuadro. Con los valores de partida, y llevando el cuadro al 149 para ver el total de todo el video, hay 282 posiciones verdaderas, 6 detecciones perdidas, ninguna pista falsa, ningún cambio de identidad y 3 identidades en total: una exactitud de seguimiento (MOTA, *multiple object tracking accuracy*) de 97,9 %. La lectura agrega el error de posición (raíz del error cuadrático medio): 1,3 px en la pista y 2,1 px en la detección cruda, o sea, el filtro quita casi la mitad del ruido. Cambia el modelo a «sin predicción» y deja activa la fusión de cajas (la roja y la azul se rozan en los cuadros 69 a 73): aparecen 3 cambios de identidad y 7 identidades, MOTA baja a 65,2 % y el error de la pista iguala al de la detección cruda (2,1 px). Vuelve a Kalman y rompe el seguimiento de dos maneras: con el ruido σ = 3 salen 5 identidades, 7 cambios y MOTA 67,4 % (con σ = 4, 11 identidades, 9 cambios y 22,3 %), y con solo 3 cuadros sin ver que se toleran salen 5 identidades, 2 cambios y 94,7 %. Mueve σa: con 5 el error de la pista baja a 1,0 px, con 30 es 1,3 px y con 300 sube a 1,8 px, y además aparecen 4 identidades, 1 cambio de identidad y MOTA 92,9 % (con 5 y con 30 sigue en 97,9 %). Un filtro que admite aceleraciones enormes deja de fiarse de su velocidad y sigue peor.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-lab-1

## Asociar detecciones con IoU y el método húngaro (está en Investigación de operaciones)

Para decidir qué caja nueva corresponde a qué pista hace falta una **medida de parecido** entre una caja predicha y una detectada. La más usada es la **intersección sobre unión** (*intersection over union*, IoU o índice de Jaccard):

$$
\mathrm{IoU}(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert} = \frac{\lvert A \cap B \rvert}{\lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert}
$$

Vale 1 si las cajas coinciden y 0 si no se tocan. Para cajas alineadas con los ejes, la intersección es el producto de los solapes en cada eje, $\max(0,\ \min(x_2, x_2') - \max(x_1, x_1'))$ y lo mismo en y. Con dos cajas iguales de 20 × 20 px desplazadas $d$ píxeles en un solo eje, la intersección es $(20 - d) \cdot 20$ y la unión $800 - (20 - d)\cdot 20$, de modo que $\mathrm{IoU} = (20 - d)/(20 + d)$: 0,714 con 3,33 px (lo que avanza una ficha en un cuadro), 0,5 con 6,67 px, 0,333 con 10 px y cero a 20 px. Por eso el umbral de 0,3 admite que la caja se haya movido hasta unos 11 px (más de tres cuadros) respecto de la predicción, pero rechaza al vecino de al lado: en el roce, la roja y la azul están separadas 12 px en vertical y su IoU es $(20 \cdot 8)/(800 - 160) = 0{,}25$, menor que 0,3.

*Diagrama: **IoU de dos cajas de 20 × 20 px.** Cuanto más se desplaza una caja, menos se encima: 1,00, 0,714, 0,500, 0,333 y 0,000 con desplazamientos de 0, 3,33, 6,67, 10 y 20 px. Abajo, la fórmula para cajas iguales y el caso del roce de la roja y la azul: 12 px de separación vertical dan IoU 0,25 y por eso no se emparejan.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-3))

Con $m$ pistas y $n$ detecciones se arma una matriz de costos $C_{ij} = 1 - \mathrm{IoU}(\text{pista}_i, \text{detección}_j)$ y se busca el **emparejamiento de costo total mínimo**, donde cada pista tiene a lo sumo una detección y viceversa. Es el **problema de asignación** (*assignment problem*), que se estudia a fondo en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/07-transporte-y-asignacion.html). La tentación es ir de lo más seguro a lo menos (**voraz**, *greedy*: tomar el par de mayor IoU, quitarlo, repetir), pero puede dejar a otra pista con una pareja pésima:

*Diagrama: **Voraz contra húngaro.** Con la matriz de IoU $[[0{,}62;\ 0{,}55],[0{,}58;\ 0{,}05]]$, el voraz toma A con la detección 1 (0,62) y deja a B con la 2 (0,05): total 0,67. El húngaro ve que A con la 2 (0,55) y B con la 1 (0,58) suman 1,13 y las dos pistas quedan bien emparejadas.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-4))

El **método húngaro** (Harold Kuhn, 1955, a partir de trabajos de los matemáticos húngaros Kőnig y Egerváry; con la variante de James Munkres, 1957) encuentra el óptimo en tiempo $O(n^3)$: unos pocos cientos de operaciones para 10 objetos. Después de la asignación se **descartan** los pares con IoU menor que el mínimo (0,3), que pasan a ser «pista sin detección» y «detección sin pista». En Python es una sola función, `scipy.optimize.linear_sum_assignment`, la que usa la práctica del final.

## SORT, DeepSORT y ByteTrack

Con lo anterior ya se puede describir la familia de seguidores por detección que domina las aplicaciones de video:

- **SORT** (*Simple Online and Realtime Tracking*, Bewley y colaboradores, 2016) es exactamente el ciclo de este capítulo: un Kalman de velocidad constante por pista, una asociación con IoU y el método húngaro, y las reglas de nacimiento y muerte de pistas. No usa la apariencia de los objetos, solo geometría. Es rápido y fue el primero que mostró que un seguidor así de simple compite con métodos mucho más pesados cuando el detector es bueno. Su debilidad: tras una oclusión larga, el IoU ya no sirve y la identidad cambia.
- **DeepSORT** (Wojke, Bewley y Paulus, 2017) le agrega una **descripción de apariencia**: una red neuronal pequeña convierte el recorte de cada detección en un vector, y la distancia entre vectores (coseno) se combina con la geometría. Así se puede reconocer a la misma persona después de que se tapó, a costa de ejecutar una red por cada detección.
- **ByteTrack** (Zhang y colaboradores, 2022) conserva SORT y cambia una idea del detector: en vez de tirar las detecciones de baja confianza, las usa en una **segunda asociación** con las pistas que se quedaron sin pareja en la primera. Un objeto medio tapado suele tener una confianza baja, y sus cajas rescatadas mantienen viva su identidad, sin necesidad de apariencia.

*Diagrama: **Tres seguidores por detección.** SORT: Kalman e IoU con húngaro, sin apariencia. DeepSORT: suma un vector de apariencia de una red de reidentificación y asocia por cascada de edad. ByteTrack: conserva SORT y añade una segunda asociación para las detecciones de baja confianza. Cada uno agrega una pieza al anterior.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-7))

El seguidor de este capítulo es un SORT con tres detalles propios del curso: la confirmación de las pistas por 3 aciertos, la regla de no corregir el filtro con una caja que mide más de **1,6 veces** el área de la pista (una caja fundida de dos objetos no es una medición confiable de ninguno; la regla está en el laboratorio y la práctica no la necesita) y la **histéresis** (*hysteresis*) del conteo.

## Oclusiones, cambios de identidad y métricas de seguimiento

La roja y la azul del video se cruzan hacia $x = 172$ a los 4,75 s (el cuadro 71): sus cajas se tocan, se **fusionan** en una sola mancha entre los cuadros 69 y 73 y luego se separan. El detector entrega una sola caja donde había dos, y el seguidor debe decidir qué hacer. Dos fallos clásicos:

- **Cambio de identidad** (*identity switch*, IDSW): la pista que seguía a la roja termina siguiendo a la azul, o una ficha vuelve a aparecer con un número nuevo. Es el error que más daña un conteo: una persona que cruza la línea con dos identidades se cuenta dos veces.
- **Fragmentación** (*fragmentation*): una pista se interrumpe y reaparece con otra identidad, aunque el objeto no cambió.

El Kalman salva la oclusión así: durante los cuadros fundidos, cada pista sigue **a ciegas** con la velocidad que ya aprendió (+50 y −50 px/s) y, al separarse, las cajas caen sobre las predicciones, con IoU por encima de 0,3. Un seguidor sin predicción deja la caja donde la vio: después de cinco cuadros a ciegas, la roja avanzó unos 16 px y el IoU con su caja guardada es de 0,09, menor que el umbral, y se crea una identidad nueva. La regla del 1,6 evita además que la caja fundida (más grande) arrastre la estimación del filtro hacia un punto intermedio.

*Diagrama: **El cruce de la roja y la azul, con y sin Kalman.** Posición en x contra número de cuadro. Entre los cuadros 69 y 73 las cajas se funden en una. Arriba, sin predicción: la caja guardada se queda quieta y al reaparecer el IoU es 0,09, menor que 0,3, así que nace una identidad nueva. Abajo, con Kalman, la predicción sigue la velocidad de cada pista, el IoU supera 0,3 y las dos identidades se conservan.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-5))

Para saber si un seguidor es bueno hay que medirlo contra una **verdad** (cuáles objetos hay y con qué identidad en cada cuadro). Las métricas clásicas, las de **CLEAR MOT** (de *Classification of Events, Activities and Relationships*, la campaña de evaluación donde nacieron; Bernardin y Stiefelhagen, 2008), cuentan en cada cuadro:

- **FN** (falsos negativos): objetos verdaderos que ninguna pista cubre.
- **FP** (falsos positivos): pistas que no corresponden a ningún objeto.
- **IDSW** (cambios de identidad): veces que la pista asignada a un objeto verdadero cambia.

y las reúnen en la **exactitud de seguimiento** (MOTA):

$$
\mathrm{MOTA} = 1 - \frac{\mathrm{FN} + \mathrm{FP} + \mathrm{IDSW}}{\mathrm{GT}}
$$

donde GT (*ground truth*, la verdad) es el número total de objetos verdaderos sumados sobre todos los cuadros. En el laboratorio de arriba, con los valores de partida y el cuadro en el 149, GT = 282 (la suma de fichas dentro del cuadro en los 150 cuadros), FN = 6, FP = 0 e IDSW = 0, así que $\mathrm{MOTA} = 1 - 6/282 = 97{,}9\,\%$; sin predicción y con la fusión de cajas aparecen 3 cambios de identidad y 7 identidades en total, y MOTA baja a 65,2 %. MOTA premia mucho el detector y poco la identidad. Por eso hay otras métricas más recientes: **IDF1** (*identification F1*, Ristani y colaboradores, 2016), que mide qué parte del tiempo cada objeto conserva su identidad, y **HOTA** (*Higher Order Tracking Accuracy*, Luiten y colaboradores, 2021), que equilibra detección y asociación en una sola cifra.

## Contar los objetos que cruzan una línea

Con identidades estables, contar es geometría. Se dibuja un segmento de línea de $A$ a $B$ y se cuenta cuántas pistas lo atraviesan en cada sentido. Para cada pista se calcula la **distancia con signo** de su centro $P$ a la recta, con el producto cruz:

$$
s = \frac{(B - A) \times (P - A)}{\lVert B - A \rVert} = \frac{(B_x - A_x)(P_y - A_y) - (B_y - A_y)(P_x - A_x)}{\lVert B - A \rVert}
$$

El signo dice de qué lado está; el valor absoluto, a cuántos píxeles. Una pista **cruza** cuando su lado cambia. Pero un centro que tiembla justo sobre la línea cambiaría de signo varias veces y se contaría de más. La solución es la **histéresis**: el lado solo cambia cuando $s$ pasa de menos de $-2$ a más de $+2$ px (o al revés); dentro de la banda de ±2 px se conserva el lado anterior. Se cuentan solo las pistas **confirmadas** (con 3 aciertos), para que una caja de ruido no sume.

*Diagrama: **Conteo de cruces con la línea x = 160.** El lado A es la izquierda y el B la derecha. Con una banda de histéresis de ±2 px, la pista 1 (verde) cruza de A a B en el cuadro 57, la 2 (roja) de A a B en el 69 y la 3 (azul) de B a A en el 76. Los cruces reales ocurren en los cuadros 57, 68 y 75: el 69 y el 76 son los cruces reales 68 y 75 retrasados por la histéresis de ±2 px.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-diagrama-6))

En el video de muestra la línea es $x = 160$ y el resultado es **2 hacia la derecha y 1 hacia la izquierda**, con 3 identidades: la verde y la roja (de izquierda a derecha) y la azul (de derecha a izquierda). Es el número que debe dar el laboratorio siguiente y el que sale de la práctica. Con un seguimiento más débil el conteo cambia: en la práctica, si cambias la matriz de transición del filtro por la identidad (la pista no avanza entre cuadros, como un seguidor sin predicción), el script cuenta 0 y 0 con 47 identidades; y en el laboratorio de la app, con una tolerancia de solo 3 cuadros a ciegas la azul se pierde en el roce y el resultado es 2 y 0 con 6 identidades (la práctica con `MAX_EDAD = 3` no es idéntica a esa tubería y da 2 y 1 con 3 identidades).

> **Laboratorio interactivo: La app del curso: dibuja una línea sobre el video (o tu cámara) y cuenta lo que la cruza**
>
> Es la tubería completa de los dos capítulos: sustracción de fondo, detección de cajas, seguimiento con Kalman y asociación húngara, y conteo de cruces en cada sentido. Elige la fuente (el video de muestra o tu cámara, solo si pulsas «Usar mi cámara»; nada sale del equipo), mueve los dos extremos de la línea (con el ratón sobre el lienzo o con los cuatro deslizadores) y pulsa «Reproducir». Cada recuadro cambia de color según el estado de su pista: una pista normal, una que ya se contó y una que va a ciegas. Pulsa «Procesar todo el video» para ver el resultado final: **2 hacia la derecha y 1 hacia la izquierda**, con la nota «coincide con la cuenta de referencia». Cambia la línea de lugar, mueve el umbral T, el área mínima, el IoU mínimo y los cuadros que se toleran a ciegas, y mira cuándo el conteo deja de coincidir. Con la cámara, tapa un objeto con otro y mira si conserva su identidad.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/10-seguimiento.html#10-lab-2

### Práctica (en la terminal): Sigue las fichas y cuenta cuántas cruzan la línea, con OpenCV y SciPy

Necesitas la carpeta `vision` con el entorno activado y el video generado (`python mesa.py --video`, [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html)). Este script usa una dependencia más, SciPy, para el método húngaro: `pip install scipy` con el entorno activado.

1. Guarda este script como `seguir.py`:

```
"""seguir.py: seguimiento por detección sobre video/ y conteo de lo que cruza la línea x = 160.

Tubería: sustracción de fondo -> cajas -> Kalman de velocidad constante + IoU + método húngaro -> cruces de la línea.
"""
import cv2
import numpy as np
from scipy.optimize import linear_sum_assignment

CUADROS, FPS, DT = 150, 15, 1 / 15
LINEA_X = 160
UMBRAL, AREA_MIN, ALFA = 25, 60, 0.02         # sustracción de fondo
IOU_MIN, MAX_EDAD, MIN_ACIERTOS = 0.3, 10, 3  # asociación y vida de las pistas
SIGMA_MED, SIGMA_ACEL = 1.5, 30.0             # ruido de la medición (px) y aceleración admitida (px/s²)

def detectar(cuadro, fondo):
    """Devuelve las cajas (x, y, w, h) de lo que se movió respecto del fondo y actualiza el fondo."""
    dif = cv2.absdiff(cuadro, cv2.convertScaleAbs(fondo)).max(axis=2)          # el mayor cambio entre canales
    mascara = (dif > UMBRAL).astype(np.uint8)
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_OPEN, np.ones((3, 3), np.uint8))
    cv2.accumulateWeighted(cuadro, fondo, ALFA)                                # fondo = promedio móvil
    n, _, stats, _ = cv2.connectedComponentsWithStats(mascara, connectivity=8)
    alto, ancho = mascara.shape
    cajas = []
    for x, y, w, h, area in stats[1:]:
        toca_borde = x == 0 or y == 0 or x + w == ancho or y + h == alto
        if area >= AREA_MIN and not toca_borde:
            cajas.append((x, y, w, h))
    return cajas

def iou(a, b):
    ix = max(0, min(a[0] + a[2], b[0] + b[2]) - max(a[0], b[0]))
    iy = max(0, min(a[1] + a[3], b[1] + b[3]) - max(a[1], b[1]))
    inter = ix * iy
    return inter / (a[2] * a[3] + b[2] * b[3] - inter)

class Pista:
    """Una pista: un filtro de Kalman de velocidad constante (estado x, y, vx, vy) y su caja."""
    siguiente_id = 1

    def __init__(self, caja):
        x, y, w, h = caja
        self.id = Pista.siguiente_id
        Pista.siguiente_id += 1
        self.w, self.h = w, h
        self.kf = cv2.KalmanFilter(4, 2)
        self.kf.transitionMatrix = np.array([[1, 0, DT, 0], [0, 1, 0, DT], [0, 0, 1, 0], [0, 0, 0, 1]], np.float32)
        self.kf.measurementMatrix = np.array([[1, 0, 0, 0], [0, 1, 0, 0]], np.float32)
        q = SIGMA_ACEL ** 2                                       # ruido de proceso: aceleración al azar
        self.kf.processNoiseCov = q * np.array([[DT**4 / 4, 0, DT**3 / 2, 0], [0, DT**4 / 4, 0, DT**3 / 2],
                                                [DT**3 / 2, 0, DT**2, 0], [0, DT**3 / 2, 0, DT**2]], np.float32)
        self.kf.measurementNoiseCov = np.eye(2, dtype=np.float32) * SIGMA_MED ** 2
        self.kf.errorCovPost = np.diag([SIGMA_MED ** 2, SIGMA_MED ** 2, 60.0 ** 2, 60.0 ** 2]).astype(np.float32)
        self.kf.statePost = np.array([[x + w / 2], [y + h / 2], [0], [0]], np.float32)
        self.aciertos, self.sin_ver, self.confirmada, self.lado = 1, 0, False, 0

    def predecir(self):
        self.kf.predict()
        self.sin_ver += 1

    def actualizar(self, caja):
        x, y, w, h = caja
        self.kf.correct(np.array([[x + w / 2], [y + h / 2]], np.float32))
        self.sin_ver = 0
        self.aciertos += 1
        if self.aciertos >= MIN_ACIERTOS:
            self.confirmada = True

    @property
    def centro(self):
        return float(self.kf.statePost[0, 0]), float(self.kf.statePost[1, 0])

    @property
    def caja(self):
        cx, cy = self.kf.statePre[0, 0], self.kf.statePre[1, 0]     # la predicción de este cuadro
        return (cx - self.w / 2, cy - self.h / 2, self.w, self.h)

def asociar(pistas, cajas):
    """Método húngaro sobre el costo 1 - IoU; descarta las parejas con IoU menor que IOU_MIN."""
    if not pistas or not cajas:
        return []
    costo = np.array([[1 - iou(p.caja, c) for c in cajas] for p in pistas])
    filas, cols = linear_sum_assignment(costo)
    return [(i, j) for i, j in zip(filas, cols) if 1 - costo[i, j] >= IOU_MIN]

def main():
    pistas, cruces = [], {"derecha": 0, "izquierda": 0}
    fondo = None
    rastro = {}
    for k in range(CUADROS):
        cuadro = cv2.imread(f"video/cuadro-{k:03d}.png")
        if fondo is None:
            fondo = cuadro.astype(np.float32)
        cajas = detectar(cuadro, fondo)
        for p in pistas:
            p.predecir()
        parejas = asociar(pistas, cajas)
        usadas = {j for _, j in parejas}
        for i, j in parejas:
            pistas[i].actualizar(cajas[j])
        for j, c in enumerate(cajas):
            if j not in usadas:
                pistas.append(Pista(c))
        pistas = [p for p in pistas if p.sin_ver <= (MAX_EDAD if p.confirmada else 0)]
        for p in pistas:
            if not p.confirmada:
                continue
            rastro.setdefault(p.id, []).append(p.centro)
            dist = p.centro[0] - LINEA_X
            lado = 1 if dist >= 2 else -1 if dist <= -2 else 0      # histéresis de 2 px
            if lado and p.lado and lado != p.lado:
                sentido = "derecha" if lado > 0 else "izquierda"
                cruces[sentido] += 1
                print(f"cuadro {k:3d}: la pista #{p.id} cruza hacia la {sentido}")
            if lado:
                p.lado = lado
    print(f"Cruzaron la línea x = {LINEA_X}: {cruces['derecha']} hacia la derecha, {cruces['izquierda']} hacia la izquierda")
    print(f"Identidades creadas: {Pista.siguiente_id - 1}")

    final = cv2.imread("video/cuadro-100.png")
    cv2.line(final, (LINEA_X, 0), (LINEA_X, 239), (0, 220, 255), 1)
    for id_, pts in rastro.items():
        cv2.polylines(final, [np.array(pts, np.int32).reshape(-1, 1, 2)], False, (255, 120, 0), 1)
        cv2.putText(final, f"#{id_}", (int(pts[0][0]) + 2, int(pts[0][1]) - 8), cv2.FONT_HERSHEY_SIMPLEX, 0.4, (255, 255, 255), 1)
    cv2.imwrite("seguir.png", cv2.resize(final, None, fx=2, fy=2, interpolation=cv2.INTER_NEAREST))

if __name__ == "__main__":
    main()
```

2. Con el entorno activado, ejecútalo:

```
pip install scipy
python seguir.py
```

3. Abre `seguir.png`: la línea amarilla es $x = 160$ y cada trayectoria lleva el número de su pista. Cambia `IOU_MIN` a `0.6`, o `MAX_EDAD` a `2`, y vuelve a ejecutar.

**Qué observar:** el script imprime tres cruces: la pista #1 hacia la derecha en el cuadro 57, la #2 hacia la derecha en el 69 y la #3 hacia la izquierda en el 76 (el 69 y el 76 son los cruces reales 68 y 75 retrasados por la histéresis de ±2 px), y la cuenta final, **2 hacia la derecha y 1 hacia la izquierda**, con **3 identidades creadas**: es lo mismo que cuenta el laboratorio de la app, y lo que cuentan los ojos al mirar el video. En el paso 3, mira cuántas identidades se crean y si la cuenta sigue siendo 2 y 1: eso mide lo robusto que es el seguimiento a sus parámetros.

> **Un caso real.** **Contar personas en una puerta.** Un operador de transporte de la región pone una cámara sobre la puerta de cada vagón para saber cuánta gente entra y sale en cada estación, sin sensores en el piso. Sobre el video corre un detector de personas, un seguidor de la familia SORT asigna una identidad a cada persona y una línea virtual sobre el umbral cuenta los cruces en cada sentido. Lo difícil no es contar: es la **hora punta**, cuando varias personas se tapan entre sí y una identidad que cambia a mitad de la puerta se cuenta dos veces. Por eso lo que se mide no es la exactitud del detector sino el error del conteo contra una cuenta manual en un tramo grabado, con la luz y el ángulo reales de cada estación. Y como son personas, la decisión de grabarlas, qué se guarda y por cuánto tiempo no es un detalle técnico: se resuelve con el aviso a los usuarios y guardando solo el número, no el video (la discusión está en [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html)).

## La idea clave

**Seguir** no es detectar de nuevo en cada cuadro, sino **conservar la identidad**. Cada pista lleva un **filtro de Kalman** que **predice** dónde estará (con velocidad constante y una incertidumbre que crece mientras no ve nada) y, cuando llega la medición, la **mezcla** ponderando por confianza con la ganancia $K = P^-/(P^- + R)$. Las detecciones del cuadro se **asocian** con las predicciones por **IoU** y el **método húngaro**, que escoge el conjunto de parejas de mejor suma total (no el mejor par primero) y descarta las de IoU menor que el mínimo. Lo que no se empareja nace, sigue a ciegas o muere por reglas simples. Con identidades estables, **contar** es geometría: una distancia con signo a la línea y una banda de histéresis. SORT, DeepSORT y ByteTrack son variaciones de este ciclo, y MOTA, IDF1 y HOTA miden qué tan bien funciona. Predecir dónde estará cada objeto y asociar lo detectado con lo predicho: así se conserva la identidad.

## Pruébate

### Pruébate

- **¿En qué se diferencia detectar de seguir, y por qué contar objetos que cruzan una línea necesita seguir?**
  Respuesta: Detectar da cajas en un cuadro, sin memoria. Seguir asocia las cajas de cuadros distintos y les da una identidad; sin ella, una ficha que está en 20 cuadros seguidos sobre la línea se contaría 20 veces.
- **Una pista tiene $P^-_{11} = 18{,}25$ y la medición tiene $R = 2{,}25$. ¿Cuánto vale la ganancia $K$ de la posición y qué significa?**
  Respuesta: $K = 18{,}25 / (18{,}25 + 2{,}25) = 0{,}890$: el filtro corrige el 89 % de la diferencia entre la medición y la predicción, porque la medición es mucho más confiable (varianza 2,25 contra 18,25).
- **Dos cajas de 20 × 20 px están desplazadas 10 px en horizontal. ¿Cuál es su IoU y se emparejan con un mínimo de 0,3?**
  Respuesta: $\mathrm{IoU} = (20 - 10)/(20 + 10) = 0{,}333$: sí, por muy poco. A 11 px o más ya no.
- **¿Por qué el método húngaro y no escoger siempre el par de mayor IoU?**
  Respuesta: Porque el par de mayor IoU puede dejar a otra pista con una pareja pésima; el húngaro minimiza el costo **total**. Con la matriz [[0,62; 0,55], [0,58; 0,05]], el voraz suma 0,67 y el húngaro 1,13.
- **Una pista confirmada pierde su detección durante 4 cuadros. ¿Qué hace el seguidor con la regla de máximo 10 cuadros a ciegas?**
  Respuesta: Sigue avanzándola con la predicción de velocidad constante (sin corregirla), con incertidumbre creciente, y si en los cuadros siguientes aparece una caja con IoU mayor que 0,3 respecto de la predicción, la retoma con la misma identidad. Pasados 10 cuadros sin ver nada, la borra.
- **Un seguidor falla en FN = 10, FP = 0 e IDSW = 2 sobre GT = 200 objetos-cuadro. ¿Cuánto es MOTA?**
  Respuesta: $1 - (10 + 0 + 2)/200 = 0{,}94$, es decir, 94 %.
- **¿Para qué sirve la banda de histéresis de ±2 px en el conteo de la línea?**
  Respuesta: Para que una pista cuyo centro tiembla sobre la línea no cambie de lado varias veces y se cuente de más: el lado solo cambia cuando la distancia con signo cruza de menos de −2 a más de +2.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el filtro de Kalman extendido y el filtro de partículas, y cuándo habría que usarlos en lugar del lineal para seguir un objeto que gira o maniobra?
   Pista: busca «extended Kalman filter vs particle filter tracking».
2. ¿Qué es la distancia de Mahalanobis y cómo la usa DeepSORT, junto con la cascada por edad (*matching cascade*), para decidir qué pistas compiten primero por una detección?
3. ¿Qué es la reidentificación (*re-identification*) de personas y cómo se entrena una red para que dos fotos de la misma persona queden cerca en el espacio de vectores?
4. ¿Cómo se calculan el F1 de identidad (IDF1) y HOTA, que es la media geométrica de la exactitud de detección (DetA) y la de asociación (AssA), y cómo usa MOTChallenge estas métricas para comparar seguidores?
5. ¿Qué hace un seguidor cuando varias cámaras ven la misma escena (seguimiento multicámara), y cómo se resuelve que una persona salga de una cámara y entre a otra?
6. ¿Qué se puede inferir sobre una persona con solo su trayectoria sobre una línea contadora, y qué decisiones de privacidad conviene tomar antes de guardar trayectorias?
   Pista: busca «anonymized trajectory data re-identification risk».

## Para saber más

### Para saber más

- [Bewley y colaboradores, «Simple Online and Realtime Tracking» (SORT, 2016)](https://arxiv.org/abs/1602.00763) · el artículo original, corto y legible, en inglés
- [Wojke, Bewley y Paulus, «Simple Online and Realtime Tracking with a Deep Association Metric» (DeepSORT, 2017)](https://arxiv.org/abs/1703.07402) · la versión con apariencia, en inglés
- [Zhang y colaboradores, «ByteTrack: Multi-Object Tracking by Associating Every Detection Box» (arXiv 2021, ECCV (European Conference on Computer Vision) 2022)](https://arxiv.org/abs/2110.06864) · la segunda asociación para las detecciones de baja confianza, en inglés
- [Luiten y colaboradores, «HOTA: A Higher Order Metric for Evaluating Multi-Object Tracking» (arXiv 2020, IJCV (International Journal of Computer Vision) 2021)](https://arxiv.org/abs/2009.07736) · una métrica que equilibra detección y asociación, en inglés
- [kalmanfilter.net](https://www.kalmanfilter.net/) · el filtro de Kalman con ejemplos numéricos paso a paso, en inglés
- [Ejemplos de OpenCV en Python](https://github.com/opencv/opencv/tree/4.x/samples/python) · incluye un ejemplo del filtro de Kalman con cv2.KalmanFilter, la clase que usa la práctica, en inglés
- [Documentación de SciPy: linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html) · el método húngaro en una función, en inglés
- [Szeliski, Computer Vision: Algorithms and Applications, 2.ª ed.](https://szeliski.org/Book/) · el seguimiento y el flujo en el contexto de toda el área, gratis, en inglés
