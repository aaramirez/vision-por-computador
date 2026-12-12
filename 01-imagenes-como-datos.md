---
titulo: "Imágenes como datos"
curso: "Visión por computador"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Imágenes como datos

*Para una computadora, una foto no es un paisaje: es una tabla de 230.400 números. Este capítulo sigue esos números desde la luz que entra por la lente hasta el archivo, mira qué guarda cada píxel y cómo se ordenan los colores, aprende a leer un histograma y a ecualizarlo, mide el ruido del sensor y lo que cuesta comprimir, y deja armada la mesa del curso: una escena con monedas, fichas y una taza, una app que lee la cámara de tu equipo cuadro por cuadro sin enviar nada a ninguna parte y una carpeta de práctica con el script que dibuja la misma mesa en Python.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo abre el hilo del curso: a la app le da lo primero que necesita, **un cuadro**, y las herramientas para mirarlo como lo mira un programa: canales, histograma y color.

## Historia: del proyecto de verano del MIT (1966) a ImageNet y la visión actual

> **Imagínalo así.** Enseñar a una computadora a ver se parece a enseñarle a leer a alguien que solo conoce los trazos de tinta: tiene la página entera, pero ninguna palabra. Cada generación de investigadores ha tenido que decidir qué es una «palabra» en una imagen: un borde, una esquina, un parche, una región o, hoy, lo que una red aprende por sí sola.

La visión por computador (*computer vision*) es el campo que intenta extraer información útil de imágenes y video: qué hay, dónde, a qué distancia y cómo se mueve. Su primera fecha famosa es una subestimación célebre. En julio de 1966, Seymour Papert escribió en el MIT una nota de laboratorio, *The Summer Vision Project* (memorando AIM-100, *Artificial Intelligence Memo* 100, del Laboratorio de Inteligencia Artificial), que proponía usar a los estudiantes del verano para construir «una parte significativa de un sistema visual». Resultó ser el comienzo de un campo que, seis décadas después, sigue abierto.

Antes ya había un trabajo fundador: la tesis doctoral de Lawrence Roberts en el MIT (1963), *Machine Perception of Three-Dimensional Solids*, que extraía líneas de la foto de un bloque y las comparaba con modelos tridimensionales; de ahí viene el primer operador de bordes, la «cruz de Roberts». David Marr resumió en 1982, en su libro *Vision*, una manera de pensar el problema en tres niveles: la **teoría computacional** (qué problema se resuelve y por qué), la **representación y el algoritmo** (cómo se codifican la entrada y la salida y con qué pasos se pasa de una a otra) y la **implementación física** (en qué circuito o neuronas corre).

*Diagrama: **Una línea de tiempo.** El eje va de 1960 a 2025. Arriba y abajo, once hitos: Roberts (1963), el Proyecto de verano de visión (1966, memorando AIM-100), Otsu, Canny y Harris (1979 a 1988), Marr (1982), SIFT (*Scale-Invariant Feature Transform*) de Lowe (1999 y 2004), Viola y Jones (2001), ImageNet (2009), AlexNet (2012), R-CNN, YOLO (*You Only Look Once*), U-Net y Mask R-CNN (2014 a 2017), NeRF, ViT y DETR (2020) y SAM (2023). Hasta 2011, casi todo es una regla escrita a mano; desde 2012, casi todo aprende de datos.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-1))

Los siguientes treinta años fueron de ingeniería de reglas: detectores de bordes (Canny, 1986), de esquinas (Harris y Stephens, 1988), características invariantes a la escala (SIFT, de David Lowe: 1999 y 2004) y el primer detector de caras en tiempo real (Viola y Jones, 2001). Todos aparecen en este curso, porque siguen vivos dentro de cámaras, robots y bibliotecas. El giro llegó con los datos: **ImageNet** (Deng y otros, 2009) reunió millones de imágenes etiquetadas (más de 15 millones en más de 22.000 categorías, según describe el artículo de AlexNet) y organizó un concurso anual sobre 1.000 categorías. En la edición de 2012, la red convolucional **AlexNet** (Krizhevsky, Sutskever y Hinton) bajó el error de los cinco mejores aciertos (*top-5*) a 15,3 %, mientras que la segunda mejor entrada tenía 26,2 %. Desde entonces el campo se reparte entre los métodos clásicos, que son rápidos, explicables y no necesitan datos, y los aprendidos, que son más potentes y necesitan muchos. La geometría de este curso sigue siendo la base de ambos.

## Formación de la imagen: luz, lente y sensor; el mosaico de Bayer

> **Imagínalo así.** Una cámara estenopeica es una caja oscura con un agujerito: cada punto de la escena manda un solo rayo y pinta un punto en la pared del fondo. Un lente es un agujero grande con trampa: reúne muchos rayos del mismo punto en un solo lugar y deja entrar mucha más luz, pero solo enfoca bien lo que está a cierta distancia.

Una imagen digital es el resultado de una cadena de tres piezas físicas y varias de cálculo. La **luz** de la escena se refleja en los objetos. La **lente** (*lens*) la reúne sobre un plano; con una lente delgada de **distancia focal** (*focal length*) $f$, un objeto a distancia $z$ se enfoca a una distancia $z'$ detrás de la lente que cumple

