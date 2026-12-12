---
titulo: "Flujo óptico"
curso: "Visión por computador"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Flujo óptico

*Hasta aquí la app mira un cuadro por vez: separa, mide y cuenta lo que ve, pero no sabe nada de lo que pasó un instante antes. Este capítulo le da memoria de un cuadro. Compara dos y mide cuánto y hacia dónde se movió cada parte de la imagen: deduce la ecuación de brillo constante, descubre por qué un borde nunca dice toda la verdad (el problema de la apertura), resuelve Lucas-Kanade como mínimos cuadrados sobre una ventana, lo compara con Horn-Schunck, usa pirámides para que quepan movimientos de 10 píxeles y termina con la solución barata cuando la cámara está quieta: restarle el fondo. Su salida, una caja alrededor de cada cosa que se mueve, es la entrada del seguimiento del capítulo 10.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html.

El material de Computación está en proceso de curado: puede tener errores.

## Movimiento aparente y la hipótesis de brillo constante

> **Imagínalo así.** Vas en un tren y miras el andén por la ventana. Los postes pasan, cada uno a su ritmo, y los más cercanos se ven más rápidos. Lo que tu ojo mide no es el movimiento real de los postes (están quietos) sino cómo se mueven **para ti**, en tu campo visual, de un instante al siguiente. El flujo óptico es ese mapa hecho con números: para cada punto de la imagen, una flecha que dice hacia dónde parece ir entre un cuadro y el siguiente.

El **flujo óptico** (*optical flow*) es el campo de **movimiento aparente** (*apparent motion*) de la imagen: a cada píxel $(x, y)$ le asigna un vector $(u, v)$, el desplazamiento en píxeles que hizo entre un cuadro y el siguiente. En este curso $u$ crece hacia la derecha y $v$ hacia abajo, como $x$ e $y$. La idea de que el movimiento relativo entre un observador y su entorno deja un patrón de flechas en el campo visual viene de la psicología de la percepción (James Gibson); la formulación matemática que usa la visión por computador es de 1981 y es la de este capítulo.

El video de muestra de la mesa fija las escalas. Corre a 15 cuadros por segundo, 1 píxel equivale a 1 mm sobre la mesa y la ficha roja cruza la imagen de izquierda a derecha, de $x = -15$ a $x = 335$, en 7 segundos:

$$
\frac{350\ \text{px}}{7\ \text{s}} = 50\ \text{px/s} = \frac{50}{15} = 3{,}33\ \text{px por cuadro}
$$

Ese 3,33 es lo que el algoritmo debe devolver donde está la ficha roja, y la azul, que viene de la derecha, debe dar $-3{,}33$. Medirlo con una sola imagen es imposible: hace falta una regla que diga qué significa «el mismo punto» en dos cuadros. La más sencilla es la **hipótesis de brillo constante** (*brightness constancy*): un punto de la escena conserva su brillo al moverse. Si en el cuadro $t$ un punto estaba en $(x, y)$ y en el cuadro $t + 1$ está en $(x + u, y + v)$, entonces

$$
I(x + u,\, y + v,\, t + 1) = I(x, y, t)
$$

Para movimientos pequeños se desarrolla el lado izquierdo en serie de Taylor de primer orden alrededor de $(x, y, t)$:

$$
I(x, y, t) + I_x\, u + I_y\, v + I_t \approx I(x, y, t)
$$

donde $I_x$ e $I_y$ son las derivadas espaciales (las del filtro de Sobel del [capítulo 2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html), aquí por diferencias centrales: $I_x = (I(x+1) - I(x-1))/2$) e $I_t = I(t+1) - I(t)$ es el cambio de brillo del píxel entre los dos cuadros. Al restar $I(x, y, t)$ de los dos lados queda la **ecuación de restricción del flujo óptico** (*optical flow constraint equation*):

$$
I_x\, u + I_y\, v + I_t = 0 \qquad\Longleftrightarrow\qquad \nabla I \cdot (u, v) = -I_t
$$

*Diagrama: **Por qué un cambio de brillo en un punto dice cuánto se movió el borde.** A la izquierda, el perfil de brillo de un borde en el cuadro $t$ (curva continua) y en el cuadro $t + 1$ (punteada), desplazado $u$ hacia la derecha. En el punto P, la pendiente de la tangente es $I_x$, el desplazamiento horizontal hasta la curva nueva es $u$ y la caída vertical, $I_t$. Como el brillo no cambió de dueño, $I_t = -I_x u$. A la derecha, la deducción y un ejemplo: con $I_x = 8$ niveles por píxel e $I_t = -27$ niveles por cuadro sale $u = 3{,}4$ px por cuadro, casi lo que avanza la ficha roja.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-1))

Es la ecuación más importante del capítulo y vale la pena leerla con calma. En una dimensión se despeja sola, $u = -I_t / I_x$: si el brillo de un píxel baja 27 niveles entre cuadros y el borde sube 8 niveles por píxel hacia la derecha, el borde se movió $27/8 = 3{,}4$ píxeles hacia la derecha. En dos dimensiones es **una sola ecuación con dos incógnitas** ($u$ y $v$), y esa falta es la protagonista de la sección siguiente.

La hipótesis de brillo constante es una aproximación, y falla en lugares conocidos:

- **Cambios de iluminación**: una sombra que pasa, un destello en una moneda plateada o el parpadeo de una luz cambian el brillo sin mover nada. Por eso la mesa del curso es de paño mate y luz fija.
- **Oclusiones**: un punto que queda tapado no tiene correspondiente en el cuadro siguiente (la roja y la azul del video se tapan un instante).
- **Movimientos grandes**: Taylor solo vale cerca; si el borde se corre más de uno o dos píxeles, la tangente ya no se parece a la curva. Se arregla con pirámides (sección 5).
- **Ruido**: $I_t$ es una resta de dos mediciones ruidosas (el sensor de la mesa tiene σ = 4 niveles por canal) y las derivadas la amplifican. Se arregla promediando sobre una ventana (sección 3).

