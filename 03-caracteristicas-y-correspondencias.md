---
titulo: "Características, correspondencias y homografías"
curso: "Visión por computador"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Características, correspondencias y homografías

*Para relacionar dos fotos del mismo lugar hay que encontrar en ambas los mismos puntos, sin que nadie los marque. Este capítulo explica qué puntos conviene elegir (las esquinas, no los bordes ni las zonas lisas), cómo los encuentra el detector de Harris, cómo SIFT y ORB los describen para reconocerlos aunque cambie la escala o el giro, cómo se emparejan con la prueba del cociente de Lowe, cómo RANSAC estima la transformación entre las dos fotos aunque la mitad de los emparejamientos sea falsa y cómo esa transformación, una homografía, une las fotos en un panorama.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo pasa de mirar **una** imagen a relacionar **dos**. Es la base de los panoramas, de la geometría de cámaras del [capítulo 4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html), del estéreo del [5](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html) y del seguimiento del [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html): todos empiezan por decidir qué puntos de una imagen reaparecen en la otra.

## Qué hace buena a una característica: esquinas frente a bordes

> **Imagínalo así.** Imagina que te piden que describas a un amigo dónde estás parado para que te encuentre en una fotografía aérea de la mesa del curso. Decir «estoy en medio del paño liso» no sirve: todos los puntos se parecen. Decir «estoy sobre el contorno de una moneda» tampoco: puedes estar en cualquier lugar del contorno. Decir «estoy en el punto donde dos monedas se tocan» sí: hay un solo sitio así.

Una **característica** (*feature*) o **punto de interés** (*keypoint*) es un lugar de la imagen que se puede **localizar con precisión** y **volver a encontrar** en otra imagen del mismo objeto. Para decidir cuáles sirven, se mira una ventana pequeña alrededor del punto y se pregunta: si la muevo un poco, ¿cuánto cambia lo que veo?

- En una **zona plana**, nada cambia en ninguna dirección: el punto no se puede localizar.
- En un **borde**, cambia al moverse de forma perpendicular al borde, pero no a lo largo: el punto se localiza en una dirección y se desliza en la otra (el *problema de la apertura*, que el capítulo 9 vuelve a encontrar en el movimiento).
- En una **esquina**, cambia en todas las direcciones: está fijo en el plano. Es la característica clásica.

Una buena característica tiene además tres propiedades: **repetibilidad** (aparece otra vez cuando cambian la luz o el punto de vista), **distintividad** (se distingue de las demás) y **eficiencia** (hay muchas y se calculan rápido). Casi todo lo que sigue del capítulo es cómo obtener esas tres.

*Diagrama: **Qué ve una ventana al moverse.** Arriba a la izquierda, tres ventanas (zona plana, borde, esquina) y cuánto cambia el contenido en cada caso. Debajo, la fórmula del cambio y de la matriz M. A la derecha, el plano de los dos autovalores de M: cerca del origen es plano, cerca de un eje es borde y con los dos grandes es esquina.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-1))

## El detector de esquinas de Harris

> **Imagínalo así.** Pon una lupa cuadrada sobre un dibujo y muévela en las ocho direcciones. Si al moverla la imagen vista por la lupa cambia mucho en todas, es una esquina; si solo cambia en una, es un borde; si no cambia, es papel liso. Harris y Stephens convirtieron esa idea en una fórmula.

El **detector de Harris** (Chris Harris y Mike Stephens, 1988) mide, para cada píxel, cuánto cambia una ventana $w$ al desplazarla $(u, v)$:

$$
E(u, v) = \sum_{x, y} w(x, y)\,\big[I(x + u,\, y + v) - I(x, y)\big]^2
$$

Con un desarrollo de Taylor de primer orden, $I(x + u, y + v) \approx I(x, y) + I_x u + I_y v$ (donde $I_x$ e $I_y$ son las derivadas de la imagen, las del capítulo 2), el cambio queda como una forma cuadrática:

$$
E(u, v) \approx \begin{pmatrix} u & v \end{pmatrix} M \begin{pmatrix} u \\ v \end{pmatrix}, \qquad M = \sum_{x, y} w(x, y) \begin{pmatrix} I_x^2 & I_x I_y \\ I_x I_y & I_y^2 \end{pmatrix}
$$

$M$ es una matriz de 2 × 2 que resume los gradientes dentro de la ventana; $w$ suele ser un gaussiano. Sus **autovalores** (*eigenvalues*) $\lambda_1 \ge \lambda_2 \ge 0$ son el mayor y el menor cambio posibles al mover la ventana, y se leen así: los dos pequeños, zona plana; uno grande y otro pequeño, borde; los dos grandes, esquina. Calcular autovalores en cada píxel es caro, y Harris propuso una **respuesta** que no los necesita:

