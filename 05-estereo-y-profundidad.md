---
titulo: "Geometría epipolar, estéreo y profundidad"
curso: "Visión por computador"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Geometría epipolar, estéreo y profundidad

*Una sola foto no dice a qué distancia está nada, pero dos fotos tomadas desde sitios distintos sí. Este capítulo explica por qué: el punto que se ve en una imagen solo puede estar sobre una línea en la otra (la geometría epipolar), cómo se estima esa relación con ocho parejas de puntos, cómo se acomodan las imágenes para que la línea sea una fila y cómo la disparidad se convierte en milímetros con Z = 18.000 / d. En la mesa del curso, el paño sale a d = 60 px y el borde de la taza, a 85,7 px. Al final: los sensores que miden la profundidad con luz propia y las redes que la adivinan desde una sola imagen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html.

El material de Computación está en proceso de curado: puede tener errores.

Con la cámara calibrada del [capítulo 4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html), la app sabe qué rayo trae cada píxel, pero no a qué distancia está lo que ve. En este capítulo le agregamos una segunda cámara: la app mide la **profundidad** de la mesa. Usamos la mesa del [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html), ahora con relieve: monedas de 2 mm, fichas de 4 mm y una taza de 90 mm de alto, vista por dos cámaras iguales a la del curso, paralelas y separadas **B = 60 mm**. Los emparejamientos entre imágenes vienen del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html).

## Dos cámaras: la geometría epipolar

> **Imagínalo así.** Te dicen que tu amigo está en una calle de la ciudad, pero no cuál. Buscarlo en todo el plano sería largo; buscarlo a lo largo de esa calle es rápido. La **geometría epipolar** hace lo mismo con dos fotos: dado un punto en la primera, su pareja en la segunda no puede estar en cualquier lugar, sino sobre una línea.

Un punto $X$ del mundo se ve en la imagen izquierda como $x$. Todo lo que el píxel $x$ sabe de $X$ es el **rayo** que sale del centro de la cámara por ese píxel: $X$ puede estar en cualquier punto del rayo, cerca o lejos. Ese mismo rayo, visto desde la otra cámara, dibuja una **recta** en la imagen derecha: la **línea epipolar** (*epipolar line*). El correspondiente de $x$ está sobre ella, y la búsqueda pasa de dos dimensiones a una.

La construcción tiene nombres propios. Los dos centros de cámara y el punto $X$ definen un **plano epipolar**; la recta que une los dos centros es la **línea base** (*baseline*), de longitud $B$. La línea base cruza cada plano de imagen en un **epipolo** (*epipole*): la imagen del centro de la otra cámara. Todas las líneas epipolares de una imagen pasan por su epipolo.

*Diagrama: **El correspondiente está sobre una línea.** Dos cámaras con centros O y O′ y sus planos de imagen; el punto X del mundo forma con los dos centros el plano epipolar (en naranja). En la imagen 1, X se ve como x. El rayo de O a X, visto desde O′, es una recta en la imagen 2: la línea epipolar l′, que pasa por el epipolo e′. Tres puntos del rayo a distintas profundidades (en rosa) se ven en la imagen 2 sobre l′: buscar el correspondiente de x es elegir uno de ellos. Los epipolos e y e′ son donde la línea base corta cada imagen.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-1))

Con las cámaras del curso, paralelas y a la misma altura, los centros están en el eje $x$: la línea base es horizontal y los epipolos están en el infinito. Las líneas epipolares son entonces las **filas** de la imagen, y el correspondiente de un píxel $(u, v)$ de la izquierda está en la misma fila $v$ de la derecha, corrido unos píxeles a la izquierda. Si la cámara derecha se gira o se adelanta, las líneas se inclinan y se juntan en un epipolo: en el laboratorio, un giro de 4° ya manda el epipolo derecho a $(-4.130; 120)$, y las líneas dejan de ser horizontales.

## La matriz esencial y la matriz fundamental

> **Imagínalo así.** Un mapa del metro no dice cuántos metros hay entre estaciones, pero sí qué estaciones están en la misma línea. Las matrices epipolares son ese mapa para dos cámaras: no dan la profundidad de ningún punto, pero dicen qué puntos pueden ser pareja.

La restricción epipolar se escribe con una sola ecuación. En **coordenadas normalizadas** ($x = K^{-1}u$, las del capítulo 4), si la segunda cámara está en $R, t$ respecto de la primera, el punto $x$ de la primera y su pareja $x'$ cumplen

$$
x'^{\,T} E\, x = 0, \qquad E = [t]_\times R
$$

donde $[t]_\times$ es la matriz del producto vectorial con $t$. La **matriz esencial** $E$ (*essential matrix*; Longuet-Higgins, 1981) tiene rango 2 y cinco grados de libertad (tres del giro y dos de la dirección de $t$: la escala de $t$ se pierde). Dado $x$, el vector $E\,x$ da los tres coeficientes de la línea epipolar.

Si en vez de coordenadas normalizadas se usan **píxeles** $u$, la misma restricción es $u'^{\,T} F\, u = 0$, con la **matriz fundamental** $F$ (*fundamental matrix*; Faugeras y Hartley, 1992), que reúne todo, incluida K:

$$
F = K'^{-T}\, E\, K^{-1}, \qquad E = K'^{\,T}\, F\, K
$$

$F$ tiene rango 2 y siete grados de libertad. Su ventaja es que se estima **sin conocer las cámaras**, solo con parejas de píxeles; $E$ es lo que se necesita para recuperar el movimiento. Si K es conocida, de $E$ salen $R$ y $t$ (con $\lvert t\rvert = 1$), con cuatro soluciones posibles, de las que se escoge la que deja los puntos **delante** de las dos cámaras (la prueba de la quiralidad, *cheirality*; `cv2.recoverPose`).