Y una advertencia de fondo: el flujo óptico no es lo mismo que el movimiento real. Una esfera lisa que gira sobre su eje se mueve de verdad pero su imagen no cambia (flujo cero), y una esfera quieta con una luz que se desplaza tiene flujo sin que nada se mueva. El flujo mide cómo cambia lo que se ve, que casi siempre coincide con el movimiento y a veces no.

## El problema de la apertura

> **Imagínalo así.** Mira un poste de barbero a través de un agujero en una cartulina. Las rayas diagonales parecen subir, aunque el poste solo gire sobre sí mismo. Desde el agujero no hay manera de distinguir una raya que sube de una que se desliza hacia un lado: las dos hacen exactamente lo mismo dentro del agujero. Un algoritmo que mide el movimiento dentro de una ventana pequeña sufre lo mismo, y le llaman **problema de la apertura** (*aperture problem*).

La ecuación $\nabla I \cdot (u, v) = -I_t$ dice que el producto punto del gradiente con el flujo vale $-I_t$. El gradiente apunta perpendicular al borde, así que la ecuación fija la componente del flujo **perpendicular al borde** y deja libre la componente **a lo largo del borde**: no cambia ningún píxel, y por eso no se puede medir. La componente medible se llama **flujo normal** (*normal flow*):

$$
\mathbf{w}_n = -\,\frac{I_t}{\lVert \nabla I \rVert}\,\frac{\nabla I}{\lVert \nabla I \rVert}
$$

Todas las velocidades $(u, v)$ que cumplen la ecuación forman una **recta** en el plano de velocidades: $\mathbf{w}_n$ más cualquier múltiplo de la dirección del borde. Un borde da una recta, no un punto. Con dos bordes de direcciones distintas, o sea con una esquina, hay dos rectas y se cortan en un solo punto: la velocidad verdadera. Con una zona lisa no hay ninguna ecuación útil y cualquier velocidad es posible.

*Diagrama: **El problema de la apertura en tres paneles.** Panel 1: una ventana circular sobre un borde inclinado 60°; la barra se mueve con velocidad real $(2; 0)$ px por cuadro, pero Lucas-Kanade solo mide la componente perpendicular al borde, $(1{,}5; -0{,}9)$, de módulo $2 \sin 60° = 1{,}73$. Panel 2: en el plano $(u, v)$, todas las velocidades de la recta explican igual de bien lo que se ve; la real y la medida están en ella. Panel 3: con una esquina hay dos bordes con direcciones distintas, dos rectas, y se cortan en la velocidad real.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-2))

> **Laboratorio interactivo: El problema de la apertura: una barra vista por un agujero**
>
> Una barra clara se mueve sobre un fondo oscuro y una ventana circular mira un pedazo de ella. Cambia el ángulo de la barra, la dirección y la rapidez del movimiento real, el radio de la ventana y su posición sobre la barra. El laboratorio corre Lucas-Kanade de verdad dentro de la ventana (con dos cuadros generados al instante) y muestra los dos autovalores (*eigenvalues*) de la matriz de la ventana, la velocidad real, la velocidad que mide y la recta de velocidades que explican la imagen. Con los valores de partida, la ventana está en medio del borde largo: λ2 = 0,00 y la velocidad medida es solo la componente normal, (1,52; −0,88) en vez de (2; 0). Pon la ventana en la esquina con el botón «Ventana en la esquina» (λ1 = 53,1 y λ2 = 43,6) y la estimación es (2,08; 0,01): casi la real. Agranda el radio de la ventana hasta abarcar la esquina y pasa lo mismo, (2,04; 0,01). Activa «ver solo por la ventana» para sentir lo que ve el algoritmo.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-lab-2

## Lucas-Kanade (1981): flujo en una ventana con mínimos cuadrados

La salida que propusieron Bruce Lucas y Takeo Kanade en 1981 es la más natural: si un solo píxel da una ecuación, mira muchos. Se supone que **todos los píxeles de una ventana pequeña** se mueven igual (el mismo $(u, v)$) y cada uno aporta su ecuación. Con una ventana de $N$ píxeles hay $N$ ecuaciones y dos incógnitas, un sistema sobredeterminado, y el flujo es la solución de **mínimos cuadrados** (*least squares*), la misma técnica del ajuste de rectas.

Para cada píxel $i$ de la ventana, $I_x(i)\,u + I_y(i)\,v = -I_t(i)$. En forma matricial, $A\,\mathbf{d} = \mathbf{b}$ con

$$
A = \begin{pmatrix} I_x(1) & I_y(1) \\ \vdots & \vdots \\ I_x(N) & I_y(N) \end{pmatrix}, \qquad \mathbf{d} = \begin{pmatrix} u \\ v \end{pmatrix}, \qquad \mathbf{b} = -\begin{pmatrix} I_t(1) \\ \vdots \\ I_t(N) \end{pmatrix}
$$

Minimizar el error cuadrático $E(\mathbf{d}) = \lVert A\mathbf{d} - \mathbf{b} \rVert^2 = \sum_i \left(I_x(i)\,u + I_y(i)\,v + I_t(i)\right)^2$ e igualar su gradiente a cero da las **ecuaciones normales** (*normal equations*):

$$
A^\top A\,\mathbf{d} = A^\top \mathbf{b} \qquad\Longrightarrow\qquad \begin{pmatrix} \sum I_x^2 & \sum I_x I_y \\ \sum I_x I_y & \sum I_y^2 \end{pmatrix} \begin{pmatrix} u \\ v \end{pmatrix} = -\begin{pmatrix} \sum I_x I_t \\ \sum I_y I_t \end{pmatrix}
$$