$$
R = \det M - k\,(\operatorname{tr} M)^2 = \lambda_1 \lambda_2 - k\,(\lambda_1 + \lambda_2)^2, \qquad k \approx 0{,}04
$$

$R$ es grande y positivo en una esquina, negativo en un borde (porque $\lambda_2 \ll \lambda_1$ y el término de la traza domina) y casi cero en una zona plana. Con $k = 0{,}04$ se llama esquina a un máximo local de $R$ por encima de un umbral, normalmente una fracción del máximo de la imagen. Shi y Tomasi (1994) propusieron usar directamente $\lambda_2$: en OpenCV, `cv2.goodFeaturesToTrack`. Harris es invariante al giro (los autovalores no cambian si se gira la imagen) y a cambios de brillo aditivos, pero **no a la escala**: una esquina de cerca es un borde curvo de lejos.

En la mesa del curso, Harris con $\sigma = 1{,}5$, $k = 0{,}04$ y umbral del 1 % del máximo encuentra apenas **2 esquinas**: las dos muescas donde M4 toca a M5. Es lógico: todo lo demás son círculos, y un círculo visto de cerca es un borde. Con una ventana mayor ($\sigma \ge 3$) la curvatura empieza a contar y aparecen más. Con un tablero de ajedrez, en cambio, cada cruce de cuatro casillas es una esquina, y girar el tablero no cambia cuáles se encuentran.

> **Laboratorio interactivo: Esquinas de Harris sobre la cámara en vivo: mueve el umbral y el tamaño de ventana**
>
> Elige «Tablero» como imagen y baja el giro a 0: las esquinas aparecen en cada cruce. Gíralo 15° y 30°: son las mismas, porque Harris es invariante al giro. Pasa a la mesa: solo dos esquinas, las muescas de M4 y M5. Sube la ventana (σ) a 3 o 4: la curvatura de las monedas empieza a contar. Baja el umbral a 0,1 %: cualquier pequeña variación del ruido se vuelve esquina; súbelo al 20 % y desaparecen las débiles. Cambia k y mira cómo se corre la frontera entre «borde» y «esquina». Con tu cámara, apunta a una hoja con escritura: las esquinas se concentran en las letras.
>
> Harris mira cómo cambia un parche al moverlo: la matriz M resume los gradientes dentro de la ventana, y sus dos autovalores dicen si hay cambio en dos direcciones (esquina), en una (borde) o en ninguna (zona plana). En la mesa solo hay círculos, y un círculo visto de cerca es un borde: Harris encuentra apenas dos esquinas, las muescas donde la moneda M4 toca a M5. Con una ventana grande (σ ≥ 3) la curvatura de las monedas empieza a contar y aparecen más. En el tablero, cada cruce de cuatro casillas es una esquina, y girar el tablero no cambia cuáles se encuentran.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-lab-1

## Escala e invariancia: espacio de escalas y SIFT (Lowe, 2004)

> **Imagínalo así.** Mira una moneda a un metro y luego a cinco: es la misma moneda, pero ocupa cinco veces menos píxeles. Un detector que busque «manchas de tamaño fijo» la perdería de lejos. La solución es buscar la mancha con una lupa de cada tamaño y quedarse con el tamaño al que la respuesta es mayor: así cada punto carga con su propia escala.

Para ser **invariante a la escala** (*scale-invariant*) hay que buscar en una familia de imágenes suavizadas, el **espacio de escalas** (*scale space*; Lindeberg, 1994, mostró que el gaussiano es el filtro natural para construirlo). La imagen se suaviza con gaussianos de $\sigma$ creciente, y el máximo de la respuesta de un detector de manchas, el **laplaciano** (*Laplacian*, la suma de las segundas derivadas, que responde a manchas) normalizado $\sigma^2 \nabla^2 G$, indica el tamaño $\sigma$ de la mancha. Calcular el laplaciano en cada escala es caro. David Lowe observó que la **diferencia de gaussianas** (*difference of Gaussians*, DoG) lo aproxima:

$$
D(x, y, \sigma) = G(x, y, k\sigma) - G(x, y, \sigma) \approx (k - 1)\,\sigma^2\, \nabla^2 G
$$