$$
\frac{1}{f} = \frac{1}{z} + \frac{1}{z'}
$$

Lo que está a otra distancia queda desenfocado: es el origen de la **profundidad de campo** (*depth of field*), el margen de distancias que se ve nítido. El **sensor** (*image sensor*) es una rejilla de millones de fotodiodos: cada uno, durante el **tiempo de exposición** (*exposure time*, lo que tarda el obturador abierto), cuenta fotones y los convierte en carga eléctrica (*fotones → electrones*). Casi todas las cámaras de consumo actuales usan sensores CMOS (*Complementary Metal-Oxide-Semiconductor*). Un convertidor analógico-digital (A/D) mide esa carga y la entrega como un número entero de 8 a 14 bits.

*Diagrama: **De la luz a los números.** Arriba, una lente delgada: el rayo por el centro de la lente y el rayo paralelo al eje se cruzan en el sensor y dibujan la imagen invertida del objeto; la distancia al objeto es $z$ y la del sensor es $z'$. Abajo, las seis etapas: luz, lente, filtro de Bayer, fotodiodos, convertidor A/D y procesado. Cada una deja una huella: el ruido de disparo aparece al contar fotones y el de lectura al medir la carga.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-2))

Hay una complicación: un fotodiodo mide **cuánta** luz recibe, no de qué color. Para obtener color, cada fotodiodo lleva encima un filtro de uno de tres colores. Casi todas las cámaras usan el **mosaico de Bayer** (*Bayer filter mosaic*), patentado por Bryce Bayer, de Kodak, en 1976: filtros rojos, verdes y azules en un patrón que se repite cada 2 × 2 celdas, con **dos verdes por cada rojo y cada azul**, porque el ojo humano es más sensible al verde. Resultado: cada píxel del sensor mide un solo color, y los otros dos se **estiman** a partir de los vecinos. Este cálculo es el **demosaico** (*demosaicing*), y por eso dos de cada tres números de una foto en color son interpolados.

*Diagrama: **El mosaico de Bayer.** A la izquierda, ocho por seis fotodiodos con el patrón rojo, verde, verde, azul; el cuadro azul marca la celda de 2 × 2 que se repite. En el centro, el demosaico de un píxel verde: su rojo es el promedio de los dos rojos a su izquierda y derecha, y su azul el de los dos azules de arriba y abajo. A la derecha, las proporciones: 50 % verdes, 25 % rojos y 25 % azules.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-3))

Después del demosaico, el procesador de imagen (ISP, *Image Signal Processor*) hace el resto: el **balance de blancos** (*white balance*, corregir los colores para que lo blanco se vea blanco con cualquier luz), la reducción de ruido, la curva de tonos (gamma) y, al final, la compresión. Todo eso ocurre antes de que tu programa vea un solo píxel, y es la razón de que una foto de celular y una del mismo objeto con otra cámara se vean distintas. Lo que sí controlas es la exposición: el tiempo de exposición, la apertura de la lente y la **ganancia** (*gain*), que se expresa en la escala **ISO** (*International Organization for Standardization*, el organismo que fijó la escala de sensibilidad de la fotografía). Más luz recogida significa menos ruido; más ganancia, más ruido.

## Píxeles, canales, profundidad de bits y espacios de color (RGB, HSV, Lab)

> **Imagínalo así.** Piensa en una hoja cuadriculada donde cada casilla lleva un número. Para una foto en gris, un número por casilla; para una en color, una pila de tres hojas, una por cada color primario. Un programa no ve «una moneda»: ve esas hojas, y lo único que puede hacer es operar con los números.

Una imagen digital es una función $I(x, y)$ que asigna a cada punto de una cuadrícula un valor: un número (en gris) o tres (en color). Cada elemento de la cuadrícula es un **píxel** (*pixel*, de *picture element*), y cada número de un píxel, un **canal** (*channel*). En un arreglo de NumPy, una imagen en color es de forma `(alto, ancho, 3)`; la mesa de este curso mide 320 × 240 y ocupa $240 \times 320 \times 3 = 230.400$ bytes sin comprimir. El origen está **arriba a la izquierda**, x crece hacia la derecha e y hacia **abajo**, y se indexa `img[y, x]`: fila primero, columna después. Los dos descuidos más frecuentes de quien empieza con OpenCV son justo esos: el orden `[y, x]` y que OpenCV guarda los canales en orden **B, G, R** y no R, G, B.

*Diagrama: **Una imagen es una tabla de números.** A la izquierda, un parche de 6 × 6 píxeles del borde de la moneda M1, dibujado como cuadros de gris y como la tabla de niveles: de unos 50 en el fondo a unos 180 dentro de la moneda. A la derecha, una imagen en color como tres tablas apiladas, de forma (240, 320, 3), con el origen arriba a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-4))

La **profundidad de bits** (*bit depth*) dice cuántos niveles distintos cabe en cada canal: 8 bits son 256 niveles (de 0 a 255), el estándar de casi todos los archivos; los sensores entregan 10, 12 o 14 bits en los formatos RAW (datos crudos del sensor), y la edición profesional usa 16 bits o números de punto flotante. Con 8 bits, el salto entre dos niveles seguidos es de menos de 0,4 % del rango; suficiente para el ojo en una pantalla, pero no para estirar el contraste de una foto muy oscura, como se verá en el histograma.

Un **espacio de color** (*color space*) es una manera de ordenar los colores con tres números. Hay tres que importan en este curso:

- **RGB** (*red, green, blue*: rojo, verde, azul): cuánta luz de cada primario. Es el que miden los sensores y emiten las pantallas, normalmente en la variante sRGB (la norma de 1999, con una curva de tonos). Su problema para un algoritmo es que mezcla color y brillo: una ficha roja a la sombra y al sol tiene R, G y B muy distintos.
- **HSV** (*hue, saturation, value*: matiz, saturación y valor): el matiz $H$ es el color puro como un ángulo de 0° a 360° (rojo en 0°, verde en 120°, azul en 240°); la saturación $S$, de 0 a 1, qué tan lejos está del gris, y el valor $V$, de 0 a 1, el brillo. Con $M = \max(R, G, B)$ y $m = \min(R, G, B)$: $V = M$, $S = (M - m)/M$ y el matiz sale de qué canal es el máximo y de la diferencia entre los otros dos. Sirve para buscar «lo rojo» aunque cambie la luz. **En OpenCV, de 8 bits, $H$ va de 0 a 179** (los grados divididos entre 2), porque 360 no cabe en un byte; $S$ y $V$ van de 0 a 255.
- **Lab** (CIELAB, de 1976): $L^*$ es la claridad (0 a 100), $a^*$ va de verde (negativo) a rojo, y $b^*$, de azul a amarillo. Se diseñó para que la **distancia euclídea** entre dos colores se parezca a cuánto los distingue el ojo: es el espacio de las comparaciones de color.

*Diagrama: **Tres maneras de ordenar los colores.** RGB es un cubo con el negro en un vértice, el blanco en el opuesto y los grises en la diagonal. HSV es un cilindro: el ángulo es el matiz, el radio la saturación y la altura el valor; la ficha roja de la mesa cae en H = 356°, S = 0,76, V = 0,75. Lab tiene un eje de claridad $L^*$ y dos ejes de color, verde a rojo y azul a amarillo.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-5))

La conversión a gris más usada pondera los canales según la sensibilidad del ojo (los coeficientes de la recomendación **ITU-R BT.601**, de la Unión Internacional de Telecomunicaciones, *International Telecommunication Union, Radiocommunication Sector*, que son los que usa OpenCV):

$$
Y = 0{,}299\,R + 0{,}587\,G + 0{,}114\,B
$$

Con la mesa del curso, la ficha roja tiene $(R, G, B) \approx (191, 45, 56)$, que en HSV es $H \approx 356°$, $S \approx 0{,}76$ y $V \approx 0{,}75$, y en gris solo vale unos 90: **más oscura que el umbral que se calculará en el capítulo 2**, así que el primer conteo la dejará fuera. Las monedas doradas tienen tono $H \approx 42°$ y $S \approx 0{,}6$; las plateadas, $S$ casi 0: son casi grises. El color distingue lo que el gris no puede.

> **Laboratorio interactivo: La cámara en vivo con su histograma: cambia el espacio de color y mira cada canal por separado**
>
> Con el video de muestra y «Color», ves el cuadro y, a la derecha, los histogramas de R, G y B. Elige «Canal R», «Canal G» y «Canal B»: las monedas plateadas son claras en los tres; la dorada, clara en R y G pero oscura en B; la ficha azul es clara solo en B. Pasa a HSV: en S las monedas plateadas se apagan y las fichas y las doradas se encienden; en H ves los colores puros (la ficha roja sale moteada porque el rojo está en 0° y en 360°). En Lab, a* separa la ficha roja (positiva) de la verde (negativa). Haz clic sobre un píxel y lee sus valores en los tres espacios. Pulsa «Usar mi cámara» para hacer lo mismo con tu propia imagen: se detiene con el mismo botón y nada sale de tu equipo.
>
> Todo corre en tu navegador: la cámara se abre solo si pulsas el botón, ningún cuadro sale de tu equipo y se puede detener en cualquier momento. Sin cámara, el video de muestra (10 s, 15 cuadros por segundo) hace lo mismo. En «Color» se superponen los histogramas de R, G y B; en los demás espacios, el del canal elegido. El matiz H es circular: el rojo está en 0° y en 360°, y por eso la ficha roja sale moteada.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-lab-1

### Práctica (en la terminal): Mira un píxel y los canales de la mesa en RGB y en HSV

Necesitas la carpeta `vision` y `mesa.png`, que genera la práctica de la sección «La app del curso», más abajo: si quieres seguir en orden, hazla primero (son dos minutos) y vuelve aquí, o pasa tu propia foto de un objeto sin personas. Con el entorno activado, el script lee la imagen, mide un píxel en RGB y HSV y separa los canales.

1. Guarda este script como `color.py`:

```
"""color.py: un píxel en RGB y HSV, y los canales de la mesa del curso.

Uso: python color.py            (usa mesa.png)
     python color.py foto.jpg   (o una foto tuya)
"""
import sys

import cv2
import numpy as np

nombre = sys.argv[1] if len(sys.argv) > 1 else "mesa.png"
img = cv2.imread(nombre)                         # OJO: OpenCV guarda BGR, no RGB
if img is None:
    sys.exit(f"No encuentro {nombre}. Corre antes: python mesa.py")
alto, ancho = img.shape[:2]
print(f"{nombre}: {ancho} x {alto} px, {img.shape[2]} canales, tipo {img.dtype}")

# 1. Un píxel: la ficha roja de la mesa está en (x, y) = (245, 42); en un arreglo se indexa [y, x]
if nombre == "mesa.png":
    b, g, r = (int(v) for v in img[42, 245])
    h, s, v = (int(c) for c in cv2.cvtColor(img[42:43, 245:246], cv2.COLOR_BGR2HSV)[0, 0])
    print(f"ficha roja: R={r} G={g} B={b}  ->  H={h * 2} grados, S={s / 255:.2f}, V={v / 255:.2f}")

# 2. Canales por separado (rojo, verde, azul) y en HSV, lado a lado
azul, verde, rojo = cv2.split(img)
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
matiz, saturacion, valor = cv2.split(hsv)       # en OpenCV de 8 bits, H va de 0 a 179 (grados / 2)
fila1 = np.hstack([rojo, verde, azul])
matiz = (matiz.astype(np.uint16) * 255 // 179).astype(np.uint8)   # llevar H de 0..179 a 0..255 para verlo
fila2 = np.hstack([matiz, saturacion, valor])
cv2.imwrite("canales.png", np.vstack([fila1, fila2]))
print("guardé canales.png (arriba R, G, B; abajo H, S, V)")
```