La matriz de $2 \times 2$ de la izquierda es la **matriz de segundos momentos** (*second-moment matrix*) o matriz de Harris del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html), con las sumas hechas sobre la ventana. Ahí está la conexión que ordena todo: la ventana en la que Harris encuentra una esquina es la misma en la que Lucas-Kanade puede medir movimiento, y por la misma razón. Los autovalores $\lambda_1 \ge \lambda_2$ de $A^\top A$ salen de la fórmula cerrada

$$
\lambda_{1,2} = \frac{a + c}{2} \pm \sqrt{\left(\frac{a - c}{2}\right)^2 + b^2}, \qquad A^\top A = \begin{pmatrix} a & b \\ b & c \end{pmatrix}
$$

y dicen cuánta información tiene la ventana en cada dirección:

- **Ambos pequeños**: zona lisa. $A^\top A$ está cerca de cero, no hay información y el flujo no se puede estimar.
- **$\lambda_1$ grande y $\lambda_2 \approx 0$**: un borde. $A^\top A$ es casi singular, la solución solo existe en la dirección normal al borde: es el problema de la apertura.
- **Ambos grandes**: una esquina o una textura en dos direcciones. $A^\top A$ es invertible y $\mathbf{d} = (A^\top A)^{-1} A^\top \mathbf{b}$ es la solución única.

El criterio práctico es exigir $\lambda_2 \ge \tau$ para aceptar el flujo. Es el criterio de **Shi y Tomasi** (1994, «Good features to track») para escoger los puntos que vale la pena seguir, y es el mismo que usa `goodFeaturesToTrack` de OpenCV. En el laboratorio anterior, con la barra a 60° y 2 px por cuadro, la ventana sobre el borde largo da $\lambda_1 = 102{,}8$ y $\lambda_2 = 0{,}00$, y en la esquina, $\lambda_1 = 53{,}1$ y $\lambda_2 = 43{,}6$.

*Diagrama: **Lucas-Kanade: una ecuación por píxel, resueltas por mínimos cuadrados.** Izquierda: una ventana de 7 × 7 píxeles, donde cada píxel aporta $I_x u + I_y v = -I_t$. Centro: las 49 ecuaciones forman un sistema $A\mathbf{d} = \mathbf{b}$ y sus ecuaciones normales $A^\top A\,\mathbf{d} = A^\top \mathbf{b}$. Derecha: según los autovalores de $A^\top A$ la ventana es zona lisa (sin información), borde (solo la componente normal) o esquina (solución única), con los valores medidos en el laboratorio anterior.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-3))

Tres detalles de ingeniería completan el método:

1. **Linealizar una vez no basta.** La ecuación de Taylor es una aproximación, así que se aplica de forma iterativa: se calcula $\mathbf{d}$, se **deforma** (*warp*) el segundo cuadro con ese flujo, $I_2(x + u, y + v)$, se vuelve a calcular el residuo $I_t$ y se estima un incremento. Es un método de Newton, y dos o tres pasadas bastan. El laboratorio hace dos.
2. **Las sumas se calculan con filtros de caja.** El **flujo denso** (*dense optical flow*: un $(u, v)$ por píxel) pide cinco sumas en una ventana alrededor de cada píxel: $\sum I_x^2$, $\sum I_x I_y$, $\sum I_y^2$, $\sum I_x I_t$ y $\sum I_y I_t$. Cada una es un filtro de caja, y con sumas acumuladas cuesta lo mismo para cualquier tamaño de ventana.
3. **La ventana es una apuesta.** Chica, sufre el problema de la apertura y el ruido; grande, mezcla objetos que se mueven distinto (la ficha mide 20 px de diámetro: una ventana de 31 incluye paño y borde).

Hay dos usos clásicos. El flujo denso calcula $(u, v)$ en todos los píxeles donde la ventana tiene respuesta; es lo que hace el laboratorio. El **flujo disperso** (*sparse optical flow*) o **seguimiento KLT** (*Kanade-Lucas-Tomasi tracker*, Tomasi y Kanade, 1991) escoge unas decenas de puntos con $\lambda_2$ alto y los sigue de cuadro en cuadro: es lo que hace `calcOpticalFlowPyrLK` en la práctica de más abajo.

## Horn-Schunck: flujo denso con suavidad

Berthold Horn y Brian Schunck publicaron en 1981, el mismo año, la otra solución clásica, con la idea contraria: en vez de suponer que el flujo es constante en una ventana, **pedir que varíe poco de un píxel al vecino** en toda la imagen. Plantean una energía con dos términos, el error de la ecuación de brillo y un castigo a la irregularidad del campo:

$$
E(u, v) = \iint \underbrace{(I_x u + I_y v + I_t)^2}_{\text{fidelidad a los datos}} + \alpha^2 \underbrace{\left(\lVert \nabla u \rVert^2 + \lVert \nabla v \rVert^2\right)}_{\text{suavidad}}\;dx\,dy
$$

El parámetro $\alpha$ pesa la suavidad: con $\alpha$ pequeña el campo copia los datos (y el ruido); con $\alpha$ grande se aplana. Las ecuaciones de Euler-Lagrange de este funcional son $I_x(I_x u + I_y v + I_t) - \alpha^2 \Delta u = 0$ y la análoga para $v$, con $\Delta$ el laplaciano. Si se aproxima $\Delta u \approx \bar u - u$, donde $\bar u$ es el promedio del flujo de los vecinos, queda un sistema que se resuelve iterando (**método de Jacobi**):