y solo cuesta una resta. Un punto es **candidato** si su valor en $D$ es el máximo o el mínimo entre sus **26 vecinos**: 8 en su propia capa y 9 en cada una de las dos capas contiguas. Los candidatos se refinan con una parábola (precisión de fracción de píxel y de escala) y se descartan los de bajo contraste y los que están sobre un borde (por el cociente de las curvaturas principales, parecido al de Harris). Las capas se agrupan en **octavas** (*octaves*): una octava es una pila de capas cuya $\sigma$ llega a duplicarse, y la siguiente parte de la imagen reducida a la mitad.

*Diagrama: **Espacio de escalas.** Arriba, la misma imagen suavizada con σ creciente y, debajo, las restas de capas contiguas (DoG). A la derecha, los 26 vecinos que un candidato tiene que superar. Cada octava reduce la imagen a la mitad y repite el proceso.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-2))

**SIFT** (*Scale-Invariant Feature Transform*, Lowe, 1999 y 2004) agrega lo que falta para un punto reconocible: a cada punto le asigna una **orientación dominante** (el pico del histograma de orientaciones del gradiente en su vecindad), gira el parche hacia ella, y lo describe con un **descriptor** (*descriptor*: el vector de números que resume el parche alrededor del punto y permite compararlo con otros) de **128 números**: el parche de 16 × 16 se divide en 4 × 4 celdas y en cada una se guarda un histograma de 8 orientaciones ($4 \times 4 \times 8 = 128$). El vector se normaliza para ser robusto a cambios de luz. Resultado: un descriptor invariante a la escala y al giro, y bastante tolerante a cambios de luz y de punto de vista. Fue la referencia durante quince años, estuvo patentado hasta 2020 y hoy forma parte del núcleo de OpenCV (`cv2.SIFT_create`).

## Descriptores binarios rápidos: ORB

> **Imagínalo así.** Para reconocer un rostro entre cien, no hace falta una descripción en prosa: bastan unas preguntas de sí o no. «¿El ojo izquierdo es más oscuro que la frente? ¿La nariz es más clara que la mejilla?». Con 256 preguntas así se obtiene una huella de 256 bits, y comparar dos huellas es contar en cuántas respuestas difieren.

SIFT necesita 128 números reales y distancias euclídeas: es preciso, pero lento para móviles y video. **BRIEF** (*Binary Robust Independent Elementary Features*; Calonder y otros, 2010) usa una idea más barata: dentro de un parche suavizado se eligen 256 pares de píxeles y, para cada par, un bit: ¿el primero es más claro que el segundo? El descriptor es una cadena de 256 bits (32 bytes) y la **distancia de Hamming** entre dos descriptores es el número de bits distintos, que se calcula con un XOR (*exclusive or*, que da 1 donde dos bits difieren) y un conteo de unos: una instrucción de procesador. **ORB** (*Oriented FAST and Rotated BRIEF*; Rublee, Rabaud, Konolige y Bradski, 2011) le agrega a BRIEF lo que le faltaba: detecta los puntos con **FAST** (*Features from Accelerated Segment Test*, que compara un píxel con un círculo de 16 vecinos), los ordena con la respuesta de Harris, calcula la **orientación** del parche con el centroide de intensidad y gira los pares según ella (*steered BRIEF*, con un aprendizaje de los pares menos correlacionados), y lo repite en una pirámide de escalas. El resultado es del orden de cien veces más rápido que SIFT (dos órdenes de magnitud, según el artículo de 2011), libre de patentes, y suficiente para tiempo real. En OpenCV, `cv2.ORB_create(nfeatures=1000)`.

*Diagrama: **Dos maneras de describir un punto.** A la izquierda, SIFT: la rejilla de 4 × 4 celdas con 8 orientaciones cada una, 128 números. A la derecha, ORB: 256 comparaciones de pares de píxeles del parche dan 256 bits, y la distancia es el número de bits distintos (en el ejemplo, dos descriptores de 16 bits que difieren en 3).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-3))

## Emparejar descriptores y la prueba del cociente

> **Imagínalo así.** Una persona llega a una fiesta con una foto de su amiga y busca en el salón. Si hay una sola persona que se le parece mucho y todas las demás se parecen poco, la identificó. Si hay dos gemelas casi iguales, no debería decidir: mejor decir «no sé» que equivocarse. La prueba del cociente es esa cautela hecha número.

**Emparejar** (*matching*) es, para cada descriptor de la foto 1, hallar el más cercano de la foto 2: la distancia de Hamming en ORB y la euclídea en SIFT. La **fuerza bruta** (`cv2.BFMatcher`) compara con todos: para miles de puntos basta; para millones se usan índices aproximados (FLANN, *Fast Library for Approximate Nearest Neighbors*). El problema es que el vecino más cercano **siempre existe**, aunque el punto no esté en la otra foto; así, una distancia pequeña no basta para fiarse y una grande tampoco: hay descriptores difíciles en los que incluso el emparejamiento correcto es lejano.