*Diagrama: **De E a F.** Tres recuadros: píxeles, con u′ᵀ F u = 0 (F de rango 2 y siete grados de libertad, sin conocer las cámaras); coordenadas normalizadas, con x′ᵀ E x = 0 (E de rango 2 y cinco grados de libertad); y el movimiento entre las cámaras, con E = [t]× R, donde la escala de t se pierde. Las flechas dicen que K y K′ pasan de uno a otro, y R, t, de E al movimiento. Abajo, la relación completa F = K′⁻ᵀ [t]× R K⁻¹, el caso de las cámaras del curso (R = I y t = (−60; 0; 0) mm, con F proporcional a una matriz que obliga a que v′ = v) y cuántas parejas hacen falta (siete para F, cinco para E con K conocida).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-2))

Para las cámaras del curso, $R = I$ y $t = (-60; 0; 0)$ mm: $F$ es proporcional a una matriz casi vacía que solo dice $v' = v$. Esa misma forma, con un par de números, es la que sale cuando se estima $F$ de un par de imágenes ya acomodadas (la práctica de abajo la recupera).

## El algoritmo de los ocho puntos (normalizado, de Hartley)

> **Imagínalo así.** Para fijar una mesa de tres patas basta con apoyar tres; para fijar una de cuatro hace falta que todas coincidan, y si una cojea, la mesa baila. Con $F$ pasa igual: siete parejas la determinan, y con muchas más, si hay ruido, se busca la matriz que menos cojea en promedio.

Las parejas vienen del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html): puntos **ORB** (*Oriented FAST and Rotated BRIEF*) emparejados y filtrados con **RANSAC** (*RANdom SAmple Consensus*, consenso de muestras al azar). Cada pareja $(u, v) \leftrightarrow (u', v')$ da una ecuación **lineal** en los nueve números de $F$: $u'u\,F_{11} + u'v\,F_{12} + u'\,F_{13} + \dots + F_{33} = 0$. Con $n \ge 8$ parejas se arma una matriz $A$ de $n \times 9$ y se busca $f$ con $A f \approx 0$ y $\lvert f\rvert = 1$: la solución es la última columna de $V$ en la **descomposición en valores singulares** (*singular value decomposition*, SVD) de $A$. Es el **algoritmo de los ocho puntos** (*eight-point algorithm*). Dos detalles lo hacen funcionar:

- **Normalizar** (Hartley, 1997). Con coordenadas en píxeles, las columnas de $A$ mezclan productos de cientos por cientos con unos, y el SVD queda mal condicionado: unas décimas de píxel de ruido bastan para torcer $F$. La receta es trasladar los puntos de cada imagen para que su centroide sea el origen, escalarlos para que su distancia media al origen sea $\sqrt{2}$, estimar con esos puntos y **desnormalizar** al final: $F = T'^{\,T}\hat{F}\,T$. Es una línea de código y cambia el resultado de «inservible» a «bueno».
- **Imponer el rango 2.** Con ruido, la $F$ estimada sale de rango 3, y entonces las líneas epipolares no pasan todas por un mismo punto. Se descompone $\hat{F}$ con SVD, se anula el menor valor singular y se recompone: la matriz de rango 2 más cercana.

*Diagrama: **El algoritmo de los ocho puntos normalizado.** Seis cajas en dos filas: las parejas de puntos (al menos 8, de ORB y RANSAC); normalizar (centroide en el origen, distancia media √2, dando T y T′); armar A, de n × 9, con una fila [u′u, u′v, u′, v′u, v′v, v′, u, v, 1] por pareja; el SVD de A, de donde f es la última columna de V; imponer el rango 2; y desnormalizar con F = T′ᵀ F̂ T. Abajo, por qué normalizar (las columnas valen hasta 10⁵ y el SVD se vuelve inestable) y por qué forzar el rango 2 (que las líneas converjan en el epipolo).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-3))

Con parejas reales hay malas (**atípicos**, *outliers*), y se mete el algoritmo dentro de RANSAC, del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html): se toman 8 parejas al azar, se estima $F$, se cuentan las parejas que cumplen $\lvert u'^{\,T} F u\rvert$ pequeño (en realidad, la distancia del punto a su línea epipolar) y se repite. Con 70 % de parejas buenas, para tener un 99 % de probabilidad de sacar al menos una muestra sin atípicos hacen falta 78 iteraciones con muestras de 8 (contra 17 para una homografía, que necesita 4 puntos): más puntos por muestra, muchas más iteraciones. En OpenCV, `cv2.findFundamentalMat(p1, p2, cv2.FM_RANSAC, 1.0, 0.99)`; ojo, que con `FM_RANSAC` cada muestra es de **7** puntos (el algoritmo de los siete puntos, que usa que $F$ tiene siete grados de libertad y puede dar hasta tres soluciones), y con 7 puntos por muestra y 70 % de parejas buenas bastan $\lceil \log 0{,}01 / \log(1 - 0{,}7^7) \rceil = 54$ iteraciones. Los 78 son la cuenta con 8. Con $K$ conocida, el **algoritmo de los cinco puntos** de Nistér (2004) estima $E$ con solo 5 parejas y es el que usa `cv2.findEssentialMat`: necesita menos iteraciones.