$$
u^{(k+1)} = \bar u^{(k)} - I_x\,\frac{I_x \bar u^{(k)} + I_y \bar v^{(k)} + I_t}{\alpha^2 + I_x^2 + I_y^2}, \qquad v^{(k+1)} = \bar v^{(k)} - I_y\,\frac{I_x \bar u^{(k)} + I_y \bar v^{(k)} + I_t}{\alpha^2 + I_x^2 + I_y^2}
$$

Cada iteración promedia el flujo con sus vecinos y lo corrige un poco hacia la restricción de brillo. Donde hay borde, los datos mandan; donde la imagen es lisa ($I_x = I_y = 0$), la corrección se anula y el flujo es **el promedio de los vecinos**: la información de los bordes se propaga hacia el interior de las regiones lisas. Así Horn-Schunck resuelve el problema de la apertura de otra manera: no mide, rellena.

*Diagrama: **Flujo disperso con ventanas o flujo denso con suavidad.** Un disco se mueve a la derecha sobre un fondo liso. Lucas-Kanade (izquierda) da flechas donde la ventana ve el borde curvo y no responde en el interior ni en el fondo liso. Horn-Schunck (derecha) llena todo el cuadro: el flujo se propaga hacia el interior y se desvanece poco a poco hacia el fondo. Debajo, el costo que minimiza cada método.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-5))

|  | Lucas-Kanade | Horn-Schunck |
|---|---|---|
| Supone | el flujo es constante en una ventana | el flujo varía suavemente en todo el cuadro |
| Parámetro principal | tamaño de la ventana, umbral $\tau$ | peso de la suavidad $\alpha$ |
| Zonas lisas | sin respuesta (flujo 0) | se rellenan desde los bordes |
| Bordes de objetos | bien, salvo que la ventana mezcle dos movimientos | los suaviza: el flujo «chorrea» sobre el fondo |
| Resultado | disperso o denso con huecos | denso, sin huecos |
| Costo | una ventana por píxel | decenas de iteraciones sobre toda la imagen |

Estos dos métodos son de hace más de cuarenta años y siguen siendo la base. OpenCV incluye además `calcOpticalFlowFarneback` (Gunnar Farnebäck, 2003), que aproxima cada vecindario con un polinomio cuadrático y lee el desplazamiento de cómo cambian sus coeficientes; produce un campo denso y es el que usa la práctica. Hoy hay también redes que estiman el flujo directamente (FlowNet, 2015; RAFT (*Recurrent All-Pairs Field Transforms*, 2020), que refina un campo con una red recurrente); las redes convolucionales están en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/06-redes-convolucionales.html) y aquí solo se nombran.

## Pirámides para movimientos grandes

La linealización de Taylor solo es honesta para desplazamientos de uno o dos píxeles. El video de muestra corre a 3,3 píxeles por cuadro, ya en el borde del rango, y con un salto de tres cuadros (10 px) la tangente del diagrama 1 ya no se parece a la curva. La solución es la misma que usan los capítulos anteriores para encontrar cosas de distinto tamaño: una **pirámide de imágenes** (*image pyramid*). Cada nivel es el anterior suavizado con un gaussiano pequeño y reducido a la mitad, y un desplazamiento de 10 píxeles abajo mide 5, 2,5 y 1,25 en los niveles siguientes.

El **método piramidal** de Lucas-Kanade (Jean-Yves Bouguet, informe técnico de Intel) trabaja de lo grueso a lo fino:

1. Empieza en el nivel más grueso con flujo cero y estima $\mathbf{d}$ con Lucas-Kanade (donde el movimiento ya es chico).
2. Sube un nivel: el flujo se interpola al tamaño doble y se **multiplica por 2** (un píxel del nivel grueso son dos del fino).
3. Con ese flujo se deforma el segundo cuadro, y Lucas-Kanade estima solo el **incremento** que falta, que ahora sí es pequeño.
4. Repite hasta el nivel 0, donde queda el flujo final.

*Diagrama: **Pirámides: un movimiento grande se vuelve pequeño en un nivel grueso.** Cuatro niveles de 320 × 240, 160 × 120, 80 × 60 y 40 × 30 píxeles. Una ficha que avanza 10 px entre cuadros (tres cuadros de la roja) avanza 5, 2,5 y 1,25 px en los niveles siguientes. El flujo se estima primero en el nivel 3 y se refina hacia abajo: en cada paso se duplica, se deforma el segundo cuadro y se estima el incremento. A la derecha, el tamaño de cada nivel, lo que avanza la ficha y cuánto del cuadro original cubre una ventana de 15 px.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-4))

La pirámide también ayuda con el ruido (los niveles gruesos promedian) y agranda la ventana efectiva: una de 15 px en el nivel 3 cubre 120 px del cuadro original. Tiene un límite: un objeto pequeño casi desaparece en los niveles gruesos (la ficha de 20 px mide 2,5 px en el nivel 3), y cuando el salto iguala al diámetro de la ficha el algoritmo ya no sabe cuál punto es cuál. En el laboratorio de abajo, un salto de 3 cuadros (10 px) con un solo nivel mide la mitad del movimiento (la ficha roja sale con +5,2 en vez de +10,0, un error de unos 5 px), y con tres niveles el error máximo baja a 0,9 px.