Lowe propuso la **prueba del cociente** (*ratio test*): comparar con **el segundo** vecino más cercano. Si $d_1$ es la distancia al mejor y $d_2$ al segundo, se acepta solo si

$$
\frac{d_1}{d_2} < \rho, \qquad \rho \approx 0{,}8 \text{ (Lowe)},\ 0{,}75 \text{ (uso habitual en OpenCV)}
$$

El razonamiento: un emparejamiento correcto suele tener un vecino claramente mejor que todos los demás; un falso tiene muchos vecinos igual de malos, de modo que $d_1 \approx d_2$. En el artículo de 2004, con $\rho = 0{,}8$ se eliminan el 90 % de los falsos emparejamientos y se pierde menos del 5 % de los correctos. En OpenCV se pide `knnMatch(des1, des2, k=2)`, que devuelve los dos mejores de cada punto, y se filtra con la desigualdad. Este paso deja pocos falsos, pero no ninguno, y el siguiente trata justamente con ellos.

*Diagrama: **La prueba del cociente.** Arriba, un emparejamiento fiable: el mejor vecino está a 18 y el segundo a 52 (cociente 0,35), se acepta. Abajo, uno ambiguo: 40 y 46 (0,87), se descarta. Con las dos vistas de la mesa de la práctica, 140 de 393 puntos pasan la prueba.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-4))

## Homografías y RANSAC: estimar un modelo con datos atípicos

> **Imagínalo así.** Para trazar una recta por una nube de puntos con unos cuantos puntos locos, el método de mínimos cuadrados se deja arrastrar por todos. RANSAC hace lo que haría un testigo desconfiado: elige dos puntos al azar, traza la recta y pregunta «¿cuántos puntos están de acuerdo?». Repite muchas veces y se queda con la recta que reunió más acuerdo. Los puntos locos nunca se ponen de acuerdo entre sí.

Si las dos fotos muestran un **plano**, o la cámara solo **gira** sobre su centro, los puntos de una foto se relacionan con los de la otra por una **homografía** (*homography*): una matriz $H$ de 3 × 3, definida salvo un factor de escala, que en **coordenadas homogéneas** (*homogeneous coordinates*) hace $\tilde{x}' \propto H\,\tilde{x}$. Las coordenadas homogéneas añaden una tercera coordenada, $(x, y, 1)$, para que la división de la perspectiva se escriba como un producto de matrices; se explican en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html). En coordenadas de píxeles, con $h_{33} = 1$:

$$
x' = \frac{h_{11} x + h_{12} y + h_{13}}{h_{31} x + h_{32} y + 1}, \qquad y' = \frac{h_{21} x + h_{22} y + h_{23}}{h_{31} x + h_{32} y + 1}
$$

Hay **8 incógnitas** y cada pareja de puntos $(x, y) \to (x', y')$ da **2 ecuaciones**, así que **4 parejas bastan**. Multiplicando por el denominador, cada pareja da dos ecuaciones lineales en los $h_{ij}$:

$$
h_{11} x + h_{12} y + h_{13} - h_{31} x x' - h_{32} y x' = x', \qquad h_{21} x + h_{22} y + h_{23} - h_{31} x y' - h_{32} y y' = y'
$$

Con $n$ parejas se arma un sistema $A\mathbf{h} = \mathbf{b}$ de $2n$ filas y 8 columnas (el método **DLT**, *Direct Linear Transform*). Con $n = 4$ se resuelve exactamente; con más, por mínimos cuadrados con las **ecuaciones normales** $A^{\top} A\,\mathbf{h} = A^{\top} \mathbf{b}$. El laboratorio 3 lo hace en JavaScript, sin bibliotecas.

*Diagrama: **Cuatro puntos fijan la homografía.** Un cuadrado de la foto 1 y la forma que toman sus cuatro esquinas en la foto 2. Debajo, la matriz, las dos ecuaciones y cómo se resuelve el sistema.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-5))