> **Laboratorio interactivo: Haz clic en un punto de la imagen izquierda y mira su línea epipolar en la derecha**
>
> Las imágenes se generan trazando rayos sobre la mesa con relieve. Con las cámaras del curso (B = 60 mm, paralelas), pulsa el punto (250; 80), que cae sobre el borde de la taza: su línea en la derecha es la fila 80 y los candidatos son el mismo rayo a Z = 150, 210, 300 y 450 mm; el verdadero está a Z = 210 mm, con una disparidad d = 85,7 px. Gira la cámara derecha 4° (o inclínala): las líneas dejan de ser horizontales y el epipolo derecho sale a (−4.130; 120). Con «Mostrar varias líneas», ves cómo se abren en abanico. Después estima F: con 20 puntos simulados y σ = 0,5 px, el error epipolar medio (la distancia de las parejas a su línea) es de 0,30 px con la normalización de Hartley y de 4,58 px sin ella; desmarca «Normalizar» para verlo, y repite con otras semillas (en una de ellas salen 1,14 y 7,24 px). Baja a 8 puntos: con el mínimo, el error se dispara.
>
> Las imágenes se generan trazando rayos sobre la mesa con relieve: monedas de 2 mm, fichas de 4 mm y la taza de 90 mm, con la cámara izquierda sobre la mesa a 300 mm (f = 300 px, centro (160; 120)). Con las cámaras del curso (paralelas, B = 60 mm) las líneas son horizontales y la disparidad de la mesa es d = 18.000 / 300 = 60 px. F verdadera sale de K, R y t: F = K⁻ᵀ [t]× R K⁻¹. Para estimarla se simulan emparejamientos de puntos al azar delante de las cámaras, con ruido, y se resuelve el sistema lineal de los ocho puntos.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-lab-1

### Práctica (en la terminal): Estima la matriz fundamental y dibuja las líneas epipolares sobre un par público

Necesitas el entorno de la carpeta `vision` (`opencv-python` y `numpy`). El par es el «aloe» de Middlebury, una de las imágenes de ejemplo del repositorio de OpenCV (se baja con `estereo.py`, de la práctica siguiente, a la carpeta `par`); también puedes usar dos fotos tuyas de una escena fija, tomadas moviendo la cámara unos centímetros hacia un lado.

1. Guarda este script en la carpeta `vision` con el nombre `epipolar.py`:

```
"""epipolar.py: estima la matriz fundamental F de dos fotos y dibuja las líneas epipolares.

Uso:
    python epipolar.py                    # par público «aloe» (lo deja estereo.py en par/)
    python epipolar.py foto1.jpg foto2.jpg
Guarda epipolar.png: a la izquierda puntos de la foto 1; a la derecha, sus líneas epipolares en la foto 2 y los puntos emparejados.
"""
import sys

import cv2
import numpy as np

ruta1, ruta2 = (sys.argv[1], sys.argv[2]) if len(sys.argv) > 2 else ("par/aloeL.jpg", "par/aloeR.jpg")
im1, im2 = cv2.imread(ruta1), cv2.imread(ruta2)
if im1 is None or im2 is None:
    raise SystemExit("No se pudieron leer las fotos. Con el par público, corre antes: python estereo.py")
g1, g2 = cv2.cvtColor(im1, cv2.COLOR_BGR2GRAY), cv2.cvtColor(im2, cv2.COLOR_BGR2GRAY)

orb = cv2.ORB_create(3000)
k1, d1 = orb.detectAndCompute(g1, None)
k2, d2 = orb.detectAndCompute(g2, None)
pares = cv2.BFMatcher(cv2.NORM_HAMMING).knnMatch(d1, d2, k=2)
buenos = [m for m, n in (p for p in pares if len(p) == 2) if m.distance < 0.75 * n.distance]     # prueba del cociente (cap. 3)
p1 = np.float32([k1[m.queryIdx].pt for m in buenos])
p2 = np.float32([k2[m.trainIdx].pt for m in buenos])
print(f"{len(k1)} y {len(k2)} puntos; {len(buenos)} emparejamientos tras la prueba del cociente")

F, mascara = cv2.findFundamentalMat(p1, p2, cv2.FM_RANSAC, 1.0, 0.99)      # RANSAC con muestras de 7 puntos (al 70 %: 54 iteraciones)
dentro = mascara.ravel() == 1
p1, p2 = p1[dentro], p2[dentro]
print(f"{dentro.sum()} puntos coherentes con una sola F ({100 * dentro.mean():.0f} %)")
F = F / np.linalg.norm(F)
print("F =\n", np.round(F, 4), f"\ndet(F) = {np.linalg.det(F):.1e} (debe ser casi 0: F tiene rango 2)")

lineas = cv2.computeCorrespondEpilines(p1.reshape(-1, 1, 2), 1, F).reshape(-1, 3)    # a x + b y + c = 0 en la foto 2
dist = np.abs(np.sum(lineas[:, :2] * p2, axis=1) + lineas[:, 2]) / np.hypot(lineas[:, 0], lineas[:, 1])
print(f"distancia de cada punto a su línea epipolar: media {dist.mean():.2f} px, máxima {dist.max():.2f} px")
inclinacion = np.degrees(np.arctan2(np.abs(lineas[:, 0]), np.abs(lineas[:, 1])))        # 0° = línea horizontal
print(f"inclinación de las líneas respecto a la horizontal: media {inclinacion.mean():.1f}°")

rng = np.random.default_rng(1)
salida1, salida2 = im1.copy(), im2.copy()
w = im2.shape[1]
for i in rng.choice(len(p1), size=min(12, len(p1)), replace=False):
    c = tuple(int(v) for v in rng.integers(60, 255, 3))
    a, b, cc = lineas[i]
    cv2.line(salida2, (0, int(round(-cc / b))), (w, int(round(-(cc + a * w) / b))), c, 1, cv2.LINE_AA)
    cv2.circle(salida1, tuple(int(v) for v in p1[i]), 6, c, -1, cv2.LINE_AA)
    cv2.circle(salida2, tuple(int(v) for v in p2[i]), 6, c, 2, cv2.LINE_AA)
cv2.imwrite("epipolar.png", np.hstack([salida1, salida2]))
print("Guardado epipolar.png")
```