2. Ejecútalo y abre `canales.png`:

```
python color.py
```

3. Prueba con una foto tuya: `python color.py foto.jpg`.

**Qué observar:** la ficha roja en `(245, 42)` sale como `R=191 G=45 B=56` y en HSV `H=356`, `S=0.76`, `V=0.75`: si hubieras indexado `[245, 42]` en vez de `[42, 245]`, estarías en otro lugar de la imagen. En `canales.png`, la fila de arriba (R, G, B) muestra que las monedas son claras en los tres canales y las fichas, solo en el suyo; en la de abajo (H, S, V), la saturación enciende las fichas y las monedas doradas y apaga las plateadas, y el matiz de la ficha roja aparece moteado porque el rojo envuelve de 359° a 0°.

## Histogramas, brillo, contraste y ecualización

> **Imagínalo así.** Imagina todos los píxeles de la foto formando fila frente a diez cajas numeradas por su nivel de gris, de la más oscura a la más clara. El **histograma** es la altura de cada pila. Una foto oscura apila todo en las primeras cajas, una demasiado clara en las últimas, y una bien expuesta reparte la gente por todo el pasillo.

El **histograma** (*histogram*) de una imagen en gris cuenta, para cada nivel $v$ de 0 a 255, cuántos píxeles lo tienen: $h(v)$. Dividido entre el número total de píxeles $N$, es una distribución de probabilidad $p(v) = h(v)/N$, y de ella salen las dos medidas más usadas: el **brillo** (*brightness*) es la media y el **contraste** (*contrast*) la desviación estándar. El histograma pierde toda la información espacial (dónde está cada píxel), pero dice mucho: el de la mesa del curso tiene dos montañas, una enorme hacia el nivel 53 (el paño oscuro) y otra pequeña y dispersa hacia 200 (las monedas y la taza). Esa forma de dos montañas es la que explota el umbral del capítulo siguiente.

Para cambiar brillo y contraste se aplica una función a cada píxel. La más simple es lineal: $g = \alpha f + \beta$, con $\alpha$ el contraste y $\beta$ el brillo, y recorte a $[0, 255]$. La **corrección gamma** (*gamma correction*), $g = 255\,(f/255)^{\gamma}$, aclara las sombras si $\gamma < 1$ sin quemar las luces. Y la **ecualización del histograma** (*histogram equalization*) elige la función de modo que el histograma de salida sea lo más plano posible. La idea es de probabilidad: si $F$ es la distribución acumulada de una variable $X$, entonces $F(X)$ es uniforme en $[0, 1]$. Aplicada a los niveles de gris, con la acumulada discreta $F(v) = \sum_{u \le v} h(u)$ y $F_m$ su primer valor no nulo:

$$
T(v) = \operatorname{round}\!\left(255\,\frac{F(v) - F_m}{N - F_m}\right)
$$

*Diagrama: **Ecualizar.** A la izquierda, el histograma de la mesa con luz 0,4 (el alto es la raíz de la cuenta, para que se vea algo más que el fondo) y su distribución acumulada: todo el gris está entre 9 y 92. En el centro, la fórmula. A la derecha, el histograma después: los niveles ocupan de 0 a 255 pero quedan separados por huecos, porque la ecualización reparte los niveles que había y no inventa los que faltan.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-6))

`cv2.equalizeHist` hace exactamente eso. Sirve para recuperar detalle en una foto oscura, pero tiene un costo, que el laboratorio deja medir: **amplifica el ruido**, porque el fondo, que ocupa casi toda la imagen, recibe casi todo el rango; y no es una operación local, así que una zona clara aislada puede arruinar el resultado. La variante que se usa en la práctica es CLAHE (*Contrast Limited Adaptive Histogram Equalization*: ecualización adaptativa con límite de contraste, en OpenCV `cv2.createCLAHE`), que ecualiza por mosaicos y limita la amplificación.

> **Laboratorio interactivo: Ecualiza el histograma de una foto oscura y compara antes y después**
>
> Con luz 0,4 la mesa vive entre los niveles 9 y 92 (en la lectura aparece el rango y cuántos niveles distintos se usan). Con «Ecualizar», el rango pasa a 0–255, pero el paño, que era liso (desviación 2,7 en el parche de fondo), sale granulado (desviación mayor que 60): ecualizar multiplicó el ruido por más de 20. «Estirar el contraste» da un resultado más limpio con el mismo rango y «Gamma» con γ = 0,5 aclara las sombras sin tocar el máximo. Baja el ruido del sensor a 0 y vuelve a ecualizar. Sube la luz a 1,5 para ver una foto sobreexpuesta, con las monedas quemadas.
>
> La escena es la mesa del curso con una sola foto (semilla 42): lo único que cambia es la luz y el ruido del sensor. Con luz 0,4 el fondo cae en torno al nivel 21 y todo vive en menos de la tercera parte de la escala. Ecualizar reparte los niveles, pero también reparte el ruido: fíjate en la desviación del parche de fondo (un cuadrado de 24 × 24 píxeles de paño, en la esquina de arriba a la izquierda) y en los huecos del histograma de abajo.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-lab-2

## Ruido del sensor y compresión

> **Imagínalo así.** Contar gotas de lluvia en un cubo durante un segundo no da siempre el mismo número, aunque llueva igual: unas veces caen 98 y otras 103. El sensor cuenta fotones, y la luz también llega «a gotas»: de ahí sale un ruido que no es un defecto del aparato, sino de la física.

