---
titulo: "Segmentación"
curso: "Visión por computador"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/vision-por-computador/07-segmentacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Segmentación

*La app del curso ya sabe contar lo que se separa con un umbral, y ya sabe dónde falla: Otsu junta las monedas M4 y M5 porque se tocan, deja fuera las tres fichas porque son más oscuras que el umbral y convierte la taza en un anillo blanco con un hueco. Este capítulo le agrega a la app una capacidad nueva: decidir qué píxeles pertenecen a cada objeto, aunque se toquen, se parezcan al fondo o tengan partes de colores distintos. Se recorre en orden de inteligencia creciente: crecer una región desde una semilla, inundar un relieve con el *watershed* para separar M4 de M5, cortar un grafo con GrabCut, y, al final, los modelos que aprenden a segmentar, de U-Net a SAM (*Segment Anything Model*), con la medida que sirve para comparar a todos: IoU y Dice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/07-segmentacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es segmentar: semántica, por instancias y panóptica

> **Imagínalo así.** Un libro para colorear. Cada región tiene un contorno y tú decides de qué color pintarla. Si pintas todas las monedas del mismo color, haces un mapa de clases. Si le das a cada moneda un color propio, haces un mapa de objetos. Y si además pintas el fondo, no queda ningún trozo de la página sin dueño.

**Segmentar** (*segmentation*) es asignar una etiqueta a cada píxel de una imagen. El resultado se llama **máscara** (*mask*): una imagen del mismo tamaño que la original en la que, en lugar de colores, cada píxel guarda un número, el de la región o la clase a la que pertenece. Los capítulos [1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html) y [2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html) ya produjeron máscaras sin decirlo: el umbral de Otsu da una máscara de dos valores, y las componentes conexas la convierten en una máscara de regiones numeradas. Lo que sigue es lo mismo con herramientas más finas.

La palabra «segmentar» cubre tres tareas distintas, y conviene separarlas porque se evalúan y se resuelven de manera diferente. Con la mesa del curso (seis monedas, tres fichas y una taza):

- La **segmentación semántica** (*semantic segmentation*) le da a cada píxel una **clase**: moneda, ficha, taza o fondo. No distingue objetos de la misma clase: las seis monedas son una sola «mancha» de clase moneda, y M4 y M5, que se tocan, forman una sola mancha continua.
- La **segmentación por instancias** (*instance segmentation*) le da a cada objeto su propia máscara. Hay diez máscaras, una por objeto, y M4 y M5 son dos máscaras distintas aunque se toquen. El fondo no se etiqueta: no es un «objeto».
- La **segmentación panóptica** (*panoptic segmentation*, propuesta por Kirillov y otros en 2018 y presentada en la conferencia CVPR, *Conference on Computer Vision and Pattern Recognition*, en 2019) combina las dos: todo píxel tiene clase, y los píxeles de los objetos contables (las *cosas*, *things*: monedas, fichas, taza) tienen además un número de instancia, mientras que el fondo y lo que no se cuenta (el paño, el cielo, el pasto; la *materia*, *stuff*) solo lleva clase.

*Diagrama: **Tres formas de segmentar la mesa del curso.** A la izquierda, la segmentación semántica: cada píxel recibe una clase (moneda en morado, ficha en ámbar, taza en verde), y las seis monedas comparten color. En el centro, por instancias: los diez objetos se numeran del 1 al 10 y cada uno tiene su máscara; M4 y M5 son el 4 y el 5. A la derecha, la panóptica: las clases de la primera y los números de la segunda, con el paño como «fondo» sin número. Debajo, la leyenda de clases.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-1))

¿Y la detección del capítulo [8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)? Responde otra pregunta: una **caja** por objeto, no una máscara. Una caja dice dónde está algo; una máscara dice qué píxeles son ese algo. La diferencia pesa cuando la forma importa: para medir el área de una hoja enferma, recortar un producto de una foto o saber cuánto del campo de un tractor es cultivo, una caja no alcanza.

Hay un motivo más profundo para que segmentar sea difícil: la imagen no sabe de objetos, sabe de píxeles. La taza lo muestra. Es un solo objeto para ti, pero para el umbral son dos regiones (el borde blanco y el café oscuro de adentro); la mitad de sus píxeles se parecen al paño. Ningún método que mire solo el brillo de un píxel puede acertar con ella. Los métodos de este capítulo se ordenan por cuánto saben del mundo, desde casi nada (un criterio de color) hasta mucho (millones de máscaras vistas durante el entrenamiento).

## Métodos clásicos: crecimiento de regiones, watershed y k-means en color

> **Imagínalo así.** Echar una gota de tinta en un papel secante. La tinta se extiende por las fibras que se parecen a las del punto donde cayó y se detiene donde el papel cambia. Si el cambio es suave, la mancha se desborda; si hay un borde claro, se detiene sola. Esa es la idea del crecimiento de regiones.