2. El par «aloe» lo baja `estereo.py`, que se escribe en la práctica siguiente (más abajo, en «Disparidad y profundidad»): guarda ese script y córrelo una vez, y después ejecuta `epipolar.py`. Si prefieres no adelantarte, usa dos fotos tuyas: `python epipolar.py foto1.jpg foto2.jpg`.

```
python estereo.py
python epipolar.py
```

3. Abre `epipolar.png`: a la izquierda, 12 puntos de la primera foto; a la derecha, sus líneas epipolares y los puntos emparejados.

**Qué observar:** con el par «aloe», ORB encuentra unas 870 parejas tras la prueba del cociente y RANSAC deja unas 700 (82 %). Es un par ya rectificado: la $F$ sale casi vacía, con dos valores $\pm 0{,}71$ en las posiciones $(2,3)$ y $(3,2)$, que dice $v' = v$; los puntos están a unos 0,02 px de su línea (la máxima, 1 px, es el umbral de RANSAC), las líneas tienen inclinación de 0° y el determinante vale casi 0, porque $F$ tiene rango 2. Con dos fotos tuyas movidas en diagonal, las líneas aparecen inclinadas y en abanico, y el error medio sube a décimas de píxel. Si RANSAC deja menos del 50 % de parejas, la escena tiene poca textura o las fotos se parecen poco.

## Rectificación: líneas epipolares horizontales

> **Imagínalo así.** Para comparar dos hojas cuadriculadas que están torcidas entre sí, primero las enderezas hasta que las filas de una caigan sobre las filas de la otra. Con las imágenes de un par estéreo se hace exactamente eso, con una transformación para cada una.

Cuando las cámaras no están perfectamente paralelas (siempre), las líneas epipolares son rectas inclinadas que se juntan en el epipolo, y buscar a lo largo de ellas es incómodo. La **rectificación** (*rectification*) aplica una homografía a cada imagen, $H$ a la izquierda y $H'$ a la derecha, que equivale a girar virtualmente las dos cámaras hasta hacerlas **paralelas y con la misma altura**. Después de rectificar, las líneas epipolares son las filas y los epipolos están en el infinito.

*Diagrama: **Antes y después de rectificar.** A la izquierda, un par de imágenes en el que cada una tiene un abanico de líneas epipolares que convergen en su epipolo: el correspondiente de un punto está en una recta inclinada distinta para cada punto. A la derecha, las mismas imágenes tras la rectificación: las líneas son filas horizontales y los correspondientes están en la misma fila, corridos solo en horizontal. Abajo, qué hace la rectificación: dos homografías (`cv2.stereoRectify` y `cv2.initUndistortRectifyMap`) que giran las cámaras hasta hacerlas paralelas, y que dejan la búsqueda en una sola dimensión.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-4))

En OpenCV, `cv2.stereoCalibrate` calibra el par (K, distorsión, y $R, t$ entre las cámaras) con fotos del tablero vistas por las dos, `cv2.stereoRectify` calcula las homografías y `cv2.initUndistortRectifyMap` y `cv2.remap` las aplican, de paso quitando la distorsión. Las cámaras del curso ya están rectificadas por construcción, y el par público «aloe» también; con tu propio par de cámaras, ese es el primer paso.

## Disparidad y profundidad: triangulación

> **Imagínalo así.** Estira el brazo y mira el dedo con un ojo y luego con el otro: el dedo salta respecto del fondo, y salta más si está cerca. Ese salto es la **disparidad**. Los ojos no miden metros, pero el cerebro sabe que más salto quiere decir más cerca.

En un par rectificado, el correspondiente de $(u, v)$ de la izquierda es $(u - d, v)$ en la derecha. El número $d$ es la **disparidad** (*disparity*), en píxeles. Con triángulos semejantes (la figura siguiente), la profundidad es

$$
Z = \frac{f\,B}{d}
$$

Con la cámara del curso, $f B = 300 \cdot 60 = 18.000$ px·mm, y $Z = 18.000 / d$ mm. El paño de la mesa, a 300 mm, tiene $d = 60$ px; las monedas (2 mm) están a $Z = 298$ mm y $d = 60{,}4$; las fichas (4 mm), a 296 y $60{,}8$; y el **borde de la taza** (90 mm de alto), a 210 mm, tiene $d \approx 85{,}7$ px. Más cerca, más disparidad; en el infinito, $d = 0$. Con $d$, $Z$ y la K de la cámara se obtiene el punto 3D completo: $X = (u - c_x)Z/f$, $Y = (v - c_y)Z/f$. Eso es **triangular** (*triangulate*): cruzar los dos rayos. `cv2.triangulatePoints` lo hace para el caso general, y `cv2.reprojectImageTo3D` para un mapa de disparidad completo.

*Diagrama: **Triangulación con dos cámaras paralelas.** Vista desde arriba y sin escala: dos cámaras separadas B = 60 mm, con focal f = 300 px. Los rayos de cada cámara cruzan el paño (Z = 300 mm, d = 60 px) y el borde de la taza (Z = 210 mm, d = 85,7 px). A la derecha, las disparidades de la mesa (paño 60 px, monedas 60,4, fichas 60,8 y borde de la taza 85,7) y la regla del error: un píxel de error en d cambia Z en Z² / 18.000, o sea 5 mm a 300 mm, 2,45 mm a 210 mm, 20 mm a 600 mm y 56 mm a 1.000 mm.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-5))

La **precisión** de la profundidad no es pareja: derivando $Z = fB/d$ se tiene $\Delta Z = Z^2\,\Delta d / (fB)$. Un error de un píxel en la disparidad cuesta 2,45 mm a 210 mm, 5 mm a 300 y 56 mm a un metro: crece con **el cuadrado de la distancia**. Dos formas de mejorar: separar más las cámaras (una **línea base** mayor, con el costo de que ven partes distintas de la escena y es más difícil emparejar) o usar una focal mayor, o medir $d$ con **subpíxel**. Es el mismo compromiso que tiene un par de ojos: sirve de cerca, y a 30 m casi no hay disparidad.