El **ruido del sensor** (*sensor noise*) tiene dos fuentes principales. El **ruido de disparo** (*shot noise*) viene de que los fotones llegan al azar: si un fotodiodo espera en promedio $N$ fotones, la cuenta real varía con desviación $\sqrt{N}$ (una distribución de Poisson), de modo que la relación señal-ruido (SNR, *signal-to-noise ratio*) es $\mathrm{SNR} = N/\sqrt{N} = \sqrt{N}$: mejora con la raíz de la luz. El **ruido de lectura** (*read noise*) es el que añade la electrónica al medir la carga, y no depende de la luz. Con poca luz domina el segundo, y la cámara sube la ganancia, que amplifica los dos: por eso las fotos nocturnas son granuladas. Los laboratorios del curso modelan el ruido como gaussiano con $\sigma = 4$ niveles, semilla fija.

Promediar cuadros del mismo objeto quieto reduce el ruido con la raíz del número de cuadros: con $\sigma = 4$ en un cuadro, el promedio de 4 cuadros deja $\sigma = 2{,}0$, el de 16, 1,0, y el de 64, 0,5 (cifras medidas con la mesa). Es lo que hace una cámara al apilar fotos en modo nocturno, y por qué el filtrado del capítulo 2 es tan importante antes de derivar.

Guardar la imagen cuesta bytes, y ahí entra la **compresión** (*compression*). El formato **PNG** (*Portable Network Graphics*) comprime **sin pérdida**: recupera cada píxel exacto, pero sacar provecho de la repetición es difícil cuando hay ruido; la mesa, que ocupa 230.400 bytes sin comprimir, pesa unos 138.000 en PNG. **JPEG** (*Joint Photographic Experts Group*, norma de 1992) comprime **con pérdida**: pasa el color a **luminancia** (*luma*, el brillo) y **crominancia** (*chroma*, el color puro), lo que se llama el espacio YCbCr, reduce la resolución del color, divide la imagen en bloques de 8 × 8 píxeles, les aplica la **transformada discreta del coseno** (DCT, *Discrete Cosine Transform*), redondea (cuantiza) los coeficientes de frecuencias altas, que el ojo nota poco, y codifica el resultado. Con calidad 95 la mesa pesa unos 25.700 bytes; con 75, unos 7.000; con 10, unos 2.500: de 5 a 55 veces menos que en PNG... pero con artefactos de bloque y «halos» junto a los bordes, que un algoritmo de bordes puede confundir con bordes reales. Moraleja: el algoritmo ve lo que dejó la compresión. Para medir con precisión, se trabaja con las imágenes sin pérdida o con la calidad más alta posible.

*Diagrama: **JPEG en cinco etapas.** De izquierda a derecha: pasar el color a YCbCr, reducir la resolución de Cb y Cr (submuestreo 4:2:0), dividir en bloques de 8 × 8 y aplicar la DCT, cuantizar los coeficientes y codificar con códigos cortos para lo frecuente. En naranja, las dos etapas que pierden información (reducir el color y cuantizar); la mayor parte del ahorro sale de la cuantización. Para descomprimir se recorre la cadena al revés.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-8))

### Práctica (en la terminal): Mide el histograma, la ecualización y el peso del JPEG de la mesa

Necesitas la misma carpeta `vision`, con el entorno activado y `mesa.png` creado (la práctica de «La app del curso», más abajo, lo genera). El script calcula el histograma del gris, ecualiza y compara el peso del PNG con el del JPEG.

1. Guarda este script como `histo.py`:

```
"""histo.py: histograma, ecualización y compresión de la mesa del curso.

Uso: python histo.py            (usa mesa.png)
     python histo.py foto.jpg   (o una foto tuya)
"""
import sys

import cv2
import numpy as np

nombre = sys.argv[1] if len(sys.argv) > 1 else "mesa.png"
img = cv2.imread(nombre)
if img is None:
    sys.exit(f"No encuentro {nombre}. Corre antes: python mesa.py")
ancho = img.shape[1]

# 1. Histograma del gris (con los pesos de ITU-R BT.601 que usa OpenCV)
gris = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
hist = cv2.calcHist([gris], [0], None, [256], [0, 256]).ravel()
print(f"gris: mínimo {gris.min()}, máximo {gris.max()}, media {gris.mean():.1f}; nivel más frecuente: {hist.argmax()}")

def dibujar_histograma(h, alto=120):
    lienzo = np.full((alto, 256), 255, np.uint8)
    escala = alto - 1 if h.max() == 0 else (alto - 1) / h.max()
    for nivel, cuenta in enumerate(h):
        cv2.line(lienzo, (nivel, alto - 1), (nivel, alto - 1 - int(cuenta * escala)), 0)
    return lienzo

# 2. Ecualización: la distribución acumulada reparte los niveles en 0..255
eq = cv2.equalizeHist(gris)
cv2.imwrite("ecualizada.png", np.vstack([np.hstack([gris, eq]),
            np.hstack([cv2.resize(dibujar_histograma(hist), (ancho, 120)),
                       cv2.resize(dibujar_histograma(cv2.calcHist([eq], [0], None, [256], [0, 256]).ravel()), (ancho, 120))])]))
print(f"ecualizada: mínimo {eq.min()}, máximo {eq.max()}, media {eq.mean():.1f}  (guardé ecualizada.png)")

# 3. Compresión: lo que pesa la misma imagen con PNG (sin pérdida) y JPEG (con pérdida)
print(f"sin comprimir: {img.size} bytes")
print(f"PNG: {len(cv2.imencode('.png', img)[1])} bytes")
for calidad in (95, 75, 50, 10):
    jpg = cv2.imencode(".jpg", img, [cv2.IMWRITE_JPEG_QUALITY, calidad])[1]
    dec = cv2.imdecode(jpg, cv2.IMREAD_COLOR)
    psnr = 10 * np.log10(255 ** 2 / np.mean((dec.astype(float) - img) ** 2))
    print(f"JPEG calidad {calidad:3d}: {len(jpg):6d} bytes, PSNR {psnr:.1f} dB")
```