**Crecimiento de regiones** (*region growing*). Se elige un píxel **semilla** y se le suman los vecinos cuyo color se parece al de la semilla; luego los vecinos de esos, y así hasta que ningún vecino cumple el criterio. El criterio es una **tolerancia** $\tau$: se acepta el vecino $\mathbf{z}$ si $\lVert \mathbf{z} - \mathbf{z}_0 \rVert \le \tau$, con $\mathbf{z}_0$ el color de la semilla y la norma en el espacio RGB (rojo, verde y azul). Es lo que hace la «varita mágica» de los editores de fotos. En el [laboratorio 3](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#lab-07-lab-3) lo puedes mover: sobre la moneda M1, la región pasa de unos 200 px con tolerancia 20 a 538 con tolerancia 150 (la moneda verdadera ocupa 540 px y el IoU llega a 0,996), porque el sombreado oscurece el borde de la moneda y una tolerancia baja la deja a medias. Sobre la ficha verde, que es más oscura y menos distinta del paño, la tolerancia 80 da 395 px y la 100 da unos 69.300 (según el píxel donde hagas clic): la región se desborda al paño y se come casi toda la imagen. El método tiene dos vicios opuestos, quedarse corto (tolerancia baja) y desbordarse (tolerancia alta), y entre ambos hay una ventana estrecha y distinta para cada objeto.

**Watershed** (*watershed*, «línea divisoria de aguas»). Es la solución clásica al problema de M4 y M5. La idea viene de la geografía: una imagen en gris se mira como un **relieve** donde el brillo (o el gradiente) es la altura. Si se perfora cada valle, se deja subir el agua y se levanta una presa donde las aguas de dos valles estarían a punto de juntarse, esas presas son las fronteras entre regiones. Se debe a Beucher y Lantuéjoul (1979), y su algoritmo de inundación por prioridad, a Vincent y Soille (1991).

Para monedas que se tocan, el relieve más útil sale de la **transformada de distancia** (*distance transform*): a cada píxel del objeto se le asigna su distancia al píxel de fondo más cercano. Una moneda redonda es una montaña de distancia con la cima en el centro; dos monedas que se tocan son dos montañas unidas por un cuello bajo. Para M4 (radio 12 px) y M5 (radio 13 px), a 23,3 px de distancia entre centros, el cuello mide 5 px de distancia al borde y las cimas, 12 y 13. Con el signo cambiado, $-d$, las cimas son valles y el cuello es una cresta: justo la presa.

*Diagrama: **Watershed sobre M4 y M5.** Un perfil del paisaje (menos la distancia al borde) a lo largo de la fila 180: dos valles, uno por moneda, con un marcador (círculo ámbar) en cada fondo, y una cresta baja de 5 px entre ellos, el cuello donde las monedas se tocan. El agua sube desde cada marcador hasta el nivel de la línea punteada; la presa (línea roja) se levanta en la cresta. A la derecha, los cuatro pasos: máscara, marcadores, inundar y presas.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-2))

Los **marcadores** son la pieza que decide. Un marcador es una pequeña semilla de objeto: un grupo de píxeles que tú (o un criterio) aseguras que pertenecen a una región. El algoritmo ordena los píxeles por altura y, de menor a mayor, le asigna a cada uno la etiqueta de sus vecinos ya etiquetados; si un píxel toca dos etiquetas distintas, queda como línea de cuenca. Sin marcadores, cada mínimo local del relieve crea una región y la imagen se **sobresegmenta** (*over-segmentation*) en cientos de trozos; con ellos, hay exactamente una región por marcador. En el curso, los marcadores salen de un criterio simple: los píxeles a más de $\delta$ px del borde de la mancha. Con $\delta \le 5$ px, M4 y M5 comparten un marcador y quedan juntas; de 7 a 11 px, cada moneda tiene el suyo y se separan; con 12 o más, las monedas de 12 px de radio ya no alcanzan y desaparecen. La taza exige un truco previo: su café oscuro es un hueco dentro de la mancha, así que se rellena antes de medir distancias.

> **Laboratorio interactivo: *Watershed* sobre monedas que se tocan: mueve los marcadores y mira cómo se separan**
>
> La mesa del curso, con Otsu y una apertura, tiene 6 regiones porque M4 y M5 se tocan. El *watershed* parte esa mancha en dos. Empieza con los valores iniciales: marcadores automáticos a más de 7 px del borde, 7 marcadores y 7 regiones; M4 y M5 aparecen con colores distintos, separadas por una línea blanca. Baja la distancia a 4: las dos monedas comparten marcador y vuelven a ser una región. Súbela a 12: las monedas de radio 12 desaparecen. Cambia a «Los pongo yo» y haz clic para poner un marcador en cada objeto; con dos marcadores en la misma moneda la partes en dos. Compara los dos paisajes: con la distancia (centros = valles) y con el gradiente de la imagen (bordes = crestas, como hace OpenCV). La lectura da el IoU de cada objeto con la escena verdadera.
>
> Con los valores iniciales (distancia 7 px) hay 7 marcadores y el watershed separa M4 de M5, que Otsu une. Baja la distancia hasta 4: M4 y M5 comparten un marcador y se quedan juntas. Súbela a 12 o más: las monedas, que miden 12 o 13 px de radio, ya no alcanzan y desaparecen. En el modo manual, pon dos marcadores en la misma moneda y verás cómo se parte en dos. Las fichas no aparecen aquí porque son más oscuras que el umbral (el capítulo 2 las encuentra con el color).
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-lab-1

**k-means en color** (*k-means clustering*). Aquí se olvida el espacio y se agrupan los píxeles solo por su color. El algoritmo parte de $k$ colores centrales al azar, asigna cada píxel al central más cercano, mueve cada central al promedio de los píxeles que le tocaron y repite hasta que nada cambia. Es la clasificación de caramelos por color en $k$ montones. Sobre la mesa, con $k = 4$ (OpenCV, semilla 42), salen cuatro grupos: paño (unos 69.000 px, un gris azulado), blanco y plata (unos 3.600 px, que junta el borde de la taza con las monedas plateadas), café (unos 2.500 px) y dorado (unos 1.300 px); los tamaños exactos cambian con la versión de OpenCV. El método separa colores, no objetos: las cuatro monedas plateadas y el borde de la taza son el mismo montón. Hace falta un segundo paso, las componentes conexas del capítulo 2, para volver a objetos, y aun así dos monedas del mismo color que se tocan seguirían siendo una sola región. Se usa mucho para reducir una imagen a unos pocos colores y como primer paso de métodos más elaborados.

## Cortes de grafos y GrabCut

> **Imagínalo así.** Recortar con tijeras una figura impresa en una revista. Empiezas con un corte holgado alrededor, y todo lo de afuera sobra. Luego te vas acercando: lo que adentro se parece al fondo se quita, lo que se parece a la figura se queda. Y el corte final no hace zigzag por el interior de un color parejo: prefiere ir por donde el color cambia de golpe, el borde.