El problema real es que los emparejamientos no son todos buenos: incluso tras la prueba del cociente quedan falsos, los **atípicos** (*outliers*: datos que no siguen el modelo), que arruinan los mínimos cuadrados. **RANSAC** (*RANdom SAmple Consensus*; Fischler y Bolles, 1981) los trata así: se repite (1) elegir al azar el mínimo de puntos necesarios, $s = 4$ para una homografía; (2) calcular el modelo con ellos; (3) contar cuántos puntos del conjunto completo concuerdan con ese modelo (son los **concordantes**, *inliers*: los que encajan con él), es decir, tienen un **error de reproyección** (*reprojection error*: la distancia en píxeles entre donde cae el punto de la foto 1 al aplicarle el modelo y donde está su pareja real en la foto 2) menor que un umbral (3 píxeles es el valor típico); y al final (4) quedarse con el modelo de mayor consenso y **reajustarlo con todos sus inliers**. ¿Cuántas veces repetir? Si $w$ es la fracción de buenos, $w^s$ es la probabilidad de que una muestra de $s$ puntos sea toda buena; para acertar al menos una vez con probabilidad $p$:

$$
1 - (1 - w^s)^N \ge p \quad\Longrightarrow\quad N = \left\lceil \frac{\log(1 - p)}{\log(1 - w^s)} \right\rceil
$$

Con $p = 0{,}99$ y $s = 4$: si el 70 % de los emparejamientos es bueno, $N = 17$; si es el 50 %, 72; si es el 30 %, 567. Nótese que $N$ no depende de cuántos puntos hay, sino de la **fracción** de buenos y del tamaño de la muestra: por eso RANSAC funciona con miles de puntos, y por eso los modelos con muchos parámetros (más puntos por muestra) cuestan más.

*Diagrama: **RANSAC.** A la izquierda, el ejemplo con una recta: la ganadora reúne 24 puntos y los atípicos quedan lejos. A la derecha, la fórmula de $N$ y la tabla de iteraciones para una recta ($s = 2$) y para una homografía ($s = 4$) con $p = 0{,}99$.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-6))

> **Laboratorio interactivo: RANSAC paso a paso: emparejamientos con atípicos, hipótesis al azar y el consenso que gana**
>
> Con 30 % de atípicos y umbral de 3 píxeles, RANSAC suele necesitar unas 17 hipótesis (la lectura muestra cuántas lleva y cuántas pedía la fórmula). Avanza una a una: cada hipótesis sale de 4 puntos al azar y los que concuerdan se pintan de verde. Sube los atípicos al 60 %: aparecen muchas más hipótesis malas y la fórmula pide más. Sube el umbral a 12: las hipótesis malas empiezan a «explicar» puntos que no deben y el consenso se infla. Con «Refinar», la homografía final se reajusta con todos los inliers y el error baja.
>
> Los datos: 40 emparejamientos entre dos imágenes de 320 × 240; los buenos cumplen una homografía verdadera con un ruido de 1 px, y los atípicos caen en cualquier lugar. Cada hipótesis sale de 4 puntos al azar (lo mínimo para fijar una homografía); el consenso es cuántos de los 40 caen a menos del umbral. Sube los atípicos al 60 % y mira cuántas hipótesis hacen falta; sube el umbral a 12 y mira cómo las hipótesis malas empiezan a «explicar» puntos que no deben. El botón «Refinar» reajusta la homografía con todos los inliers del mejor consenso: es el último paso real de RANSAC.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-lab-2

## Panoramas: unir fotos con una homografía

> **Imagínalo así.** Cuando panoramizas con el teléfono, no mueves de lugar la cámara: la giras. Las fotos sucesivas son vistas del mismo mundo desde el mismo punto, y cada una se relaciona con la anterior por una homografía. Unir es «pegar» una sobre la otra, deformada para que los puntos coincidan, y suavizar la costura.

La tubería de un panorama junta todo lo del capítulo. Se detectan puntos en las dos fotos (Harris, DoG o FAST), se describen (SIFT u ORB), se emparejan con la prueba del cociente, se estima $H$ con RANSAC y se **deforma** (*warp*) la foto 2 con `cv2.warpPerspective` hasta el marco de la foto 1. En la zona común se **mezclan** (*blending*) las dos fotos, con un peso que pasa de 1 a 0 a lo largo del traslape (mezcla lineal, o por bandas de frecuencia si hace falta ocultar un cambio de exposición). Dos condiciones deben cumplirse, y son los casos en que el método falla: la escena es **plana o lejana**, o la cámara **solo gira**; y hay **textura suficiente** (una pared lisa no da puntos) sin patrones repetidos (rejas, tejas), que producen emparejamientos falsos con cociente cercano a 1. Los programas profesionales agregan una compensación de exposición y el **ajuste de haces** (*bundle adjustment*: afinar a la vez todas las cámaras y todos los puntos hasta que el error de reproyección total sea el menor posible), que aparece en el [capítulo 6](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html).