2. Ejecútalo y abre `ecualizada.png`:

```
python histo.py
```

3. Prueba con una foto tuya, de un objeto de la casa sin personas: `python histo.py foto.jpg`.

**Qué observar:** en el histograma del gris, el nivel más frecuente es 53 (el paño). Con la ecualización, el gris pasa de 37–218 a 0–255. Y en la compresión: sin comprimir son 230.400 bytes, PNG unos 138.000 y JPEG con calidad 75, unos 7.000, con un PSNR (*Peak Signal-to-Noise Ratio*, relación señal-ruido de pico) de unos 34 dB: el JPEG «limpia» parte del ruido, y por eso su PSNR contra la imagen ruidosa no pasa de unos 36 dB ni con calidad 95.

## La app del curso: la cámara en el navegador, cuadro por cuadro, sin enviar nada

> **Imagínalo así.** Piensa en una mesa de trabajo con una lupa encima: cada capítulo le agrega a la lupa un instrumento (un filtro, una regla, un contador) y la mesa siempre es la misma. Así se recorre este curso: una sola escena, unas pocas piezas, y cada vez más cosas que la app sabe hacer con ellas.

El hilo del curso es **una app con la cámara que crece capítulo a capítulo**: al final cuenta y sigue objetos en vivo (capítulo [11](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html)). Todos los laboratorios comparten la misma apariencia y la misma **mesa del curso**: una imagen de 320 × 240 píxeles de un paño oscuro con diez objetos, vista desde arriba por una cámara a 300 mm de la mesa. Con esa cámara, **1 píxel equivale a 1 mm** sobre la mesa, de modo que las medidas en píxeles son medidas reales (el capítulo [4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html) explica por qué).

| Objeto | Cantidad | Posición (x, y), en píxeles | Radio |
|---|---|---|---|
| Monedas plateadas M1, M3, M4, M6 | 4 | (60, 55), (78, 112), (150, 178), (262, 200) | 13, 13, 12, 12 |
| Monedas doradas M2, M5 | 2 | (112, 48), (173, 182) | 12, 13 |
| Fichas roja, azul y verde | 3 | (245, 42), (290, 118), (36, 196) | 10 |
| La taza vista desde arriba | 1 | (196, 92) | 36 (café: 27) |

Las monedas M4 y M5 **se tocan** a propósito: serán el problema de los capítulos 2 y 7. Además de la escena fija hay un **video de muestra** de 10 segundos a 15 cuadros por segundo, 150 cuadros: las monedas y la taza no se mueven y las tres fichas atraviesan la imagen en línea recta. Este curso no tiene personajes: son «tú», «la app», «la mesa del curso» y «el video de muestra».

Cada laboratorio saca sus cuadros de una **fuente de cuadros** (*frame source*) con tres opciones: el video de muestra (por omisión), la mesa fija, o **tu cámara**, que solo se abre si pulsas el botón «Usar mi cámara». En un navegador, la cámara se pide con `navigator.mediaDevices.getUserMedia`, que solo funciona en una página segura (HTTPS, *Hypertext Transfer Protocol Secure*, o `localhost`) y siempre pide permiso; el cuadro se copia a un lienzo (`canvas`) con `drawImage` y se lee con `getImageData`, que entrega los píxeles **RGBA** (*red, green, blue, alpha*; alpha es la transparencia) como el arreglo de números de las secciones anteriores. **Ningún cuadro sale de tu equipo**: no hay envíos a ningún servidor, el proceso ocurre en tu navegador y hay un botón para detener la cámara. Si el permiso falla, el laboratorio lo dice y sigue con el video de muestra. La privacidad de las imágenes de personas es un tema serio: aquí se evita (solo objetos sobre una mesa) y se retoma en el capítulo 11 y en el curso de [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html).

*Diagrama: **La app del curso.** A la izquierda, la fuente de cuadros: el video de muestra, la mesa fija o tu cámara. Dentro del recuadro de «tu equipo», donde no sale ningún cuadro, el cuadro de 320 × 240 entra a la tubería que crece: gris, color e histograma (capítulo 1); filtros, bordes, umbral y conteo (2); esquinas y emparejamiento (3); cámaras, estéreo y reconstrucción (4 a 6); segmentación y detección (7 y 8); flujo y seguimiento (9 y 10); y la app completa del 11, que cuenta cuántas fichas cruzan una línea. Abajo, la carpeta de práctica y los scripts de cada capítulo.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html#01-diagrama-7))

La parte de código del curso vive en una carpeta, `vision`, con su entorno virtual de Python y la biblioteca de visión más usada, **OpenCV** (*Open Source Computer Vision Library*), junto con NumPy. El primer script, `mesa.py`, dibuja en Python la misma mesa que ven los laboratorios y la guarda como imagen; los demás capítulos lo usan para tener siempre la misma escena, con las mismas cifras.

### Práctica (en la terminal): Prepara la carpeta `vision` y genera la mesa del curso

Necesitas Python 3.9 o más reciente (`python --version` lo dice; si no lo tienes, instálalo desde python.org). Todo es local y gratuito. La instalación baja unos cuantos megabytes de OpenCV y NumPy.