**GrabCut** (Rother, Kolmogorov y Blake, 2004) formaliza ese recortable. El lector solo dibuja un **rectángulo** (*bounding box*) alrededor del objeto. Todo lo de afuera es fondo seguro; lo de adentro es «probablemente objeto». Con eso, el algoritmo aprende cómo se ven el objeto y el fondo y decide, píxel por píxel, de qué lado queda cada uno. Se plantea como la minimización de una energía sobre las etiquetas $\alpha_p \in \{\text{fondo}, \text{objeto}\}$ de cada píxel $p$:

$$
E(\alpha) = \sum_p D_p(\alpha_p) + \gamma \sum_{(p,q)} [\alpha_p \neq \alpha_q]\, e^{-\beta \lVert \mathbf{z}_p - \mathbf{z}_q \rVert^2}
$$

El primer término, el de **dato** (*data term*), cuesta caro etiquetar un píxel con una etiqueta que no se parece a su color: $D_p(\alpha) = -\log p(\mathbf{z}_p \mid \alpha)$, donde $p(\mathbf{z} \mid \alpha)$ es la densidad del color $\mathbf{z}$ bajo un **modelo de mezcla de gaussianas** (*Gaussian mixture model*, GMM) con 5 componentes, uno para el objeto y otro para el fondo. Es una forma de decir «qué tan raro sería ver este color entre los píxeles del objeto». El segundo, el de **suavidad** (*smoothness term*), cobra por cada par de vecinos con etiquetas distintas, pero cobra casi nada si sus colores son muy diferentes: cortar por un borde sale barato y cortar por el interior de una región uniforme, caro. En el artículo $\gamma = 50$ y $\beta = 1/\big(2\,\langle \lVert \mathbf{z}_p - \mathbf{z}_q \rVert^2 \rangle\big)$, con el promedio tomado sobre todos los pares de vecinos de la imagen.

Minimizar esa energía es un problema de **corte mínimo** (*minimum cut*). Se construye un grafo con un nodo por píxel, más dos nodos especiales: la **fuente** (objeto) y el **sumidero** (fondo). Cada píxel se une a la fuente y al sumidero con aristas cuyo peso es su costo de dato, y a sus vecinos con aristas cuyo peso es el costo de suavidad. Cortar el grafo en dos mitades, una con la fuente y otra con el sumidero, equivale a etiquetar cada píxel, y el costo del corte es exactamente $E$. Por el teorema del **flujo máximo y corte mínimo** (*max-flow min-cut*, Ford y Fulkerson, 1956), el corte más barato tiene el mismo valor que el flujo máximo que se puede empujar de la fuente al sumidero, y existen algoritmos eficientes para hallarlo. Es como intentar hacer pasar agua por una red de tuberías: la capacidad que se agota primero es el cuello de botella, y esas tuberías saturadas son el corte.

*Diagrama: **GrabCut en cinco pasos.** ① El lector dibuja un rectángulo. ② Se ajustan dos mezclas de cinco gaussianas de color, una al objeto y otra al fondo. ③ Se arma el grafo: un nodo por píxel, aristas a la fuente y al sumidero con el costo $-\log p$ y aristas entre vecinos con el costo de suavidad. ④ El corte mínimo, igual al flujo máximo, separa objeto y fondo. ⑤ Con las nuevas etiquetas se vuelven a ajustar las mezclas, de tres a cinco veces. Abajo a la izquierda, el grafo de una imagen de 3 × 3 píxeles con su corte; abajo a la derecha, la energía que se minimiza.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-3))

Como la etiqueta cambia, los modelos de color cambian, y el corte cambia, GrabCut **itera**: ajusta las mezclas con las etiquetas actuales, corta el grafo, vuelve a ajustar. Casi siempre converge en 3 a 5 vueltas. En el laboratorio, con el rectángulo sobre la taza ($150 \le x \le 242$, $46 \le y \le 138$), 3 vueltas dan un recorte de 4.110 px frente a los 4.060 del círculo verdadero, con un IoU de 0,987. Con la ficha roja, 0,958. Y cuando el rectángulo corta la taza por dentro (el botón «Rectángulo que corta la taza»), lo que quedó afuera es fondo seguro y nunca se recupera: el recorte baja a 2.344 px y el IoU a 0,577. Ese es el primer defecto de GrabCut: su rectángulo manda. El segundo es que solo mira colores, de modo que dos objetos parecidos dentro del rectángulo salen juntos. Para esos casos, el lector puede agregar **trazos** de objeto seguro y de fondo seguro y volver a cortar, que es lo que hacen las herramientas de «seleccionar sujeto» de los editores.

> **Laboratorio interactivo: GrabCut: marca un rectángulo y unos trazos y mira el recorte que resulta**
>
> La mesa del curso sobre la que arrastras un rectángulo (o usas un botón). Pulsa «Recortar»: GrabCut ajusta las mezclas de color, arma el grafo de 76.800 píxeles y lo corta con flujo máximo; a la derecha, lo que quedó como objeto. Con el rectángulo sobre la taza, el IoU es 0,987; con el rectángulo que la corta, 0,577: añade un trazo verde sobre la parte que falta y recorta otra vez. Cambia el número de vueltas y mira cuánto mejora la segunda y cuánto casi nada la quinta. La lectura da el IoU y el Dice contra el objeto verdadero más cercano.
>
> Arrastra un rectángulo que contenga todo el objeto y pulsa «Recortar»: GrabCut aprende los colores del fondo de lo que quedó afuera y del objeto de lo que quedó adentro, y corta la imagen en dos con un grafo (unas 3 vueltas toman cerca de un segundo). Prueba el botón «Rectángulo que corta la taza»: lo que queda fuera del rectángulo es fondo seguro y nunca se recupera; después añade un trazo verde sobre la parte que falta y recorta otra vez. Con la moneda M4 en un rectángulo que incluya a M5, mira cuál de las dos se queda: GrabCut solo mira colores.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-lab-2

### Práctica (en la terminal): Separa M4 de M5 con *watershed* y recorta la taza con GrabCut en OpenCV

Usas el entorno de la carpeta `vision` del capítulo 1, con `opencv-python` y `numpy` instalados y el `mesa.py` que ya tienes. No instala nada nuevo y no toca archivos fuera de esa carpeta.