Falta el emparejamiento: para cada píxel de la izquierda, hallar $d$. El método más simple es el **emparejamiento por bloques** (*block matching*): se compara la ventana de $w \times w$ píxeles alrededor del píxel con las ventanas de la derecha desplazadas $d = 0, 1, \dots, d_{\max}$, y gana la de menor **suma de diferencias absolutas** (*sum of absolute differences*, SAD). Se vale de que la ventana tiene **textura**: un paño liso da la misma respuesta en todas las $d$. Dos refinamientos muy usados son la **comprobación izquierda-derecha** (un píxel vale solo si, buscando desde la derecha, vuelve al mismo sitio, lo que descarta los píxeles que una cámara ve y la otra no, las **oclusiones**) y los métodos que además exigen que $d$ cambie suavemente entre vecinos, como el **semiglobal matching** (*semi-global matching*, SGM; Hirschmüller, 2005), en el que se inspira `cv2.StereoSGBM`. Las comparaciones estándar de los algoritmos de estéreo vienen de Scharstein y Szeliski (2002) y de su banco de pruebas de Middlebury.

*Diagrama: **El emparejamiento por bloques.** A la izquierda, una ventana de w × w alrededor del píxel (u, v) de la imagen izquierda y, debajo, la misma fila de la derecha con ventanas candidatas corridas d píxeles a la izquierda; gana la de menor costo, y d es la disparidad. A la derecha, el costo de cada d (la suma de diferencias absolutas, SAD), con una curva de ejemplo: con textura hay un mínimo claro (aquí en d = 60 px, el paño de la mesa); con una ventana lisa el costo es casi parejo y no hay ganador. Abajo, los tres pasos: tomar la ventana, medir el costo para cada d y quedarse con el menor.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-7))

> **Laboratorio interactivo: Mapa de disparidad de un par estéreo: cambia el tamaño de ventana y el rango de búsqueda y mira el ruido y los huecos**
>
> El par es la mesa con relieve vista con B = 60 mm; el paño tiene un grano fino para que haya textura. Con ventana de 9 y rango de 96 px, el 77,5 % de los píxeles tiene respuesta y el 96,3 % de ellos es correcto (error de 1 px o menos); el paño sale a d = 60 y la cara superior de la taza, a d ≈ 85,7 (99,9 % bien). Baja el rango a 64: **la taza queda fuera de rango** (0 % bien) y recibe una disparidad equivocada; el laboratorio lo dice. Vuelve a 96 y baja la ventana a 3: solo el 76 % de las respuestas son correctas y el paño baja a 41 % (el ruido gana). Sube la ventana a 25: se limpia el paño, pero los bordes de la taza se ensanchan y las monedas, de 2 mm, desaparecen. Con «Comprobación izquierda-derecha» apagada, todos los píxeles dan respuesta (100 %) pero solo 74,7 % está bien. El 19 % de la izquierda (las primeras 60 columnas) no tiene pareja en la derecha: cae fuera de ella.
>
> Mesa a Z = 300 mm: d = f·B/Z = 300·60/300 = 60 px. Borde de la taza (90 mm de alto, Z = 210 mm): d ≈ 85,7 px. La correspondencia es la más simple: para cada píxel de la izquierda, se compara una ventana con las de la derecha desplazadas d = 0, 1, …, d máx y gana la de menor suma de diferencias absolutas (SAD). Con la comprobación izquierda-derecha, un píxel solo vale si, buscando desde la derecha, vuelve al mismo sitio. La mesa tiene un grano fino para que haya textura; sin él, el paño liso no se podría emparejar.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-lab-2

### Práctica (en la terminal): Calcula un mapa de disparidad con `cv2.StereoSGBM`

Necesitas el entorno de la carpeta `vision`. El script tiene tres modos: el par público «aloe» (Middlebury, en las muestras de OpenCV; se descarga solo, unos 600 KB), tu propio par ya rectificado, y un par sintético de la mesa del curso con B = 60 mm.

1. Guarda este script como `estereo.py`:

```
"""estereo.py: mapa de disparidad con cv2.StereoSGBM.

Uso:
    python estereo.py                   # par público «aloe» (Middlebury, en las muestras de OpenCV), se descarga solo
    python estereo.py izq.png der.png   # tu propio par, ya rectificado (misma altura, cámaras paralelas)
    python estereo.py --mesa            # par sintético de la mesa del curso: B = 60 mm, f = 300 px, Z = 18000 / d
Guarda disparidad.png (colores: cálido = cerca) y, con --mesa, también mesa-izq.png y mesa-der.png.
"""
import argparse
import urllib.request
from pathlib import Path

import cv2
import numpy as np

URL = "https://raw.githubusercontent.com/opencv/opencv/4.x/samples/data/"
F_MM, B_MM = 300.0, 60.0                      # la cámara del curso: f en px, base en mm

def descargar():
    Path("par").mkdir(exist_ok=True)
    for nombre in ("aloeL.jpg", "aloeR.jpg"):
        destino = Path("par") / nombre
        if not destino.exists():
            print("descargando", nombre)
            urllib.request.urlretrieve(URL + nombre, destino)
    return str(Path("par") / "aloeL.jpg"), str(Path("par") / "aloeR.jpg")

def par_mesa():
    """Las dos vistas de la mesa: el paño y las monedas, las fichas y la taza, cada capa corrida su disparidad."""
    rng = np.random.default_rng(42)
    suave = lambda: cv2.GaussianBlur(rng.normal(128, 40, (240, 460)).astype(np.float32), (0, 0), 1.2)
    paño = suave()
    izq = paño[:, 0:320].copy()
    der = paño[:, 60:380].copy()                          # la mesa, a Z = 300 mm, se corre d = 18000 / 300 = 60 px
    objetos = [("M1", 60, 55, 13, 2, 198), ("M2", 112, 48, 12, 2, 177), ("M3", 78, 112, 13, 2, 198), ("M4", 150, 178, 12, 2, 198),
               ("M5", 173, 182, 13, 2, 177), ("M6", 262, 200, 12, 2, 198), ("roja", 245, 42, 10, 4, 93),
               ("azul", 290, 118, 10, 4, 85), ("verde", 36, 196, 10, 4, 103), ("taza", 196, 92, 36, 90, 225)]
    yy, xx = np.mgrid[0:240, 0:320].astype(np.float32)
    for _, x, y, r, alto, gris in objetos:
        d = F_MM * B_MM / (300 - alto)                    # disparidad del tope del objeto
        tex = gris + (suave()[:, :320] - 128) * 0.35
        for img, dx in ((izq, 0.0), (der, -d)):
            m = ((xx - (x + dx)) ** 2 + (yy - y) ** 2 <= r * r)
            sh = tex if dx == 0 else cv2.warpAffine(tex, np.float32([[1, 0, -d], [0, 1, 0]]), (320, 240))
            img[m] = sh[m]
    return [np.clip(i + rng.normal(0, 2, i.shape), 0, 255).astype(np.uint8) for i in (izq, der)]

def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("izq", nargs="?")
    ap.add_argument("der", nargs="?")
    ap.add_argument("--mesa", action="store_true")
    ap.add_argument("--ventana", type=int, default=5, help="tamaño del bloque (impar)")
    a = ap.parse_args()

    if a.mesa:
        gi, gd = par_mesa()
        cv2.imwrite("mesa-izq.png", gi); cv2.imwrite("mesa-der.png", gd)
        maxd = 96
    else:
        ri, rd = (a.izq, a.der) if a.izq and a.der else descargar()
        gi, gd = cv2.imread(ri, cv2.IMREAD_GRAYSCALE), cv2.imread(rd, cv2.IMREAD_GRAYSCALE)
        if a.izq is None:                                 # el par público es grande: a la mitad es más rápido
            gi, gd = cv2.resize(gi, None, fx=0.5, fy=0.5, interpolation=cv2.INTER_AREA), cv2.resize(gd, None, fx=0.5, fy=0.5, interpolation=cv2.INTER_AREA)
        maxd = 16 * int(np.ceil(gi.shape[1] / 4 / 16))    # a la vista, hasta un cuarto del ancho
    b = a.ventana
    sgbm = cv2.StereoSGBM_create(minDisparity=0, numDisparities=maxd, blockSize=b, P1=8 * b * b, P2=32 * b * b,
                                 disp12MaxDiff=1, uniquenessRatio=10, speckleWindowSize=100, speckleRange=2)
    disp = sgbm.compute(gi, gd).astype(np.float32) / 16.0   # OpenCV devuelve la disparidad por 16
    valido = disp > 0
    print(f"imagen {gi.shape[1]} x {gi.shape[0]}, búsqueda de 0 a {maxd} px, bloque {b}: {100 * valido.mean():.1f} % de píxeles con respuesta")
    if a.mesa:
        print(f"mesa (paño, Z = 300 mm): d = {np.median(disp[valido & (disp < 70)]):.1f} px (esperado 60,0)")
        taza = disp[60:125, 165:228]                                                # el disco de la taza, sin su borde
        print(f"taza (borde, Z = 210 mm): d = {np.median(taza[taza > 0]):.1f} px (esperado 85,7)")
        print(f"con d = 60 y d = 85,7 salen Z = {F_MM * B_MM / 60:.0f} y {F_MM * B_MM / 85.7:.0f} mm")
    vis = np.clip(disp / maxd * 255, 0, 255).astype(np.uint8)
    color = cv2.applyColorMap(vis, cv2.COLORMAP_TURBO)
    color[~valido] = 0                                                              # negro: sin respuesta
    cv2.imwrite("disparidad.png", np.hstack([cv2.cvtColor(gi, cv2.COLOR_GRAY2BGR), color]))
    print("Guardado disparidad.png (izquierda: la imagen; derecha: la disparidad).")

if __name__ == "__main__":
    main()
```

2. Ejecútalo con el par sintético de la mesa y después con el par público:

```
python estereo.py --mesa
python estereo.py
```

3. Abre `disparidad.png` (se sobrescribe en cada corrida: míralo después de cada una): a la izquierda la imagen y a la derecha el mapa, con colores cálidos para lo cercano y negro para lo que no tiene respuesta.

**Qué observar:** con `--mesa` el script imprime que el paño sale a $d = 60{,}0$ px y el borde de la taza a unos 86 px (la teoría dice 85,7), y que a esas disparidades corresponden $Z = 300$ y $Z = 210$ mm con $Z = 18.000 / d$. Cerca del 67 % de los píxeles tiene respuesta: las primeras 60 columnas de la izquierda no existen en la derecha. Con el par «aloe» (641 × 555 al reducirlo a la mitad) responde cerca del 64 %: el fondo de tela es lo más lejano, la maceta y las hojas quedan más cerca, y los huecos negros están junto a los bordes de las hojas, donde una cámara ve lo que la otra no (oclusión). Prueba `--ventana 3` y `--ventana 15` sobre la mesa: con 3 el mapa es más ruidoso; con 15, más liso y con los bordes más gruesos. Con tu propio par, las imágenes deben estar rectificadas: si no, no hay disparidad horizontal que encontrar.