*Diagrama: **La tubería completa.** Seis etapas: dos fotos, puntos, descriptores, emparejamiento con el cociente, RANSAC y mezcla. Con las dos vistas de la mesa de la práctica: 393 puntos de ORB, 140 emparejamientos tras el cociente y 126 aceptados por RANSAC.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-diagrama-7))

> **Laboratorio interactivo: Arma un panorama con dos fotos y mira la homografía que las une**
>
> Dos «fotos» de un mismo mantel tomadas por una cámara que gira 6° entre una y otra. La tubería es la del capítulo: esquinas de Harris, un descriptor por esquina (un parche de 15 × 15 normalizado), prueba del cociente, RANSAC y homografía final con todos los inliers. Con los valores iniciales el panorama sale limpio y la lectura muestra emparejamientos y aceptados. Sube el giro: con unos 15° a 18° casi no sobreviven emparejamientos, porque el parche simple no es invariante al giro (para eso están SIFT y ORB) y el panorama se rompe. Cambia la exposición de la foto 2 y la mezcla de la zona común. Baja el cociente de Lowe a 0,5: casi no quedan emparejamientos; súbelo a 1: pasan todos, también los falsos, y RANSAC tiene más trabajo.
>
> Las dos «fotos» son vistas de un mismo mantel de parches (con las monedas y la taza de la mesa encima) tomadas con una cámara que solo gira: la imagen de un plano y la de una cámara que gira se relacionan siempre con una homografía. La tubería es la del capítulo: esquinas de Harris, un descriptor por esquina (un parche de 15 × 15 normalizado), prueba del cociente, RANSAC y la homografía final reajustada con todos los inliers. El descriptor de parches no es invariante al giro: a partir de unos 15° casi no sobreviven emparejamientos y el panorama se rompe. Para eso están SIFT y ORB.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html#03-lab-3

### Práctica (en la terminal): Empareja ORB entre dos vistas de la mesa y compara la homografía que encuentra RANSAC con la real

Necesitas la carpeta `vision` con el entorno activado y `mesa.png` creado (capítulo 1). Para que el resultado se pueda comprobar, la segunda vista no es una foto nueva: se obtiene deformando `mesa.png` con una homografía **que tú conoces**. Después, ORB y RANSAC tienen que encontrarla sin ayuda. Al final puedes repetirlo con dos fotos tuyas de un mismo lugar con textura (un objeto con letras, una estantería), **sin personas**.

1. Guarda este script como `segunda.py`; gira la mesa 4° alrededor de su centro y después la desplaza 12 píxeles a la derecha y 8 hacia abajo:

```
"""segunda.py: genera mesa2.png, la mesa vista tras un giro conocido de la cámara.

Uso: python segunda.py     (necesita mesa.png)
"""
import cv2
import numpy as np

a = cv2.imread("mesa.png")
if a is None:
    raise SystemExit("No encuentro mesa.png. Corre antes: python mesa.py")

# Movimiento conocido: giro de 4 grados alrededor del centro y desplazamiento de (12, 8) píxeles
H_real = np.vstack([cv2.getRotationMatrix2D((160, 120), 4, 1.0), [0, 0, 1]])
H_real[:2, 2] += (12, 8)
b = cv2.warpPerspective(a, H_real, (320, 240), borderMode=cv2.BORDER_REPLICATE)
cv2.imwrite("mesa2.png", b)
print("guardé mesa2.png. La homografía real (mesa.png -> mesa2.png) es:")
print(np.round(H_real, 4))
```

2. Guarda este otro como `emparejar.py`:

```
"""emparejar.py: ORB, prueba del cociente de Lowe y homografía con RANSAC entre dos fotos.

Uso: python emparejar.py                      (mesa.png y mesa2.png)
     python emparejar.py foto1.jpg foto2.jpg  (dos fotos tuyas)
"""
import sys

import cv2
import numpy as np

nombre1, nombre2 = (sys.argv[1], sys.argv[2]) if len(sys.argv) > 2 else ("mesa.png", "mesa2.png")
a = cv2.imread(nombre1)
b = cv2.imread(nombre2)
if a is None or b is None:
    sys.exit("No encuentro las dos fotos. Uso: python emparejar.py foto1.jpg foto2.jpg")

# 1. Características: puntos de interés y descriptores binarios de 256 bits (32 bytes)
orb = cv2.ORB_create(nfeatures=1000)
kp1, des1 = orb.detectAndCompute(cv2.cvtColor(a, cv2.COLOR_BGR2GRAY), None)
kp2, des2 = orb.detectAndCompute(cv2.cvtColor(b, cv2.COLOR_BGR2GRAY), None)
print(f"puntos en la foto 1: {len(kp1)}, en la foto 2: {len(kp2)}")

# 2. Emparejar por distancia de Hamming; para cada descriptor, sus 2 vecinos más cercanos
bf = cv2.BFMatcher(cv2.NORM_HAMMING)
pares = bf.knnMatch(des1, des2, k=2)
print("emparejamientos de fuerza bruta:", len(pares))

# 3. Prueba del cociente de Lowe: el mejor vecino debe ser claramente mejor que el segundo
buenos = [p[0] for p in pares if len(p) == 2 and p[0].distance < 0.75 * p[1].distance]
print("tras la prueba del cociente (0,75):", len(buenos))

# 4. Homografía con RANSAC: umbral de 3 píxeles de error de reproyección
if len(buenos) >= 4:
    origen = np.float32([kp1[m.queryIdx].pt for m in buenos]).reshape(-1, 1, 2)
    destino = np.float32([kp2[m.trainIdx].pt for m in buenos]).reshape(-1, 1, 2)
    H, mascara = cv2.findHomography(origen, destino, cv2.RANSAC, 3.0)
    if H is None:
        sys.exit("RANSAC no encontró ninguna homografía: prueba con fotos del mismo lugar y con más textura")
    n_buenos = int(mascara.sum())
    print(f"RANSAC acepta {n_buenos} de {len(buenos)} ({100 * n_buenos / len(buenos):.0f} %)")
    print("homografía H (la foto 1 en la foto 2):")
    print(np.round(H / H[2, 2], 4))
    salida = cv2.drawMatches(a, kp1, b, kp2, buenos, None, matchesMask=mascara.ravel().tolist(),
                             matchColor=(0, 200, 0), flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
    cv2.imwrite("emparejamientos.png", salida)
    print("guardé emparejamientos.png (en verde, los que RANSAC acepta)")
else:
    print("muy pocos emparejamientos buenos: prueba con fotos del mismo lugar y con más textura")
```

3. Ejecútalos en orden:

```
python segunda.py
python emparejar.py
```

4. Abre `emparejamientos.png`: cada línea une un punto de la foto 1 con su pareja en la foto 2; en verde, los que RANSAC acepta. Cambia `0.75` por `0.9` y por `0.6`, y `3.0` por `1.0`, y vuelve a ejecutar. Para fotos tuyas: `python emparejar.py foto1.jpg foto2.jpg`.

**Qué observar:** `segunda.py` imprime la homografía real, `[[0,9976 0,0698 4,019], [-0,0698 0,9976 19,4533], [0 0 1]]`: el giro de 4° está en el bloque de arriba a la izquierda y la última columna mezcla los 12 y 8 píxeles con el giro hecho alrededor del centro. `emparejar.py` encuentra 393 puntos en la foto 1 y 368 en la 2; la prueba del cociente deja 140 emparejamientos y RANSAC acepta 126 (90 %), con una homografía casi idéntica a la real: `[[0,9974 0,072 3,95], [-0,0664 0,9978 19,10], [0 0 1]]`. (Los números pueden variar un poco con la versión de OpenCV.) Con el cociente en 0,9 pasan 253 emparejamientos y RANSAC acepta 192 (76 %): la proporción baja porque entran los falsos que el cociente ya no filtra. Con 0,6 quedan 73 y acepta 69 (95 %): pocos y casi todos buenos. Con el umbral de RANSAC en 1,0 píxel acepta solo 77 de los 140, porque exige más precisión que la del descriptor. Las dos vistas comparten el ruido (una sale de la otra), así que con fotos reales los números serán menores. Con una pared lisa o con una reja repetida, los emparejamientos se disparan en cualquier dirección y RANSAC acepta pocos. Si la escena no es plana y la cámara se desplaza mucho, la homografía no puede explicar todo: es el límite que lleva al capítulo 4.

> **En la práctica.** **Dónde vive esto hoy.** El panorama del teléfono, el estabilizador de video y la realidad aumentada que clava un objeto sobre una página o una mesa usan esta tubería (con variantes aprendidas de la detección y la descripción). El reconocimiento de objetos «de catálogo» (una portada de libro, un cuadro, una etiqueta) empareja características con una base de imágenes y valida con RANSAC. La reconstrucción 3D de ciudades a partir de fotos (capítulo 6), el seguimiento visual de un robot y el escaneo de documentos con el teléfono empiezan por la misma pregunta: ¿qué puntos de esta imagen están en aquella?

## La idea clave