1. En la carpeta `vision` (con el entorno virtual activado), genera la mesa y guarda el script de abajo como `segmentar.py`:

```
# Windows (PowerShell)
cd $HOME\vision
.venv\Scripts\Activate.ps1
python mesa.py

# macOS y Linux
cd ~/vision
source .venv/bin/activate
python mesa.py
```

```
"""segmentar.py: watershed y GrabCut sobre mesa.png (capítulo 7)."""
import cv2
import numpy as np

from mesa import ESCENA  # la escena de mesa.py: (id, color, x, y, r)

UMBRAL_DIST = 7        # distancia mínima al borde (px) para que un píxel sea marcador
CAJA_TAZA = (150, 46, 92, 92)   # x, y, ancho, alto del rectángulo de GrabCut

img = cv2.imread("mesa.png")
gris = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

def verdad(oid):
    """Máscara verdadera de un objeto de la escena: el disco de su radio."""
    _, _, x, y, r = next(o for o in ESCENA if o[0] == oid)
    m = np.zeros(gris.shape, np.uint8)
    cv2.circle(m, (x, y), r, 255, -1)
    return m > 0

def iou_dice(a, b):
    inter = np.logical_and(a, b).sum()
    union = np.logical_or(a, b).sum()
    return inter / union, 2 * inter / (a.sum() + b.sum())

# 1. Otsu y apertura: M4 y M5 quedan unidas
T, binaria = cv2.threshold(gris, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
binaria = cv2.morphologyEx(binaria, cv2.MORPH_OPEN, np.ones((3, 3), np.uint8))
n, _ = cv2.connectedComponents(binaria)
print(f"Otsu = {T:.0f}: {n - 1} regiones (M4 y M5 cuentan como una)")

# 2. Marcadores: rellenar el café de la taza y quedarse con lo que está lejos del borde
contornos, _ = cv2.findContours(binaria, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
llena = np.zeros_like(binaria)
cv2.drawContours(llena, contornos, -1, 255, cv2.FILLED)
dist = cv2.distanceTransform(llena, cv2.DIST_L2, 5)
_, seguro = cv2.threshold(dist, UMBRAL_DIST, 255, cv2.THRESH_BINARY)
seguro = seguro.astype(np.uint8)
k, marcadores = cv2.connectedComponents(seguro)
print(f"Marcadores con distancia > {UMBRAL_DIST} px: {k - 1}")

marcadores = marcadores + 1                              # 1 = fondo seguro; 2, 3... = objetos
fondo_seguro = cv2.dilate(llena, np.ones((3, 3), np.uint8), iterations=3)
marcadores[fondo_seguro == 0] = 1
marcadores[(fondo_seguro > 0) & (seguro == 0)] = 0       # 0 = «todavía no sé»: lo decide el watershed

# 3. Watershed: inunda desde los marcadores sobre el gradiente de la imagen en color
marcadores = cv2.watershed(img, marcadores)             # deja -1 en las líneas de cuenca
etiquetas = [e for e in np.unique(marcadores) if e >= 2]
print(f"Watershed: {len(etiquetas)} objetos")
salida = img.copy()
salida[marcadores == -1] = (0, 0, 255)
for e in etiquetas:
    ys, xs = np.nonzero(marcadores == e)
    print(f"  región {e}: área {len(xs):4d} px, centro ({xs.mean():.0f}, {ys.mean():.0f})")
cv2.imwrite("watershed.png", cv2.resize(salida, None, fx=3, fy=3, interpolation=cv2.INTER_NEAREST))

print("IoU y Dice de cada región contra la escena verdadera:")
for oid in ("M1", "M2", "M3", "M4", "M5", "M6", "taza"):
    gt = verdad(oid)
    centro = np.argwhere(gt).mean(axis=0).astype(int)    # (fila, columna)
    et = marcadores[centro[0], centro[1]]
    iou, dice = iou_dice(marcadores == et, gt)
    print(f"  {oid:5s} IoU {iou:.3f}  Dice {dice:.3f}")

# 4. GrabCut: un rectángulo alrededor de la taza
mascara = np.zeros(gris.shape, np.uint8)
fondo_gmm = np.zeros((1, 65), np.float64)
objeto_gmm = np.zeros((1, 65), np.float64)
cv2.grabCut(img, mascara, CAJA_TAZA, fondo_gmm, objeto_gmm, 5, cv2.GC_INIT_WITH_RECT)
recorte = (mascara == cv2.GC_FGD) | (mascara == cv2.GC_PR_FGD)
iou, dice = iou_dice(recorte, verdad("taza"))
print(f"GrabCut sobre la taza: área {recorte.sum()} px, IoU {iou:.3f}, Dice {dice:.3f}")
vista = img.copy()
vista[~recorte] = vista[~recorte] // 4
x, y, w, h = CAJA_TAZA
cv2.rectangle(vista, (x, y), (x + w, y + h), (0, 255, 255), 1)
cv2.imwrite("grabcut.png", cv2.resize(vista, None, fx=3, fy=3, interpolation=cv2.INTER_NEAREST))
```

2. Ejecútalo y abre `watershed.png` y `grabcut.png`:

```
# Windows, macOS y Linux
python segmentar.py
```

3. Cambia `UMBRAL_DIST` a 4 y vuelve a ejecutar; luego a 13. Cambia `CAJA_TAZA` por `(166, 62, 60, 60)`, que corta la taza por dentro.

**Qué observar:** con 7 salen «Otsu = 118: 6 regiones» y, después, 7 marcadores y 7 regiones de *watershed*: M4 (área 408 px, centro 149, 177) y M5 (487 px, centro 172, 182) separadas, con un IoU de 0,90 cada una (las monedas más pequeñas del conjunto salen entre 0,90 y 0,92 y la taza en 0,97). Con 4, los marcadores se juntan (6 en total) y M4 y M5 vuelven a ser una sola región de 907 px, con un IoU de 0,45 para M4; con 13 sobrevive un solo marcador, el de la taza, y las monedas desaparecen. GrabCut recorta la taza con 4.101 px, IoU 0,975, y con el rectángulo que la corta, 2.334 px y IoU 0,58: lo de afuera es fondo seguro. En OpenCV, *watershed* trabaja sobre el gradiente de la imagen en color, no sobre la distancia: por eso las regiones salen un poco más chicas que las del laboratorio (IoU de 0,90 frente a 0,98).