## Sensores de profundidad: luz estructurada y tiempo de vuelo

> **Imagínalo así.** En una habitación a oscuras puedes medir distancias de dos maneras: gritar y contar cuánto tarda el eco (el tiempo de vuelo), o proyectar un patrón de puntos con una linterna y mirar cuánto se corren al caer en objetos cercanos (la luz estructurada). Los dos sensores hacen eso, con luz infrarroja.

El estéreo es **pasivo**: no emite nada, y falla donde no hay textura (una pared lisa). Los **sensores activos** resuelven eso emitiendo luz propia:

- **Luz estructurada** (*structured light*). Un proyector infrarrojo lanza un patrón conocido (puntos o franjas) y una cámara lo ve. Cada punto del patrón vuelve a la cámara corrido según la distancia de la superficie: es triangulación, con la misma fórmula $Z = fB/d$, donde el proyector hace el papel de la segunda cámara. El primer Kinect (2010) funcionaba así.
- **Tiempo de vuelo** (*time of flight*, ToF). Se mide cuánto tarda la luz en ir y volver. La luz recorre 1 m de ida y vuelta en unos 6,7 ns, así que o se miden pulsos muy cortos (el **tiempo de vuelo directo**, que usan los sensores **LiDAR**, *Light Detection and Ranging*, de algunos teléfonos y tabletas) o se modula la luz y se mide el **desfase** de lo que vuelve (el **tiempo de vuelo continuo**). Con modulación a 100 MHz, el desfase se repite cada 1,5 m, y hay que resolver esa ambigüedad. El Kinect de 2013 (Xbox One) y el Azure Kinect usan ToF.
- Una variante intermedia es el **estéreo activo**: dos cámaras y un proyector infrarrojo que pone textura en lo liso (por ejemplo, la familia RealSense D400 de Intel).

*Diagrama: **Tres maneras de obtener profundidad con luz.** Tres columnas: estéreo pasivo (dos cámaras y luz del ambiente: bien al aire libre y sin emisor, mal en superficies lisas o repetidas, y el error crece con Z²); luz estructurada (un proyector infrarrojo y una cámara, que mide cuánto se corre un patrón de puntos conocido: bien en superficies lisas y en interiores, mal con el sol, el vidrio y los sensores que se interfieren); y tiempo de vuelo (un emisor y un sensor que miden el tiempo o el desfase de la luz: no buscan correspondencias, pero sufren con reflexiones múltiples y superficies brillantes).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html#05-diagrama-6))

Ninguno es mejor siempre. Al aire libre y a pleno sol, el infrarrojo del sensor se pierde en el de la luz solar, y el estéreo pasivo gana. En interiores y a pocos metros, un ToF es más simple y no necesita textura. Las superficies transparentes o espejadas, que desvían la luz, engañan a los activos y a los pasivos por igual. Los sensores activos entregan un mapa de profundidad ya listo, pero sus números se leen con el mismo cuidado: tienen ruido, huecos y un rango útil.

## Profundidad desde una sola imagen: las redes, como ejemplo del estado actual

> **Imagínalo así.** Si ves una foto de una calle, sabes sin pensar qué está más lejos: los edificios del fondo, el carro que tapa a otro, la calle que se angosta. No hay medidas, pero hay pistas, y las aprendiste de ver millones de escenas. Una red neuronal aprende lo mismo de millones de imágenes.

Una sola imagen no determina la profundidad: el mismo píxel puede venir de un rayo largo. Pero las imágenes del mundo tienen regularidades (el tamaño de las cosas, la perspectiva, las oclusiones, las sombras) y una **red neuronal** (convolucional o de atención) entrenada con muchas imágenes y su profundidad puede **estimar la profundidad monocular** (*monocular depth estimation*). Con redes como las de [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/06-redes-convolucionales.html), ya no se mide: se *adivina bien*.

El ejemplo del estado actual son los modelos que se usan sin reentrenar en imágenes cualesquiera. **MiDaS** (Ranftl y otros, 2020; publicado en 2022) mezcló conjuntos de datos con distinta escala y entrenó con una pérdida que no depende de la escala ni del desplazamiento. **Depth Anything** (Yang y otros, 2024) y su versión 2 (NeurIPS 2024) lo llevaron más lejos con muchas imágenes sin etiquetar. Tienen dos límites que conviene tener claros. El primero es que entregan **profundidad relativa**: un mapa que dice qué está más cerca, salvo una escala y un desplazamiento desconocidos; es el mismo problema de la ambigüedad de escala del [capítulo 6](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html), y hay modelos que estiman profundidad **métrica**, pero a base de suponer tamaños de cosas conocidas. El segundo es que la red puede equivocarse con seguridad: en un espejo, un vidrio o una escena rara, el mapa se ve bien y está mal.

### Práctica (en el navegador): Prueba una red de profundidad de una sola imagen en el navegador

La demostración pública de Depth Anything V2 está alojada en Hugging Face Spaces, es gratuita y normalmente no pide cuenta, pero corre en un procesador gráfico compartido (GPU, *graphics processing unit*; el servicio se llama ZeroGPU) y puede pedir iniciar sesión cuando se agota la cuota de uso; si pasa, salta esta práctica, que no hace falta para lo que sigue (también puede tardar si hay cola). **La imagen se envía a un servidor externo:** usa solo una foto de un objeto de tu casa o de un paisaje, **sin personas**, y no subas nada privado.