```
# Windows (PowerShell)
cd ~
mkdir vision
cd vision
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install opencv-python numpy

# macOS y Linux
cd ~
mkdir vision
cd vision
python3 -m venv .venv
source .venv/bin/activate
pip install opencv-python numpy
```

Si PowerShell se niega a activar el entorno («la ejecución de scripts está deshabilitada»), escribe `Set-ExecutionPolicy -Scope Process RemoteSigned`, que solo vale para esa ventana, y repite la línea de `Activate.ps1`.

1. Guarda este script en la carpeta `vision` con el nombre `mesa.py`:

```
"""mesa.py: dibuja la mesa del curso «Visión por computador» (la misma escena de los laboratorios).

Uso:
    python mesa.py                 -> mesa.png (escena fija)
    python mesa.py --madera        -> mesa-madera.png (fondo de madera clara)
    python mesa.py --video         -> carpeta video/ con los 150 cuadros (10 s a 15 cuadros/s)

320 x 240 px; 1 px = 1 mm sobre la mesa (cámara a 300 mm, f = 300 px). Ruido gaussiano de sigma 4 con semilla fija.
"""
import sys
from pathlib import Path

import cv2
import numpy as np

ANCHO, ALTO, FPS, CUADROS = 320, 240, 15, 150
COLOR = {  # RGB
    "plateada": (196, 198, 204), "dorada": (212, 172, 82),
    "roja": (196, 48, 52), "azul": (44, 88, 196), "verde": (40, 140, 70),
    "taza": (232, 232, 226), "cafe": (78, 50, 34),
}
ESCENA = [  # id, color, x, y, r (px = mm); la taza tiene además el café de radio 27
    ("M1", "plateada", 60, 55, 13), ("M2", "dorada", 112, 48, 12), ("M3", "plateada", 78, 112, 13),
    ("M4", "plateada", 150, 178, 12), ("M5", "dorada", 173, 182, 13), ("M6", "plateada", 262, 200, 12),
    ("roja", "roja", 245, 42, 10), ("azul", "azul", 290, 118, 10), ("verde", "verde", 36, 196, 10),
    ("taza", "taza", 196, 92, 36),
]
TRAYECTOS = {  # x0, y0, x1, y1, t0, t1
    "roja": (-15, 140, 335, 140, 1.0, 8.0),
    "azul": (335, 152, -15, 152, 1.5, 8.5),
    "verde": (-15, 228, 335, 228, 0.5, 7.0),
}

def objetos(t=None):
    out = []
    for oid, col, x, y, r in ESCENA:
        if t is not None and oid in TRAYECTOS:
            x0, y0, x1, y1, t0, t1 = TRAYECTOS[oid]
            u = min(1.0, max(0.0, (t - t0) / (t1 - t0)))
            x, y = x0 + (x1 - x0) * u, y0 + (y1 - y0) * u
        out.append((oid, col, x, y, r))
    return out

def mesa(t=None, madera=False, luz=1.0, semilla=42):
    yy, xx = np.mgrid[0:ALTO, 0:ANCHO].astype(np.float64) + 0.5
    dc = np.hypot(xx - 160, yy - 120) / 200
    if madera:
        veta = 10 * np.sin(yy * 0.23 + 3 * np.sin(xx * 0.021)) + 6 * np.sin(yy * 0.071)
        k = 1 - 0.18 * dc ** 2
        img = np.stack([(186 + veta) * k, (146 + veta * 0.8) * k, (102 + veta * 0.5) * k], axis=-1)
    else:
        k = 1 + 0.25 * (1 - dc ** 2)
        img = np.stack([38 * k, 46 * k, 58 * k], axis=-1)
    for oid, col, x, y, r in objetos(t):
        d = np.hypot(xx - x, yy - y)
        cob = np.clip(r - d + 0.5, 0, 1)[..., None]
        c = np.array(COLOR[col], dtype=np.float64)[None, None, :].repeat(ALTO, 0).repeat(ANCHO, 1)
        if oid == "taza":
            cin = np.clip(27 - d + 0.5, 0, 1)[..., None]
            c = c * (1 - cin) + np.array(COLOR["cafe"]) * cin
        sh = (1 - 0.15 * (d / r) ** 2)[..., None]
        img = img * (1 - cob) + c * sh * cob
    rng = np.random.default_rng(semilla)
    img = img * luz + rng.normal(0, 4, img.shape)
    return cv2.cvtColor(np.clip(np.round(img), 0, 255).astype(np.uint8), cv2.COLOR_RGB2BGR)

if __name__ == "__main__":
    if "--video" in sys.argv:
        Path("video").mkdir(exist_ok=True)
        for k in range(CUADROS):
            cv2.imwrite(f"video/cuadro-{k:03d}.png", mesa(t=k / FPS, semilla=1000 + k))
        print(f"{CUADROS} cuadros en video/")
    elif "--madera" in sys.argv:
        cv2.imwrite("mesa-madera.png", mesa(madera=True))
        print("mesa-madera.png")
    else:
        cv2.imwrite("mesa.png", mesa())
        print("mesa.png")
```

2. Con el entorno activado, ejecútalo de tres maneras:

```
python mesa.py
python mesa.py --madera
python mesa.py --video
```

3. Abre `mesa.png` y `mesa-madera.png` con cualquier visor, y mira la carpeta `video`.

**Qué observar:** `mesa.png` es la misma escena que ven los laboratorios: un paño oscuro, seis monedas, tres fichas y una taza, con M4 y M5 pegadas. `video/` tiene 150 cuadros (`cuadro-000.png` a `cuadro-149.png`) donde las fichas atraviesan la imagen. El ruido es gaussiano de σ = 4 con semilla fija, así que obtienes **exactamente** los mismos píxeles que cualquier otro lector: en los capítulos siguientes las cifras (el umbral de Otsu en 118, las 6 regiones) salen iguales para todos.