## Segmentación con redes: codificador-decodificador y U-Net

Los métodos anteriores no aprenden nada de las imágenes: tienen una regla y la aplican. La alternativa es aprender de ejemplos, con redes convolucionales (que se explican en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/06-redes-convolucionales.html); aquí solo hace falta saber que una capa convolucional aplica el mismo filtro aprendido en toda la imagen y que el *pooling* reduce el tamaño a la mitad). El primer paso fue el de Long, Shelhamer y Darrell (2015): una **red totalmente convolucional** (*fully convolutional network*, FCN) que, en vez de decir una clase para toda la imagen, produce un mapa de clases, uno por cada píxel (o, mejor dicho, por cada trozo de la imagen).

El problema de la red que solo contrae es que, para ver contexto, hay que reducir la imagen; y al reducirla, se pierde el detalle fino que se necesita para trazar bien el borde. La arquitectura **codificador-decodificador** (*encoder-decoder*) lo resuelve en dos mitades: un **codificador** que reduce la imagen paso a paso y acumula contexto (qué hay), y un **decodificador** que la vuelve a agrandar hasta el tamaño original (dónde, con precisión). La **U-Net** (Ronneberger, Fischer y Brox, 2015) agrega la idea que la hizo famosa: **conexiones de salto** (*skip connections*) que copian las características del codificador, en cada nivel, y las pegan en el decodificador del mismo nivel. El codificador sabe «hay algo redondo»; el decodificador sabe «dónde acaba»; el puente le pasa al segundo el detalle fino que el primero ya había calculado y luego descartado. Sale en forma de «U».

*Diagrama: **La U-Net.** A la izquierda, cuatro bloques que contraen (azul): cada uno aplica dos convoluciones de 3 × 3 y un *max pooling* de 2 × 2, así que el tamaño se reduce a la mitad y los canales se duplican, de 64 a 512. En el centro, el cuello de botella de 1024 canales a 1/16 del tamaño por lado (1/256 del área). A la derecha, cuatro bloques que expanden (verde), con una convolución transpuesta de 2 × 2 que duplica el tamaño. Las flechas punteadas son los puentes: copian los rasgos de cada nivel del codificador y los concatenan en el mismo nivel del decodificador. Al final, una convolución de 1 × 1 da una máscara por clase.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-4))

Se entrena con ejemplos en los que cada píxel ya trae su etiqueta, y la pérdida es la entropía cruzada calculada píxel por píxel. El artículo original de la U-Net resolvía un problema que te sonará: células que se tocan en una imagen de microscopio. La solución fue un **mapa de pesos** en la pérdida que subía mucho el costo de equivocarse en las líneas delgadas de fondo entre dos células vecinas, que es la misma situación de M4 y M5. Los autores la entrenaron con muy pocas imágenes, apoyándose en deformaciones elásticas y otras alteraciones de las imágenes, y superaron al mejor método anterior en el reto ISBI (*International Symposium on Biomedical Imaging*) de estructuras neuronales; con la misma red ganaron además el reto ISBI de seguimiento de células de 2015. Desde entonces, «U-Net» es el nombre de una familia: la mayoría de los modelos de segmentación médica y satelital, y el núcleo del que predice el ruido en los modelos de difusión, son variantes de la misma forma.

## Mask R-CNN y la segmentación por instancias

Una red de segmentación semántica no sabe contar: dos monedas pegadas salen como una mancha. Para separar instancias hace falta, primero, **detectar** los objetos (el tema del [capítulo 8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)). **Mask R-CNN** (He, Gkioxari, Dollár y Girshick, 2017) toma el detector de dos etapas Faster R-CNN y le añade, en paralelo a la clase y la caja, una tercera cabeza que predice la máscara de cada objeto. La cadena es: una red convolucional produce un mapa de rasgos; una red propone cajas candidatas (la RPN, *Region Proposal Network*, del capítulo 8); para cada caja se recorta su trozo del mapa de rasgos con una operación llamada **RoIAlign**; y sobre ese recorte, tres cabezas contestan «qué es», «dónde exactamente» y «qué píxeles». Mask R-CNN sigue la idea de «detectar, luego segmentar dentro de la caja».

El aporte que dio nombre a la mejora es **RoIAlign**. El método anterior, RoIPool, redondeaba las coordenadas de la caja a números enteros del mapa de rasgos; un error de medio píxel en un mapa reducido son varios píxeles en la imagen, aceptable para una caja y desastroso para una máscara. RoIAlign no redondea: calcula el valor en posiciones fraccionarias por interpolación bilineal, como el remuestreo del capítulo 1. La cabeza de máscara predice una máscara de 28 × 28 por cada clase y usa una sigmoide por píxel, de modo que la máscara no compite con la clase: primero se decide qué es, luego se toma la máscara de esa clase. En el artículo, el conjunto corre a unos 5 cuadros por segundo.

*Diagrama: **Dos rutas a la máscara de un objeto.** Arriba, Mask R-CNN: la imagen pasa por una red convolucional; una RPN propone cajas; RoIAlign recorta los rasgos de cada caja; tres cabezas dan la clase, la caja y una máscara de 28 × 28 por clase. Abajo, SAM: un codificador de imagen pesado (un Transformer de visión) corre una sola vez por imagen y produce una incrustación; una indicación (un clic, varios o una caja) pasa por un codificador liviano; un decodificador de máscaras liviano combina ambos y devuelve hasta tres máscaras posibles con un puntaje de calidad cada una.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-5))

## Modelos que segmentan cualquier cosa: SAM y las indicaciones con un clic