> **Laboratorio interactivo: Flujo óptico denso sobre el video de la mesa (o sobre tu cámara)**
>
> El laboratorio compara dos cuadros del video de muestra (o de tu cámara, solo si pulsas «Usar mi cámara»; ninguna imagen sale de tu equipo) y calcula el flujo de todo el cuadro con tu elección de Lucas-Kanade o Horn-Schunck. A la izquierda, flechas sobre el cuadro de partida; a la derecha, el flujo por colores: el tono es la dirección y el brillo, la magnitud, con negro donde no hay movimiento o no hay confianza (la rueda de colores está en la esquina). La lectura compara, para cada ficha dentro del encuadre, el movimiento real con el medido. Con los valores de partida (cuadro 60, salto de 2 cuadros, ventana de 9 px, 3 niveles) la lectura da la roja en (+6,9; +0,3) y la azul en (−6,7; −0,6), contra (+6,7) y (−6,7) reales, y concluye «el flujo concuerda con el movimiento real (error máximo 0,6 px)»; la verde sale en +7,3 contra +7,2. Sube la ventana a 15 y el campo de la roja se desordena, (+9,7; +1,6), y aparece el aviso «el flujo no concuerda con lo real»: una ventana grande mezcla ficha y paño. Vuelve a 9, sube el salto a 3 y baja los niveles a 1: el movimiento (10 px) ya no cabe en la linealización y la roja sale en +5,2, la mitad de lo real (error de unos 5 px), con el mismo aviso. Con 3 niveles el error máximo baja a 0,9 px. Mueve el umbral de confianza y mira cómo se vacía o se llena el campo. Cambia a Horn-Schunck con α = 10: con salto 3 el error máximo es 1,4 px (la roja sale en +8,8 en vez de +10,0, porque la suavidad subestima un poco el movimiento) y con salto 2 baja a 0,8 px. Con salto 2, sube α a 20: la roja sale en +5,2 y el error crece a unos 1,8 px.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-lab-1

### Práctica (en la terminal): Calcula el flujo óptico del video de la mesa con OpenCV

Necesitas la carpeta `vision` con el entorno activado y el video generado con `python mesa.py --video` del [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html) (la carpeta `video/` con 150 cuadros). Todo es local y no instala nada nuevo.

1. Guarda este script en la carpeta `vision` como `flujo.py`:

```
"""flujo.py: flujo óptico del video de muestra con OpenCV (Farneback denso y Lucas-Kanade piramidal disperso)."""
import cv2
import numpy as np

SALTO = 2          # compara el cuadro K con el K + SALTO
K = 60
FPS = 15

a = cv2.imread(f"video/cuadro-{K:03d}.png")
b = cv2.imread(f"video/cuadro-{K + SALTO:03d}.png")
ga = cv2.cvtColor(a, cv2.COLOR_BGR2GRAY)
gb = cv2.cvtColor(b, cv2.COLOR_BGR2GRAY)

# La verdad del video: la roja va de x = -15 a 335 entre 1,0 s y 8,0 s (50 px/s); la azul, al revés.
def x_roja(k):
    return -15 + 350 * (k / FPS - 1.0) / 7.0

def x_azul(k):
    return 335 - 350 * (k / FPS - 1.5) / 7.0

real_roja = x_roja(K + SALTO) - x_roja(K)
real_azul = x_azul(K + SALTO) - x_azul(K)
print(f"Movimiento real entre los cuadros {K} y {K + SALTO}: roja {real_roja:+.2f} px, azul {real_azul:+.2f} px")

# 1) Flujo denso de Farnebäck: un vector (u, v) por píxel.
flujo = cv2.calcOpticalFlowFarneback(ga, gb, None, pyr_scale=0.5, levels=3, winsize=15,
                                     iterations=3, poly_n=5, poly_sigma=1.2, flags=0)
for nombre, x, y in (("roja", x_roja(K), 140), ("azul", x_azul(K), 152)):
    u, v = flujo[int(y) - 4:int(y) + 5, int(x) - 4:int(x) + 5].reshape(-1, 2).mean(axis=0)
    print(f"Farnebäck en la ficha {nombre}: u = {u:+.2f}, v = {v:+.2f}")

# Color por dirección: el tono es el ángulo y el brillo, la magnitud (como en el laboratorio).
mag, ang = cv2.cartToPolar(flujo[..., 0], flujo[..., 1], angleInDegrees=True)
hsv = np.zeros_like(a)
hsv[..., 0] = (ang / 2).astype(np.uint8)          # OpenCV guarda el tono en 0..179
hsv[..., 1] = 255
hsv[..., 2] = np.clip(mag * 255 / 10, 0, 255).astype(np.uint8)
cv2.imwrite("flujo.png", cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR))

# 2) Lucas-Kanade piramidal sobre las esquinas de Shi-Tomasi (flujo disperso). Las fichas son discos lisos y casi no
#    tienen esquinas: hay que bajar mucho la calidad exigida (qualityLevel) para que salgan puntos sobre ellas.
puntos = cv2.goodFeaturesToTrack(ga, maxCorners=300, qualityLevel=0.01, minDistance=3, blockSize=7)
nuevos, estado, error = cv2.calcOpticalFlowPyrLK(ga, gb, puntos, None, winSize=(15, 15), maxLevel=3)
ok = estado.ravel() == 1
mov = (nuevos - puntos).reshape(-1, 2)[ok]
rapidos = np.hypot(mov[:, 0], mov[:, 1]) > 2
print(f"LK: {len(puntos)} puntos, {ok.sum()} seguidos, {rapidos.sum()} se mueven más de 2 px")
for nombre, grupo in (("hacia la derecha", mov[rapidos & (mov[:, 0] > 0)]), ("hacia la izquierda", mov[rapidos & (mov[:, 0] < 0)])):
    if len(grupo):
        print(f"   {len(grupo)} puntos {nombre}: flujo medio (u, v) = {grupo.mean(axis=0).round(2)}")
```

2. Con el entorno activado, ejecútalo:

```
python flujo.py
```

3. Abre `flujo.png`. Cambia `SALTO` a 1 y a 4, y mira cómo cambian las cifras.