1. Abre [huggingface.co/spaces/depth-anything/Depth-Anything-V2](https://huggingface.co/spaces/depth-anything/Depth-Anything-V2).
2. Sube una foto de una mesa con objetos a distintas distancias, tomada en diagonal, y mira el mapa de profundidad.
3. Prueba después una foto con un espejo o un vidrio, y una de un dibujo plano de una calle en perspectiva.

**Qué observar:** el mapa ordena bien lo cercano y lo lejano en la foto de la mesa, con bordes limpios, y no trae unidades: es profundidad relativa. En el espejo, la red suele tratar el reflejo como si hubiera un cuarto del otro lado, y en el dibujo plano de la calle ve profundidad donde no la hay: lo que aprendió son pistas de las imágenes, no geometría. Compara con el mapa del laboratorio 2, que sí sale de una medida (la disparidad), y fíjate en qué sabe cada uno.

## La idea clave

La **restricción epipolar** reduce la búsqueda del punto correspondiente de toda la imagen a una línea, y se resume en una matriz de rango 2, $E$ (en coordenadas normalizadas) o $F$ (en píxeles), que se estima con el algoritmo de los ocho puntos **normalizado** dentro de RANSAC. Rectificadas las imágenes, la línea es una fila y la profundidad sale de la **disparidad**: $Z = fB/d$, que con las cámaras del curso es $Z = 18.000/d$ y cuyo error crece con $Z^2$. Los sensores activos miden la profundidad con luz propia, y las redes la **estiman** sin medirla.

## Pruébate

### Pruébate

- **¿Cuántas dimensiones tiene la búsqueda del correspondiente de un píxel antes y después de aplicar la restricción epipolar?**
  Respuesta: Antes, dos (toda la imagen); después, una (la línea epipolar). Tras rectificar, es una fila.
- **Con f = 300 px y B = 60 mm, ¿qué disparidad tiene un punto a 210 mm y a cuántos milímetros está uno con d = 40 px?**
  Respuesta: $d = 18.000/210 = 85{,}7$ px (el borde de la taza). Con $d = 40$, $Z = 18.000/40 = 450$ mm.
- **¿Por qué un error de 1 px en la disparidad es más grave a 1 m que a 30 cm?**
  Respuesta: Porque $\Delta Z = Z^2\,\Delta d/(fB)$: a 300 mm da 5 mm, y a 1.000 mm da unos 56 mm, más de diez veces más.
- **¿Para qué se normalizan los puntos en el algoritmo de los ocho puntos y qué pasa si no se hace?**
  Respuesta: Para que las columnas de la matriz A tengan magnitudes parecidas y el SVD sea estable. Sin normalizar, con 20 puntos y σ = 0,5 px el error epipolar fue de 4,58 px frente a 0,30 px con normalización.
- **¿Por qué una matriz fundamental estimada con ruido debe forzarse a rango 2?**
  Respuesta: Porque la verdadera tiene rango 2, y con rango 3 las líneas epipolares no pasarían por un solo punto (el epipolo). Se anula el menor valor singular para llevarla a la matriz de rango 2 más cercana.
- **¿Qué le pasa a la taza en el mapa de disparidad si el rango de búsqueda es de 64 px?**
  Respuesta: Su disparidad (85,7 px) queda fuera del rango, no se puede hallar, y el algoritmo le asigna una equivocada: 0 % de acierto en la taza, mientras el paño (d = 60) sigue bien.
- **¿En qué se parece la luz estructurada al estéreo y en qué se diferencia?**
  Respuesta: Los dos triangulan con la misma fórmula $Z = fB/d$, pero en la luz estructurada la segunda «cámara» es un proyector con un patrón conocido, así que funciona también en superficies lisas, donde el estéreo pasivo no encuentra textura.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se rellenan los huecos de un mapa de disparidad (los píxeles que la comprobación izquierda-derecha descarta)?
   Pista: busca «disparity map hole filling weighted median filter».
2. ¿Qué es la disparidad con precisión de subpíxel y cómo se obtiene al ajustar una parábola al costo?
   Pista: busca «sub-pixel disparity parabola fitting stereo».
3. ¿Cómo mide un LiDAR de tiempo de vuelo directo y por qué los de los automóviles son rotatorios?
   Pista: busca «LiDAR time of flight direct dToF spinning».
4. ¿Qué es una pérdida invariante a escala y desplazamiento y cómo se entrena una red de profundidad con ella?
   Pista: busca «scale and shift invariant loss MiDaS».
5. ¿Qué es el estéreo de varias vistas (*multi-view stereo*) y cómo extiende lo de este capítulo?
   Pista: busca «multi-view stereo PatchMatch».
6. ¿Qué es un volumen de costo (*cost volume*) y cómo lo usan las redes de estéreo?
   Pista: busca «stereo cost volume deep learning PSMNet».

## Para saber más

### Para saber más

- [Hartley y Zisserman, Multiple View Geometry in Computer Vision](https://www.robots.ox.ac.uk/~vgg/hzbook/) · los capítulos 9 a 11 tratan la geometría epipolar y la estimación de F, con la normalización de Hartley (1997), en inglés
- [Tutorial de geometría epipolar de OpenCV (Python)](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_calib3d/py_epipolar_geometry/py_epipolar_geometry.markdown) · la práctica epipolar.py con otro par (texto fuente en GitHub), en inglés
- [Tutorial de mapa de profundidad de OpenCV (Python)](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_calib3d/py_depthmap/py_depthmap.markdown) · el block matching, en inglés (texto fuente en GitHub)
- [Middlebury Stereo Vision](https://vision.middlebury.edu/stereo/) · el banco de pruebas de estéreo con pares y verdades, en inglés
- [Sarbolandi y otros, «Kinect Range Sensing: Structured-Light versus Time-of-Flight Kinect»](https://arxiv.org/abs/1505.05459) · una comparación de las dos versiones del Kinect, en inglés
- [R. Szeliski, Computer Vision: Algorithms and Applications, 2.ª ed. (2022)](https://szeliski.org/Book/) · el capítulo 12 trata la estimación de profundidad (estéreo), gratis en línea, en inglés