Las redes anteriores aprenden un conjunto cerrado de clases: una U-Net entrenada con células solo segmenta células, y Mask R-CNN solo conoce las 80 clases de COCO (el conjunto de imágenes anotadas que se explica en el capítulo 8). **SAM** (*Segment Anything Model*, de Kirillov y otros, Meta, 2023) invierte la pregunta: no decide qué hay, segmenta lo que se le señala. Cambia la tarea a **segmentación con indicaciones** (*promptable segmentation*): el usuario da una **indicación** (*prompt*): un clic, varios clics positivos y negativos, una caja o una máscara tosca, y el modelo devuelve la máscara del objeto que se quiso señalar, sea cual sea.

Para lograrlo hicieron falta dos cosas: una arquitectura barata en cada clic y una cantidad enorme de datos. La arquitectura tiene tres piezas (figura anterior). El **codificador de imagen** es un Transformer de visión (*Vision Transformer*, ViT, del capítulo de atención de [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/03-atencion-y-transformer.html)) grande, que corre **una sola vez** por imagen, es lo caro, y produce una incrustación. El **codificador de indicaciones** convierte clics o cajas en vectores. El **decodificador de máscaras**, pequeño, combina ambos y responde en milisegundos, de manera que cada clic nuevo cuesta casi nada: es lo que hace posible la interacción en vivo. En los datos, SA-1B (el conjunto que se armó para SAM) reúne unos 11 millones de imágenes y más de mil millones de máscaras, construidas en un ciclo en que el modelo propone, personas corrigen y el modelo se reentrena.

Un clic es ambiguo: apuntar al borde de la taza puede significar un tramo del borde (subparte), el borde blanco (parte) o la taza entera (todo). SAM no escoge: devuelve **hasta tres máscaras** (subparte, parte y todo) con un puntaje de calidad para cada una, y es la persona quien elige. Pasa lo mismo con la mesa del curso. En la práctica de este capítulo, con MobileSAM (una versión destilada de SAM de 40 MB), un clic sobre el borde blanco de la taza devuelve 1.891 px, solo el anillo; un clic sobre el café, 2.302 px; y los dos clics en una sola indicación, 4.080 px, la taza entera (el círculo verdadero mide unos 4.060). Un clic sobre M4 devuelve 987 px, las dos monedas M4 y M5 juntas (unos 980 px sumando sus áreas): para el modelo, dos monedas pegadas pueden ser «un objeto». Con la indicación que falta, un clic negativo sobre M5, quedaría la moneda sola. Es lo mismo que le pasa al método clásico del laboratorio, y por eso conviene tener los dos a mano.

**SAM 2** (Ravi y otros, 2024) extiende la misma idea al **video**: con una memoria que arrastra la máscara de un cuadro al siguiente, un clic en un cuadro sigue al objeto durante todo el clip. Es un adelanto de lo que hace el [capítulo 10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html) con cajas, hecho aquí con máscaras.

> **Laboratorio interactivo: Un clic sobre la imagen y la máscara que devuelve un método de crecimiento de regiones**
>
> SAM necesita un modelo de decenas de megabytes que no se descarga en un laboratorio, así que este usa el método clásico que hace lo mismo en miniatura: del píxel donde haces clic crece una región con los píxeles de color parecido. Tiene la interfaz de SAM: clics positivos (+) y negativos (−), y varios por objeto. Con un clic en el borde blanco de la taza, la máscara es solo el anillo; con dos clics positivos, uno en el borde y otro en el café, se completa la taza y el IoU sube a 0,88. La tolerancia hace de «qué tan amplio es el objeto»: sube a 100 y la ficha verde se desborda al paño. Un clic negativo resta la región que crece desde él. La lectura da el IoU contra el objeto verdadero del primer clic.
>
> Este laboratorio hace con crecimiento de regiones lo que SAM hace con una red: «un clic y la máscara». No es SAM: aquí no hay ningún modelo, solo una comparación de colores con el píxel del clic, y por eso un clic sobre el borde blanco de la taza devuelve solo el borde, no la taza. Con dos clics positivos (borde y café) la máscara se completa, como en SAM. Sube la tolerancia a 100: la ficha verde se desborda hacia todo el paño (pasa de 395 px a casi toda la imagen), mientras la moneda M1 sigue completa hasta 200; hacia 150, M4 se junta con M5. El modelo real, MobileSAM, está en la práctica de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-lab-3

### Práctica (en la terminal): Un clic y una máscara con MobileSAM, un modelo real que corre en tu CPU (el procesador del equipo)

Instala `ultralytics` en el mismo entorno de la carpeta `vision`. Aviso honesto: arrastra PyTorch, y el entorno pasa a ocupar más de 1 GB en disco (en Windows, con la versión para CPU; en Linux, sin una GPU (tarjeta gráfica) de NVIDIA, instala antes la versión para CPU del primer paso, que evita varios GB de bibliotecas de CUDA, la plataforma de cálculo de NVIDIA). La primera ejecución descarga `mobile_sam.pt` (unos 40 MB) desde los lanzamientos de Ultralytics en GitHub; después todo corre en tu equipo y **la imagen no sale de él**. Ultralytics se distribuye con licencia AGPL-3.0 (*Affero General Public License*): para aprender es gratis, pero un producto cerrado necesita su licencia comercial. No hace falta cuenta ni GPU.

1. Instala, desde la carpeta `vision` y con el entorno activado (en Linux sin GPU de NVIDIA, usa la pestaña de Linux, que antes instala PyTorch para CPU):

```
# Windows y macOS
pip install ultralytics

# Linux
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics
```

2. Guarda esto como `clic.py`:

```
"""clic.py: segmentar lo que está bajo uno o más clics con MobileSAM, un modelo tipo SAM pequeño (capítulo 7).

Uso:  python clic.py [imagen] [x,y ...]
      (clics en píxeles de la imagen; por omisión, el borde de la taza de mesa.png)
"""
import sys

import cv2
import numpy as np
from ultralytics import SAM

imagen = sys.argv[1] if len(sys.argv) > 1 else "mesa.png"
puntos = [[int(v) for v in a.split(",")] for a in sys.argv[2:]] or [[165, 92]]

modelo = SAM("mobile_sam.pt")        # la primera vez descarga el modelo (unos 40 MB)
# Todos los clics van en UNA indicación y todos son positivos (etiqueta 1: «esto es parte del objeto»).
resultado = modelo.predict(imagen, points=[puntos], labels=[[1] * len(puntos)], verbose=False)[0]

mascara = resultado.masks.data[0].cpu().numpy() > 0.5     # alto x ancho, booleano
ys, xs = np.nonzero(mascara)
print(f"{imagen}: clics {puntos} -> máscara de {mascara.sum()} px, caja ({xs.min()}, {ys.min()}) - ({xs.max()}, {ys.max()})")

vista = cv2.imread(imagen)
vista[mascara] = (0.5 * vista[mascara] + 0.5 * np.array([0, 255, 255])).astype(np.uint8)
for x, y in puntos:
    cv2.circle(vista, (x, y), 2, (0, 0, 255), -1)
cv2.imwrite("clic.png", cv2.resize(vista, None, fx=3, fy=3, interpolation=cv2.INTER_NEAREST))
print("Guardado clic.png")
```

3. Ejecútalo con un clic y con dos, y abre `clic.png` cada vez. Después prueba un clic sobre M4 y otro sobre una moneda aislada (M1):

```
# Windows, macOS y Linux
python clic.py mesa.png 165,92
python clic.py mesa.png 165,92 196,92
python clic.py mesa.png 150,178
python clic.py mesa.png 60,55
```

4. Repite con una foto tuya, sin personas, de objetos de tu casa (por ejemplo `python clic.py foto.jpg 400,300`).

**Qué observar:** con ultralytics 8.4.233, un clic en el borde de la taza da una máscara de 1.891 px (solo el anillo); con el clic en el borde y en el café, 4.080 px, la taza entera. Sobre M1, 543 px (la moneda mide unos 530); sobre M4, 987 px: el modelo juntó M4 con M5, que se tocan. Las cifras pueden variar un poco con otras versiones. Compárala con tu laboratorio de crecimiento de regiones: el modelo adivina «qué objeto quisiste señalar» sin ajustar ninguna tolerancia, pero no es infalible, y un clic ambiguo da un resultado ambiguo.

## Medir: IoU y el coeficiente de Dice

Para saber si un método segmenta bien, hay que compararlo con la máscara que haría una persona, la **verdad de referencia** (*ground truth*). La **exactitud por píxel** (*pixel accuracy*), la fracción de píxeles bien etiquetados, engaña cuando el fondo domina. En la mesa del curso, los diez objetos cubren unos 7.962 px de los 76.800 (10,4 %): un «segmentador» que declare todo paño acierta casi el 90 % de los píxeles y no encontró nada. Hace falta una medida que ignore el fondo y mire el objeto.

La **intersección sobre la unión** (*Intersection over Union*, **IoU**, también llamada **índice de Jaccard**) compara la máscara predicha $B$ con la verdadera $A$ así:

$$
\mathrm{IoU}(A, B) = \frac{|A \cap B|}{|A \cup B|}
$$

Es 1 si las máscaras coinciden y 0 si no se tocan. El **coeficiente de Dice** (*Dice coefficient*, o **puntaje F1** si se mira como precisión y exhaustividad de los píxeles) le da más peso a lo que coincide:

$$
\mathrm{Dice}(A, B) = \frac{2\,|A \cap B|}{|A| + |B|}
$$

Miden lo mismo con otra escala, y una se calcula de la otra. Con $I = |A \cap B|$, la unión es $|A \cup B| = |A| + |B| - I$, de modo que $\mathrm{IoU} = I/(|A| + |B| - I)$. Si en la fórmula de Dice se despeja $|A| + |B| = 2I/\mathrm{Dice}$ y se sustituye:

$$
\mathrm{IoU} = \frac{I}{2I/\mathrm{Dice} - I} = \frac{\mathrm{Dice}}{2 - \mathrm{Dice}}, \qquad \mathrm{Dice} = \frac{2\,\mathrm{IoU}}{1 + \mathrm{IoU}}
$$

Por eso Dice nunca es menor que IoU, y siempre se ordenan igual: la comparación de dos métodos no cambia con la métrica. Un ejemplo: M5 y una predicción del mismo tamaño (radio 13 px) corrida 5 px. Cada una mide 531 px; la intersección, 402; la unión, 660. IoU = 402/660 = 0,61 y Dice = 804/1.062 = 0,76. Corrida 2 px, IoU 0,82 y Dice 0,90; corrida 10 px, 0,35 y 0,52. Con varios objetos o clases se promedia: el **mIoU** (*mean IoU*) es el IoU promedio sobre las clases.

*Diagrama: **IoU y Dice.** A la izquierda, dos círculos de radio 13 px (la máscara verdadera de M5 y su predicción corrida 5 px) y su intersección. A la derecha, las fórmulas con las cifras (|A| = |B| = 531 px, |A ∩ B| = 402 px, |A ∪ B| = 660 px, IoU = 0,61, Dice = 0,76) y la relación entre ambas medidas. Debajo, la tabla del mismo círculo con cuatro desplazamientos: 0, 2, 5 y 10 px.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html#07-diagrama-6))

El valor de IoU que se considera «bueno» depende de la tarea. En detección, por tradición, 0,5 cuenta como acierto (capítulo 8); en segmentación médica se pide Dice sobre 0,9. Con la mesa, los resultados del *watershed* de OpenCV de la práctica (IoU de 0,90 a 0,92 en las monedas y de 0,97 en la taza) y el de GrabCut (0,975 en la taza) muestran algo útil para el resto del curso: aunque la máscara «se ve» perfecta, el IoU baja de 1 por unos píxeles en el borde, y eso es normal.

> **En la práctica.** **Dónde vive esto hoy.** OpenCV trae `watershed` y `grabCut` listos, y es la forma más rápida de probar una idea. La segmentación con redes (U-Net y sus variantes) es la herramienta de la imagen médica, de la cartografía satelital y de la inspección industrial, donde importa el área y no solo la posición. Los editores de fotos ofrecen «seleccionar sujeto» y «quitar fondo», que son segmentación con indicaciones, y las herramientas de anotación de datos usan modelos tipo SAM para trazar una máscara con un par de clics en lugar de dibujar el contorno a mano. Una caja dice dónde está algo; una máscara dice cuánto: para medir una cobertura, un derrame o una hoja enferma, hace falta la máscara.