> **En la práctica.** **Dónde vive esto hoy.** Todo lo de este capítulo está dentro de cualquier teléfono. El sensor con su mosaico de Bayer y el procesador de imagen (ISP) hacen el demosaico, el balance de blancos y el apilado de varias fotos antes de que una app reciba el cuadro; lo que una app recibe ya es una imagen procesada. En el navegador, la API (*Application Programming Interface*, interfaz de programación) `getUserMedia` y el lienzo (`canvas`) dan acceso a los píxeles; en Python, OpenCV y NumPy son el estándar, y en el aprendizaje profundo, bibliotecas como PyTorch trabajan con los mismos arreglos (con el orden de ejes cambiado: canales primero). ImageNet, de 2009, sigue siendo el banco de pruebas con el que se entrenan y comparan los modelos de visión.

## La idea clave

Una imagen es una función que asigna un color a cada punto de una cuadrícula, y se puede operar como cualquier dato. El sensor cuenta fotones a través de un mosaico de Bayer y entrega un número por píxel con su ruido; el espacio de color decide qué significan esos números (RGB mezcla color y brillo, HSV los separa y Lab mide diferencias que el ojo percibe); el histograma resume la distribución de los niveles, y la ecualización la reparte, a costa de amplificar el ruido. En la mesa del curso, donde un píxel es un milímetro, la app ya tiene su primera capacidad: leer un cuadro, de la cámara o del video de muestra, sin enviarlo a ninguna parte.

## Pruébate

### Pruébate

- **En NumPy, ¿qué píxel es `img[42, 245]` en la mesa del curso, y en qué orden vienen sus tres números en OpenCV?**
  Respuesta: La fila 42 y la columna 245, o sea el punto (x, y) = (245, 42): la ficha roja. Los tres números vienen en orden B, G, R.
- **Un sensor recoge en promedio 10.000 fotones en un píxel. ¿Cuánto es el ruido de disparo y qué relación señal-ruido tiene?**
  Respuesta: $\sqrt{10000} = 100$ fotones, y SNR $= 10000/100 = 100$. Con 100 veces menos luz (100 fotones), SNR = 10.
- **¿Por qué un mosaico de Bayer tiene el doble de verdes que de rojos o azules?**
  Respuesta: Porque el ojo humano es más sensible al verde: tener más muestras en ese canal da más detalle de brillo percibido. Los otros dos colores de cada píxel se interpolan con el demosaico.
- **¿Por qué ecualizar la foto oscura de la mesa multiplica el ruido del fondo?**
  Respuesta: Porque el fondo ocupa casi toda la imagen y por tanto casi todo el histograma: la acumulada lo estira sobre medio rango, y las pequeñas diferencias de ruido entre un nivel y el siguiente quedan separadas por muchos niveles.
- **La ficha roja tiene H = 356° y una moneda dorada, unos 42°. ¿Por qué al buscar «los píxeles rojos» en HSV hay que mirar los dos extremos del matiz?**
  Respuesta: Porque el matiz es un ángulo: el rojo está tanto cerca de 0° como cerca de 360°, y una condición como $H < 10°$ pierde los píxeles de 350° a 360°.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la curva gamma de sRGB y por qué promediar dos píxeles directamente en sRGB no da la media física de la luz?
   Pista: busca «sRGB gamma linear light».
2. ¿Qué es el obturador rodante (*rolling shutter*) y qué deformación produce en una cámara que se mueve?
   Pista: busca «rolling shutter distortion CMOS».
3. ¿Qué significan los tres números de 4:4:4, 4:2:2 y 4:2:0, y en qué imagen se nota más el submuestreo de crominancia (por ejemplo, texto rojo sobre fondo azul)?
   Pista: busca «chroma subsampling 4:2:0 4:2:2 4:4:4 explained».
4. ¿Qué es un archivo DNG (*Digital Negative*, un formato abierto de RAW) y cómo se abre un RAW en Python (por ejemplo con `rawpy`) para ver los números del sensor antes del procesado, con su nivel de negro y su patrón de Bayer?
   Pista: busca «rawpy DNG black level Bayer pattern».
5. ¿Qué diferencia hay entre un sensor CCD (*Charge-Coupled Device*) y uno CMOS?
   Pista: busca «CCD vs CMOS sensor».

## Para saber más

### Para saber más

- [Richard Szeliski, Computer Vision: Algorithms and Applications (2.ª ed., 2022)](https://szeliski.org/Book/) · el libro de referencia, gratuito en línea; el capítulo 2 trata la formación de la imagen, en inglés
- [Visión por computador (computer vision)](https://en.wikipedia.org/wiki/Computer_vision) · la historia del campo y el memorando de Papert de 1966, en inglés
- [Krizhevsky, Sutskever y Hinton, «ImageNet Classification with Deep Convolutional Neural Networks» (NeurIPS 2012)](https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) · el artículo de AlexNet, en inglés
- [HSL y HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) · las fórmulas del matiz, la saturación y el valor, en inglés
- [Ecualización del histograma](https://en.wikipedia.org/wiki/Histogram_equalization) · la derivación con la distribución acumulada y CLAHE, en inglés
- [MDN: MediaDevices.getUserMedia()](https://developer.mozilla.org/es/docs/Web/API/MediaDevices/getUserMedia) · cómo pide permiso el navegador para usar la cámara
- [ImageNet](https://en.wikipedia.org/wiki/ImageNet) · el conjunto de datos y el concurso, en inglés