**Qué observar:** entre los cuadros 60 y 62 la roja avanza +6,67 px y la azul −6,67. Con OpenCV 5.1, Farnebäck mide $u = +6{,}64$ en la roja y $-6{,}51$ en la azul. Lucas-Kanade parte de 160 esquinas y solo 27 se mueven más de 2 px: 23 hacia la derecha con flujo medio $(+6{,}99; +0{,}04)$ y 4 hacia la izquierda con $(-6{,}72; +0{,}08)$. Son las pocas que cayeron sobre el borde de una ficha en movimiento, porque una ficha es un disco liso y casi no tiene esquinas; el resto de los 160 puntos son del paño, las monedas, la taza y las fichas quietas, y no se mueven. Con `SALTO = 1` el movimiento es de 3,3 px; con `SALTO = 4` pasa de 13 px: compara cuánto se acercan las cifras a la verdad en cada caso.

## Sustracción de fondo para cámaras fijas

> **Imagínalo así.** Tienes una foto de tu escritorio ordenado y la comparas con cómo está ahora. Todo lo que cambió de lugar salta a la vista, aunque no entiendas qué es. No necesitas saber nada de las cosas, solo cómo se veía el escritorio «cuando no pasaba nada».

Si la cámara está fija, el flujo óptico es más de lo que hace falta: lo que se mueve en la imagen es, casi siempre, lo que **cambió respecto del fondo**. La **sustracción de fondo** (*background subtraction*) mantiene un **modelo del fondo** y marca como **primer plano** (*foreground*) lo que se aleja de él. Es la etapa que une este capítulo con el siguiente: su salida son cajas alrededor de lo que se mueve, es decir, **detecciones**, sin necesidad de ninguna red neuronal.

La versión más simple del modelo es un **promedio móvil exponencial** (*running average*) por píxel y por canal, $m$:

$$
m_t = m_{t-1} + \alpha\,(I_t - m_{t-1}) \qquad\Longleftrightarrow\qquad m_t = (1 - \alpha)\,m_{t-1} + \alpha\,I_t
$$

con $\alpha$ pequeña. Cada cuadro nuevo pesa $\alpha$ y el pasado se va olvidando: el peso de un cuadro de hace $n$ cuadros es $\alpha(1-\alpha)^n$, y después de $1/\alpha$ cuadros queda $(1 - \alpha)^{1/\alpha} \approx e^{-1} = 0{,}37$ del peso original. Con $\alpha = 0{,}02$ la **constante de tiempo** son 50 cuadros, 3,3 segundos a 15 cuadros por segundo: el fondo se adapta a un cambio lento de luz y no se traga a una ficha que pasa por un píxel durante unos pocos cuadros. Dos reglas completan la tubería:

1. **Máscara**: un píxel es de primer plano si algún canal se aleja del modelo más que un umbral $T$: $\max_c \lvert I_c - m_c \rvert > T$. La máscara se calcula **antes** de actualizar el modelo.
2. **Limpieza y cajas**: una **apertura** (el [capítulo 2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html): erosión y luego dilatación) borra las manchas de un píxel que deja el ruido; las **componentes conexas** agrupan lo que queda y cada región con un área mínima da una caja. Se ignoran las cajas que tocan el borde de la imagen, porque un objeto cortado por el borde engaña al seguimiento: su caja crece al entrar y su centro no avanza con él.

*Diagrama: **Sustracción de fondo: lo que cambia respecto de lo que casi no cambia.** Del cuadro $I$ y del fondo $m$ sale la máscara $\max_c \lvert I_c - m_c \rvert > T$ (con $T = 25$); una apertura de 3 × 3 quita el ruido suelto; las componentes conexas de al menos 60 píxeles dan una caja por ficha. Después de calcular la máscara, el fondo se actualiza con $m \leftarrow m + \alpha(I - m)$, con $\alpha = 0{,}02$.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-diagrama-6))

Los números de partida sobre el video de muestra son $T = 25$, área mínima de 60 px (una ficha entera ocupa unos 300) y $\alpha = 0{,}02$. Con ellos, el laboratorio da tres cajas casi todo el tiempo; en cambio, solo hay dos en los cuadros 69 a 73: la roja y la azul se rozan hacia $x = 172$ (el roce es en el cuadro 71) y forman **una sola mancha**. La sustracción de fondo ve píxeles que cambiaron, no objetos: no sabe cuántos hay dentro de una mancha. Resolverlo es el trabajo del seguimiento.

Los fallos típicos también se ven en el laboratorio. Con $\alpha$ alta el fondo aprende demasiado rápido y deja una **estela** (*ghosting*) detrás de cada ficha; con $T$ alto desaparecen las fichas menos contrastadas con el paño; con $T$ bajo entra el ruido. Un objeto que se detiene termina absorbido por el fondo, y una luz que cambia de golpe pinta todo el cuadro de primer plano. Por eso existen variantes más robustas, como la **mezcla de gaussianas** (*Gaussian mixture model*) de Stauffer y Grimson (1999), que modela cada píxel con varias gaussianas para tolerar fondos que oscilan (hojas, olas), y su mejora de Zivkovic (2004), llamada **MOG2** (*Mixture of Gaussians*, segunda versión), que es `createBackgroundSubtractorMOG2` en OpenCV.

> **Laboratorio interactivo: Sustracción de fondo: aprende el fondo y encuentra lo que se mueve**
>
> El laboratorio procesa el video de muestra (o tu cámara) cuadro por cuadro con la tubería de la figura: a la izquierda el cuadro con las cajas, al centro el modelo del fondo que va aprendiendo y a la derecha la máscara tras la apertura. Pulsa «Reproducir» y mira cómo el fondo se queda sin fichas y la máscara se llena de manchas. Cambia la tasa de aprendizaje α y compara la huella que deja cada ficha en el fondo. Sube el umbral T hasta valores altos y mira qué ficha pierde primero su caja. Con 10 cuadros por paso llegas rápido a los cuadros 69 a 73 (el roce es en el 71), donde la roja y la azul comparten caja. Activa la actualización selectiva (el fondo no se actualiza donde hay movimiento) y compara. Con la cámara, quédate fuera de cuadro al empezar: el fondo es lo primero que ve.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html#09-lab-3