## La idea clave

**Segmentar es clasificar cada píxel**, y hay tres tareas: la semántica (clase por píxel), por instancias (una máscara por objeto) y panóptica (ambas). Los métodos clásicos usan una regla: el **crecimiento de regiones** compara colores con una semilla y se desborda si la tolerancia es alta; el ***watershed*** inunda un relieve (la transformada de distancia) desde **marcadores** y levanta presas donde las aguas se tocan, lo que separa M4 de M5, que Otsu une; **k-means** agrupa colores, no objetos. **GrabCut** aprende dos mezclas de color desde un rectángulo y corta un grafo, con un término de suavidad que prefiere cortar por los bordes; el rectángulo manda. Las redes aprenden: la **U-Net** contrae para entender, expande para localizar y usa **puentes** para no perder el detalle; **Mask R-CNN** detecta y segmenta dentro de cada caja con **RoIAlign**; **SAM** segmenta lo que se le señala con un clic y devuelve hasta tres máscaras. La calidad se mide comparando máscaras: **IoU** $= |A \cap B| / |A \cup B|$ y **Dice** $= 2|A \cap B| / (|A| + |B|)$, relacionados por $\mathrm{Dice} = 2\,\mathrm{IoU}/(1 + \mathrm{IoU})$.

## Pruébate

### Pruébate

- **¿Cuántas regiones salen con Otsu y una apertura sobre la mesa del curso y por qué no son 10?**
  Respuesta: Seis: M4 y M5 se tocan y forman una sola, y las tres fichas, más oscuras que el umbral (118), quedan fuera; la taza es un anillo. Con el *watershed* y los marcadores a más de 7 px del borde, las monedas y la taza dan 7 regiones.
- **Un criterio de crecimiento de regiones con tolerancia 100 sobre la ficha verde casi llena la imagen, pero con 80 no. ¿Por qué?**
  Respuesta: La ficha verde está a unos 86 de distancia (en RGB) del color del paño. Con una tolerancia menor, la región no cruza al paño; con una mayor, el paño entra a la región y, como es continuo, se come toda la imagen.
- **¿Por qué la transformada de distancia sirve para separar dos monedas que se tocan?**
  Respuesta: Cada moneda es una cima de distancia (la del centro, de 12 y 13 px) y el cuello donde se tocan es un puesto bajo (5 px). Con un umbral entre 5 y 12 px, cada moneda queda con su propio marcador, y el *watershed* levanta la presa en el cuello.
- **Dos máscaras de 100 px cada una tienen 60 px en común. ¿Cuánto valen IoU y Dice?**
  Respuesta: La unión es 100 + 100 − 60 = 140, así que IoU = 60/140 = 0,43; Dice = 2 · 60/200 = 0,60. Se comprueba: 2 · 0,43/(1 + 0,43) = 0,60.
- **¿Qué problema resuelven los puentes de la U-Net?**
  Respuesta: El codificador, al reducir la imagen, descarta el detalle fino necesario para trazar bien el borde; los puentes copian los rasgos de cada nivel del codificador al decodificador del mismo nivel y se lo devuelven.
- **¿Por qué SAM devuelve hasta tres máscaras para un clic?**
  Respuesta: Porque un clic es ambiguo: puede señalar una subparte (un tramo del borde de la taza), una parte (el borde blanco) o el todo (la taza). El modelo devuelve las tres con un puntaje de calidad y deja elegir a la persona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la segmentación semántica con **DeepLab** y por qué usa convoluciones dilatadas (*atrous*) en lugar de reducir tanto la imagen?
   Pista: busca «DeepLab atrous convolution semantic segmentation».
2. ¿Cómo son los **superpíxeles** y el algoritmo **SLIC**, y para qué sirven antes de segmentar?
   Pista: busca «SLIC superpixels Achanta».
3. ¿Qué es un **campo aleatorio condicional** (CRF) y cómo se usa para afinar los bordes de una máscara de red?
   Pista: busca «dense CRF segmentation refinement».
4. ¿Cómo se combinan SAM y un detector con texto, como en los sistemas de «segmenta lo que describo»?
   Pista: busca «Grounded SAM».
5. ¿Qué métrica se usa para segmentación panóptica y cómo combina el reconocimiento con la calidad de las máscaras?
   Pista: busca «panoptic quality PQ».

## Para saber más

### Para saber más

- [Interactive Foreground Extraction using GrabCut Algorithm, de OpenCV](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_imgproc/py_grabcut/py_grabcut.markdown) · el tutorial oficial (su texto fuente en GitHub) del algoritmo de Rother, Kolmogorov y Blake, «GrabCut: Interactive Foreground Extraction using Iterated Graph Cuts» (SIGGRAPH, 2004), en inglés
- [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597) · el artículo de Ronneberger, Fischer y Brox (2015), en inglés
- [Mask R-CNN](https://arxiv.org/abs/1703.06870) · el artículo de He, Gkioxari, Dollár y Girshick (2017), en inglés
- [Segment Anything](https://arxiv.org/abs/2304.02643) · el artículo de SAM (2023) y [SAM 2](https://arxiv.org/abs/2408.00714), su versión para video (2024), en inglés
- [Faster Segment Anything: Towards Lightweight SAM for Mobile Applications](https://arxiv.org/abs/2306.14289) · MobileSAM, el modelo de la práctica, de Zhang y otros (2023), en inglés
- [Image Segmentation with Watershed Algorithm, de OpenCV](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_imgproc/py_watershed/py_watershed.markdown) · el tutorial oficial (su texto fuente en GitHub), con la misma receta de marcadores, en inglés
- [GrabCut, en Wikipedia](https://en.wikipedia.org/wiki/GrabCut) · el algoritmo, sus parámetros y sus limitaciones, en inglés