RANSAC: estimar con subconjuntos al azar y quedarse con el modelo que más datos explica. Antes, una característica útil es un punto que se localiza con precisión en todas las direcciones (una esquina, que Harris mide con $R = \det M - k\,\mathrm{tr}(M)^2$), que conserva su identidad al cambiar la escala (SIFT, con diferencias de gaussianas) y que se describe con un vector comparable (128 números en SIFT, 256 bits en ORB). Emparejar siempre da un vecino más cercano, también para puntos que no están en la otra foto; la prueba del cociente $d_1/d_2 < 0{,}75$ descarta los ambiguos, y RANSAC, con $N = \lceil \log(1 - p) / \log(1 - w^s) \rceil$ intentos de $s = 4$ puntos, encuentra la homografía que explica a los demás aunque la mitad esté mal.

## Pruébate

### Pruébate

- **Una ventana sobre un borde recto: ¿cómo son los autovalores de la matriz M y cuánto vale el signo de R?**
  Respuesta: Uno grande y otro casi cero. R = λ₁λ₂ − k(λ₁+λ₂)² es negativo, porque el segundo término domina: Harris descarta los bordes.
- **¿Por qué Harris no es invariante a la escala?**
  Respuesta: Porque la ventana tiene un tamaño fijo: una esquina de cerca, vista de lejos con la misma ventana, es un borde curvo. SIFT lo resuelve buscando en el espacio de escalas.
- **¿Cuántos números tiene un descriptor SIFT y de dónde sale esa cifra?**
  Respuesta: 128: una rejilla de 4 × 4 celdas con un histograma de 8 orientaciones en cada una (4 · 4 · 8 = 128).
- **Dos descriptores de 8 bits son 10110010 y 10010011. ¿Cuál es su distancia de Hamming?**
  Respuesta: Difieren en 2 posiciones (el tercer bit y el último), así que la distancia es 2.
- **Con p = 0,99, s = 4 y w = 0,5, ¿cuántas iteraciones de RANSAC hacen falta?**
  Respuesta: N = ⌈log 0,01 / log(1 − 0,5⁴)⌉ = ⌈−4,605 / −0,0645⌉ = 72. Con w = 0,7 bastan 17.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el detector FAST y por qué es tan rápido?
   Pista: busca «FAST corner detector Rosten Drummond».
2. ¿Qué son SURF (*Speeded-Up Robust Features*), BRISK (*Binary Robust Invariant Scalable Keypoints*) y AKAZE (*Accelerated-KAZE*) y en qué se parecen y se diferencian de SIFT y ORB?
   Pista: busca «AKAZE BRISK SURF comparison feature detectors».
3. ¿Qué es LO-RANSAC (*Locally Optimized RANSAC*), MSAC (*M-estimator SAmple Consensus*) o PROSAC (*PROgressive SAmple Consensus*) y qué mejora cada variante de RANSAC?
   Pista: busca «MSAC PROSAC USAC RANSAC variants».
4. ¿En qué se diferencian las proyecciones plana, cilíndrica y esférica de un panorama, y por qué una sola homografía deforma los bordes cuando el panorama pasa de unos 90°?
   Pista: busca «cylindrical spherical panorama warping image stitching».
5. ¿Qué es SuperPoint y cómo reemplaza a un detector de esquinas con una red aprendida?
   Pista: busca «SuperPoint SuperGlue learned features».

## Para saber más

### Para saber más

- [Lowe, «Distinctive Image Features from Scale-Invariant Keypoints» (IJCV, 2004)](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf) · el artículo de SIFT, con la prueba del cociente, en inglés
- [Detección de esquinas](https://en.wikipedia.org/wiki/Corner_detection) · Harris, Shi-Tomasi y FAST, en inglés
- [ORB (Oriented FAST and Rotated BRIEF)](https://en.wikipedia.org/wiki/Oriented_FAST_and_rotated_BRIEF) · el descriptor y el artículo de 2011, en inglés
- [RANSAC](https://en.wikipedia.org/wiki/Random_sample_consensus) · el algoritmo, la fórmula de N y sus variantes, en inglés
- [Homografía en visión por computador](https://en.wikipedia.org/wiki/Homography_%28computer_vision%29) · la matriz, el DLT y sus usos, en inglés
- [Unión de imágenes (image stitching)](https://en.wikipedia.org/wiki/Image_stitching) · el flujo completo de un panorama, en inglés
- [Szeliski, Computer Vision: Algorithms and Applications (2.ª ed.), capítulo 7](https://szeliski.org/Book/) · detección, descripción y alineamiento, en inglés