### Práctica (en la terminal): Compara el promedio móvil con la mezcla de gaussianas (MOG2)

Necesitas la carpeta `vision` con el entorno activado y el video generado (`python mesa.py --video`). El script procesa los 150 cuadros con los dos métodos y cuenta las regiones de al menos 60 píxeles que deja cada uno.

1. Guarda este script como `fondo.py`:

```
"""fondo.py: dos formas de separar lo que se mueve del fondo en video/ (promedio móvil y mezcla de gaussianas)."""
import cv2
import numpy as np

AREA_MIN = 60
kernel = np.ones((3, 3), np.uint8)

def regiones(mascara):
    """Número de regiones de al menos AREA_MIN píxeles después de una apertura de 3 × 3."""
    limpia = cv2.morphologyEx(mascara, cv2.MORPH_OPEN, kernel)
    n, _, stats, _ = cv2.connectedComponentsWithStats(limpia, connectivity=8)
    return sum(1 for s in stats[1:] if s[cv2.CC_STAT_AREA] >= AREA_MIN)

promedio = None
mog = cv2.createBackgroundSubtractorMOG2(history=150, varThreshold=16, detectShadows=False)
cuenta = {"promedio": [], "mog2": []}
for k in range(150):
    cuadro = cv2.imread(f"video/cuadro-{k:03d}.png")
    if promedio is None:
        promedio = cuadro.astype(np.float32)
    # 1) Promedio móvil: m <- m + alfa (I - m), como en el laboratorio
    dif = cv2.absdiff(cuadro, cv2.convertScaleAbs(promedio)).max(axis=2)
    m1 = (dif > 25).astype(np.uint8)
    cv2.accumulateWeighted(cuadro, promedio, 0.02)
    # 2) MOG2: cada píxel es una mezcla de gaussianas que se ajusta sola
    m2 = (mog.apply(cuadro) > 0).astype(np.uint8)
    cuenta["promedio"].append(regiones(m1))
    cuenta["mog2"].append(regiones(m2))

print("cuadro  promedio  MOG2")
for k in (10, 30, 60, 70, 71, 72, 100, 140):
    print(f"{k:6d}  {cuenta['promedio'][k]:8d}  {cuenta['mog2'][k]:4d}")
for nombre, serie in cuenta.items():
    print(f"{nombre}: {sum(1 for c in serie if c == 3)} cuadros con 3 regiones, {sum(1 for c in serie if c == 2)} con 2, máximo {max(serie)}")
```

2. Con el entorno activado, ejecútalo:

```
python fondo.py
```

3. Cambia el `0.02` del promedio móvil por `0.3` y el `25` por `10`, y vuelve a ejecutar.

**Qué observar:** con los valores originales los dos métodos dan lo mismo en la mesa: 0 regiones en los cuadros 10 y 140 (no hay fichas dentro del cuadro), 3 en los cuadros 30, 60 y 100, y **solo 2 en los cuadros 70, 71 y 72**, donde la roja y la azul son una sola mancha (en el laboratorio la mancha dura del 69 al 73, con el roce en el 71; el script imprime los tres del centro). En total son 72 cuadros con 3 regiones, 28 con 2 y nunca más de 3. La mezcla de gaussianas no gana nada aquí porque el fondo es perfectamente estable; su ventaja aparece con hojas que se mueven, luz que cambia o sombras. En el paso 3 mira qué pasa con el número de regiones.

> **En la práctica.** **Dónde vive esto hoy.** El movimiento entre cuadros se mide en casi todos los sistemas que manejan video. Los códecs (H.264, HEVC (*High Efficiency Video Coding*), AV1 (*AOMedia Video 1*)) comprimen estimando **vectores de movimiento por bloques**, un pariente grosero del flujo óptico que no busca precisión sino un buen parecido barato de codificar. Los estabilizadores de video usan el flujo (o el seguimiento de esquinas con KLT) para medir cuánto tembló la cámara, y los drones pequeños llevan sensores de flujo óptico apuntando al suelo para mantenerse quietos sin GPS (*Global Positioning System*, el sistema de posicionamiento por satélite). La sustracción de fondo, mucho más simple, sigue siendo la primera etapa de muchos contadores de personas y vehículos con cámara fija: es barata, corre en un procesador modesto y no necesita datos de entrenamiento. En OpenCV, `calcOpticalFlowFarneback`, `calcOpticalFlowPyrLK` y `createBackgroundSubtractorMOG2` son las tres funciones de este capítulo.

## La idea clave

El **flujo óptico** mide el **movimiento aparente** entre dos cuadros con una sola ecuación por píxel, $I_x u + I_y v + I_t = 0$, que supone que el brillo se conserva y que el movimiento es pequeño. Como son **una ecuación y dos incógnitas**, un borde solo revela su componente perpendicular (el **problema de la apertura**), y por eso hay que mirar más: **Lucas-Kanade** resuelve por mínimos cuadrados todos los píxeles de una ventana, con la matriz de Harris $A^\top A$ y sus autovalores decidiendo si hay información; **Horn-Schunck** pide suavidad a todo el campo y rellena lo liso desde los bordes. Las **pirámides** reducen un movimiento grande a uno pequeño en los niveles gruesos y lo refinan hacia abajo. Si la cámara está fija, la **sustracción de fondo** da algo más barato y directo: cajas alrededor de lo que cambia, que es lo que consume el seguimiento del [capítulo 10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html). El flujo óptico mide el movimiento aparente, y una ventana pequeña no basta para saberlo todo.

## Pruébate

### Pruébate

- **Una ficha avanza 50 px/s en un video de 15 cuadros por segundo. ¿Cuánto avanza entre dos cuadros consecutivos y entre dos cuadros con salto de 3?**
  Respuesta: $50/15 = 3{,}33$ px entre cuadros consecutivos y $3 \times 3{,}33 = 10$ px con salto de 3.
- **En un píxel $I_x = 8$ niveles/px, $I_y = 0$ e $I_t = -27$ niveles/cuadro. ¿Qué dice la ecuación de brillo constante del flujo?**
  Respuesta: $8u + 0 \cdot v - 27 = 0$, así que $u = 27/8 = 3{,}4$ px por cuadro y $v$ queda **indeterminada**: el gradiente es horizontal (un borde vertical) y no dice nada del movimiento a lo largo del borde.
- **Una ventana de Lucas-Kanade da $\lambda_1 = 102{,}8$ y $\lambda_2 = 0{,}00$. ¿Qué hay en la ventana y qué puede medir el algoritmo?**
  Respuesta: Un borde recto: $A^\top A$ es casi singular y solo se puede medir la componente del flujo perpendicular al borde. Es el problema de la apertura; para obtener $(u, v)$ completos hace falta una esquina u otro borde con distinta dirección.
- **Un movimiento de 10 px, ¿cuánto mide en el nivel 3 de una pirámide que reduce a la mitad en cada nivel, y por qué ayuda?**
  Respuesta: $10/2^3 = 1{,}25$ px: ya entra en la hipótesis de movimiento pequeño de la linealización de Taylor. Se estima ahí, se duplica al subir de nivel y en cada nivel solo se corrige el incremento.
- **Con $\alpha = 0{,}02$ en el promedio móvil del fondo, ¿qué fracción del peso del pasado queda después de 50 cuadros, y cuánto son en segundos a 15 cuadros por segundo?**
  Respuesta: $(1 - 0{,}02)^{50} \approx 0{,}364$ (alrededor de $e^{-1}$), es decir, la constante de tiempo es $1/\alpha = 50$ cuadros, 3,3 s.
- **¿Por qué Horn-Schunck da flujo dentro de un disco liso y Lucas-Kanade no?**
  Respuesta: Porque en el interior liso $I_x = I_y = 0$ y las ventanas de Lucas-Kanade tienen autovalores casi nulos (sin información), mientras que en Horn-Schunck la restricción de suavidad promedia el flujo con el de los vecinos y propaga el de los bordes hacia adentro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo estima el movimiento un códec como H.264 (búsqueda de bloques) y en qué se parece y en qué se diferencia del flujo óptico?
   Pista: busca «block matching motion estimation H.264 motion vector».
2. ¿Qué es el error de punto final (*endpoint error*) y cómo se evalúan los métodos de flujo en los bancos de pruebas Middlebury, KITTI (*Karlsruhe Institute of Technology and Toyota Technological Institute*) y Sintel?
3. ¿Cómo funciona RAFT y por qué refinar un campo de flujo con una red recurrente da mejores resultados que predecirlo de una vez?
   Pista: busca «RAFT all-pairs field transforms optical flow».
4. ¿Qué es la variante TV-L1 (*total variation L1*) y por qué un castigo a la variación total protege mejor los bordes de los objetos que la suavidad cuadrática de Horn-Schunck?
5. ¿Qué son las «sombras» que detecta MOG2 (`detectShadows=True`) y cómo las distingue de un objeto?
   Pista: busca «Zivkovic improved adaptive Gaussian mixture model background subtraction».
6. ¿Cómo se estima y se quita el movimiento de la propia cámara (flujo global con una homografía) para poder detectar objetos en movimiento con una cámara que se mueve?

## Para saber más

### Para saber más

- [Szeliski, Computer Vision: Algorithms and Applications, 2.ª ed.](https://szeliski.org/Book/) · el capítulo de estimación de movimiento, con el flujo óptico, las pirámides y los métodos con redes, gratis, en inglés
- [Lucas y Kanade, «An Iterative Image Registration Technique with an Application to Stereo Vision» (1981)](https://www.ri.cmu.edu/pub_files/pub3/lucas_bruce_d_1981_1/lucas_bruce_d_1981_1.pdf) · el artículo original, de seis páginas, en inglés
- [Horn y Schunck, «Determining optical flow» (1981)](https://doi.org/10.1016/0004-3702%2881%2990024-2) · el artículo original de la otra solución clásica, en inglés
- [Baker y Matthews, «Lucas-Kanade 20 Years On: A Unifying Framework» (2004)](https://www.ri.cmu.edu/pub_files/pub3/baker_simon_2004_1/baker_simon_2004_1.pdf) · todas las variantes de Lucas-Kanade bajo un mismo esquema, en inglés
- [Bouguet, «Pyramidal Implementation of the Lucas Kanade Feature Tracker»](http://robots.stanford.edu/cs223b04/algo_tracking.pdf) · informe técnico de Intel con el algoritmo piramidal que usa OpenCV, en inglés
- [Teed y Deng, «RAFT: Recurrent All-Pairs Field Transforms for Optical Flow» (2020)](https://arxiv.org/abs/2003.12039) · el método con redes más citado, en inglés
- [Ejemplos de OpenCV en Python](https://github.com/opencv/opencv/tree/4.x/samples/python) · programas completos de flujo óptico (Lucas-Kanade y Farnebäck) y de sustracción de fondo, en inglés
