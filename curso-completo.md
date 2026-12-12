# Visión por computador

> Cómo una computadora interpreta imágenes: filtros y bordes, características y correspondencias, geometría de cámaras y calibración, estéreo y reconstrucción 3D, flujo óptico, seguimiento, segmentación y detección de objetos, con una app que usa la cámara del lector.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/vision-por-computador/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · La imagen

Qué es una imagen digital y las operaciones clásicas que la limpian, la realzan y separan lo que importa.

### 01. Imágenes como datos

Cómo se forma una imagen en el sensor, qué guarda cada píxel y la app con la cámara que crece en el curso.

- Historia: del proyecto de verano del MIT (1966) a ImageNet y la visión actual
- Formación de la imagen: luz, lente y sensor; el mosaico de Bayer
- Píxeles, canales, profundidad de bits y espacios de color (RGB, HSV, Lab)
- Histogramas, brillo, contraste y ecualización
- Ruido del sensor y compresión
- La app del curso: la cámara en el navegador, cuadro por cuadro, sin enviar nada

**Laboratorios**

- La cámara en vivo con su histograma: cambia el espacio de color y mira cada canal por separado
- Ecualiza el histograma de una foto oscura y compara antes y después

**La idea clave:** Una imagen es una función que asigna un color a cada punto de una cuadrícula, y se puede operar como cualquier dato.

### 02. Filtros, bordes, umbrales y morfología

Suavizar, encontrar bordes y separar los objetos del fondo para contarlos por primera vez.

- Filtros lineales: la convolución como operación de imagen (la convolución dentro de una red está en Aprendizaje profundo)
- Suavizado gaussiano y filtro de mediana
- La imagen en frecuencias: la transformada de Fourier en dos dimensiones
- Gradientes y bordes: Sobel y el detector de Canny (1986)
- Umbralizar: umbral fijo, adaptativo y el método de Otsu
- Morfología: erosión, dilatación, apertura y cierre
- Componentes conexas: el primer conteo de objetos de la app

**Laboratorios**

- Mueve el sigma del gaussiano y los dos umbrales de Canny y mira los bordes de la cámara en vivo
- Otsu sobre el histograma: el umbral que elige y las monedas que separa del fondo
- Contar monedas: umbral, apertura y componentes conexas, con el conteo que cambia al mover cada parámetro

**La idea clave:** Separar primero lo que importa del fondo: después contar es solo etiquetar regiones conexas.

## Parte 2 · Geometría

Relacionar puntos entre imágenes y con el mundo: características, la cámara como modelo matemático y la profundidad.

### 03. Características, correspondencias y homografías

Encontrar los mismos puntos en dos imágenes y la transformación que las une, aunque haya errores.

- Qué hace buena a una característica: esquinas frente a bordes
- El detector de esquinas de Harris
- Escala e invariancia: espacio de escalas y SIFT (Lowe, 2004)
- Descriptores binarios rápidos: ORB
- Emparejar descriptores y la prueba del cociente
- Homografías y RANSAC: estimar un modelo con datos atípicos
- Panoramas: unir fotos con una homografía

**Laboratorios**

- Esquinas de Harris sobre la cámara en vivo: mueve el umbral y el tamaño de ventana
- RANSAC paso a paso: emparejamientos con atípicos, hipótesis al azar y el consenso que gana
- Arma un panorama con dos fotos y mira la homografía que las une

**Prácticas**

- Instala OpenCV en Python y empareja ORB entre dos fotos tuyas del mismo lugar. Qué observar: cuántos emparejamientos sobreviven a la prueba del cociente y cuántos acepta RANSAC como consistentes con la homografía.

**La idea clave:** RANSAC: estimar con subconjuntos al azar y quedarse con el modelo que más datos explica.

### 04. Geometría de cámaras y calibración

El modelo estenopeico al revés: de los píxeles a los rayos, y cómo medir los parámetros de una cámara real.

- El modelo estenopeico; las coordenadas homogéneas y la proyección están en Computación gráfica
- Parámetros intrínsecos: distancia focal, centro óptico y la matriz K
- Parámetros extrínsecos: dónde está la cámara y hacia dónde mira
- Distorsión de la lente: radial y tangencial
- Calibración con un tablero de ajedrez: el método de Zhang (2000)
- Pose de la cámara a partir de puntos conocidos: el problema PnP
- Realidad aumentada con marcadores

**Laboratorios**

- Mueve la focal, el centro óptico y la distorsión y mira cómo se proyecta un cubo sobre la imagen
- Calibra la cámara de tu equipo con un tablero en pantalla o impreso y mira la imagen antes y después de corregir la distorsión
- Un marcador sobre la mesa y un cubo virtual que se queda pegado a él al mover la cámara

**Prácticas**

- Calibra tu cámara con `cv2.calibrateCamera` usando 15 fotos de un tablero de ajedrez impreso. Qué observar: el error de reproyección, la matriz K obtenida y cuánto se enderezan las líneas en los bordes de la imagen corregida.

**La idea clave:** Una cámara calibrada convierte cada píxel en un rayo del mundo.

### 05. Geometría epipolar, estéreo y profundidad

Dos vistas bastan para medir distancias: la restricción epipolar y el mapa de disparidad.

- Dos cámaras: la geometría epipolar
- La matriz esencial y la matriz fundamental
- El algoritmo de los ocho puntos (normalizado, de Hartley)
- Rectificación: líneas epipolares horizontales
- Disparidad y profundidad; triangulación
- Sensores de profundidad: luz estructurada y tiempo de vuelo
- Profundidad desde una sola imagen con redes, como ejemplo del estado actual

**Laboratorios**

- Haz clic en un punto de la imagen izquierda y mira su línea epipolar en la derecha
- Mapa de disparidad de un par estéreo: cambia el tamaño de ventana y el rango de búsqueda y mira el ruido y los huecos

**La idea clave:** La restricción epipolar reduce la búsqueda de un punto correspondiente de toda la imagen a una línea.

### 06. Reconstrucción 3D: estructura a partir del movimiento

Recuperar la forma de una escena y la posición de la cámara a partir de muchas fotos.

- Estructura a partir del movimiento: el problema y su ambigüedad de escala
- Reconstrucción incremental y ajuste de haces (*bundle adjustment*)
- Nubes de puntos, mallas y reconstrucción densa
- Odometría visual; el SLAM completo está en Robótica
- Representaciones nuevas: campos de radiancia neuronales (NeRF) y *Gaussian splatting*

**Laboratorios**

- Una reconstrucción de juguete: varias vistas de una escena, las cámaras estimadas y la nube de puntos que aparece
- Ajuste de haces en vivo: mira cómo baja el error de reproyección y se acomodan cámaras y puntos

**La idea clave:** Ajustar a la vez cámaras y puntos para que todo lo observado se reproyecte donde se vio.

## Parte 3 · Reconocer

Dar nombre a lo que se ve: separar cada objeto por píxel y encontrarlo con una caja, con métodos clásicos y con aprendizaje profundo.

### 07. Segmentación

Dividir la imagen en regiones con sentido: de los métodos clásicos a la segmentación por píxel con redes.

- Qué es segmentar: semántica, por instancias y panóptica
- Métodos clásicos: crecimiento de regiones, *watershed* y *k-means* en color
- Cortes de grafos y GrabCut
- Segmentación con redes: arquitecturas codificador-decodificador y U-Net (la convolución está en Aprendizaje profundo)
- Mask R-CNN y la segmentación por instancias
- Modelos que segmentan cualquier cosa: SAM y las indicaciones con un clic
- Medir: IoU y el coeficiente de Dice

**Laboratorios**

- *Watershed* sobre monedas que se tocan: mueve los marcadores y mira cómo se separan
- GrabCut: marca un rectángulo y unos trazos y mira el recorte que resulta
- Un clic sobre la imagen y la máscara que devuelve un modelo de segmentación que corre en el navegador

**La idea clave:** Segmentar es clasificar cada píxel, y la calidad se mide comparando máscaras con IoU.

### 08. Detección de objetos

Encontrar y nombrar cada objeto con una caja: de las ventanas deslizantes a YOLO y DETR.

- Clasificar, localizar y detectar
- Antes de las redes: ventanas deslizantes, Viola-Jones (2001) y HOG
- Detectores de dos etapas: la familia R-CNN
- Detectores de una etapa: YOLO y las cajas ancla
- Detectores con atención: DETR (el Transformer está en Modelos de IA)
- Supresión de no máximos, IoU y mAP
- Ajustar un detector a objetos propios; la transferencia de aprendizaje está en Aprendizaje profundo

**Laboratorios**

- Un detector preentrenado sobre la cámara en vivo: mueve el umbral de confianza y el de supresión de no máximos y mira las cajas
- Calcula la precisión y la exhaustividad de un detector caja por caja y arma la curva que da el mAP

**La idea clave:** Detectar es proponer muchas cajas, puntuarlas y quedarse con las mejores sin repetir objetos.

## Parte 4 · Movimiento

El video como secuencia: medir cómo se mueven los píxeles, seguir objetos con identidad y cerrar la app.

### 09. Flujo óptico

Cuánto y hacia dónde se mueve cada parte de la imagen entre un cuadro y el siguiente.

- Movimiento aparente y la hipótesis de brillo constante
- El problema de la apertura
- Lucas-Kanade (1981): flujo en una ventana con mínimos cuadrados
- Horn-Schunck: flujo denso con suavidad
- Pirámides para movimientos grandes
- Sustracción de fondo para cámaras fijas

**Laboratorios**

- Flujo óptico denso sobre la cámara en vivo, con colores por dirección: mueve la mano y mira el campo de vectores
- El problema de la apertura: una barra que se mueve vista por un agujero, y lo que el algoritmo puede y no puede saber

**La idea clave:** El flujo óptico mide el movimiento aparente, y una ventana pequeña no basta para saberlo todo.

### 10. Seguimiento de objetos

Dar identidad a cada objeto a lo largo del video y contar los que cruzan una línea.

- Seguir un objeto: plantillas, *mean shift* y KLT
- Seguimiento por detección: detectar en cada cuadro y asociar
- Predecir la posición siguiente: el filtro de Kalman a fondo está en Robótica
- Asociar detecciones con IoU y el método húngaro (está en Investigación de operaciones)
- SORT, DeepSORT y ByteTrack
- Oclusiones, cambios de identidad y métricas de seguimiento
- Contar los objetos que cruzan una línea

**Laboratorios**

- Fichas que se mueven y se cruzan: mira la predicción de Kalman, la asociación y las identidades que se conservan o se cambian
- La app del curso: dibuja una línea sobre la cámara y cuenta los objetos que la cruzan en cada sentido

**La idea clave:** Predecir dónde estará cada objeto y asociar lo detectado con lo predicho: así se conserva la identidad.

### 11. La app completa: rendimiento, evaluación y uso responsable

Juntar todo en una app que corre en el dispositivo, medirla con honestidad y decidir dónde no debe usarse.

- La tubería completa: captura, preproceso, detección, seguimiento y conteo
- Correr en el dispositivo: WebGPU, cuantización y modelos pequeños (servir modelos en producción está en IA en producción)
- Evaluar con datos propios: luz, ángulo y fondos que no vio el modelo
- Fallos típicos y ataques adversariales
- Cámaras y personas: reconocimiento facial, vigilancia y sesgo (a fondo en IA responsable y en Ética y sociedad de la computación)
- Hacia dónde va el área: modelos fundacionales de visión y modelos de visión y lenguaje

**Laboratorios**

- La app terminada: activa y desactiva cada etapa y mira el conteo, los cuadros por segundo y el tiempo de cada etapa
- Cambia la luz y el fondo de un video de prueba y mira cuánto baja la precisión del detector

**La idea clave:** Un sistema de visión es una tubería de etapas, y su calidad se mide con los datos del lugar donde va a funcionar.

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

---

# Filtros, bordes, umbrales y morfología

*La mesa del curso tiene diez objetos y la app todavía no sabe contar ninguno. Este capítulo le da las herramientas clásicas para lograrlo: suavizar el ruido del sensor con un gaussiano o una mediana, mirar la imagen en frecuencias, encontrar bordes con Sobel y Canny, separar lo claro de lo oscuro con el umbral de Otsu, limpiar con morfología y etiquetar regiones conexas. Al final, la app cuenta por primera vez: seis regiones. Y seis no es diez, un desajuste que enseña tanto como el conteo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html.

El material de Computación está en proceso de curado: puede tener errores.

Este capítulo le agrega a la app su primera capacidad de **medir**: separar los objetos del fondo y contarlos. Parte de lo que dejó el [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html), una imagen como tabla de números con ruido, y deja listo lo que usan las características del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html) y la segmentación del [capítulo 7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html).

## Filtros lineales: la convolución como operación de imagen (la convolución dentro de una red está en Aprendizaje profundo)

> **Imagínalo así.** Imagina una ventanita con un agujero cuadrado que se desliza sobre la foto. En cada posición miras lo que se ve por el agujero, haces una cuenta con esos números (un promedio, una diferencia) y apuntas el resultado en una hoja nueva, en la misma posición. Esa hoja es la imagen filtrada.

Un **filtro lineal** (*linear filter*) reemplaza cada píxel por una suma ponderada de sus vecinos. Los pesos forman una pequeña tabla, el **núcleo** (*kernel*) o máscara, $k$, de tamaño impar, por ejemplo 3 × 3. La **correlación** (*cross-correlation*: deslizar el núcleo sin girarlo y sumar los productos) de la imagen $f$ con el núcleo es

$$
g(x, y) = \sum_{i=-r}^{r} \sum_{j=-r}^{r} k(i, j)\, f(x + i,\; y + j)
$$

La **convolución** (*convolution*) es lo mismo con el núcleo girado 180° ($f(x - i, y - j)$); para núcleos simétricos coinciden. OpenCV, con `cv2.filter2D`, calcula en realidad la correlación; en visión se suele llamar «convolución» a las dos. La figura sigue un caso minúsculo: un escalón de 50 a 200. Con el filtro de caja (todos los pesos iguales a 1/9), el píxel central da $(50 + 50 + 200)/3 = 100$ en cada fila, y el escalón se convierte en una rampa de tres píxeles. Con el núcleo de Sobel horizontal, el mismo píxel da 600: una respuesta grande donde hay un borde y cero en las zonas lisas.

*Diagrama: **Una ventana que recorre la imagen.** A la izquierda, un parche de 5 × 5 con un escalón vertical (50 a la izquierda, 200 a la derecha) y la ventana de 3 × 3 en azul. A la derecha, tres núcleos aplicados a esa ventana: caja, que da 100; gaussiano, 87,5; Sobel horizontal, 600. Abajo, la fila central del resultado de la caja: 50, 50, 100, 150, 200.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-1))

Dos detalles prácticos. Primero, **el borde de la imagen**: en las filas y columnas de la orilla, la ventana se sale. Se puede repetir el píxel del borde (`cv2.BORDER_REPLICATE`, que usan los laboratorios), reflejar la imagen (el modo por omisión de OpenCV, `BORDER_REFLECT_101`) o rellenar con ceros. Segundo, **el costo**: un núcleo de $k \times k$ cuesta $k^2$ multiplicaciones por píxel, pero muchos núcleos (el gaussiano y el de caja) son **separables** (*separable*): se escriben como el producto de una columna y una fila, y se aplican en dos pasadas de $k$ multiplicaciones cada una. Con $k = 11$ son 22 operaciones por píxel y no 121. Dentro de una red neuronal, la convolución es la misma operación, pero con núcleos que se aprenden: eso se explica en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/06-redes-convolucionales.html).

## Suavizado gaussiano y filtro de mediana

> **Imagínalo así.** Cuando una foto sale granulada, entrecerrar los ojos la «limpia»: la vista promedia los puntos vecinos. Un filtro de suavizado hace eso, con una regla para decidir cuánto pesa cada vecino. Si los de al lado pesan más que los lejanos, es un gaussiano. Si en vez de promediar se pide a los vecinos que voten por el valor del medio, es una mediana, y un punto raro, como un grano de sal en la foto, simplemente pierde la votación.

El **filtro gaussiano** (*Gaussian filter*) usa los pesos de la campana de Gauss en dos dimensiones, con su parámetro $\sigma$ (desviación estándar, en píxeles):

$$
G(x, y) = \frac{1}{2\pi\sigma^2}\, e^{-(x^2 + y^2)/(2\sigma^2)}
$$

Es separable ($G(x, y) = g(x)\,g(y)$), así que se aplica como dos filtros de una dimensión. Casi todo su peso queda a menos de $3\sigma$ del centro, por lo que el núcleo mide $2\lceil 3\sigma \rceil + 1$ píxeles de ancho: 11 para $\sigma = 1{,}4$. En OpenCV, `cv2.GaussianBlur(img, (0, 0), sigma)` calcula el tamaño solo. Más $\sigma$ quita más ruido y más detalle: en la mesa, el ruido del paño baja de una desviación de 2,7 niveles (en gris) a menos de 1 con $\sigma = 1{,}4$, pero los bordes de las monedas se ensanchan unos 3 píxeles.

La **mediana** (*median filter*) ordena los valores de la ventana y se queda con el de en medio. No es lineal: no se puede escribir como un núcleo. En la figura, una señal con un pico aislado de 255 y un escalón de 53 a 120: la media reparte el pico entre sus vecinos y redondea el escalón; la mediana borra el pico y conserva el escalón. Por eso se usa contra el ruido de «sal y pimienta» (*salt-and-pepper noise*: píxeles que fallan y quedan en negro o blanco): `cv2.medianBlur(img, 5)`. Hay variantes que conservan bordes y suavizan a la vez, como el **filtro bilateral** (*bilateral filter*, Tomasi y Manduchi, 1998), que pesa a cada vecino por su cercanía y también por lo parecido que es su gris, de modo que no mezcla los dos lados de un borde: `cv2.bilateralFilter`.

*Diagrama: **Media, gaussiano y mediana sobre la misma señal.** Once muestras con un pico aislado (255) y un escalón de 53 a 120. La media de tres da 52, 52, 52, 119, 120, 121, 76, 98, 120, 120, 120: el pico se reparte y el escalón se redondea. La mediana da 52, 52, 52, 52, 54, 54, 54, 120, 120, 120, 120: el pico desaparece y el escalón queda intacto.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-2))

## La imagen en frecuencias: la transformada de Fourier en dos dimensiones

> **Imagínalo así.** Una nota musical es una onda, pero un acorde es una suma de ondas, y un oído entrenado lo separa en sus notas. La transformada de Fourier hace con una imagen lo que el oído con el acorde: la descompone en rejillas de rayas de distinta anchura y orientación. Las rayas anchas son lo suave y gradual de la imagen; las finas, los bordes y el detalle.

La **transformada discreta de Fourier en dos dimensiones** (*2D discrete Fourier transform*, DFT) de una imagen $f$ de $M \times N$ píxeles es

$$
F(u, v) = \sum_{x=0}^{M-1} \sum_{y=0}^{N-1} f(x, y)\, e^{-2\pi i\,(ux/M + vy/N)}
$$

Cada $F(u, v)$ dice cuánto de la rejilla de rayas con frecuencia $(u, v)$ hay en la imagen: la distancia al centro del **espectro** (*spectrum*: el mapa de cuánta energía tiene la imagen en cada frecuencia) es la frecuencia y su dirección es la de las rayas. Se calcula con la FFT (*fast Fourier transform*, de Cooley y Tukey, 1965) en tiempo $O(MN \log MN)$. En NumPy, `np.fft.fft2`; con `np.fft.fftshift` se lleva el cero al centro:

```
import cv2, numpy as np
g = cv2.imread("mesa.png", 0).astype(np.float32)
F = np.fft.fftshift(np.fft.fft2(g))
espectro = np.log1p(np.abs(F))      # el logaritmo hace visible lo que no es el centro
```

En la mesa, el máximo del espectro está justo en el centro, $(u, v) = (0, 0)$: es la media de la imagen. Lo que importa es un resultado que une este tema con el primero: el **teorema de la convolución** (*convolution theorem*) dice que convolucionar en el espacio equivale a multiplicar en el espectro. Un filtro suavizante es un **pasa bajos** (*low-pass*): deja pasar las frecuencias cercanas al centro y apaga las lejanas. El gaussiano es especial: su espectro también es una gaussiana, de ancho inverso a $\sigma$, así que no deja «rebotes» (ondas fantasma) como el filtro de caja. Un **pasa altos** (*high-pass*) hace lo contrario: deja bordes y detalle. Para núcleos pequeños conviene filtrar en el espacio; para núcleos muy grandes, la FFT es más barata. El espectro también sirve para ver lo que no se ve: un patrón periódico (las líneas de una pantalla fotografiada, el **muaré**, *moiré*: las ondas falsas que salen al superponer dos tramas finas) aparece como puntos aislados que se pueden borrar. Y el formato JPEG (*Joint Photographic Experts Group*) del capítulo 1 usa una transformada hermana, la del coseno.

*Diagrama: **Frecuencias en dos dimensiones.** Arriba, tres rejillas (rayas anchas, finas y diagonales) con su espectro: cada una es un par de puntos simétricos, más lejos del centro cuanto más finas son las rayas. Abajo, un filtro pasa bajos deja el disco central y suaviza; un pasa altos deja lo de afuera y conserva solo bordes y detalle.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-3))

## Gradientes y bordes: Sobel y el detector de Canny (1986)

> **Imagínalo así.** En un mapa topográfico, la pendiente es mayor donde las curvas de nivel se aprietan. En una imagen, el «relieve» es el brillo, y un borde es una cuesta empinada: un lugar donde el gris cambia de golpe. El **gradiente** mide la pendiente y su dirección; detectar bordes es marcar las cuestas más empinadas.

El **gradiente** (*gradient*) de la imagen es el vector $\nabla f = (\partial f/\partial x,\ \partial f/\partial y)$. Su **magnitud** $|\nabla f| = \sqrt{g_x^2 + g_y^2}$ dice qué tan fuerte es el cambio, y su dirección, $\operatorname{atan2}(g_y, g_x)$, hacia dónde sube el brillo; el borde corre perpendicular a ella. Las derivadas se aproximan con diferencias entre vecinos, pero esas diferencias amplifican el ruido, así que se combinan con un suavizado. El **operador de Sobel** (de Irwin Sobel y Gary Feldman, 1968; la cruz de 2 × 2 de Roberts, de 1963, es el antecesor) lo hace en un solo núcleo de 3 × 3: la derivada $[-1, 0, 1]$ en un sentido por el suavizado $[1, 2, 1]$ en el otro.

$$
G_x = \begin{pmatrix} -1 & 0 & 1 \\ -2 & 0 & 2 \\ -1 & 0 & 1 \end{pmatrix} * f, \qquad G_y = \begin{pmatrix} -1 & -2 & -1 \\ 0 & 0 & 0 \\ 1 & 2 & 1 \end{pmatrix} * f
$$

En el escalón de 50 a 200 de la sección 1, $G_x = 4 \cdot (200 - 50) = 600$ y $G_y = 0$; el máximo del gradiente señala el borde, pero ocupa una franja de dos o tres píxeles. Para convertirlo en una línea de un píxel hace falta algo más: el **detector de Canny** (John Canny, 1986), que busca bordes bien detectados, bien localizados y de respuesta única, y lo hace en cinco etapas: **suavizar** con un gaussiano; calcular el **gradiente** con Sobel; **suprimir los no máximos** (*non-maximum suppression*), es decir, conservar un píxel solo si su magnitud es mayor que la de sus dos vecinos en la dirección del gradiente, lo que afina la franja a un píxel; clasificar con **dos umbrales** (por encima del alto, borde seguro o «fuerte»; entre el bajo y el alto, «débil»; por debajo del bajo, descartado); y aplicar **histéresis** (*hysteresis*, el nombre que se da a que lo decidido antes influye en lo que se decide ahora): un píxel débil se conserva solo si está conectado, por 8 vecinos, a uno fuerte. La histéresis es la idea más fina: sin ella, un umbral único corta bordes continuos en trocitos si el contraste fluctúa.

*Diagrama: **Canny en cinco etapas, con los umbrales 20 y 50.** Arriba, las etapas: suavizar, gradiente, supresión de no máximos, doble umbral e histéresis. Abajo a la izquierda, la magnitud a través de un borde (4, 11, 26, 44, 58, 43, 25, 10, 4): solo el 58 sobrevive a la supresión. Abajo a la derecha, una cadena de píxeles: 62 y 55 son fuertes; 38 y 24, débiles pero conectados, se conservan; 12 queda bajo el umbral bajo y un débil aislado de 30 se descarta.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-4))

Los dos umbrales y $\sigma$ se eligen a ojo, y el laboratorio deja ver por qué. Con $\sigma = 1{,}4$ y umbrales 20 y 50, la mesa tiene unos 1.190 píxeles de borde (1.188 en el laboratorio y 1.186 con OpenCV), casi todos en los contornos de los diez objetos. En OpenCV, `cv2.Canny(img, 20, 50)` **no suaviza**: hay que pasar antes un `GaussianBlur`; sin suavizar, la misma mesa da unos 1.760 píxeles (unos 1.340 si se pide `L2gradient=True`, que mide la magnitud con la raíz y no con la suma de valores absolutos), con bordes falsos en el paño. Las cifras pueden variar unos pocos píxeles según la versión de OpenCV.

> **Laboratorio interactivo: Mueve el sigma del gaussiano y los dos umbrales de Canny y mira los bordes de la cámara en vivo**
>
> Con el video de muestra (o tu cámara) y los valores del curso, los contornos de las monedas y la taza son líneas finas y continuas. Baja σ a 0: el ruido del sensor llena el paño de puntos sueltos. Súbelo a 3: los contornos se vuelven suaves, pero M4 y M5 se funden en un solo contorno. Sube el umbral bajo hasta casi igualar al alto: los bordes se rompen en trozos (la histéresis ya no ayuda). Baja los dos a 5 con σ = 1,4: aparecen bordes del ruido y de la viñeta del paño. Cambia el panel de la derecha a «Magnitud del gradiente» para ver qué recibe Canny y a «La imagen suavizada» para ver el efecto de σ.
>
> Con σ = 0 el ruido del sensor (σ = 4 niveles) llena la imagen de bordes falsos; con σ = 3 los círculos se hinchan y las monedas pegadas se funden en un solo contorno. Los dos umbrales actúan sobre el gradiente suavizado: todo lo que pasa el alto es borde, y lo que está entre los dos solo si toca un borde seguro (histéresis). Elige «La mesa fija» para reproducir la cifra del capítulo: con σ = 1,4 y umbrales 20 y 50 hay 1.188 píxeles de borde.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-lab-1

## Umbralizar: umbral fijo, adaptativo y el método de Otsu

> **Imagínalo así.** Para separar los granos de arroz blancos de los negros, no hace falta saber nada de ellos: basta una raya en el nivel de gris, y todo lo que queda de un lado es arroz blanco. La pregunta es dónde poner la raya. Si la pones a ojo, sirve para esta foto; si cambia la luz, hay que mover la raya. Otsu propone un criterio: poner la raya donde los dos montones queden lo más separados posible entre sí y lo más compactos por dentro.

**Umbralizar** (*thresholding*) es convertir la imagen en gris en una máscara binaria: un píxel es «objeto» si su gris supera un umbral $T$ y «fondo» si no. Un **umbral fijo** (`cv2.threshold`) usa el mismo $T$ para toda la imagen y falla cuando cambia la iluminación: en la mesa con luz 0,4, el gris máximo es 92 y un umbral de 118 no deja pasar nada. Un **umbral adaptativo** (*adaptive threshold*) calcula un $T$ distinto para cada píxel, a partir del promedio (o promedio gaussiano) de su vecindad menos una constante: `cv2.adaptiveThreshold`. Sirve con iluminación desigual, como una página escaneada con una sombra, pero marca como «objeto» las manchas de ruido en las zonas lisas, y no es lo que se quiere con objetos de interior uniforme.

El **método de Otsu** (Nobuyuki Otsu, 1979) elige $T$ automáticamente. Para cada umbral $t$ divide los píxeles en dos clases, fondo (gris $\le t$) y primer plano (gris $> t$), con proporciones $\omega_0(t)$ y $\omega_1(t) = 1 - \omega_0(t)$ y medias $\mu_0$, $\mu_1$. La varianza total del histograma se descompone en lo que hay **dentro** de las clases (*within-class variance*) y lo que hay **entre** ellas (la **varianza entre clases**, *between-class variance*, que mide qué tan lejos quedan las dos medias), $\sigma_T^2 = \sigma_W^2 + \sigma_B^2$, y como $\sigma_T^2$ no depende de $t$, minimizar la varianza dentro de las clases es lo mismo que maximizar la varianza entre ellas. Con la media total $\mu_T = \omega_0 \mu_0 + \omega_1 \mu_1$:

$$
\sigma_B^2(t) = \omega_0 (\mu_0 - \mu_T)^2 + \omega_1 (\mu_1 - \mu_T)^2 = \omega_0\,\omega_1\,(\mu_0 - \mu_1)^2
$$

(la segunda igualdad sale de $\mu_0 - \mu_T = \omega_1(\mu_0 - \mu_1)$ y $\mu_1 - \mu_T = -\omega_0(\mu_0 - \mu_1)$). Otsu prueba los 256 valores de $t$, con las sumas acumuladas del histograma, y se queda con el que maximiza $\sigma_B^2$. En la mesa: $T = 118$; el fondo es el 93,9 % de los píxeles con gris medio 52,9, el primer plano el 6,1 % con 184,1, y $\sigma_B^2 = 990$ frente a una varianza total de 1.051, es decir, una separabilidad de 0,94. Un valor cercano a 1 dice que el histograma es muy bimodal.

*Diagrama: **Otsu en la mesa.** El histograma en gris tiene dos montañas, la del paño (media 53) y la de los objetos (media 184). La curva verde es la varianza entre clases para cada umbral; su máximo, en $T = 118$, es el umbral de Otsu. A la derecha, las fórmulas y los números de la mesa.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-5))

Otsu **supone** dos montañas. Con luz 0,4 sigue funcionando, porque el valle se mueve a 47; con luz 1,5 se corre a 162. Pero con el fondo de madera clara de `mesa.py --madera` el paño desaparece, el fondo sube a cerca del nivel 143, las monedas plateadas dejan de contrastar y Otsu elige 105: por debajo del fondo, de modo que la máscara se traga la mesa entera y queda una sola región. Un método automático no repara una escena mal planteada; por eso el capítulo 11 la cambia (el fondo, la luz).

> **Laboratorio interactivo: Otsu sobre el histograma: el umbral que elige y las monedas que separa del fondo**
>
> Con los valores iniciales, el umbral de Otsu es 118 y la máscara conserva las monedas y la taza. Arrastra T a 60: la máscara se llena de manchas de ruido (el paño ya se cuela). Arrástralo a 180: las monedas doradas, de gris más bajo, desaparecen. El botón «Usar el umbral de Otsu» devuelve el máximo de la curva verde. Baja la luz a 0,4: el histograma se comprime y Otsu baja solo a 47, mientras que un umbral fijo de 118 perdería todo. Cambia el fondo a madera: el histograma ya no tiene dos montañas y Otsu cae dentro de la mesa (105 y una sola región).
>
> Otsu prueba los 256 umbrales posibles y se queda con el que más separa las dos clases: el que maximiza ω₀ ω₁ (μ₀ − μ₁)². Con el paño, el histograma tiene dos montañas (el fondo, hacia 53, y los objetos claros, hacia 200) y el valle está en 118. Cambia a la madera clara: el fondo sube a cerca del nivel 143 y las monedas plateadas dejan de contrastar, así que el umbral de Otsu (105) cae por debajo del fondo y la máscara se traga la mesa entera. Con luz 0,4 el valle se corre a 47 y Otsu lo sigue; un umbral fijo de 118 pierde todo.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-lab-2

## Morfología: erosión, dilatación, apertura y cierre

> **Imagínalo así.** Piensa en un sello de goma en forma de cuadradito de 3 × 3 con el que repasas una mancha de tinta. Si solo dejas la tinta que cubre el sello entero, la mancha se encoge y las motas pequeñas desaparecen (**erosión**, *erosion*). Si dejas toda la tinta que toca el sello en algún punto, la mancha se ensancha y los agujeritos se tapan (**dilatación**, *dilation*).

La **morfología matemática** (*mathematical morphology*) opera sobre imágenes binarias con una forma pequeña, el **elemento estructurante** (*structuring element*) $B$, en la práctica un cuadrado, una cruz o un círculo de pocos píxeles. La **erosión** $A \ominus B$ deja un píxel encendido solo si $B$, centrado en él, cabe entero dentro de $A$; la **dilatación** $A \oplus B$, si $B$ toca a $A$ en algún píxel. Son operaciones de mínimo y de máximo sobre la ventana. Sus dos combinaciones son las que se usan:

- La **apertura** (*opening*) $A \circ B$ es una erosión seguida de una dilatación con el mismo $B$. Borra lo más pequeño que $B$ (motas de ruido, rebabas finas) y deja casi igual lo grande.
- El **cierre** (*closing*) $A \bullet B$ es una dilatación seguida de una erosión. Tapa lo que es más pequeño que $B$ (agujeros, grietas finas) sin ensanchar lo grande.

En OpenCV, `cv2.erode`, `cv2.dilate` y `cv2.morphologyEx(img, cv2.MORPH_OPEN, nucleo)`. Con el umbral en 60, el etiquetado del final del capítulo cuenta unas 496 regiones en total: 9 son objetos y las demás, unas 487, son manchas de ruido del paño de uno a pocos píxeles; una apertura de 3 × 3 borra todas las manchas y quedan 9 regiones. La mesa con el umbral de Otsu casi no tiene ruido, y la apertura apenas cambia nada: es un seguro. La limitación de la apertura con cuadrados de 3 × 3 es que **no separa** dos monedas pegadas (M4 y M5 tienen un cuello de varios píxeles), a menos que el elemento sea tan grande que borre las monedas también.

*Diagrama: **Las cuatro operaciones con un elemento de 3 × 3.** Una imagen binaria de 13 × 9 con un rectángulo con un agujero de un píxel, un punto de ruido y una rebaba. La erosión encoge todo y agranda el agujero; la dilatación ensancha y lo tapa; la apertura quita el ruido y la rebaba; el cierre tapa el agujero.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-6))

## Componentes conexas: el primer conteo de objetos de la app

> **Imagínalo así.** Cuenta las islas de un mapa. Dos casillas de tierra que se tocan por un lado son la misma isla; dos que solo se tocan en la esquina, ¿lo son? Depende de la regla de vecindad, y hay que decidirla de antemano. Después, recorres el mapa, le pones el mismo número a cada casilla de la misma isla, y el número más alto es el conteo.

Una **componente conexa** (*connected component*) es un conjunto maximal de píxeles encendidos unidos por vecindad. Con **4 vecinos** cuentan solo los lados; con **8 vecinos**, también las diagonales. El etiquetado clásico recorre la imagen una vez, asigna etiquetas provisionales mirando a los vecinos ya visitados, anota las equivalencias cuando dos etiquetas resultan ser de la misma región y en una segunda pasada las unifica. De paso se calculan las medidas de cada región: área, caja que la encierra y **centroide** (*centroid*, el punto medio de sus píxeles). En OpenCV, `cv2.connectedComponentsWithStats(mascara, connectivity=8)` devuelve el número de etiquetas (contando el fondo, que es la 0), el mapa de etiquetas, una tabla de `[x, y, ancho, alto, área]` por región y los centroides.

La tubería de este capítulo, entera, son cuatro líneas: **gris, Otsu, apertura, componentes conexas**. Sobre la mesa del curso da **6 regiones**: las monedas M1, M2, M3 y M6, la taza (como un anillo de unos 1.795 píxeles) y una sola mancha de unos 961 píxeles con M4 y M5 unidas. El conteo correcto es diez (6 monedas, 3 fichas y 1 taza), y la diferencia tiene dos causas que se ven en la figura. Las tres **fichas** son más oscuras que el umbral (grises de 85 a 103 frente a 118) y quedan fuera: se encuentran por el color, con una saturación $S \approx 0{,}7$ y no por el gris. Y **M4 y M5 se tocan**, por lo que ninguna operación de este capítulo las separa: se necesita la **transformada de la distancia** (*distance transform*, que da a cada píxel de la máscara su distancia al fondo más cercano) y la **cuenca** o *watershed* (que inunda esa distancia como un relieve y levanta un muro donde se juntan dos charcos), del [capítulo 7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html). Si se suma la máscara de color (con un cierre que una el anillo de la taza con su café, también saturado), salen **9 regiones**: se recuperan las fichas y falta solo separar M4 de M5.

*Diagrama: **Componentes conexas.** A la izquierda, la vecindad de 4 y la de 8 píxeles, y un ejemplo de 7 × 5 donde dos píxeles que se tocan por la esquina dan 4 componentes con 4 vecinos y 3 con 8. A la derecha, la mesa con sus seis regiones tras Otsu y la apertura; la región 5 junta las monedas M4 y M5, y las tres fichas (círculos punteados) quedan fuera.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-diagrama-7))

> **Laboratorio interactivo: Contar monedas: umbral, apertura y componentes conexas, con el conteo que cambia al mover cada parámetro**
>
> Con «La mesa fija» y «Solo gris» salen 6 regiones y la lectura te dice cuáles son los problemas: tres objetos sin región (las fichas) y una región que junta dos objetos (M4 + M5). Pasa la máscara a «Gris o color» y pulsa «Gris y color, con cierre 2»: salen 9 regiones, y solo M4 y M5 siguen unidas. Sin el cierre, la taza se parte en dos (el anillo y el café) y el conteo sube a 10 por una razón equivocada. Baja el radio de la apertura a 0 y el umbral a 60: aparecen decenas de regiones de ruido; con el área mínima en 30 se descartan. Cambia el fondo a madera: una sola región. Elige el video de muestra: el conteo oscila a medida que las fichas entran, se rozan y salen.
>
> Hay 10 objetos en la mesa: 6 monedas, 3 fichas y 1 taza. Con «Solo gris» y los valores iniciales salen 6 regiones: las fichas quedan fuera (son más oscuras que el umbral) y M4 y M5, que se tocan, cuentan como una sola. Con el color se recuperan las fichas, pero la taza se parte en dos (el anillo blanco y el café saturado) hasta que un cierre de radio 2 las une: salen 9 regiones, y todavía falta separar M4 de M5 (capítulo 7). En el video de muestra las fichas entran y salen de la imagen y se rozan, y el conteo cambia de un cuadro a otro. En la cámara no hay respuesta correcta que comparar: solo se cuentan las regiones.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html#02-lab-3

### Práctica (en la terminal): Cuenta las regiones de la mesa con OpenCV: Otsu, apertura y componentes conexas

Necesitas la carpeta `vision` del capítulo anterior, con el entorno activado y `mesa.png` creado (`python mesa.py`). El script repite en Python lo que hace el laboratorio.

1. Guarda este script como `contar.py`:

```
"""contar.py: el primer conteo de la mesa del curso (Otsu, apertura y componentes conexas)."""
import cv2
import numpy as np

img = cv2.imread("mesa.png")                          # BGR, 240 x 320
gris = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# 1. Umbral de Otsu: el primer parámetro (0) se ignora, OpenCV elige el umbral
T, binaria = cv2.threshold(gris, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
print("umbral de Otsu:", T)

# 2. Apertura con un elemento cuadrado de 3 x 3: borra las motas de ruido
nucleo = np.ones((3, 3), np.uint8)
limpia = cv2.morphologyEx(binaria, cv2.MORPH_OPEN, nucleo)

# 3. Componentes conexas con 8 vecinos: etiqueta, estadísticas y centroides
n, etiquetas, stats, centros = cv2.connectedComponentsWithStats(limpia, connectivity=8)
print("regiones (sin contar el fondo):", n - 1)
for i in range(1, n):
    x, y, w, h, area = stats[i]
    print(f"  región {i}: área {area:5d} px, caja ({x}, {y}) {w} x {h}, centro ({centros[i][0]:.0f}, {centros[i][1]:.0f})")

# 4. Con el color: las fichas son oscuras en gris, pero tienen saturación alta
hsv = cv2.cvtColor(cv2.GaussianBlur(img, (5, 5), 0), cv2.COLOR_BGR2HSV)
saturada = cv2.inRange(hsv, (0, 128, 60), (179, 255, 255))     # S >= 0,5 y V >= 60 (escala 0..255 de OpenCV)
saturada = cv2.morphologyEx(saturada, cv2.MORPH_OPEN, nucleo)
mascara = cv2.bitwise_or(limpia, saturada)
mascara = cv2.morphologyEx(mascara, cv2.MORPH_CLOSE, np.ones((5, 5), np.uint8))   # el cierre une el anillo y el café de la taza
n2, _, stats2, _ = cv2.connectedComponentsWithStats(mascara, connectivity=8)
print("regiones con gris O color:", n2 - 1, "de 10 objetos")

cv2.imwrite("regiones.png", cv2.cvtColor(((etiquetas > 0) * 255).astype(np.uint8), cv2.COLOR_GRAY2BGR))
for i in range(1, n2):
    print(stats2[i])
cv2.imwrite("mascara2.png", mascara)
```

2. Ejecútalo:

```
python contar.py
```

3. Cambia la apertura `np.ones((3, 3), np.uint8)` por `np.ones((9, 9), np.uint8)` y vuelve a ejecutar. Después prueba `python mesa.py --madera` y cambia `mesa.png` por `mesa-madera.png` en la línea de `imread`. Por último, vuelve a la apertura de 3 × 3, cambia el umbral de Otsu por uno fijo, `T, binaria = cv2.threshold(gris, 60, 255, cv2.THRESH_BINARY)`, y agrega justo antes de la apertura `print(cv2.connectedComponents(binaria, connectivity=8)[0] - 1)`.

**Qué observar:** con los valores originales, el umbral de Otsu es 118 y salen 6 regiones con áreas de 441, 530, 1.795, 533, 961 y 448 píxeles: la de 961 es M4 y M5 juntas y la de 1.795 es el anillo de la taza. Con la máscara de color (saturación de 0,5 o más, sobre una imagen suavizada), las fichas se suman y sale **9 de 10 objetos**: de nuevo falta separar M4 de M5. Con una apertura de 9 × 9 las monedas pequeñas se erosionan y el conteo baja. Con la madera, Otsu da 105 y queda una sola región enorme (73.614 px en el laboratorio): un método automático puede equivocarse si cambia la escena. Con el umbral fijo en 60, la línea que agregaste imprime 496 (9 objetos y unas 487 manchas de ruido) y, tras la apertura, el conteo vuelve a 9.

> **En la práctica.** **Dónde vive esto hoy.** Estos pasos están en todas partes donde una cámara tiene que contar o medir algo sencillo sobre un fondo controlado: la inspección de una línea de producción (piezas en una banda con luz uniforme), los lectores de códigos de barras y de formularios escaneados (umbral adaptativo y morfología para limpiar), el conteo de colonias en una caja de Petri o de células en un portaobjetos. El suavizado gaussiano y el gradiente son la primera capa de casi cualquier algoritmo clásico, y las primeras capas de las redes convolucionales aprenden filtros parecidos al de Sobel. Cuando el fondo no se controla, el mismo problema se resuelve con segmentación aprendida (capítulo 7).

## La idea clave

Separar primero lo que importa del fondo: después contar es solo etiquetar regiones conexas. Un filtro lineal reemplaza cada píxel por una suma ponderada de su vecindad; el gaussiano quita ruido sin crear rebotes y la mediana quita puntos sueltos sin romper bordes; el gradiente de Sobel y la cadena de Canny (suavizar, derivar, afinar, doble umbral, histéresis) convierten cuestas en líneas de un píxel; el método de Otsu elige el umbral que maximiza $\omega_0\omega_1(\mu_0-\mu_1)^2$; la morfología limpia la máscara y las componentes conexas la convierten en regiones con área y caja. La app cuenta por primera vez: 6 regiones de 10 objetos, y cada uno de los cuatro errores (fichas oscuras, M4 con M5, la taza partida, la madera) ya tiene dueño: el color, el *watershed*, el cierre y la escena.

## Pruébate

### Pruébate

- **Una ventana de 3 × 3 con el filtro de caja se aplica sobre los valores 50, 50, 200 en cada una de sus tres filas. ¿Cuánto da el píxel central?**
  Respuesta: $(3 \cdot 50 + 3 \cdot 50 + 3 \cdot 200)/9 = 100$. Con un gaussiano de pesos 1-2-1 por fila daría 87,5, porque el centro pesa más.
- **¿Por qué un núcleo gaussiano de σ = 1,4 mide 11 píxeles de ancho?**
  Respuesta: Porque su radio es $\lceil 3\sigma \rceil = \lceil 4{,}2 \rceil = 5$ y el ancho es $2 \cdot 5 + 1 = 11$; fuera de $3\sigma$ queda menos del 0,3 % del peso.
- **En una señal de 52, 53, 255, 54, 53, ¿qué da la mediana de tres en el punto del 255 y por qué es mejor que la media contra un píxel que falla?**
  Respuesta: Ordena (53, 255, 54) y se queda con 54. La media daría unos 121, que arrastra el valor a los vecinos; la mediana ignora un extremo aislado.
- **Un histograma tiene dos montañas, con ω₀ = 0,9, ω₁ = 0,1, μ₀ = 50 y μ₁ = 190. ¿Cuánto vale la varianza entre clases?**
  Respuesta: $\omega_0 \omega_1 (\mu_0 - \mu_1)^2 = 0{,}9 \cdot 0{,}1 \cdot 140^2 = 1.764$. Otsu prueba cada umbral y se queda con el que da el valor más alto.
- **¿Por qué la apertura de 3 × 3 no separa M4 de M5, y qué capítulo lo resuelve?**
  Respuesta: Porque las monedas se tocan por un cuello de varios píxeles de ancho, y la erosión de 3 × 3 solo adelgaza un píxel por lado. Hace falta la transformada de la distancia con *watershed* (capítulo 7).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el operador laplaciano de gaussiana (LoG) y qué son los cruces por cero que usaban Marr y Hildreth para detectar bordes?
   Pista: busca «Marr-Hildreth edge detector zero crossings».
2. ¿En qué se diferencian los umbrales locales de Niblack y Sauvola del adaptativo de OpenCV, y cuándo conviene cada uno?
   Pista: busca «Sauvola thresholding document binarization».
3. ¿Qué es la transformada de la distancia y cómo ayuda a separar objetos que se tocan?
   Pista: busca «distance transform OpenCV».
4. ¿Qué es Otsu multinivel y qué pasa cuando el histograma tiene tres montañas en vez de dos?
   Pista: busca «multi-Otsu thresholding».
5. ¿Por qué `cv2.dft` suele ser más rápida que `np.fft.fft2` y qué tamaño de imagen conviene (`cv2.getOptimalDFTSize`)?
   Pista: busca «OpenCV getOptimalDFTSize dft zero padding».

## Para saber más

### Para saber más

- [Szeliski, Computer Vision: Algorithms and Applications (2.ª ed.), capítulo 3, «Image processing»](https://szeliski.org/Book/) · filtros, Fourier, umbrales y morfología, en inglés
- [Detector de bordes de Canny](https://en.wikipedia.org/wiki/Canny_edge_detector) · las cinco etapas y el artículo original de 1986, en inglés
- [Método de Otsu](https://en.wikipedia.org/wiki/Otsu%27s_method) · la derivación de la varianza entre clases y el artículo de 1979, en inglés
- [Filtro gaussiano](https://en.wikipedia.org/wiki/Gaussian_blur) · el núcleo, la separabilidad y el espectro, en inglés
- [Filtro de mediana](https://en.wikipedia.org/wiki/Median_filter) · por qué conserva los bordes, en inglés
- [Umbralización](https://en.wikipedia.org/wiki/Thresholding_%28image_processing%29) · fijo, adaptativo y de Otsu, en inglés
- [Morfología matemática](https://en.wikipedia.org/wiki/Mathematical_morphology) · erosión, dilatación, apertura y cierre, en inglés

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

---

# Geometría de cámaras y calibración

*Hasta aquí la app trabajó en píxeles. Para medir, calcular distancias o pegar un objeto virtual sobre la mesa hay que saber qué rayo del mundo trae cada píxel. Este capítulo recorre el modelo estenopeico al revés: la matriz K de la cámara del curso (f = 300 px, centro en (160; 120)), la pose que dice dónde está y hacia dónde mira, la distorsión de la lente, la calibración con un tablero de 9 × 6 esquinas de 25 mm y el problema PnP. Al final, un marcador ArUco de 60 mm sobre la hoja ancla un cubo virtual que se queda pegado a la mesa cuando la cámara se mueve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html.

El material de Computación está en proceso de curado: puede tener errores.

Con este capítulo la app del curso aprende a **convertir píxeles en rayos**: ya no solo ve la mesa, sino que sabe dónde está la cámara respecto de ella. La mesa, la app y la carpeta `vision` son las del [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html); los puntos que se emparejan entre dos fotos, las del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html). La proyección vista por quien dibuja (coordenadas homogéneas, la matriz de proyección y el viaje de un vértice) está en [Computación gráfica](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html); aquí se recorre al revés, de la imagen al mundo.

## El modelo estenopeico

> **Imagínalo así.** Haz un agujero pequeño en una caja de cartón oscura y mira el fondo: aparece, de cabeza, lo que hay afuera. Cada punto del exterior manda un solo rayo por el agujero y toca un solo punto del fondo. No hay lente que enfoque ni nada que decidir: una cámara es una regla que dice «este punto del mundo va a este punto de la imagen», y esa regla es una división.

El **modelo estenopeico** (*pinhole camera model*, de *pinhole*, agujero de alfiler) reduce la cámara a un **centro de proyección** $O$ y un plano de imagen. Un punto del mundo $(X, Y, Z)$, medido en el sistema de la cámara, se proyecta en la imagen en $(x, y) = f\,(X/Z,\; Y/Z)$, donde $f$ es la **distancia focal** (*focal length*): la distancia del centro al plano. Por semejanza de triángulos, lo que está al doble de distancia mide la mitad en la imagen.

Las convenciones del curso son las de OpenCV: el origen en el centro de la cámara, $X$ hacia la derecha de la imagen, $Y$ hacia abajo, $Z$ hacia adelante (por donde mira) y la imagen con el origen arriba a la izquierda. El plano de la imagen se dibuja delante del centro para no tener que invertirla; en una cámara real queda detrás y la imagen sale de cabeza, y el sensor la ordena.

*Diagrama: **Semejanza de triángulos.** De izquierda a derecha, en vista lateral y sin escala: el centro de la cámara O, el plano de la imagen a f = 300 px y un vértice del cubo virtual a Z = 240 mm de distancia y 25 mm por encima del eje óptico. El rayo de O al vértice cruza el plano 31,25 px por encima del centro óptico, porque 300 · 25 / 240 = 31,25. Como el centro óptico está en la fila 120, el vértice cae en la fila 88,75. Debajo, las dos fórmulas: la semejanza de triángulos y su versión en las dos direcciones de la imagen.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-diagrama-1))

Con la cámara del curso, a 300 mm de la mesa y mirando hacia abajo, un punto de la mesa que está 24 mm a la derecha del eje cae 24 px a la derecha del centro: sobre la mesa, **1 px = 1 mm**. Esa coincidencia es la razón de que las monedas de la mesa del capítulo 1 midan de 24 a 26 px de diámetro y también de 24 a 26 mm. El campo de visión sale de la misma división: $2\arctan(160/f) = 56{,}1°$ en horizontal y $2\arctan(120/f) = 43{,}6°$ en vertical.

Una lente real no es un agujero: junta mucha más luz y, enfocada, se comporta casi igual que él, con dos diferencias que el capítulo trata en su momento. Una es que el modelo necesita unos números propios de cada cámara (los **parámetros intrínsecos**). La otra es que la lente curva las líneas rectas (la **distorsión**).

## Parámetros intrínsecos: distancia focal, centro óptico y la matriz K

> **Imagínalo así.** Piensa en una regla de medir cuyas marcas no están en milímetros sino en «píxeles de esta cámara». Para usarla necesitas saber cuánto vale cada marca (la focal en píxeles) y dónde está el cero (el centro óptico). Esos números pertenecen a la cámara, no a lo que fotografía: los llevas contigo a cualquier escena.

En píxeles, el modelo necesita cuatro números. La **distancia focal en píxeles** $f_x$ y $f_y$ es la focal física dividida entre el tamaño de un píxel del sensor en cada dirección (por ejemplo, una focal de 4 mm con píxeles de 1,4 µm da unos 2.860 px; si el píxel es cuadrado, $f_x = f_y$). El **centro óptico** o **punto principal** (*principal point*) $(c_x, c_y)$ es el píxel donde el eje óptico cruza el sensor; suele estar cerca del centro de la imagen, pero no exactamente. Con coordenadas homogéneas todo cabe en una matriz:

$$
\begin{pmatrix} u \\ v \\ 1 \end{pmatrix} \sim K \begin{pmatrix} X/Z \\ Y/Z \\ 1 \end{pmatrix}, \qquad
K = \begin{pmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{pmatrix}
$$

Para la cámara del curso, $K = \begin{pmatrix}300&0&160\\0&300&120\\0&0&1\end{pmatrix}$ en una imagen de 320 × 240. La matriz **K** (*camera matrix* o *intrinsic matrix*) se llama así porque no depende de dónde esté la cámara. Algunos modelos añaden un quinto parámetro, el **sesgo** (*skew*), si los ejes del sensor no son perpendiculares; en las cámaras actuales vale cero y se ignora.

Lo valioso de K es que se invierte. Un píxel $(u, v)$ define un **rayo**: todos los puntos del mundo de la forma $\lambda\,K^{-1}(u, v, 1)^T$, con $\lambda > 0$. El píxel $(184; 120)$ da la dirección $(0{,}08;\; 0;\; 1)$: a 300 mm, ese rayo pasa por $X = 24$ mm. Sobre un solo píxel no se sabe a qué distancia está lo que se ve: eso lo resuelven el estéreo (capítulo 5) y el movimiento (capítulo 6). Una cámara con K conocida, la **cámara calibrada**, convierte cada píxel en una dirección del mundo.

## Parámetros extrínsecos: dónde está la cámara y hacia dónde mira

> **Imagínalo así.** Un fotógrafo que se mueve por una sala no cambia su cámara, pero sí cambia lo que ve. Para decir dónde está hacen falta seis datos: tres para el lugar (cuánto adelante, a la derecha y arriba) y tres para el giro (hacia dónde apunta, qué tan inclinada, qué tan torcida). Los números de la lente no cambian al caminar; estos seis sí, con cada foto.

Los **parámetros extrínsecos** (*extrinsic parameters*) dicen cómo pasar de las coordenadas del mundo $X_w$ a las de la cámara: una rotación $R$ (3 × 3, con tres grados de libertad) y una traslación $t$ (tres números):

$$
X_c = R\,X_w + t
$$

Hay un error clásico: **$t$ no es la posición de la cámara**. Es la posición del origen del mundo visto desde la cámara. El centro de la cámara en coordenadas del mundo es $C = -R^T t$. Con la cámara del curso a 300 mm sobre la mesa y mirando hacia abajo (el eje $Z$ del mundo apunta hacia arriba), $R = \mathrm{diag}(1, -1, -1)$ y, si está 35 mm a un lado y 5 mm adelante del origen, $t = (-35; 5; 300)$ mm, y $C = (35; 5; 300)$. El giro se guarda también como un **vector de Rodrigues** (*rotation vector*) de tres números, que es lo que usan `rvec` en OpenCV y el ajuste de haces del capítulo 6. Las matrices de rotación y de traslación son las mismas de [Computación gráfica](https://aaramirez.github.io/computacion-grafica/02-transformaciones.html); lo nuevo es que aquí se miden en lugar de elegirse.

La cadena completa, de un punto del mundo a un píxel, es entonces $K\,[R\,|\,t]$ más la distorsión del siguiente apartado. Tomemos un vértice del cubo virtual de 60 mm, en $(30; 30; 60)$ mm: el cubo está sobre la hoja y el vértice es una esquina de arriba.

*Diagrama: **Del mundo al píxel.** Cinco cajas de izquierda a derecha, con los números de un vértice del cubo: en el mundo, (30; 30; 60) mm; multiplicado por la pose [R | t], en la cámara, (−5; −25; 240) mm; dividido entre Z, en coordenadas normalizadas, (−0,0208; −0,1042); con la distorsión radial de k₁ = −0,25, que lo multiplica por 0,9972, (−0,0208; −0,1039); y multiplicado por K, el píxel (153,77; 88,84). Debajo, dos recuadros: los intrínsecos (cinco números que no cambian al mover la cámara) y los extrínsecos (seis que cambian con cada foto). Calibrar es hallar los primeros; el problema PnP de más abajo, los segundos.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-diagrama-2))

Las **coordenadas normalizadas** $(x, y) = (X_c/Z_c,\; Y_c/Z_c)$ son lo que vería una cámara de focal 1 y centro en el origen: la imagen sin lente. En ellas se hace casi toda la geometría de los capítulos siguientes, y se vuelve a píxeles multiplicando por K al final.

## Distorsión de la lente: radial y tangencial

> **Imagínalo así.** Mira una cuadrícula a través de un vidrio de fondo de botella: en el centro las líneas son rectas y hacia los bordes se curvan, porque la lente dobla la luz de más o de menos según qué tan lejos del eje pasa. La lente de una cámara hace lo mismo, solo que mucho menos; y se puede medir cuánto.

El modelo estenopeico predice que las líneas rectas del mundo son rectas en la imagen. Una lente real las curva, y lo hace de dos maneras. La **distorsión radial** (*radial distortion*) cambia la posición de un punto según su distancia $r$ al centro: **barril** (*barrel*) si los bordes se «comprimen» hacia el centro (típica de los gran angulares), **cojín** (*pincushion*) si se estiran hacia afuera. La **distorsión tangencial** (*tangential distortion*) aparece cuando la lente no queda exactamente paralela al sensor y desplaza los puntos de lado.

El modelo que usa OpenCV, y el curso, es el de **Brown** (1966), y se aplica sobre las coordenadas normalizadas $(x, y)$, con $r^2 = x^2 + y^2$:

$$
\begin{aligned}
x_d &= x\,(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + 2 p_1 x y + p_2 (r^2 + 2x^2) \\
y_d &= y\,(1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + p_1 (r^2 + 2y^2) + 2 p_2 x y
\end{aligned}
$$

Los coeficientes se guardan en el orden `(k1, k2, p1, p2, k3)`. El ejemplo del curso es radial de barril con $k_1 = -0{,}25$ y los demás en cero: el factor $1 + k_1 r^2$ vale 1 en el centro y baja al alejarse. El vértice del ejemplo anterior está cerca del centro ($r^2 = 0{,}0113$): el factor es 0,9972 y se mueve apenas 0,09 px. Una esquina de la imagen, en cambio, tiene $r^2 = 0{,}44$ y el punto que sin distorsión caería en $(0; 0)$ cae en $(17{,}8; 13{,}3)$: se corre 22,2 px hacia el centro.

*Diagrama: **Tres lentes, la misma rejilla.** A la izquierda, k₁ = −0,25 (barril): las líneas rectas de la rejilla se curvan hacia afuera y la imagen parece inflada en el centro. En medio, sin distorsión: todo recto. A la derecha, k₁ = +0,25 (cojín): las líneas se curvan hacia adentro y las esquinas se estiran. El recuadro punteado es el borde de la imagen ideal; debajo, la fórmula y la nota de que lo que más se mueve es lo que está lejos del centro.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-diagrama-3))

La corrección tiene una trampa: el modelo va de la imagen ideal a la distorsionada, y lo que se tiene es la distorsionada. **Quitar** la distorsión (*undistort*) exige invertir una ecuación sin solución cerrada, y se hace iterando; `cv2.undistort` y `cv2.undistortPoints` lo hacen, y el laboratorio también. Los lentes de ojo de pez, con campos de visión de 180°, necesitan otro modelo (`cv2.fisheye`).

> **Laboratorio interactivo: Mueve la focal, el centro óptico y la distorsión y mira cómo se proyecta un cubo sobre la imagen**
>
> La cámara mira la mesa desde arriba y el cubo de 60 mm está sobre la hoja del marcador. Con los valores del curso (f = 300, centro (160; 120), k₁ = 0) la imagen coincide con la del capítulo 1 y 1 px = 1 mm. Sube la focal a 450: el campo de visión horizontal baja de 56,1° a 39,1°, 1 px pasa a ser 0,67 mm y la mesa se «acerca». Mueve el centro óptico: toda la imagen se desplaza, pero el cubo no cambia de forma, porque cx y cy solo trasladan. Pulsa «Barril k₁ = −0,25» y activa «Superponer la cámara ideal»: las líneas de la rejilla se curvan y el punto de la esquina (0; 0) se corre 22,2 px hacia el centro, mientras el centro casi no se mueve. Prueba con k₁ positivo para ver el cojín. Luego mueve la inclinación y el giro: son extrínsecos, cambian la pose del cubo pero no la curvatura de las líneas.
>
> La cámara mira la mesa desde arriba. El cubo de 60 mm está sobre la hoja del marcador, en el punto (125; 125) de la mesa. Con los valores del curso, 1 píxel = 1 mm sobre la mesa y la imagen coincide con la del capítulo 1. El modelo es el de OpenCV: píxel = K · distorsión(x/z, y/z).
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-lab-1

## Calibración con un tablero de ajedrez: el método de Zhang

> **Imagínalo así.** Para saber cuánto vale cada marca de una regla, la pones contra algo que mide lo que ya sabes. Con una cámara, lo que ya sabes es una hoja con un tablero de ajedrez: casillas de 25 mm, exactas y fáciles de encontrar. Fotografías el tablero en distintas posturas, y de cuánto se deforma en cada foto sale la regla.

**Calibrar** una cámara es estimar K y los coeficientes de distorsión a partir de fotos de algo cuya geometría se conoce. El método de **Zhang** (2000) usa un **tablero de ajedrez** plano y se volvió el estándar porque necesita solo una hoja impresa y entre 10 y 20 fotos. En el curso, el tablero tiene 9 × 6 esquinas interiores (10 × 7 casillas) de 25 mm, igual que el ejemplo de OpenCV.

La idea clave es que el tablero es un plano, y los puntos de un plano $z = 0$ se relacionan con la imagen por una **homografía** $H$ (la del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html)) que, con K, vale $H = K\,[r_1\; r_2\; t]$: las dos primeras columnas de la rotación, y la traslación. Como $r_1$ y $r_2$ son perpendiculares y unitarias, cada foto da **dos ecuaciones** sobre K, escritas sobre la matriz simétrica $B = K^{-T}K^{-1}$ (seis números, de los que sale K con una factorización). Tres fotos en posturas distintas dan seis ecuaciones, y quince dan treinta y se promedia el ruido.

*Diagrama: **La calibración de Zhang en seis pasos.** Fila de arriba: las fotos del tablero; la detección de las esquinas con precisión de subpíxel (`findChessboardCorners` y `cornerSubPix`); y una homografía por foto. Fila de abajo, de izquierda a derecha: las ecuaciones sobre B = K⁻ᵀK⁻¹, K en forma cerrada y un refinamiento con mínimos cuadrados no lineales de K, la distorsión y las poses de todas las fotos. El recuadro de abajo explica por qué funciona (el tablero es plano), cuántas fotos hacen falta y por qué hay que inclinar el tablero.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-diagrama-4))

Esa solución «cerrada» ignora la distorsión, porque la ecuación $H = K[r_1\, r_2\, t]$ solo vale para la imagen sin ella. El último paso corrige eso: se toma lo que salió como punto de partida y se minimiza, con **Levenberg-Marquardt** (un método iterativo de mínimos cuadrados no lineales que, en cada paso, mezcla el paso de Gauss-Newton con el del descenso por gradiente), el **error de reproyección** (*reprojection error*): la suma de los cuadrados de las distancias, en píxeles, entre cada esquina detectada y donde la cámara estimada la proyectaría. Las incógnitas son las de la cámara (cuatro de K y uno o dos coeficientes) y seis por cada foto. Es el mismo error que el capítulo 6 minimiza en el ajuste de haces.

Para que salga bien, valen unas reglas de oficio: el tablero debe ir pegado a una superficie **plana y rígida**; las fotos, con el **mismo enfoque y zoom** que se usarán después; el tablero debe aparecer **inclinado**, hasta unos 45°, y en todas las zonas de la imagen, sobre todo en las esquinas, que es donde la distorsión se nota; y un tablero siempre de frente, sin inclinar, deja la focal casi indeterminada. Un detalle útil: el tamaño de la casilla solo fija la **escala** de las traslaciones (si imprimes mal el tablero, tus $t$ salen en milímetros erróneos), pero K sale igual.

> **Laboratorio interactivo: Calibra la cámara con fotos simuladas de un tablero y mira la imagen antes y después de corregir la distorsión**
>
> Las fotos son simuladas con la cámara del curso, con k₁ = −0,25 y ruido en las esquinas. Con 15 fotos y σ = 0,30 px, pulsa «Calibrar»: la forma cerrada, que ignora la distorsión, deja un error de reproyección de 1,76 px, y el refinamiento lo baja a 0,41 px en 11 iteraciones, con un error de la focal de 1,3 px (0,4 %), del centro óptico de 1,6 px y de k₁ de 0,002. Baja a 3 fotos y calibra de nuevo: el error de reproyección queda igual de bajo (0,40 px), pero la focal falla por 9 px (3,0 %) y el centro por 5,2 px: un error de reproyección bajo no basta, hace falta variedad de posturas. Con 15 fotos y el ruido en 1,2 px, el error de reproyección sube a 1,62 px, en proporción al ruido, y la focal falla por 5 px. A la derecha, la imagen de la mesa con distorsión y su versión corregida: las líneas de la rejilla vuelven a ser rectas. «Otras fotos» cambia la semilla.
>
> Las fotos son simuladas: un tablero de 9 × 6 esquinas con casillas de 25 mm visto por la cámara del curso (f = 300, centro (160; 120), k2 = 0) desde posiciones y ángulos al azar, con ruido normal en cada esquina. La calibración es la de Zhang: homografía de cada foto, K en forma cerrada y refinamiento de todo (K, k1, k2 y las poses) por mínimos cuadrados no lineales (Levenberg-Marquardt). La práctica de la sección hace lo mismo con fotos reales y `cv2.calibrateCamera`.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-lab-2

### Práctica (en la terminal): Calibra una cámara con `cv2.calibrateCamera` y quince fotos de un tablero

Necesitas la carpeta `vision` y el entorno virtual del capítulo 1 (con `opencv-python` y `numpy`). El script sirve para una cámara real y para un modo simulado. Con fotos tuyas: imprime el tablero de 9 × 6 esquinas de OpenCV (`pattern.png` de la documentación de OpenCV (docs.opencv.org/4.x/pattern.png), a escala 100 %), pégalo a una superficie plana y rígida, mide el lado de una casilla (si no sale de 25 mm, cambia `LADO` en el script) y toma de 15 a 20 fotos con la cámara que quieras calibrar, con el tablero inclinado y en todos los rincones, sin cambiar el zoom. Si no puedes imprimir, el modo `--simular` crea 15 fotos simuladas de la cámara del curso.

1. Guarda este script en la carpeta `vision` con el nombre `calibrar.py`:

```
"""calibrar.py: calibra una cámara con fotos de un tablero de ajedrez (método de Zhang, cv2.calibrateCamera).

Uso:
    python calibrar.py                 # lee las fotos de la carpeta tablero/
    python calibrar.py mis-fotos       # otra carpeta
    python calibrar.py --simular       # primero crea 15 fotos simuladas en tablero/ (cámara del curso, k1 = -0,25)
Guarda camara.npz (K, dist, tamaño y error) y corregida.png (la primera foto, antes y después).
"""
import argparse
from pathlib import Path

import cv2
import numpy as np

COLS, FILAS, LADO = 9, 6, 25.0            # esquinas interiores y lado de la casilla en mm
K_CURSO = np.array([[300, 0, 160], [0, 300, 120], [0, 0, 1]], dtype=np.float64)
DIST_CURSO = np.array([-0.25, 0, 0, 0, 0], dtype=np.float64)   # k1, k2, p1, p2, k3

def simular(carpeta, n=15, semilla=42):
    """Crea n fotos de 320 x 240 de un tablero de 10 x 7 casillas visto por la cámara del curso."""
    rng = np.random.default_rng(semilla)
    carpeta.mkdir(exist_ok=True)

    def poligono(rvec, tvec, esquinas):
        pts = []
        for a, b in zip(esquinas, esquinas[1:] + esquinas[:1]):        # cada borde en 12 tramos: la distorsión lo curva
            pts += [a + (b - a) * s / 12 for s in range(12)]
        p, _ = cv2.projectPoints(np.array(pts, dtype=np.float64), rvec, tvec, K_CURSO, DIST_CURSO)
        return np.round(p.reshape(-1, 2) * 16).astype(np.int32)         # 4 bits de subpíxel

    centro = np.array([(COLS + 1) * LADO / 2, (FILAS + 1) * LADO / 2, 0])
    for k in range(n):
        rvec = np.radians(rng.uniform(-32, 32, 3) * [1, 1, 0.5])
        tvec = np.array([rng.uniform(-30, 30), rng.uniform(-20, 20), rng.uniform(380, 520)])
        R = cv2.Rodrigues(rvec)[0]
        t = tvec - R @ np.zeros(3)
        img = np.full((240, 320), 70, np.uint8)
        hoja = [np.array(c) - centro for c in [(-LADO, -LADO, 0), ((COLS + 2) * LADO, -LADO, 0),
                                                ((COLS + 2) * LADO, (FILAS + 2) * LADO, 0), (-LADO, (FILAS + 2) * LADO, 0)]]
        cv2.fillPoly(img, [poligono(rvec, tvec, hoja)], 235, cv2.LINE_AA, 4)
        for i in range(COLS + 1):
            for j in range(FILAS + 1):
                if (i + j) % 2 == 0:
                    x0, y0 = i * LADO, j * LADO
                    cas = [np.array(c, dtype=float) - centro for c in
                           [(x0, y0, 0), (x0 + LADO, y0, 0), (x0 + LADO, y0 + LADO, 0), (x0, y0 + LADO, 0)]]
                    cv2.fillPoly(img, [poligono(rvec, tvec, cas)], 25, cv2.LINE_AA, 4)
        img = cv2.GaussianBlur(img, (0, 0), 0.8).astype(np.float64) + rng.normal(0, 2, img.shape)
        cv2.imwrite(str(carpeta / f"foto-{k + 1:02d}.png"), np.clip(img, 0, 255).astype(np.uint8))
    print(f"{n} fotos simuladas en {carpeta}/")

def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("carpeta", nargs="?", default="tablero")
    ap.add_argument("--simular", action="store_true", help="crea 15 fotos simuladas en la carpeta antes de calibrar")
    a = ap.parse_args()
    carpeta = Path(a.carpeta)
    if a.simular:
        simular(carpeta)

    rejilla = np.zeros((COLS * FILAS, 3), np.float32)
    rejilla[:, :2] = np.mgrid[0:COLS, 0:FILAS].T.reshape(-1, 2) * LADO   # esquinas del tablero en mm, con z = 0
    obj, img, nombres, tam = [], [], [], None
    fin = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
    for ruta in sorted(carpeta.glob("*")):
        if ruta.suffix.lower() not in (".png", ".jpg", ".jpeg", ".bmp"):
            continue
        gris = cv2.imread(str(ruta), cv2.IMREAD_GRAYSCALE)
        if gris is None:
            continue
        tam = gris.shape[::-1]
        ok, esq = cv2.findChessboardCorners(gris, (COLS, FILAS), cv2.CALIB_CB_ADAPTIVE_THRESH | cv2.CALIB_CB_NORMALIZE_IMAGE)
        if not ok:
            print(f"  {ruta.name}: no se encontró el tablero, se descarta")
            continue
        esq = cv2.cornerSubPix(gris, esq, (7, 7), (-1, -1), fin)         # esquinas con precisión de subpíxel
        obj.append(rejilla); img.append(esq); nombres.append(ruta.name)
    print(f"{len(img)} fotos útiles de {tam[0]} x {tam[1]} px" if img else "no hay fotos útiles")
    if len(img) < 10:
        raise SystemExit("Se necesitan al menos 10 fotos con el tablero completo (mejor 15 a 20) y en posturas distintas.")

    # k3 y la distorsión tangencial fijas en 0: con pocas fotos, más coeficientes se ajustan al ruido, no a la lente
    banderas = cv2.CALIB_FIX_K3 | cv2.CALIB_ZERO_TANGENT_DIST
    rms, K, dist, rvecs, tvecs = cv2.calibrateCamera(obj, img, tam, None, None, flags=banderas)
    print(f"\nError de reproyección RMS (raíz del error cuadrático medio): {rms:.3f} px")
    print("Matriz K:\n", np.round(K, 2))
    print("Distorsión (k1, k2, p1, p2, k3):", np.round(dist.ravel(), 4))
    print("\nError por foto (px):")
    for nom, o, i, rv, tv in zip(nombres, obj, img, rvecs, tvecs):
        p = cv2.projectPoints(o, rv, tv, K, dist)[0].reshape(-1, 2)
        print(f"  {nom}: {np.sqrt(np.mean(np.sum((p - i.reshape(-1, 2)) ** 2, axis=1))):.3f}")

    w, h = tam
    esq4 = np.array([[[0, 0]], [[w - 1, 0]], [[w - 1, h - 1]], [[0, h - 1]]], np.float64)
    mov = np.linalg.norm(cv2.undistortPoints(esq4, K, dist, P=K) - esq4, axis=-1).ravel()
    print(f"\nAl corregir, las esquinas de la imagen se mueven {mov.min():.1f} a {mov.max():.1f} px; el centro casi no se mueve.")

    np.savez("camara.npz", K=K, dist=dist, tam=np.array(tam), rms=rms)
    primera = cv2.imread(str(carpeta / nombres[0]))
    lado_a_lado = np.hstack([primera, cv2.undistort(primera, K, dist)])
    cv2.imwrite("corregida.png", lado_a_lado)
    print("\nGuardado camara.npz y corregida.png (izquierda: la foto; derecha: corregida).")

if __name__ == "__main__":
    main()
```

2. Ejecútalo, primero en modo simulado y después, si tienes fotos, con las tuyas en una carpeta `tablero`:

```
python calibrar.py --simular
python calibrar.py
```

3. Abre `corregida.png`: a la izquierda la primera foto, a la derecha la misma foto corregida con tu K y tu distorsión. Con fotos reales, conserva `camara.npz`: el capítulo 6 lo lee.

**Qué observar:** con las 15 fotos simuladas salen unos 300 px de focal (K ≈ 300,0 y 300,2), el centro cerca de (159; 119), $k_1 \approx -0{,}246$ (la verdad es −0,25) y un error de reproyección (RMS, *root mean square*: la raíz del error cuadrático medio) de 0,22 px; la lista por foto muestra cuáles se alejan del resto (las mal detectadas o movidas). Las esquinas de la imagen se mueven unos 45 px al corregir y el centro casi nada: la distorsión es un fenómeno de los bordes. ¿Por qué 45 y no los 22,2 px del laboratorio 1? Son dos cosas distintas. Los 22,2 px son el sentido directo: un punto ideal de la esquina cae, con k₁ = −0,25, a 22,2 px de donde caería sin distorsión. Corregir recorre el sentido inverso: la esquina de la foto distorsionada hay que llevarla hacia afuera hasta el punto ideal, y como el factor $1 + k_1 r^2$ crece con el radio, ese camino es más largo (unos 37 px con la verdad, k₁ = −0,25 y k₂ = 0). Los 8 px que faltan hasta 45 son del modelo: el script deja libre k₂ y estima k₂ ≈ −0,055 aunque la verdad es 0, porque con pocas fotos k₁ y k₂ se compensan en parte y solo difieren en los bordes, donde el término de $r^4$ pesa; por eso el RMS sale bien y la corrección en las esquinas sale un poco exagerada. Con tus fotos los números serán otros; un RMS por debajo de 0,5 px es buena señal, pero no la prueba: si K cambia mucho al quitar tres fotos, te faltó variedad de posturas. Si el script dice «no se encontró el tablero» en muchas fotos, revisa que se vea completo y sin reflejos sobre el papel.

## Pose de la cámara a partir de puntos conocidos: el problema PnP

> **Imagínalo así.** Estás de pie en un parque y ves tres torres cuyas posiciones están en el mapa. Por cómo se ven una respecto de otra (cuál queda a tu izquierda, qué tan juntas se ven) puedes saber dónde estás parado y hacia dónde miras. Eso es el problema de la pose: con K ya sabida, lo que falta es la posición y la orientación.

El problema **PnP** (*perspective-n-point*, perspectiva de n puntos) pide hallar $R$ y $t$ dados $n$ puntos 3D conocidos, sus $n$ píxeles y la matriz K. Cada pareja da dos ecuaciones y la pose tiene seis incógnitas, de modo que tres puntos bastan en principio: con ellos hay hasta cuatro soluciones (el problema **P3P**, que Fischler y Bolles formularon en 1981 al presentar **RANSAC**, *RANdom SAmple Consensus*, consenso de muestras al azar). Con cuatro puntos coplanares la solución es única, y con más se resuelve por mínimos cuadrados: se parte de una estimación (de una homografía, si los puntos son coplanares, o de la **transformación lineal directa**, *Direct Linear Transform*, DLT, si no) y se refina con Levenberg-Marquardt minimizando el error de reproyección. En OpenCV es `cv2.solvePnP`, con varios algoritmos (`SOLVEPNP_ITERATIVE`, `SOLVEPNP_EPNP`, `SOLVEPNP_IPPE_SQUARE` para un cuadrado); si hay emparejamientos malos, `cv2.solvePnPRansac`, que aplica RANSAC.

La calibración, de hecho, ya resolvió un PnP por foto: cada postura del tablero es una pose. Y la cadena entera, mundo → cámara → píxel, ahora se puede recorrer en los dos sentidos: con los extrínsecos se proyecta un objeto virtual; con los píxeles, se halla la pose.

Hay un caso donde el PnP engaña: el **plano visto de frente**. Con cuatro esquinas coplanares y casi de frente, dos poses distintas explican las esquinas casi igual de bien, con el plano girado en un sentido o en el otro. Con un poco de ruido, la solución elegida puede saltar a la «gemela», y el cubo dibujado encima del marcador parpadea. La posición suele estar bien; la orientación, no.

## Realidad aumentada con marcadores

> **Imagínalo así.** Para que una decoración quede donde debe, el decorador pone una marca en el piso y mide todo desde ella. Un **marcador** hace lo mismo con una cámara: es un dibujo cuadrado, blanco y negro, fácil de encontrar y distinto de todos los demás, que sirve de ancla en el mundo.

Un **marcador fiducial** (*fiducial marker*) es un patrón impreso que un programa detecta de forma fiable y del que extrae sus cuatro esquinas y, a veces, un número que lo identifica. El del curso es un **ArUco** (Garrido-Jurado y otros, 2014) del diccionario `DICT_4X4_50`: un cuadrado de 4 × 4 bits rodeado de un borde negro, con 50 identificadores posibles; el nuestro es el de id 0, de 60 mm, sobre una hoja blanca. Hay otras familias parecidas, como AprilTag (Olson, 2011) o los códigos QR (*quick response*, de respuesta rápida).

El flujo tiene seis pasos, y solo el quinto es nuevo: encontrar cuadriláteros de contorno oscuro (bordes y umbral adaptativo, del [capítulo 2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html)); enderezar cada candidato con una homografía y leer su cuadrícula de bits; buscar esos bits en el diccionario (probando las cuatro rotaciones, lo que da el id y el orden de las esquinas); tomar las cuatro esquinas; resolver PnP con las esquinas 3D del marcador, $(\pm 30; \pm 30; 0)$ mm, y la K de la cámara; y proyectar con esa pose los ocho vértices de un cubo de 60 mm. Como el marcador es la referencia del mundo, el cubo queda «pegado» a la mesa aunque la cámara se mueva.

*Diagrama: **De la imagen al cubo.** Seis cajas en dos filas: candidatos (bordes y umbral adaptativo, contornos de cuatro lados); lectura de los bits (rectificar con una homografía y leer la cuadrícula de 4 × 4); identificación (diccionario DICT_4X4_50, id 0, probando las cuatro rotaciones); las cuatro esquinas (u, v) ordenadas; PnP con las esquinas 3D (±30; ±30; 0) mm y K, que entrega R y t; y el dibujo, que proyecta los ocho vértices del cubo de 60 mm. Debajo, qué es el PnP (tres puntos dan hasta cuatro soluciones, cuatro coplanares dan una) y la trampa del marcador plano visto de frente.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-diagrama-5))

> **Laboratorio interactivo: Un marcador sobre la mesa y un cubo virtual que se queda pegado a él al mover la cámara**
>
> Arrastra sobre la imagen para orbitar, o ajusta la elevación, el acimut y la distancia. Las esquinas del marcador se simulan con la pose verdadera más ruido σ (por omisión, 0,5 px), y el cubo se dibuja con la pose que halla el PnP: una homografía y unas iteraciones de Levenberg-Marquardt. Con la cámara a 60° de elevación y 30° de acimut, la pose sale con 0,9° de error de rotación y 0,3 mm de posición. Vuelve a la vista de frente (90°) y sube el ruido a 3 px: el error de rotación salta a unos 18°, el cubo se «voltea» y el laboratorio avisa que la pose saltó a su gemela, mientras la posición sigue bien (0,8 mm). Con la vista de frente y σ = 0,5 el error de rotación ya es de unos 6°, y con el marcador inclinado 55° vuelve a ser de menos de 1°. Activa «Mostrar también el cubo con la pose verdadera» para comparar.
>
> El marcador es el ArUco DICT_4X4_50, id 0, de 60 mm, sobre una hoja blanca. Las cuatro esquinas se proyectan con la pose verdadera y se les suma ruido normal: eso simula lo que entrega el detector. De ahí, la homografía del plano del marcador da una pose inicial (R y t desde K⁻¹H), y unas iteraciones de Levenberg-Marquardt minimizan el error de reproyección: es lo que hace `cv2.solvePnP`. El cubo se dibuja con la pose estimada. Si el marcador se ve casi de frente y el ruido es grande, la pose puede saltar a su gemela: es la ambigüedad del PnP plano.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html#04-lab-3

> **En la práctica.** **Dónde vive esto hoy.** La calibración es el primer paso de casi todo sistema de visión que mide: robots que agarran piezas, cámaras de inspección industrial, vehículos con visión estéreo y fotogrametría. Los marcadores se usan para calibrar robots y cámaras entre sí, para ubicar herramientas en una línea de producción y para la realidad aumentada más sencilla. Los sistemas de realidad aumentada de los teléfonos (ARKit en iOS, ARCore en Android) hacen algo parecido sin marcador: estiman la pose de la cámara con visión y sensores de movimiento, con la geometría del [capítulo 6](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html).

## La idea clave

Una cámara es una regla de tres: **K** convierte direcciones en píxeles y los **extrínsecos** $R, t$ la colocan en el mundo; la **distorsión** curva lo que la regla supone recto. **Calibrar** (Zhang, 2000) es medir K y la distorsión con un tablero plano visto en varias posturas, minimizando el error de reproyección; el **PnP** es el problema inverso, hallar la pose con K y puntos conocidos. Una **cámara calibrada convierte cada píxel en un rayo del mundo**, y esa es la base del estéreo ([capítulo 5](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html)) y de la reconstrucción ([capítulo 6](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html)).

## Pruébate

### Pruébate

- **Con f = 300 px, ¿en qué fila cae un punto que está 25 mm por encima del eje y a 240 mm de distancia, si cy = 120?**
  Respuesta: A $300 \cdot 25 / 240 = 31{,}25$ px por encima del centro; como la fila crece hacia abajo, cae en la fila $120 - 31{,}25 = 88{,}75$.
- **La traslación de una cámara es t = (−35; 5; 300) y la rotación es diag(1; −1; −1). ¿Dónde está la cámara en el mundo?**
  Respuesta: En $C = -R^T t = (35; 5; 300)$ mm: 300 mm sobre el origen. $t$ no es la posición de la cámara, sino la del origen del mundo visto desde ella.
- **¿Por qué la distorsión de barril casi no mueve un vértice cercano al centro y sí una esquina de la imagen?**
  Respuesta: Porque el factor $1 + k_1 r^2$ depende del cuadrado de la distancia al centro: con $k_1 = -0{,}25$ vale 0,9972 con $r^2 = 0{,}0113$ y 0,89 con $r^2 = 0{,}44$ en la esquina, que se corre 22 px.
- **Una calibración con 3 fotos da un error de reproyección de 0,40 px, igual que con 15. ¿Significa que es igual de buena?**
  Respuesta: No. Con 3 fotos casi todo cabe en el ruido y el error es bajo aunque K esté mal: la focal falla por 9 px (3 %) y con 15 fotos por 1,3 px (0,4 %). Hace falta variedad de posturas y más fotos, no solo un error bajo.
- **¿Por qué hay que inclinar el tablero al calibrar?**
  Respuesta: Porque con el tablero siempre de frente, todas las homografías aportan las mismas ecuaciones y la focal queda casi indeterminada (la perspectiva no se nota). Al inclinarlo, cada foto aporta información distinta.
- **Un marcador visto de frente con ruido hace que el cubo virtual parpadee. ¿Qué pasa y cómo se arregla?**
  Respuesta: Dos poses de un plano casi de frente explican las cuatro esquinas casi igual de bien, y el PnP salta de una a otra. Se arregla mirando el marcador inclinado, usando más puntos (varios marcadores) o filtrando la pose en el tiempo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el modelo de distorsión de Brown–Conrady y el de ojo de pez de `cv2.fisheye`, y cuándo conviene el segundo?
   Pista: busca «OpenCV fisheye camera model equidistant».
2. ¿Cómo se calibra una cámara con un patrón de círculos en lugar de un tablero, y qué ventaja tiene sobre las esquinas?
   Pista: busca «circle grid calibration OpenCV findCirclesGrid».
3. ¿Qué es la calibración mano-ojo (*hand-eye calibration*) y por qué la necesita un robot con una cámara?
   Pista: busca «hand-eye calibration robot camera».
4. ¿Qué es el «obturador rodante» (*rolling shutter*) y por qué el modelo estenopeico deja de valer cuando la cámara se mueve rápido?
   Pista: busca «rolling shutter distortion».
5. ¿Qué relación hay entre la distancia focal en milímetros, el tamaño del sensor y el campo de visión de una cámara de teléfono?
   Pista: busca «focal length 35mm equivalent field of view».
6. ¿Por qué se usa el vector de Rodrigues para guardar una rotación y no los nueve números de la matriz?
   Pista: busca «Rodrigues rotation formula axis-angle».

## Para saber más

### Para saber más

- [Camera resectioning (Wikipedia)](https://en.wikipedia.org/wiki/Camera_resectioning) · un resumen de la calibración de cámaras con las referencias del método de Zhang (2000) y de la DLT (transformación lineal directa), en inglés
- [Tutorial de calibración de OpenCV (Python)](https://github.com/opencv/opencv/blob/4.x/doc/py_tutorials/py_calib3d/py_calibration/py_calibration.markdown) · el mismo ejercicio con las funciones de la práctica (texto fuente en GitHub), en inglés
- [Tutorial de detección de marcadores ArUco de OpenCV](https://github.com/opencv/opencv/blob/4.x/doc/tutorials/objdetect/aruco_detection/aruco_detection.markdown) · detectar el marcador y estimar su pose (texto fuente en GitHub), en inglés
- [R. Szeliski, Computer Vision: Algorithms and Applications, 2.ª ed. (2022)](https://szeliski.org/Book/) · el capítulo 2 (formación de la imagen) y el 11 (estructura a partir del movimiento, con la calibración y la pose), gratis en línea, en inglés
- [Hartley y Zisserman, Multiple View Geometry in Computer Vision](https://www.robots.ox.ac.uk/~vgg/hzbook/) · la referencia clásica de la geometría de cámaras (capítulos 6 y 7), en inglés
- [Computación gráfica, capítulo 3: cámaras y proyecciones](https://aaramirez.github.io/computacion-grafica/03-camaras-y-proyecciones.html) · el mismo modelo, visto de quien dibuja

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

---

# Reconstrucción 3D: estructura a partir del movimiento

*Con dos cámaras se mide la profundidad; con muchas fotos tomadas al caminar alrededor de algo, se reconstruye su forma y se averigua dónde estuvo la cámara en cada foto. Este capítulo explica cómo: la estructura a partir del movimiento y su ambigüedad de escala (con todo al doble, las fotos salen iguales), la reconstrucción incremental y el ajuste de haces que acomoda cámaras y puntos a la vez, las nubes de puntos y las mallas, la odometría visual y las representaciones nuevas, NeRF y Gaussian splatting. La mesa del curso en 3D, con 80 puntos y seis cámaras, es el hilo de los dos laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta aquí la app midió con dos cámaras fijas, separadas 60 mm ([capítulo 5](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html)). Ahora la cámara se mueve y la app aprende a **construir un modelo 3D de la mesa** y a saber dónde estuvo en cada foto. Usa la cámara calibrada del [capítulo 4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html), las parejas de puntos del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html) y la mesa del [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html), ahora con relieve: monedas de 2 mm, fichas de 4 mm y taza de 90 mm. Dos aclaraciones de alcance: el mapeo con sensores, los filtros y el cierre de lazo (el SLAM, *simultaneous localization and mapping*, completo) están en [Robótica, cap. 10 «Mapeo y SLAM»](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html), y aquí se ve la parte geométrica.

## Estructura a partir del movimiento: el problema y su ambigüedad de escala

> **Imagínalo así.** Caminas alrededor de una estatua y tomas diez fotos sin anotar dónde estabas. Por cómo se mueven los detalles de una foto a otra puedes reconstruir la forma de la estatua y, de paso, dónde estuviste parado en cada foto. Lo que no puedes saber es de qué tamaño es la estatua: una estatua pequeña vista de cerca da las mismas fotos que una gigante vista de lejos, si tú caminas en proporción.

La **estructura a partir del movimiento** (*structure from motion*, SfM) recibe $N$ fotos de una escena fija y devuelve **dos cosas a la vez**: la posición y la orientación de cada cámara (el movimiento) y la posición 3D de los puntos que se vieron (la estructura). Parte de las parejas de puntos entre fotos y de las ecuaciones del [capítulo 5](https://aaramirez.github.io/vision-por-computador/05-estereo-y-profundidad.html): cada punto visto en dos cámaras queda determinado por la **triangulación**. La diferencia con el estéreo del capítulo 5 es que las posiciones de las cámaras no se conocen: se estiman junto con todo lo demás.

Con una escena casi plana como la mesa, los dos métodos de arranque no se comportan igual: la **matriz esencial** del capítulo 5 estima mal el movimiento cuando todos los puntos están casi en un plano (la solución es casi indeterminada), y una **homografía** entre las dos vistas, del [capítulo 3](https://aaramirez.github.io/vision-por-computador/03-caracteristicas-y-correspondencias.html), lo estima bien. Cuando la escena tiene volumen, la esencial es lo normal.

Hay una ambigüedad que ningún método elimina. Si se multiplica por 2 toda la escena y todas las distancias entre cámaras, **las fotos no cambian**: los rayos, que dependen solo de ángulos, son los mismos. El SfM recupera la escena salvo una **semejanza**: un giro, una traslación y un **factor de escala** (7 números). Por eso las reconstrucciones del curso fijan por convención que la distancia entre las dos primeras cámaras vale 1, y para pasar a milímetros hace falta una medida real: la taza de 72 mm, el tablero de 25 mm, la base del estéreo de 60 mm o un sensor de movimiento.

*Diagrama: **Dos mundos que se ven igual.** Vista desde arriba. A la izquierda, el mundo A: dos cámaras separadas 60 mm miran un punto a 300 mm. A la derecha, el mundo B, todo al doble: cámaras separadas 120 mm y el punto a 600 mm. Los ángulos de los rayos son los mismos, así que los píxeles son los mismos y las fotos son idénticas. Abajo, lo que fija y lo que no fija la reconstrucción con imágenes solamente: se recupera la forma y la posición relativa de las cámaras, salvo un giro, una traslación y un factor de escala (7 números); la reconstrucción de juguete sale con |t| = 1 entre las dos primeras cámaras, y la escala real exige una medida conocida.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-diagrama-1))

La cuenta de las incógnitas ayuda a verlo. Cada cámara tiene 6 (giro y traslación) y cada punto 3, de modo que 6 cámaras y 80 puntos suman $6 \cdot 6 + 80 \cdot 3 = 276$ incógnitas. Cada observación (un punto visto en una cámara) aporta 2 ecuaciones, el $u$ y el $v$. De esas 276, **siete son libres** (el sistema de coordenadas y la escala del conjunto): se pueden fijar a gusto sin cambiar ningún píxel.

### Práctica (en la terminal): Reconstruye una nube de puntos con dos vistas: `cv2.findEssentialMat`, `cv2.recoverPose` y `cv2.triangulatePoints`

Necesitas el entorno de la carpeta `vision` y, para el dibujo, `matplotlib`. El script usa la cámara del curso (`--curso`) con el par sintético de la mesa del capítulo 5 (`estereo.py --mesa`, que guarda `mesa-izq.png` y `mesa-der.png`); con fotos tuyas, usa el `camara.npz` que dejó `calibrar.py` en el capítulo 4 y dos fotos de una escena fija, tomadas moviendo la cámara unos centímetros y con textura.

```
pip install matplotlib
python estereo.py --mesa
```

1. Guarda este script en la carpeta `vision` con el nombre `dos_vistas.py`:

```
"""dos_vistas.py: reconstruye una nube de puntos 3D a partir de dos fotos de la misma escena.

Uso:
    python dos_vistas.py foto1.jpg foto2.jpg                    # con camara.npz (la que dejó calibrar.py)
    python dos_vistas.py mesa-izq.png mesa-der.png --curso      # con la cámara del curso: f = 300, centro (160, 120)
Pasos: ORB y emparejamiento, matriz esencial con RANSAC, recoverPose (R y t), triangulatePoints.
Guarda nube.ply (ábrelo con MeshLab o CloudCompare) y nube.png (tres vistas de la nube).
La escala es arbitraria: la distancia entre las dos cámaras vale 1.
"""
import argparse

import cv2
import numpy as np

ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
ap.add_argument("foto1"); ap.add_argument("foto2")
ap.add_argument("--curso", action="store_true", help="usa la cámara del curso en vez de camara.npz")
a = ap.parse_args()

im1, im2 = cv2.imread(a.foto1), cv2.imread(a.foto2)
if im1 is None or im2 is None:
    raise SystemExit("No se pudieron leer las fotos.")
if a.curso:
    K, dist = np.array([[300, 0, 160], [0, 300, 120], [0, 0, 1]], np.float64), np.zeros(5)
else:
    c = np.load("camara.npz")
    K, dist = c["K"], c["dist"]
g1, g2 = (cv2.cvtColor(i, cv2.COLOR_BGR2GRAY) for i in (im1, im2))

orb = cv2.ORB_create(4000)
k1, d1 = orb.detectAndCompute(g1, None)
k2, d2 = orb.detectAndCompute(g2, None)
pares = cv2.BFMatcher(cv2.NORM_HAMMING).knnMatch(d1, d2, k=2)
buenos = [m for m, n in (p for p in pares if len(p) == 2) if m.distance < 0.75 * n.distance]
p1 = np.float64([k1[m.queryIdx].pt for m in buenos])
p2 = np.float64([k2[m.trainIdx].pt for m in buenos])
print(f"{len(buenos)} emparejamientos")
if len(buenos) < 20:
    raise SystemExit("Hay muy pocos emparejamientos: usa fotos con textura y que se parezcan (con movimiento corto).")

# a coordenadas normalizadas (quita K y la distorsión): así E se estima con la cámara calibrada
n1 = cv2.undistortPoints(p1.reshape(-1, 1, 2), K, dist).reshape(-1, 2)
n2 = cv2.undistortPoints(p2.reshape(-1, 1, 2), K, dist).reshape(-1, 2)
E, mascara = cv2.findEssentialMat(n1, n2, np.eye(3), cv2.RANSAC, 0.999, 1.0 / K[0, 0])   # umbral de 1 px en coordenadas normalizadas
dentro = mascara.ravel() == 1
n1, n2, p1, p2 = n1[dentro], n2[dentro], p1[dentro], p2[dentro]
print(f"{dentro.sum()} coherentes con la matriz esencial")
n_pos, R, t, mp = cv2.recoverPose(E, n1, n2, np.eye(3))               # elige de las cuatro soluciones la que deja los puntos delante
print(f"{n_pos} puntos delante de las dos cámaras (prueba de quiralidad)")
ang = np.degrees(np.arccos(np.clip((np.trace(R) - 1) / 2, -1, 1)))
print(f"giro entre las cámaras: {ang:.1f}°; dirección del traslado (|t| = 1): {np.round(t.ravel(), 3)}")

P1 = np.hstack([np.eye(3), np.zeros((3, 1))])
P2 = np.hstack([R, t])
X = cv2.triangulatePoints(P1, P2, n1.T, n2.T)
X = (X[:3] / X[3]).T
# error de reproyección en píxeles, en la foto 2
proy = cv2.projectPoints(X, cv2.Rodrigues(R)[0], t, K, dist)[0].reshape(-1, 2)
err = np.linalg.norm(proy - p2, axis=1)
buenos_3d = (X[:, 2] > 0) & (err < 3.0)
X, p1, err = X[buenos_3d], p1[buenos_3d], err[buenos_3d]
print(f"{len(X)} puntos 3D; error de reproyección medio {err.mean():.2f} px; profundidad Z de {np.percentile(X[:, 2], 5):.2f} a {np.percentile(X[:, 2], 95):.2f} (en unidades de |t|)")

color = im1[np.clip(p1[:, 1].astype(int), 0, im1.shape[0] - 1), np.clip(p1[:, 0].astype(int), 0, im1.shape[1] - 1)][:, ::-1]
with open("nube.ply", "w") as f:
    f.write(f"ply\nformat ascii 1.0\nelement vertex {len(X)}\nproperty float x\nproperty float y\nproperty float z\n"
            "property uchar red\nproperty uchar green\nproperty uchar blue\nend_header\n")
    for (x, y, z), (r, g, b) in zip(X, color):
        f.write(f"{x:.5f} {y:.5f} {z:.5f} {r} {g} {b}\n")
print("Guardado nube.ply")

try:
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    z = np.clip(X[:, 2], *np.percentile(X[:, 2], [2, 98]))
    fig, ejes = plt.subplots(1, 3, figsize=(12, 4))
    for ax, (i, j, nom) in zip(ejes, [(0, 1, "x - y (de frente)"), (0, 2, "x - Z (desde arriba)"), (2, 1, "Z - y (de lado)")]):
        ax.scatter(X[:, i], X[:, j], c=z, s=4, cmap="turbo"); ax.set_title(nom); ax.set_aspect("equal"); ax.grid(alpha=0.3)
    ejes[0].invert_yaxis(); ejes[2].invert_yaxis()
    fig.tight_layout(); fig.savefig("nube.png", dpi=110)
    print("Guardado nube.png")
except ImportError:
    print("(sin matplotlib no se dibuja nube.png; pip install matplotlib)")
```

2. Ejecútalo con el par de la mesa. El segundo comando es opcional: úsalo solo si tienes `camara.npz` y dos fotos tuyas (sin `--curso`):

```
python dos_vistas.py mesa-izq.png mesa-der.png --curso
# opcional, con fotos tuyas:
python dos_vistas.py foto1.jpg foto2.jpg
```

3. Abre `nube.png` (tres vistas de la nube) y, si tienes MeshLab o CloudCompare (gratuitos), abre `nube.ply` y gírala con el ratón.

**Qué observar:** con el par de la mesa, el script imprime unos 175 emparejamientos, de los que 172 son coherentes con la matriz esencial, giro de 0,0° y una dirección de traslado $(-1; 0; 0)$: las cámaras no se giraron, solo se corrió una a la derecha. Con $\lvert t\rvert = 1$ como unidad, casi todos los puntos salen a $Z \approx 5{,}0$ (el paño: 300 mm de profundidad entre 60 mm de base) y el único punto que cae en la taza sale a 3,5 ($210 / 60$). Es la ambigüedad de escala a la vista: la forma está bien (la taza a 0,7 de la profundidad de la mesa), y los milímetros solo salen si dices que la base vale 60. El error de reproyección medio es de unas centésimas de píxel porque la escena es sintética y sin ruido. Con fotos reales sale más: un error por debajo de 1 px es razonable, y unos pocos puntos fuera de lugar son normales.

## Reconstrucción incremental y ajuste de haces (*bundle adjustment*)

> **Imagínalo así.** Armar un rompecabezas empieza con dos piezas que encajan; después agregas una a una, siempre apoyada en lo ya armado. Si en algún momento una pieza queda un poco torcida, el error se arrastra a las siguientes. La salida es parar de vez en cuando y **ajustar todo el conjunto** para que cada pieza quede lo menos torcida posible.

El método más usado es la **reconstrucción incremental** (*incremental SfM*), de la que son ejemplos Bundler (Snavely y otros, con el proyecto *Photo Tourism*, 2006) y COLMAP (Schönberger y Frahm, 2016). Sus pasos:

1. **Emparejar** las fotos de a dos con características y **RANSAC** (*RANdom SAmple Consensus*, consenso de muestras al azar; capítulo 3), y quedarse con las parejas que cumplen la geometría epipolar.
2. Elegir un **par inicial** con buena separación entre las cámaras (el **paralaje**, *parallax*: sin ella no hay triangulación) y estimar su movimiento con la esencial o la homografía; triangular sus puntos.
3. **Registrar** una foto nueva: con los puntos que ya tienen posición 3D y que la foto ve, resolver **PnP** (*perspective-n-point*, la pose de una cámara a partir de puntos 3D conocidos y sus píxeles) con RANSAC ([capítulo 4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html)) y obtener su pose.
4. **Triangular** los puntos nuevos que la foto nueva y alguna ya registrada comparten.
5. Correr un **ajuste de haces** y descartar los puntos con error de reproyección alto.
6. Repetir desde el 3 hasta que no queden fotos.

*Diagrama: **La reconstrucción incremental.** Seis cajas: emparejar las fotos (características y RANSAC, y el grafo de fotos que se ven entre sí); el par inicial (con buen paralaje, con homografía o esencial, y triangular); registrar una foto nueva (PnP con RANSAC sobre los puntos 3D ya conocidos); triangular lo nuevo; el ajuste de haces, que acomoda cámaras y puntos a la vez y descarta atípicos; y la pregunta de si quedan fotos, que vuelve al paso 3 o termina con una nube dispersa y las cámaras. Abajo, por qué se hace incrementalmente y los resultados del laboratorio con la mesa: con seis vistas, 80 puntos y ruido de 0,5 px, el error baja de 0,74 px y 1,5 mm a 0,60 px y 1,0 mm con el ajuste de haces.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-diagrama-2))

El **ajuste de haces** (*bundle adjustment*; Triggs y otros, 2000) es el paso que lo sostiene todo. Su nombre viene de los «haces de rayos» que unen cada punto con cada cámara que lo ve. Plantea un solo problema de mínimos cuadrados: hallar las cámaras $(R_i, t_i)$ y los puntos $X_j$ que minimizan el **error de reproyección** total,

$$
\min_{R_i,\, t_i,\, X_j}\; \sum_{(i,j)\ \text{observados}} \left\lVert x_{ij} - \pi\!\left(K, R_i, t_i, X_j\right) \right\rVert^2
$$

donde $x_{ij}$ es el píxel donde se vio el punto $j$ en la cámara $i$ y $\pi$ la proyección del capítulo 4. Es el mismo error que minimiza la calibración, ahora con cámaras y puntos como incógnitas. No tiene solución cerrada: se resuelve con **Levenberg-Marquardt** (un método iterativo que en cada paso linealiza el problema, resuelve un sistema de ecuaciones normales y mezcla el paso de Gauss-Newton con el del descenso por gradiente, según qué tan bien funcionó el paso anterior).

Lo que lo hace práctico es que la matriz del problema (el **jacobiano**, *Jacobian*: las derivadas de cada residuo respecto de cada incógnita) es **dispersa**: la fila de cada observación solo toca las seis columnas de su cámara y las tres de su punto, y el resto es cero. Con esa estructura se eliminan primero los puntos (el **complemento de Schur**, *Schur complement*) y queda un sistema del tamaño de las cámaras, con lo que se resuelven reconstrucciones de miles de fotos y millones de puntos. Los programas estándar son Ceres Solver, g2o y GTSAM (bibliotecas abiertas de optimización), y COLMAP lleva el suyo.

*Diagrama: **El problema del ajuste de haces.** A la izquierda, un grafo con cuatro cámaras (C1 a C4) y seis puntos (X1 a X6) unidos por las observaciones: cada línea es un punto visto por una cámara. A la derecha, la forma de la matriz jacobiana: una fila por observación y solo dos bloques con valores en cada una, el de su cámara (6 columnas) y el de su punto (3 columnas); el resto son ceros. Abajo, la fórmula del error de reproyección y los números del laboratorio 2: 5 cámaras y 40 puntos son 150 incógnitas y 200 observaciones (400 ecuaciones), y el error baja de unos 20 px a 0,4 en 4 iteraciones.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-diagrama-3))

> **Laboratorio interactivo: Una reconstrucción de juguete: varias vistas de la mesa, las cámaras estimadas y la nube de puntos que aparece**
>
> Seis cámaras de f = 300 orbitan la mesa en 3D a 420 mm y 55° de elevación; los 80 puntos son el borde, la base y el café de la taza, 14 puntos de su pared (a 30 y 60 mm de alto), el borde de monedas y fichas y 6 del paño. La reconstrucción no ve la verdad: la compara al final, tras alinearla con una semejanza. Con las seis vistas, σ = 0,5 px y el arranque con homografía, se registran las 6 cámaras y los 80 puntos: el error de reproyección es de 0,74 px, el error 3D de 1,54 mm y la posición de las cámaras queda a 4,4 mm. Marca «Ajuste de haces»: 276 incógnitas, 479 observaciones, 9 iteraciones, y el error baja a 0,60 px, 1,02 mm y 2,0 mm. La escala sale con |t| = 1 y el laboratorio la fija con el diámetro de la taza (72 mm, de los puntos 0 y 6 del borde): s = 364,2 contra 364,2 de la escala óptima (0,0 % de diferencia; sin el ajuste, 367,1 contra 363,1). Baja a 2 vistas: se reconstruye igual, pero con menos precisión de las cámaras. Cambia el arranque a «matriz esencial»: el resultado cambia con la semilla y con el ruido (sube σ a 2 px y pulsa «Otro ruido»), y el laboratorio avisa cuando el par inicial sale mal. La pared de la taza le da algo de relieve a la escena; sin ella, con todos los puntos casi en el plano de la mesa, la matriz esencial degenera. Arrastra la nube para girarla.
>
> Escena: la mesa del curso en 3D, con 80 puntos (borde, base y café de la taza de 90 mm, el borde de monedas y fichas, 14 puntos de la pared de la taza, a 30 y a 60 mm, y 6 del paño). Las seis cámaras, con f = 300 px, orbitan a 420 mm de la mesa, a 55° de elevación y acimutes de −50° a 50°; se usan en el orden −50°, 50°, −10°, 10°, −30°, 30°. Los puntos se ven sin oclusiones y con ruido normal. La reconstrucción no ve la verdad: la compara al final. Como la escala es ambigua, la nube se alinea con la verdad con una semejanza (escala, giro y traslación) solo para dibujarla y medir el error.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-lab-1

> **Laboratorio interactivo: Ajuste de haces en vivo: mira cómo baja el error de reproyección y se acomodan cámaras y puntos**
>
> Se parte de la verdad torcida: cada cámara gira unos 3° y se corre unos 25 mm, y cada punto se mueve unos 15 mm. Con 5 cámaras, 40 puntos, σ = 0,5 px y la partida por omisión, el error de reproyección es de 20,5 px; pulsa «Un paso» o «Ejecutar» y baja a 1,8, a 0,41 y se detiene en 0,41 px (con σ = 0,5, el error mínimo posible es de ese orden). Mira a la derecha cómo las cruces de la estimación van cayendo sobre los puntos observados. El error 3D queda en 1,1 mm tras alinear con la verdad. Con σ = 0 llega casi a cero (0,00 px y 0,00 mm): sin ruido, hay solución exacta. Sube «Qué tan mala es la partida» a 3: parte de unos 62 px y llega al mismo mínimo en unas 5 iteraciones; no es mágico, y con partidas aún peores el método puede atascarse en un mínimo local. Con 3 cámaras y 20 puntos (78 incógnitas contra 120 ecuaciones) el ajuste es más holgado y queda un error de 1,2 mm.
>
> Se parte de la verdad torcida: cada cámara gira y se corre, y cada punto se mueve, con la magnitud que fije el control. Cada iteración de Levenberg-Marquardt ajusta a la vez 6 incógnitas por cámara (giro y posición) y 3 por punto. Si hay observaciones con σ = 0, el error llega casi a cero; con ruido, se detiene cerca de σ, porque el ruido ya no se puede explicar con ningún acomodo. El ajuste no fija la posición, el giro ni la escala del conjunto (siete grados de libertad): por eso el error 3D se mide tras alinear con la verdad.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-lab-2

## Nubes de puntos, mallas y reconstrucción densa

> **Imagínalo así.** El SfM clava unas cuantas tachuelas en el espacio, una por cada detalle que se pudo emparejar. Con eso se ve la forma general, pero no la superficie: es como ver un animal por sus lunares. Para tener el cuerpo hace falta mirar píxel por píxel, ya con las cámaras conocidas, y después unir los puntos con una piel.

La salida del SfM es una **nube de puntos dispersa** (*sparse point cloud*): unos miles de puntos 3D, solo donde hubo características. Para obtener una superficie completa se sigue con el **estéreo de varias vistas** (*multi-view stereo*, MVS), que con las cámaras ya conocidas calcula una profundidad para casi cada píxel: es el estéreo del capítulo 5, hecho con muchas fotos y con restricciones entre ellas (PMVS, *patch-based multi-view stereo*, de Furukawa y Ponce, 2010, y el MVS de COLMAP, con *PatchMatch*, una técnica que propone profundidades al azar para cada pequeño parche y deja que los vecinos se las corrijan unos a otros). El resultado es una **nube densa** con millones de puntos.

Después, si se quiere una superficie, se pasa de puntos a **malla** (*mesh*): triángulos que unen los puntos, que son lo que entienden los motores gráficos y los programas de impresión 3D. La reconstrucción de superficie de Poisson (Kazhdan y otros, 2006) es la más usada: ajusta una superficie suave a los puntos y a sus normales. La malla se **texturiza** con los colores de las fotos. Las nubes se guardan en formatos como PLY (*polygon file format*), y se ven en programas gratuitos como MeshLab y CloudCompare.

La reconstrucción densa falla donde fallaba el estéreo: superficies lisas, brillantes o transparentes; y la malla, donde los datos son pocos o ruidosos: pelo, vegetación, vidrio. Es la razón del interés por las representaciones de los apartados siguientes, que reproducen las fotos sin pasar por una superficie.

## Odometría visual

> **Imagínalo así.** Si caminas por un pasillo con los ojos abiertos y sin mapa, puedes decir cuánto avanzaste comparando lo que ves ahora con lo que veías hace un instante. Lo haces paso a paso, y los errores de cada paso se suman: al volver al punto de partida, tu cuenta no coincide con la realidad.

La **odometría visual** (*visual odometry*; Nistér, Naroditsky y Bergen, 2004) usa la misma geometría para algo más pequeño: estimar cuánto se movió la cámara entre un cuadro y el siguiente. Cada par de cuadros da un movimiento relativo $\Delta T_k$ (con parejas de puntos y la matriz esencial, o con PnP si ya hay puntos 3D), y la pose actual es el producto de todos: $T_k = T_{k-1}\,\Delta T_k$. No guarda un mapa completo ni corrige hacia atrás, y por eso es rápida.

Su problema es la **deriva** (*drift*): el pequeño error de cada paso se acumula, y tras un recorrido la trayectoria estimada se separa de la verdadera. Con una sola cámara también deriva la **escala**, porque cada movimiento entre cuadros sale con $\lvert t\rvert = 1$ arbitrario. Se frena con una ventana de ajuste de haces sobre los últimos cuadros, con otro sensor (la unidad de medición inercial, *inertial measurement unit*, IMU, de un teléfono) o con un par estéreo, que da la escala. La corrección grande, que es reconocer que se volvió a un lugar ya visto y arreglar toda la trayectoria, es el **cierre de lazo**, y con el mapa conforman el **SLAM**, que se trata en [Robótica, cap. 10 «Mapeo y SLAM»](https://aaramirez.github.io/robotica/10-mapeo-y-slam.html).

*Diagrama: **Odometría visual y deriva.** Una cámara recorre un circuito cerrado (la línea punteada es la trayectoria verdadera) y en cada cuadro se estima su movimiento relativo y se compone con lo anterior: la trayectoria estimada (en azul) no vuelve al punto de salida, y queda un hueco, la deriva. A la derecha, tres recuadros: cada paso es T_k = T_(k−1) · ΔT_k; los errores se suman con la distancia recorrida y, con una cámara, también la escala; y cómo se frena (ajuste de haces sobre una ventana, otro sensor o el cierre de lazo del SLAM).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-diagrama-5))

## Representaciones nuevas: campos de radiancia neuronales (NeRF) y *Gaussian splatting*

> **Imagínalo así.** Una maqueta de una ciudad guarda cada edificio. Una película de la ciudad guarda lo que se ve desde un recorrido. Si tuvieras una película hecha de tantas tomas que pudieras «cambiar de recorrido» y verla desde cualquier esquina, sin tener la maqueta, tendrías lo que buscan estas técnicas: reproducir lo que se vería desde un punto de vista nuevo, no una superficie.

Dos técnicas recientes cambian el objetivo: en vez de una nube o una malla, aprenden una representación de la escena con la que se **dibuja** una foto desde un punto de vista nuevo (la **síntesis de vistas nuevas**, *novel view synthesis*). Las dos necesitan las poses de las cámaras, que casi siempre salen de un SfM como COLMAP.

Un **campo de radiancia neuronal** (*neural radiance field*, **NeRF**; Mildenhall y otros, 2020) guarda la escena como una **red neuronal** pequeña (un perceptrón multicapa, *multilayer perceptron*, MLP) que recibe una posición $(x, y, z)$ y una dirección de mirada y devuelve el color y la **densidad** (qué tanta materia hay allí). Para dibujar un píxel se lanza el rayo de la cámara, se toma la red en muchos puntos del rayo y se integran color y densidad con el **render volumétrico** (*volume rendering*); la red se entrena para que lo dibujado coincida con las fotos reales (un problema de optimización, como el ajuste de haces, con los pesos de la red como incógnitas). Entrenarla y dibujar con ella eran lentos en el artículo original, y desde entonces muchas variantes los aceleraron.

El ***Gaussian splatting*** en tres dimensiones (**3DGS**; Kerbl y otros, SIGGRAPH 2023) guarda la escena como millones de **gaussianas 3D** (nubes difusas con forma de elipsoide), cada una con posición, forma, color y opacidad. Parte de la nube dispersa del SfM, y para dibujar proyecta las gaussianas sobre la imagen y las mezcla en orden de profundidad: es **rasterizado** (el de [Computación gráfica](https://aaramirez.github.io/computacion-grafica/04-rasterizado.html)), no lanzado de rayos, y por eso dibuja en tiempo real. El costo es memoria: millones de gaussianas.

*Diagrama: **Cuatro maneras de guardar lo reconstruido.** Cuatro columnas: la nube de puntos (puntos 3D con color, sin superficie; sale de SfM o de MVS); la malla (triángulos, una superficie, que entienden los motores gráficos; mala con pelo, vidrio y brillos); NeRF, de 2020 (una red que da color y densidad por punto y dirección, y se dibuja con rayos; vistas nuevas muy realistas, y la versión original es lenta); y Gaussian splatting, de 2023 (millones de gaussianas 3D que se proyectan y se suman; parte de la nube de SfM, dibuja en tiempo real y ocupa mucha memoria). Abajo, la nota de que el SfM entrega las cámaras y una nube dispersa que son el punto de partida de las otras tres.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html#06-diagrama-4))

Hay que tener claro lo que son y lo que no. NeRF y 3DGS reproducen **cómo se ve** una escena, y no garantizan una geometría que se pueda medir: una malla extraída de ellos suele ser peor que la del MVS clásico. A cambio, tratan bien lo que a las mallas se les da mal: reflejos, transparencias, pelo. El tema se mueve rápido; lo que aquí está fijo son las poses de cámara y el error de reproyección que el capítulo ya conoce.

> **En la práctica.** **Dónde vive esto hoy.** La fotogrametría (reconstruir objetos y terrenos a partir de fotos) usa SfM y MVS, y es herramienta cotidiana de topografía, arqueología y efectos visuales; COLMAP es un programa abierto y gratuito que lo hace en una computadora de escritorio. El ajuste de haces está dentro de la realidad aumentada de los teléfonos y de los sistemas de navegación de robots y drones. NeRF y Gaussian splatting se usan para capturar escenas reales (una habitación, un producto) y verlas desde cualquier punto.

## La idea clave

El SfM recupera **a la vez** las cámaras y los puntos de una escena a partir de las parejas de puntos entre fotos, pero solo **salvo una semejanza**: la escala no sale de las imágenes. Se hace de manera incremental (par inicial, PnP, triangulación) y se afina con el **ajuste de haces**: acomodar **a la vez cámaras y puntos para que todo lo observado se reproyecte donde se vio**, con un problema de mínimos cuadrados disperso que se resuelve rápido. Sobre las cámaras y la nube resultantes se construyen las mallas, la reconstrucción densa, y las representaciones que dibujan vistas nuevas, NeRF y Gaussian splatting.

## Pruébate

### Pruébate

- **¿Por qué dos reconstrucciones, una al doble de la otra, no se distinguen con las fotos solas?**
  Respuesta: Porque los píxeles dependen de los ángulos de los rayos, y al multiplicar todas las distancias por 2 los ángulos no cambian. La escala solo sale de una medida real (el diámetro de la taza, el tablero, la base de un estéreo).
- **¿Cuántas incógnitas tiene el ajuste de haces con 6 cámaras y 80 puntos, y cuántas ecuaciones aporta cada observación?**
  Respuesta: $6 \cdot 6 + 80 \cdot 3 = 276$ incógnitas; cada observación (un punto visto en una cámara) aporta 2 ecuaciones, el $u$ y el $v$.
- **¿Por qué la matriz del ajuste de haces es dispersa y por qué eso importa?**
  Respuesta: Cada observación depende solo de su cámara (6 columnas) y su punto (3), y el resto es cero. Con esa estructura se eliminan los puntos y queda un sistema del tamaño de las cámaras, lo que permite miles de fotos.
- **Con la mesa casi plana, ¿qué arranque conviene, la esencial o la homografía, y por qué?**
  Respuesta: La homografía. Cuando todos los puntos están casi en un plano, la esencial queda casi indeterminada y puede dar un movimiento equivocado (el laboratorio le agrega la pared de la taza para que tenga relieve), mientras que la homografía de un plano está bien determinada.
- **¿Qué cambia entre el SfM incremental y la odometría visual?**
  Respuesta: La odometría visual solo encadena movimientos entre cuadros y no corrige hacia atrás, y su error crece con la distancia (deriva); el SfM guarda todos los puntos y ajusta todo el conjunto a la vez.
- **¿En qué se parecen y en qué se diferencian NeRF y Gaussian splatting?**
  Respuesta: Los dos aprenden la escena de las fotos y las poses y dibujan vistas nuevas. NeRF usa una red y lanza rayos (en su versión original, lento); 3DGS guarda millones de gaussianas y las rasteriza, lo que permite tiempo real, a cambio de más memoria.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo aproxima Gauss-Newton la hessiana del error de reproyección con el jacobiano, y qué término descarta?
   Pista: busca «Gauss-Newton approximation Hessian J^T J bundle adjustment».
2. ¿Qué son las funciones de pérdida robustas (Huber, Cauchy) y por qué se usan en el ajuste de haces?
   Pista: busca «robust loss function Huber bundle adjustment outliers».
3. ¿Qué es el SfM global frente al incremental y qué ventajas tiene?
   Pista: busca «global structure from motion vs incremental».
4. ¿Qué es la reconstrucción de superficie de Poisson?
   Pista: busca «Poisson surface reconstruction Kazhdan».
5. ¿Qué es el render volumétrico de un NeRF y qué papel tiene la codificación posicional?
   Pista: busca «NeRF volume rendering positional encoding».
6. ¿Qué es la fusión visual-inercial (*visual-inertial odometry*) y por qué fija la escala?
   Pista: busca «visual inertial odometry metric scale IMU».

## Para saber más

### Para saber más

- [COLMAP](https://colmap.github.io/) · el SfM y MVS abierto que se usa como referencia, con documentación y ejemplos, en inglés
- [Hartley y Zisserman, Multiple View Geometry in Computer Vision](https://www.robots.ox.ac.uk/~vgg/hzbook/) · el capítulo 18 (métodos de N vistas) trata la reconstrucción con varias vistas, y el apéndice 6, el ajuste de haces, en inglés
- [Ceres Solver: el ajuste de haces como tutorial](https://ceres-solver.org/nnls_tutorial.html) · un problema real de mínimos cuadrados, con el ejemplo del ajuste de haces, en inglés
- [Photo Tourism](https://phototour.cs.washington.edu/) · el proyecto que mostró el SfM con fotos de turistas, en inglés
- [NeRF: Representing Scenes as Neural Radiance Fields](https://www.matthewtancik.com/nerf) · la página del proyecto, con el artículo y videos, en inglés
- [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) · la página del proyecto, en inglés
- [R. Szeliski, Computer Vision: Algorithms and Applications, 2.ª ed. (2022)](https://szeliski.org/Book/) · los capítulos 11 (estructura a partir del movimiento y SLAM), 13 (reconstrucción 3D) y 14 (renderizado basado en imágenes, con NeRF), gratis en línea, en inglés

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

---

# Detección de objetos

*El capítulo 7 separó los objetos de la mesa píxel por píxel. Pero para contar, seguir y decidir, la app del curso casi nunca necesita la forma exacta: le basta una caja alrededor de cada objeto, con su nombre y con cuánta seguridad tiene el sistema. Eso es detectar. Este capítulo recorre la idea en el orden en que la historia la fue refinando: probar una ventana en cada posición, mirar la imagen con una red en una o dos etapas, y, en todos los casos, el mismo problema final de quedarse con una caja por objeto y medir con honestidad cuántos aciertos y cuántas falsas hay. Al final, el detector clásico de los laboratorios y un detector real de 2,6 millones de parámetros se miran con la misma vara.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Clasificar, localizar y detectar

> **Imagínalo así.** Un portero de discoteca con una lista. Clasificar es decir «esta persona está en la lista». Localizar es señalarla con el dedo entre la multitud. Detectar es recorrer toda la fila, señalar a cada una de las personas de la lista y decir su nombre, con una cara de «estoy casi seguro» o de «no estoy tan seguro». Y no repetir: si dos porteros señalan a la misma persona, solo cuenta uno.

Hay tres preguntas distintas que se le hacen a una imagen, y cada una pide una salida diferente. **Clasificar** (*image classification*) responde una sola cosa para toda la imagen: «hay monedas, fichas y una taza». **Localizar** (*localization*) agrega dónde está un único objeto: una caja y una clase. **Detectar** (*object detection*) hace lo anterior para todos los objetos a la vez, sin saber de antemano cuántos hay: devuelve una lista de **cajas delimitadoras** (*bounding boxes*), cada una con su **clase** (*class label*) y una **confianza** (*confidence score*), un número entre 0 y 1 que mide cuán seguro está el detector.

*Diagrama: **Tres preguntas sobre la misma mesa.** A la izquierda, clasificar: una etiqueta para toda la imagen, sin posición ni cantidad. En el centro, localizar: una caja y una clase para un solo objeto, la taza. A la derecha, detectar: una caja con su clase y su confianza por cada uno de los diez objetos.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-1))

La salida de un detector es difícil de manejar para una red neuronal por una razón simple: la lista no tiene un tamaño fijo. Una imagen puede tener cero objetos o doscientos. Toda la historia de este capítulo es la historia de cómo se resolvió eso: o se prueba una cantidad enorme de cajas candidatas y se descartan casi todas, o se obliga a la red a producir un número fijo de cajas y se aprende a dejar muchas «vacías».

Detectar no es segmentar. El capítulo [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html) dio una máscara por objeto, píxel por píxel; aquí solo se da una caja. A cambio de ser menos precisa, una caja es mucho más barata de calcular y de anotar, y alcanza para contar, para seguir un objeto de un cuadro al siguiente (capítulo [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html)) y para decirle a una persona qué hay en una escena. Para casi todas las aplicaciones de la vida real, una caja alcanza.

## Antes de las redes: ventanas deslizantes, Viola-Jones (2001) y HOG

> **Imagínalo así.** Buscar una palabra en una página con una lupa. La pasas por todos los renglones, de izquierda a derecha y de arriba abajo, y en cada lugar te preguntas si lo que ves ahí es la palabra. Si la palabra puede tener letras grandes o chicas, repites con una lupa más grande y otra más chica.

La primera solución a la detección es exactamente esa. Una **ventana deslizante** (*sliding window*) es una caja de tamaño fijo que se recorre por toda la imagen, de a unos pocos píxeles. En cada posición, se recorta lo que cae adentro y un **clasificador** responde si es un objeto o no. Como el objeto puede tener cualquier tamaño, se repite con ventanas de varios tamaños (o, equivalentemente, con la imagen a varias escalas). En la mesa del curso, con 14 tamaños de ventana y un paso de 2 px, son unas 190.000 posiciones por imagen: por eso el clasificador de cada ventana tiene que ser muy barato.

La idea que lo hizo posible en tiempo real fue de **Viola y Jones** (2001), pensada para detectar caras. Combinaron tres cosas:

- Una **imagen integral** (*integral image*): una tabla en la que cada casilla guarda la suma de todos los píxeles que quedan arriba y a la izquierda. Con ella, la suma de los píxeles de *cualquier* rectángulo se calcula con cuatro lecturas, sin importar su tamaño (figura abajo).
- **Rasgos de Haar** (*Haar-like features*): diferencias entre la suma de un rectángulo claro y otro oscuro, como «los ojos son más oscuros que las mejillas». Con la imagen integral, cada rasgo cuesta unas pocas lecturas.
- Una **cascada** (*cascade*) de clasificadores, cada vez más exigentes, que descarta rápido las ventanas obviamente vacías (casi todas) y gasta tiempo solo en las pocas que se parecen a una cara. La selección de los rasgos útiles entre decenas de miles la hizo **AdaBoost** (*adaptive boosting*), un método que combina muchos clasificadores débiles, cada uno apenas mejor que el azar, y le da más peso en cada ronda a los ejemplos que los anteriores fallaron.

*Diagrama: **Ventanas deslizantes y la imagen integral.** A la izquierda, tres tamaños de ventana recorren la mesa. A la derecha, una imagen de 4 × 4 y su imagen integral de 5 × 5: la suma del cuadro central de 2 × 2 sale de cuatro casillas, D − B − C + A = 12 − 3 − 4 + 1 = 6, y esas cuatro lecturas cuestan lo mismo para un rectángulo chico que para uno de la imagen entera.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-2))

El detector de caras de Viola y Jones corría a unos 15 cuadros por segundo con el equipo de 2001, y fue de los primeros en llegar a las cámaras compactas. Otra receta clásica es **HOG** (*histograms of oriented gradients*, Dalal y Triggs, 2005), pensada para personas a pie: la ventana de 64 × 128 px se divide en celdas de 8 × 8 px, en cada una se cuenta cuántos bordes apuntan en cada una de 9 direcciones (los gradientes del capítulo [2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html)), y los 3.780 números resultantes van a un clasificador lineal, una **máquina de vectores de soporte** (*support vector machine*, SVM), que traza la frontera más ancha posible entre las dos clases. Los dos son detectores de **rasgos diseñados a mano**: alguien decidió qué medir. Las redes cambiaron eso.

El laboratorio de este capítulo usa la misma estructura, con una medida mucho más sencilla, para que todo quede a la vista en el navegador. Una ventana puntúa más alto cuando está llena de «algo distinto del fondo» y rodeada de fondo; la clase sale del color medio de lo que contiene; todo se mide con una imagen integral. Para ver lo que sucede después de puntuar, que es lo difícil de verdad, es suficiente.

> **Laboratorio interactivo: Un detector sobre la mesa: mueve el umbral de confianza y el de la supresión de no máximos y mira las cajas**
>
> Este detector no es una red neuronal: puntúa unas 190.000 ventanas de la mesa y te deja decidir cuáles conservar. Empieza con la mesa fija y los valores iniciales: 10 cajas verdes (aciertos), ninguna naranja (falsa). Baja la confianza a 0,3: aparecen 20 cajas falsas, sombras y mitades de monedas. Sube el IoU de la supresión a 0,7 y luego a 0,9: cada objeto se cubre de cajas casi iguales, las ventanas vecinas. Desactiva la supresión y quedan unas 1.150 cajas. Sube la confianza a 0,75: se pierden M4 y M5 (las cajas punteadas), que se tocan. Mira el histograma: las cajas buenas puntúan alto, pero hay una cola larga de puntajes medios, y el umbral que elijas decide cuántas pasan. Después pasa al video y a tu cámara.
>
> Este detector no es una red neuronal: es el equivalente clásico del curso (ventanas deslizantes medidas con una imagen integral, la estructura de Viola-Jones) y no aprende nada; el detector preentrenado real va en la práctica de este capítulo. Con los valores iniciales, la mesa fija da 10 aciertos y ninguna caja falsa. Baja la confianza a 0,3: aparecen 20 falsas, sombras y mitades de monedas. Sube la supresión a 0,7: cada objeto recibe una pila de cajas casi iguales (83 falsas); a 0,9, 815. Desactiva la supresión y quedan unas 1.150. Súbele la confianza a 0,75: M4 y M5, que se tocan y puntúan menos, se pierden. Pasa al video para ver el detector con las fichas en movimiento.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-lab-1

## Detectores de dos etapas: la familia R-CNN

> **Imagínalo así.** Un revisor de fotos en una agencia. Primero, un asistente rápido marca en la foto unos dos mil recuadros donde «podría haber algo». Después, un especialista examina cada recuadro y dice qué es. Dos etapas: proponer y clasificar. El especialista es muy bueno pero lento, y si hay que mirar dos mil recuadros por foto, la cola no se acaba.

Cuando las redes convolucionales empezaron a ganar los concursos de clasificación (2012), la pregunta fue cómo usarlas para detectar. **R-CNN** (*regions with CNN features*, Girshick y otros, 2014) fue la primera respuesta de éxito: un algoritmo clásico, la **búsqueda selectiva** (*selective search*), propone unas 2.000 regiones que *podrían* contener algo; cada región se recorta, se deforma a un tamaño fijo y se pasa por una red convolucional; un clasificador dice qué es y una regresión corrige la caja. Mejoró en más de 30 % relativo el mejor resultado de entonces en PASCAL VOC (53,3 % de mAP). El precio era la velocidad: 2.000 pasadas completas de la red por imagen, unos 47 segundos con VGG16 (una red convolucional de 16 capas) en una GPU (la tarjeta gráfica).

**Fast R-CNN** (2015) tuvo la idea obvia: pasar la imagen *entera* por la red una sola vez y recortar las regiones sobre los rasgos que la red ya calculó, con una operación llamada **RoI pooling** (*region of interest pooling*). Entrenó 9 veces más rápido y probó 213 veces más rápido, con más precisión. Pero seguía pidiendo las propuestas de un algoritmo externo, que pasó a ser el cuello de botella. **Faster R-CNN** (2015) lo reemplazó por una **red de propuestas de regiones** (*region proposal network*, RPN) que comparte los rasgos con el detector y aprende dónde mirar: unas 5 imágenes por segundo en una GPU, con todos los pasos incluidos.

*Diagrama: **De R-CNN a Faster R-CNN.** R-CNN pasa cada una de unas 2.000 regiones por una red completa. Fast R-CNN pasa la imagen una sola vez y recorta los rasgos de cada región con RoI pooling. Faster R-CNN aprende también las propuestas con una red que comparte los rasgos. Los tres proponen primero y clasifican después.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-3))

Hoy la familia sigue viva, sobre todo porque es la base de la segmentación por instancias: Mask R-CNN, del capítulo [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html), es un Faster R-CNN con una rama más. Su fuerte es la precisión; su límite, la velocidad.

## Detectores de una etapa: YOLO y las cajas ancla

> **Imagínalo así.** Un cartero que ve la calle una sola vez desde el camión y, en cada casa, anota si hay alguien en la puerta, dónde se para y qué lleva. No hay una primera pasada para «buscar candidatos» y una segunda para mirarlos: todo sale de una sola mirada, y por eso es rápido.

**YOLO** (*you only look once*, Redmon y otros, 2016) planteó la detección como un problema de regresión directa. La imagen se divide en una **cuadrícula** de S × S celdas; la celda en la que cae el centro de un objeto es la responsable de detectarlo. Cada celda predice, en una sola pasada de la red, varias cajas con una confianza cada una y las probabilidades de cada clase. La primera versión corría a 45 imágenes por segundo, y su variante pequeña a 155. **SSD** (*single shot multibox detector*, Liu y otros, 2016) siguió la idea con cajas en varias escalas de la red, para que las capas finas se ocupen de los objetos chicos y las gruesas de los grandes.

Una dificultad es que los objetos tienen formas muy distintas: una persona de pie es alta y angosta; un auto, bajo y ancho. Muchos detectores de una etapa resuelven esto con **cajas ancla** (*anchor boxes*): formas de referencia (por ejemplo, un cuadrado, un rectángulo ancho y uno alto) y la red solo predice cuánto hay que estirar y mover cada ancla para que encaje con el objeto. Es más fácil corregir una forma casi correcta que inventar una desde cero. Las versiones recientes, como YOLO11 (la versión de 2024 de Ultralytics), ya no usan anclas: predicen directamente la distancia del centro de la celda a cada lado de la caja.

*Diagrama: **Una sola pasada: YOLO y DETR.** A la izquierda, YOLO: una cuadrícula en la que la celda que contiene el centro de la ficha azul predice sus cajas, medidas respecto de tres cajas ancla. A la derecha, DETR (*detection transformer*): un Transformer recibe 100 consultas de objeto y cada una devuelve una caja y una clase, o «nada». Los dos son de una etapa; DETR, además, no necesita supresión de no máximos.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-4))

Hoy un detector de una etapa se consigue ya entrenado, en tamaños que van de «corre en un celular» a «necesita una GPU». El más pequeño de la familia YOLO11, `yolo11n`, tiene 2,6 millones de parámetros y un peso de 5,4 MB, y alcanza 39,5 de mAP en COCO (la métrica de la última sección de este capítulo), según sus autores. Está entrenado con las 80 clases de COCO, entre ellas persona, auto, taza o pelota: las clases que el detector «conoce» son las de su entrenamiento, y no otras. En la práctica de más abajo lo vas a ver con la mesa del curso.

## Detectores con atención: DETR

Una de las partes menos elegantes de los detectores anteriores es que producen *muchas* cajas por objeto y hay que podarlas después. **DETR** (*detection transformer*, Carion y otros, 2020) lo evita planteando la detección como la predicción de un **conjunto**: un Transformer recibe una cantidad fija de **consultas de objeto** (*object queries*, 100 en el artículo) y cada una devuelve una caja con su clase, o una clase especial «nada». Durante el entrenamiento, un **emparejamiento húngaro** (*Hungarian matching*) asigna cada objeto real a *una sola* consulta, y las demás se entrenan para decir «nada». Como el entrenamiento ya impide predecir dos veces el mismo objeto, no hace falta la supresión de no máximos ni las anclas. En COCO, DETR igualó a un Faster R-CNN del mismo tamaño (42 de AP, la medida de acierto que se define en la próxima sección), con un diseño más simple y a cambio de entrenar mucho más tiempo. Qué es un Transformer y cómo funciona la atención se explica en el curso de Modelos de IA (inteligencia artificial); para este capítulo basta con saber que «atención» significa que cada parte de la imagen puede consultar a todas las demás.

## Supresión de no máximos, IoU y mAP

Todos los detectores terminan con el mismo problema: varias cajas casi iguales sobre el mismo objeto. La solución es la **supresión de no máximos** (*non-maximum suppression*, NMS), y depende de medir cuánto se solapan dos cajas. Esa medida es el **IoU** (*intersection over union*, el mismo del capítulo [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html), pero ahora entre cajas): el área de la intersección dividida por el área de la unión. Vale 1 si las cajas son idénticas y 0 si no se tocan.

La NMS es un algoritmo voraz. Ordena las cajas de una clase por confianza, toma la mejor y la conserva, descarta todas las que la solapan por encima de un **umbral de IoU**, y repite con la mejor de las que quedan. El umbral es una decisión con dos riesgos. Si es muy bajo, dos objetos *distintos* que se tocan, como M4 y M5 en la mesa, pueden ser tomados por duplicados y se pierde uno. Si es muy alto, sobreviven cajas repetidas sobre el mismo objeto.

*Diagrama: **IoU y supresión de no máximos.** A la izquierda, dos cajas sobre una moneda: la intersección es 9.000 y la unión 24.800, así que el IoU es 0,36. A la derecha, la supresión de no máximos con umbral 0,5 sobre cuatro cajas: se conserva la mejor de cada moneda y se descartan sus casi duplicados.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-5))

Hay un segundo umbral, que no es de la NMS: el de **confianza**. Las cajas por debajo se descartan antes. Subirlo da menos falsas y más objetos perdidos; bajarlo, lo contrario. Para contar ese compromiso hay dos números:

- La **precisión** (*precision*): de las cajas que el detector entregó, qué fracción acertó.
- La **exhaustividad** (*recall*): de los objetos que de verdad había, qué fracción encontró.

Una caja cuenta como **acierto** (*true positive*) si tiene la clase correcta y su IoU con una caja de verdad supera un umbral, por convención 0,5, y cada objeto de verdad se puede emparejar con una sola caja. Las demás cajas son **falsas** (*false positives*), y los objetos que nadie encontró son **perdidos** (*false negatives*). Al bajar el umbral de confianza, la exhaustividad sube y la precisión tiende a bajar. Si se ordenan todas las detecciones por confianza y se calcula la precisión y la exhaustividad acumuladas después de cada una, sale una curva: la **curva de precisión contra exhaustividad** (*precision-recall curve*). Un detector bueno mantiene la precisión alta hasta que la exhaustividad es alta. El **AP** (*average precision*) es el área bajo esa curva, tras reemplazar la precisión de cada punto por el máximo de los que están a su derecha; se calcula por clase. El **mAP** (*mean average precision*) es el promedio del AP de las clases. El concurso PASCAL VOC usaba un IoU de 0,5; **COCO** (un conjunto con 80 clases y más de 200.000 imágenes anotadas) promedia además sobre diez umbrales de IoU, de 0,5 a 0,95, lo que castiga las cajas que no ajustan bien.

*Diagrama: **De la lista ordenada a la curva y al AP.** A la izquierda, diez detecciones ordenadas por puntaje con su resultado y la precisión y exhaustividad acumuladas; hay 8 objetos de verdad, así que quedó uno perdido. A la derecha, la curva con esos diez puntos y el área sombreada, el AP, que aquí vale 0,76.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-diagrama-6))

> **Laboratorio interactivo: Precisión, exhaustividad y la curva que da el AP**
>
> El mismo detector del laboratorio anterior, ahora medido de verdad sobre la mesa y sobre 15 cuadros del video (134 objetos). A la izquierda, la curva; a la derecha, las detecciones ordenadas por puntaje, con acierto o falsa. Con los valores iniciales, el AP es 0,985 y el promedio sobre IoU de 0,5 a 0,95, el mAP de COCO, 0,849. Sube el IoU mínimo a 0,9: el AP cae a 0,625, porque las cajas del detector son un poco más grandes o chicas que los objetos. Sube la supresión a 0,8: aparecen duplicados con puntaje alto, que son los que más lastiman la precisión, y el AP baja a 0,80. Mueve el umbral de confianza y mira el punto de operación, la fila resaltada de la tabla, recorrer la curva. Elige solo las fichas o solo la taza: el AP de cada clase es distinto, y el mAP es el promedio.
>
> Es el mismo detector clásico del laboratorio anterior, medido de verdad. En el video, con IoU 0,5 y supresión de 0,40, el AP es 0,985: la mesa es fácil. Sube el IoU mínimo a 0,9 y baja a 0,625: las cajas son un poco más grandes o más chicas que los objetos, y a 0,9 casi la mitad no encaja. Sube la supresión a 0,8 y el AP baja a 0,80: quedan duplicados con puntaje alto, que son los que más dañan la curva. Bájala a 0,1 y baja a 0,97: se pierden algunas monedas que se tocan, como M4 y M5, y las fichas que se cruzan. El mAP de COCO promedia el AP sobre IoU de 0,5 a 0,95 y por eso castiga la precisión de la caja: aquí 0,849 en el video.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html#08-lab-2

Un detector real se evalúa exactamente así, solo que con miles de imágenes y decenas de clases. Los números de un artículo (el mAP de COCO) y los de un laboratorio no son comparables entre sí: dependen de los datos y de la métrica. Lo que sí se puede comparar es el mismo detector con dos umbrales, o dos detectores con los mismos datos.

### Práctica (en la terminal): Un detector real, YOLO11 nano, sobre la mesa del curso

Usas el entorno de la carpeta `vision` del capítulo 1 y el `mesa.py` que ya tienes. Instalas `ultralytics`, la biblioteca que trae el detector. Aviso honesto: arrastra PyTorch, y el entorno pasa a ocupar más de 1 GB en disco (con la versión para CPU, *central processing unit*, el procesador del equipo; en Linux, si no tienes una GPU de NVIDIA, instala antes la versión para CPU con la primera línea de abajo). Ultralytics se distribuye con la licencia AGPL-3.0 (*Affero General Public License*), que es de código abierto pero exige publicar el código de cualquier servicio que la use; para una práctica personal no hay problema, para un producto hay que leer la licencia. El modelo `yolo11n.pt` (5,4 MB) se descarga la primera vez que lo pides. Nada de tu imagen sale de tu equipo.

1. En la carpeta `vision`, con el entorno activado, instala el paquete y genera la mesa:

```
# Windows (PowerShell)
cd $HOME\vision
.venv\Scripts\Activate.ps1
pip install ultralytics
python mesa.py

# macOS
cd ~/vision
source .venv/bin/activate
pip install ultralytics
python mesa.py

# Linux (sin GPU de NVIDIA: primero torch para CPU)
cd ~/vision
source .venv/bin/activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics
python mesa.py
```

2. Guarda esto como `detectar.py`:

```
"""detectar.py: un detector preentrenado (YOLO11 nano, de Ultralytics) sobre una imagen (capítulo 8).

Uso:  python detectar.py [imagen] [confianza] [iou_nms]
"""
import sys

import cv2
from ultralytics import YOLO

imagen = sys.argv[1] if len(sys.argv) > 1 else "mesa.png"
conf = float(sys.argv[2]) if len(sys.argv) > 2 else 0.25
iou_nms = float(sys.argv[3]) if len(sys.argv) > 3 else 0.7

modelo = YOLO("yolo11n.pt")          # la primera vez descarga el modelo (unos 5 MB)
resultado = modelo(imagen, conf=conf, iou=iou_nms, verbose=False)[0]

print(f"{imagen}: {len(resultado.boxes)} cajas con confianza >= {conf} y NMS con IoU {iou_nms}")
for caja in resultado.boxes:
    x1, y1, x2, y2 = caja.xyxy[0].tolist()
    print(f"  {modelo.names[int(caja.cls)]:12s} {float(caja.conf):.2f}  ({x1:.0f}, {y1:.0f}) - ({x2:.0f}, {y2:.0f})")

cv2.imwrite("detectado.png", resultado.plot())   # la imagen con las cajas dibujadas
print("Guardado detectado.png")
```

3. Ejecútalo con los valores iniciales y luego bajando la confianza. Abre `detectado.png` cada vez:

```
# Windows, macOS y Linux
python detectar.py mesa.png 0.25
python detectar.py mesa.png 0.5
python detectar.py mesa.png 0.01
python detectar.py mesa.png 0.25 0.3
```

4. Repite con una foto tuya, sin personas, de objetos de tu casa. Cambia el nombre del archivo y mira qué clases nombra el modelo.

**Qué observar:** con ultralytics 8.4.233, `yolo11n.pt` y una confianza de 0,25 salen 9 cajas, todas de la clase `sports ball` (pelota), con puntajes de 0,79 a 0,31: el modelo toma las monedas y las fichas por pelotas, porque *no tiene una clase «moneda» ni «ficha»*: solo conoce las 80 de COCO. Encontró nueve de los diez objetos; falta la taza. Con 0,5 quedan 6 cajas (se pierden las que puntúan 0,39, 0,38 y 0,31) y con 0,01 aparece una décima caja sobre la taza, que el modelo llama `stop sign` (señal de alto) con 0,02: la taza vista desde arriba no se parece a una taza de COCO. Cambiar el IoU de la supresión de 0,7 a 0,3, o a 0,95, no cambia nada aquí, porque ningún par de cajas se solapa lo suficiente: ni siquiera las de M4 y M5, que se tocan. Moraleja: un detector sabe lo que vio en el entrenamiento, y para que reconozca monedas hay que entrenarlo con monedas.

### Práctica (en la terminal): Tu cámara (o el video de la mesa) con el detector en vivo

Sigues en la carpeta `vision`, con `ultralytics` instalado. Este script lee tu cámara, un archivo de video o la carpeta de cuadros que genera `mesa.py --video`, y muestra el detector cuadro a cuadro con el número de cajas y el tiempo por cuadro. La cámara solo se abre cuando ejecutas el script, y ningún cuadro sale de tu equipo.

1. Genera los cuadros del video de la mesa (una carpeta `video` con 150 imágenes):

```
# Windows (PowerShell)
cd $HOME\vision
.venv\Scripts\Activate.ps1
python mesa.py --video

# macOS y Linux
cd ~/vision
source .venv/bin/activate
python mesa.py --video
```

2. Guarda este script como `detectar_video.py`:

```
"""detectar_video.py: YOLO11 nano sobre la cámara, un video o la carpeta de cuadros de mesa.py (capítulo 8).

Uso:  python detectar_video.py [fuente] [confianza]
      fuente: 0 (la cámara), un archivo de video o una carpeta de imágenes (por ejemplo video, de mesa.py --video).
Se cierra con la tecla q. Ningún cuadro sale de tu equipo.
"""
import sys
import time
from pathlib import Path

import cv2
from ultralytics import YOLO

fuente = sys.argv[1] if len(sys.argv) > 1 else "0"
conf = float(sys.argv[2]) if len(sys.argv) > 2 else 0.25
modelo = YOLO("yolo11n.pt")

def cuadros(fuente):
    if Path(fuente).is_dir():                     # carpeta de imágenes, en orden
        for ruta in sorted(Path(fuente).glob("*.png")):
            yield cv2.imread(str(ruta))
        return
    cap = cv2.VideoCapture(int(fuente) if fuente.isdigit() else fuente)
    while True:
        ok, cuadro = cap.read()
        if not ok:
            break
        yield cuadro
    cap.release()

n, t0 = 0, time.time()
for cuadro in cuadros(fuente):
    t1 = time.time()
    r = modelo(cuadro, conf=conf, verbose=False)[0]
    salida = r.plot()
    ms = (time.time() - t1) * 1000
    cv2.putText(salida, f"{len(r.boxes)} cajas, {ms:.0f} ms", (8, 20), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 255), 2)
    cv2.imshow("detectar_video (q para salir)", salida)
    n += 1
    if cv2.waitKey(1) & 0xFF == ord("q"):
        break
cv2.destroyAllWindows()
print(f"{n} cuadros en {time.time() - t0:.1f} s: {n / max(time.time() - t0, 1e-9):.1f} cuadros por segundo")
```

3. Ejecútalo primero sobre el video de la mesa y después sobre tu cámara (se cierra con la tecla `q`):

```
# Windows, macOS y Linux
python detectar_video.py video 0.25
python detectar_video.py 0 0.4
```

**Qué observar:** sobre los 150 cuadros del video de la mesa, en una CPU de escritorio el script procesó unos 9 cuadros por segundo, cerca de 110 ms por cuadro con el dibujo incluido. En tu equipo el número será otro, pero el orden de magnitud (decenas de milisegundos) es el de un detector pequeño sin GPU. Con la cámara, mira qué objetos de tu escritorio reconoce bien (una taza, un teléfono, una persona) y cuáles confunde, y si la confianza cae cuando cambias la luz o lo giras. Si la cámara no abre, revisa que otra aplicación no la esté usando y los permisos del sistema para tu terminal.

> **En la práctica.** **Dónde vive esto hoy.** Los detectores de una etapa corren en los celulares, en las cámaras de seguridad con procesamiento en el equipo y en los autos, para contar personas, leer patentes, revisar productos en una línea de producción o avisar de un obstáculo. Los de dos etapas se usan cuando la precisión importa más que la velocidad, y como base de la segmentación. En todos los casos, el detector es solo una pieza: antes hay una cámara y un preproceso, y después hay un seguimiento y una regla de negocio (capítulos [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html) y [11](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html)).

## Ajustar un detector a objetos propios

Un detector preentrenado conoce las clases de su entrenamiento. Para que reconozca tus objetos (un tipo de pieza, un producto, una herramienta) hay que **ajustarlo** (*fine-tuning*): partir de los pesos preentrenados, que ya saben ver bordes, texturas y formas, y seguir entrenando con tus propias imágenes. Esto se llama **transferencia de aprendizaje** (*transfer learning*) y se explica a fondo en el curso de Aprendizaje profundo. El flujo es siempre el mismo, y lo que cambia es el tamaño del trabajo:

1. **Juntar imágenes** del lugar donde va a funcionar: con la luz, el ángulo y los fondos reales. Unas pocas decenas de imágenes por clase bastan para una primera prueba; unos cientos para algo útil.
2. **Anotarlas**: dibujar una caja y una clase por objeto, con una herramienta de anotación. Es la parte más lenta, y la calidad de las cajas fija el techo del resultado.
3. **Separar** una parte de las imágenes (por ejemplo, el 20 %) que el modelo no verá al entrenar, para medir el AP con datos nuevos.
4. **Entrenar** unos minutos u horas, según el tamaño del modelo y del equipo, y **medir** con la curva de este capítulo.
5. **Mirar los errores** y volver al paso 1 con imágenes de los casos en que falla.

Casi siempre el cuello de botella no es el modelo sino los datos: un detector entrenado con imágenes de un solo fondo falla con otro. Ese punto vuelve en el capítulo [11](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html).

## La idea clave

**Detectar es proponer muchas cajas, puntuarlas y quedarse con las mejores sin repetir objetos.** Las ventanas deslizantes lo hacen por fuerza bruta, con la imagen integral para que sea barato; la familia R-CNN propone regiones y las clasifica; YOLO y SSD predicen todo en una sola pasada; DETR predice un conjunto fijo de objetos y evita la supresión. En todos los casos quedan dos umbrales que el usuario mueve: la **confianza** (qué tan seguro) y el **IoU de la supresión de no máximos** (cuánto solape es «el mismo objeto»), y se evalúa con la curva de precisión contra exhaustividad, cuya área es el AP.

## Pruébate

### Pruébate

- **¿Por qué hace falta la supresión de no máximos si el detector ya puntúa cada caja?**
  Respuesta: Porque muchas ventanas o celdas vecinas ven el mismo objeto y todas lo puntúan alto: salen varias cajas casi iguales sobre una moneda. La supresión conserva la de mayor puntaje y descarta las que la solapan demasiado.
- **Dos cajas de 100 × 100 px se solapan en un cuadrado de 50 × 50. ¿Cuánto vale el IoU?**
  Respuesta: La intersección es 2.500; la unión es 10.000 + 10.000 − 2.500 = 17.500. El IoU es 2.500 / 17.500 = 0,14.
- **Subes el umbral de confianza de 0,5 a 0,9. ¿Qué pasa con la precisión y con la exhaustividad?**
  Respuesta: La precisión suele subir (quedan solo las cajas más seguras, con menos falsas) y la exhaustividad baja (se pierden los objetos que el detector puntuaba más bajo).
- **¿Por qué la imagen integral hace posible probar miles de ventanas?**
  Respuesta: Porque la suma de los píxeles de cualquier rectángulo se calcula con cuatro lecturas de la tabla, sin importar el tamaño: el costo por ventana es constante.
- **¿En qué se diferencia R-CNN de Fast R-CNN?**
  Respuesta: R-CNN pasa cada región propuesta por la red completa (unas 2.000 pasadas por imagen); Fast R-CNN pasa la imagen una sola vez y recorta los rasgos de cada región con RoI pooling, y por eso es unas 200 veces más rápido al probar.
- **El detector YOLO11 llamó `sports ball` a las monedas de la mesa. ¿Por qué?**
  Respuesta: Porque se entrenó con las 80 clases de COCO y ninguna es «moneda»: el modelo nombra lo más parecido que conoce. Para reconocer monedas hay que ajustarlo con imágenes de monedas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué problemas traían las anclas (formas y tamaños que hay que ajustar a mano para cada conjunto de datos) y cómo decide un detector sin anclas qué celdas deben predecir cada objeto?
   Pista: busca «FCOS anchor-free» y «label assignment object detection».
2. ¿Qué es la **pérdida focal** (*focal loss*) de RetinaNet y qué problema de los detectores de una etapa resuelve?
   Pista: busca «focal loss dense object detection RetinaNet».
3. ¿Cómo detectan objetos pequeños los detectores modernos, y qué es una **pirámide de rasgos** (FPN)?
   Pista: busca «feature pyramid network small objects».
4. ¿Qué es **Soft-NMS** y qué problema de la supresión de no máximos resuelve cuando dos objetos se tocan, como M4 y M5?
   Pista: busca «Soft-NMS improving object detection».
5. ¿Qué miden el AP de objetos pequeños, medianos y grandes que reporta COCO, y por qué un detector con buen mAP puede fallar con los pequeños?
   Pista: busca «COCO AP small medium large».
6. ¿Qué es la **detección de vocabulario abierto** (por ejemplo, con un modelo que recibe texto) y cómo evita tener que reentrenar para cada clase nueva?
   Pista: busca «open-vocabulary object detection OWL-ViT».

## Para saber más

### Para saber más

- [Rich feature hierarchies for accurate object detection and semantic segmentation](https://arxiv.org/abs/1311.2524) · el artículo de R-CNN, de Girshick y otros (2014; en arXiv desde 2013), en inglés, y [Fast R-CNN](https://arxiv.org/abs/1504.08083) y [Faster R-CNN](https://arxiv.org/abs/1506.01497), sus continuaciones (2015)
- [You Only Look Once: Unified, Real-Time Object Detection](https://arxiv.org/abs/1506.02640) · el artículo de YOLO, de Redmon y otros (2016; en arXiv desde 2015), en inglés, y [SSD: Single Shot MultiBox Detector](https://arxiv.org/abs/1512.02325), de Liu y otros (2016)
- [End-to-End Object Detection with Transformers](https://arxiv.org/abs/2005.12872) · el artículo de DETR, de Carion y otros (2020), en inglés
- [YOLO11, en la documentación de Ultralytics](https://docs.ultralytics.com/models/yolo11/) · los tamaños de modelo, sus cifras de COCO y cómo usarlos, en inglés
- [COCO: Common Objects in Context](https://cocodataset.org/) · el conjunto de datos y las métricas con que se mide casi todo detector, en inglés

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

---

# La app completa: rendimiento, evaluación y uso responsable

*Diez capítulos después, la app del curso tiene todas sus piezas: lee un cuadro, lo prepara, encuentra los objetos, les da una identidad y cuenta cuántos cruzan una línea. Este capítulo la cierra y le hace las preguntas que separan una demostración de un sistema que se puede usar: cuánto tarda cada etapa y qué se hace cuando tarda demasiado, qué pasa cuando la luz, el fondo o la cámara cambian, de qué maneras falla y cómo se la puede engañar, y, sobre todo, cuándo no se debe instalar. Las dos primeras mitades son técnicas y se miden en los laboratorios; la última no se contesta con código, y por eso es la más importante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html.

El material de Computación está en proceso de curado: puede tener errores.

## La tubería completa: captura, preproceso, detección, seguimiento y conteo

> **Imagínalo así.** Una línea de montaje con cinco puestos. El primero recibe la pieza (el cuadro de la cámara), el segundo la limpia y la acomoda, el tercero la reconoce, el cuarto le pone un número de serie y el quinto la anota en el registro. Si un puesto se atrasa, se atrasa toda la línea; si un puesto se equivoca, el siguiente trabaja con el error.

Una **tubería** (*pipeline*) es una cadena de etapas en la que la salida de cada una es la entrada de la siguiente. La app del curso tiene cinco, y cada una es un capítulo:

1. **Captura**: se lee un cuadro de la cámara o del video (capítulos [1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html) y [4](https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html)).
2. **Preproceso**: se suaviza el ruido o se reduce el tamaño (capítulo [2](https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html)).
3. **Detección**: se encuentran los objetos y se entrega una lista de cajas con su clase y su confianza (capítulos [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html) y [8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)).
4. **Seguimiento**: se le da una identidad a cada caja y se la mantiene de un cuadro al siguiente, con un filtro de Kalman y la asociación húngara (capítulo [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html)).
5. **Conteo**: se cuentan las identidades que cruzan una línea en cada sentido (capítulos [9](https://aaramirez.github.io/vision-por-computador/09-flujo-optico.html) y [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html)).

*Diagrama: **La tubería de la app.** Cinco etapas, cada una con lo que entrega y el capítulo donde se explicó: captura, preproceso, detección, seguimiento y conteo. En el laboratorio, un cuadro tarda unos 17 ms, casi todo en la detección, frente a un presupuesto de 67 ms a 15 cuadros por segundo. La luz, el fondo y el ruido entran por la captura y se amplifican en la detección.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-diagrama-1))

Lo que cambia respecto de los capítulos anteriores es que ahora las etapas **dependen unas de otras**. Si el detector pierde una caja en tres cuadros seguidos, el seguimiento pierde la identidad y el conteo se salta un cruce. Si el seguimiento se confunde entre dos objetos que se cruzan, el conteo se duplica. Un error chico en una etapa temprana puede ser un error grande en el resultado final, y por eso la tubería se mide **entera**, de punta a punta, y no etapa por etapa.

El laboratorio de abajo es la app terminada, con una diferencia: cada etapa tiene un interruptor, y cada etapa mide su tiempo. Usa el mismo detector clásico del capítulo 8 y las piezas del capítulo 10. Con los valores iniciales cuenta bien (2 hacia la derecha y 1 hacia la izquierda en el video de muestra); lo interesante es ver qué se rompe cuando apagas o aceleras algo.

> **Laboratorio interactivo: La app terminada: activa y desactiva cada etapa y mira el conteo, los cuadros por segundo y el tiempo de cada etapa**
>
> La tubería completa sobre el video de muestra, o sobre tu cámara si pulsas el botón (ningún cuadro sale de tu equipo). Empieza con los valores iniciales y pulsa «Correr los 150 cuadros de golpe»: el conteo final es 2 hacia la derecha y 1 hacia la izquierda, y casi todo el tiempo, unos 17 ms por cuadro, es la detección. Pasa a media resolución: baja a unos 5,6 ms y el conteo sigue bien. Detecta solo cada 3 cuadros: unos 5 ms, y el filtro de Kalman predice entre una detección y la siguiente. Con cada 4 cuadros el conteo ya se pierde (0 y 0), y con 5 o 6 también: la ficha avanza unos 13 px entre detecciones, dos tercios de su tamaño, y la asociación por IoU (*intersection over union*, el solape entre dos cajas que se midió en el [capítulo 8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)) deja de funcionar (el mínimo es 0,3). El conteo no depende del reloj: «Correr los 150 cuadros de golpe» usa siempre los mismos cuadros, así que da lo mismo en cualquier equipo, y solo cambian los milisegundos. Apaga el seguimiento y mira qué se puede decir sin identidades. Los tiempos dependen de tu equipo; las proporciones, no.
>
> Es la app del curso con todas sus etapas: preproceso, detección con el detector clásico del capítulo 8, seguimiento con Kalman y asignación húngara (las piezas del capítulo 10) y conteo de cruces. Con los valores iniciales, el video completo da 2 hacia la derecha y 1 hacia la izquierda, que es lo correcto, y en el equipo donde se probó cada cuadro tarda unos 17 ms, de los cuales 17 son la detección: el seguimiento y el conteo cuestan menos de 0,2 ms. Pasa a media resolución: baja a unos 5,6 ms y el conteo sigue bien. Detecta cada 3 cuadros: unos 5 ms, y el conteo sigue bien porque el filtro de Kalman predice entre detecciones. Con cada 4 cuadros la ficha avanza unos 13 px entre detecciones, dos tercios de su tamaño, la asociación por IoU falla y el conteo se pierde (0 y 0); con 5 y 6, igual. El conteo no depende del reloj, solo los milisegundos. Suavizar suma unos 5 ms y no mejora nada en este video. Apaga el seguimiento: sin identidades solo puedes decir cuántos objetos hay a cada lado ahora, no cuántos cruzaron. Los tiempos dependen de tu equipo; las proporciones, no. Para ver cuánto baja la precisión con otra luz y otro fondo, usa el laboratorio siguiente.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-lab-1

La misma app, escrita con las piezas reales de los capítulos 8 y 10, es la práctica de abajo. Usa el detector YOLO11 en lugar del clásico, y las pistas y la asociación húngara de `seguir.py`.

### Práctica (en la terminal): La app completa en un solo script: YOLO11, Kalman, método húngaro y conteo, sobre el video de la mesa o tu cámara

Necesitas la carpeta `vision` con el entorno activado, el video generado (`python mesa.py --video`, [capítulo 1](https://aaramirez.github.io/vision-por-computador/01-imagenes-como-datos.html)), `ultralytics` instalado ([capítulo 8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)) y el `seguir.py` del [capítulo 10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html) en la misma carpeta, que trae sus pistas y su asociación (usa SciPy, que instalas en el primer paso). Este script las importa en lugar de copiarlas. Mide cuánto tarda cada etapa, pero solo cuatro de las cinco: no incluye el preproceso, porque YOLO11 ya redimensiona y normaliza la imagen por dentro. La cámara solo se abre si la pides, y ningún cuadro sale de tu equipo.

1. Instala SciPy, que usa `seguir.py` (si ya lo hiciste en el capítulo 10, sáltate este paso):

```
# Windows, macOS y Linux
pip install scipy
```

2. Guarda este script como `app.py`:

```
"""app.py: la app completa del curso (capítulo 11).

Tubería: captura -> detección (YOLO11 nano, capítulo 8) -> seguimiento (Kalman + método húngaro, capítulo 10) -> conteo.
Mide cuánto tarda cada etapa y cuántos cuadros por segundo da el conjunto.

Uso:  python app.py [fuente] [confianza] [--cada N] [--sin-ventana]
      fuente: video (la carpeta de cuadros de mesa.py --video), 0 (tu cámara) o un archivo de video.
      --cada N: detecta solo cada N cuadros; en los demás, el filtro de Kalman predice.
      Con la tecla q se cierra la ventana.
Necesita seguir.py del capítulo 10 en la misma carpeta (se importan sus pistas y su asociación).
"""
import argparse
import time
from pathlib import Path

import cv2
from ultralytics import YOLO

from seguir import MAX_EDAD, Pista, asociar

ap = argparse.ArgumentParser(description="La app completa del curso")
ap.add_argument("fuente", nargs="?", default="video", help="video (carpeta de mesa.py --video), 0 (cámara) o un archivo")
ap.add_argument("confianza", nargs="?", type=float, default=0.15)
ap.add_argument("--cada", type=int, default=1, help="detectar solo cada N cuadros")
ap.add_argument("--sin-ventana", action="store_true", help="no abrir la ventana (para correr sin pantalla)")
op = ap.parse_args()
fuente, conf, cada, ventana = op.fuente, op.confianza, op.cada, not op.sin_ventana
modelo = YOLO("yolo11n.pt")

def cuadros(fuente):
    if Path(fuente).is_dir():
        for ruta in sorted(Path(fuente).glob("*.png")):
            yield cv2.imread(str(ruta))
        return
    cap = cv2.VideoCapture(int(fuente) if fuente.isdigit() else fuente)
    while True:
        ok, cuadro = cap.read()
        if not ok:
            break
        yield cuadro
    cap.release()

def detectar(cuadro):
    """Etapa de detección: cajas (x, y, w, h) con confianza >= conf; se ignoran las que tocan el borde."""
    alto, ancho = cuadro.shape[:2]
    cajas = []
    for c in modelo(cuadro, conf=conf, verbose=False)[0].boxes:
        x1, y1, x2, y2 = c.xyxy[0].tolist()
        if x1 <= 0 or y1 <= 0 or x2 >= ancho - 1 or y2 >= alto - 1:
            continue
        cajas.append((x1, y1, x2 - x1, y2 - y1))
    return cajas

pistas, cruces = [], {"derecha": 0, "izquierda": 0}
tiempo = {"captura": 0.0, "detección": 0.0, "seguimiento": 0.0, "conteo": 0.0}
n, t_inicio, linea_x = 0, time.time(), None
iterador = cuadros(fuente)
while True:
    t = time.time()
    cuadro = next(iterador, None)                                    # 1) captura
    if cuadro is None:
        break
    tiempo["captura"] += time.time() - t
    if linea_x is None:
        linea_x = cuadro.shape[1] // 2                               # la línea vertical, en el centro
    t = time.time()
    cajas = detectar(cuadro) if n % cada == 0 else None              # 2) detección (cada N cuadros)
    tiempo["detección"] += time.time() - t

    t = time.time()                                                  # 3) seguimiento
    for p in pistas:
        p.predecir()
        if cajas is None:
            p.sin_ver -= 1                                           # sin detección no hay evidencia de que se perdió
    if cajas is not None:
        parejas = asociar(pistas, cajas)
        usadas = {j for _, j in parejas}
        for i, j in parejas:
            pistas[i].actualizar(cajas[j])
        pistas += [Pista(c) for j, c in enumerate(cajas) if j not in usadas]
        pistas = [p for p in pistas if p.sin_ver <= (MAX_EDAD if p.confirmada else 0)]
    tiempo["seguimiento"] += time.time() - t

    t = time.time()                                                  # 4) conteo de cruces
    for p in pistas:
        if not p.confirmada:
            continue
        dist = p.centro[0] - linea_x
        lado = 1 if dist >= 2 else -1 if dist <= -2 else 0           # histéresis de 2 px
        if lado and p.lado and lado != p.lado:
            cruces["derecha" if lado > 0 else "izquierda"] += 1
        if lado:
            p.lado = lado
    tiempo["conteo"] += time.time() - t
    n += 1

    if ventana:
        vista = cuadro.copy()
        cv2.line(vista, (linea_x, 0), (linea_x, vista.shape[0] - 1), (0, 220, 255), 1)
        for p in pistas:
            x, y, w, h = p.caja
            cv2.rectangle(vista, (int(x), int(y)), (int(x + w), int(y + h)), (255, 160, 0) if p.confirmada else (150, 150, 150), 1)
            if p.confirmada:
                cv2.putText(vista, f"#{p.id}", (int(x), int(y) - 3), cv2.FONT_HERSHEY_SIMPLEX, 0.4, (255, 255, 255), 1)
        cv2.putText(vista, f"derecha {cruces['derecha']}  izquierda {cruces['izquierda']}", (5, 14), cv2.FONT_HERSHEY_SIMPLEX, 0.45, (0, 255, 255), 1)
        cv2.imshow("app (q para salir)", cv2.resize(vista, None, fx=2, fy=2, interpolation=cv2.INTER_NEAREST))
        if cv2.waitKey(1) & 0xFF == ord("q"):
            break

total = time.time() - t_inicio
cv2.destroyAllWindows()
print(f"{n} cuadros en {total:.1f} s ({n / total:.1f} cuadros por segundo); detección cada {cada} cuadro(s)")
for etapa, s in tiempo.items():
    print(f"  {etapa:12s} {1000 * s / n:6.1f} ms por cuadro")
print(f"Cruzaron la línea x = {linea_x}: {cruces['derecha']} hacia la derecha, {cruces['izquierda']} hacia la izquierda")
```

3. Ejecútalo con el video de la mesa y con distintos valores. Cada ejecución imprime el tiempo por etapa y el conteo. Con `--sin-ventana` corre sin abrir ninguna ventana:

```
# Windows, macOS y Linux
python app.py video
python app.py video 0.25
python app.py video --cada 3
python app.py video --cada 6
python app.py 0
```

4. Con la última línea usas tu cámara. La línea de conteo queda en el centro de la imagen; atraviésala con un objeto de tu escritorio y mira el conteo. Los parámetros del seguimiento de `seguir.py` están en píxeles del video de la mesa (320 × 240): con una cámara de 640 × 480 los objetos se mueven más píxeles por cuadro, y quizá debas subir `SIGMA_ACEL`.

**Qué observar:** con ultralytics 8.4.233 y los valores iniciales (confianza 0,15) el video da **2 hacia la derecha y 1 hacia la izquierda**, con la detección como casi todo el tiempo (en el equipo de prueba, unos 117 ms de unos 120 por cuadro, 8 cuadros por segundo; el seguimiento cuesta cerca de 1 ms y el conteo nada). Con `--cada 3` el conteo no cambia y el tiempo medio baja a unos 46 ms de detección por cuadro, unos 20 cuadros por segundo. Con `--cada 6` el conteo se pierde (0 y 0), como en el laboratorio, donde ya se pierde desde `cada 4`. Con confianza 0,25 el conteo baja a 1 y 1: una de las fichas que van a la derecha puntúa por debajo de ese umbral cuando está en movimiento y su pista nunca se confirma. Es la misma lección del capítulo 8: el umbral es una decisión, y se escoge con datos del lugar.

## Correr en el dispositivo: WebGPU, cuantización y modelos pequeños

> **Imagínalo así.** Mudarse de una casa grande a un departamento. Hay que decidir qué te llevas (un modelo más pequeño), si guardas las cosas en cajas más compactas (cuantizar) y si usas los muebles que ya trae el departamento (la tarjeta gráfica del equipo). Lo que no cabe se queda atrás.

Correr un modelo en el propio equipo, en lugar de mandar la imagen a un servidor, tiene tres ventajas: la **privacidad** (la imagen no sale de ahí, y eso lo cambia todo cuando hay personas), la **latencia** (*latency*: el tiempo entre que llega la imagen y sale la respuesta, sin ir y volver por la red) y el **costo** (no hay que pagar por cada imagen procesada). Tiene también un precio: el equipo tiene memoria y potencia limitadas, y el modelo hay que adelgazarlo.

Hay cuatro palancas, de la más barata a la más cara en esfuerzo:

1. **Hacer menos trabajo**: detectar solo cada N cuadros y dejar que el filtro de Kalman prediga el resto, o reducir la imagen a la mitad. Es lo que muestran los laboratorios, y no cuesta entrenar nada.
2. **Usar un modelo más pequeño**: la familia YOLO11 tiene un modelo «nano» de 2,6 millones de parámetros (5,4 MB) y otros mucho más grandes; el pequeño es menos preciso pero corre en un celular.
3. **Cuantizar** el modelo (más abajo).
4. **Usar la tarjeta gráfica** del equipo. Una GPU (*graphics processing unit*) hace miles de cuentas a la vez, y las redes son justamente eso: miles de multiplicaciones iguales.

*Diagrama: **Cuánto tarda la tubería según lo que se cambie.** Arriba, el detector clásico del laboratorio: 17,3 ms con todo, 5,6 con media resolución, 5,0 detectando cada 3 cuadros y 19,2 con suavizado; los cuatro cuentan 2 → y 1 ←. Abajo, YOLO11 nano en una CPU (*central processing unit*, el procesador central) de escritorio: 117 ms por cuadro (unos 8 cuadros por segundo) y 46 ms detectando cada 3 (unos 20), con el mismo conteo. La línea roja es el presupuesto de 67 ms de 15 cuadros por segundo.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-diagrama-2))

La **cuantización** (*quantization*) consiste en guardar los parámetros del modelo con menos bits. Un parámetro entrenado suele ser un número de 32 bits (4 bytes, *float32*); pasarlo a 16 bits (2 bytes) o a un entero de 8 bits (1 byte) reduce el tamaño del modelo y, en equipos con hardware para enteros, acelera la cuenta. El archivo de YOLO11 nano pesa 5,4 MB, que cuadra con 2,6 millones de parámetros a 2 bytes cada uno (5,2 MB); en 8 bits serían unos 2,6 MB. A cambio de menos tamaño, cada peso se redondea: un peso de 0,37 se guarda como un entero y se recupera como 0,3717. El error por peso es pequeño y casi siempre no se nota, pero hay que comprobarlo: se mide el AP del capítulo 8 antes y después de cuantizar, con datos propios. El esquema de enteros de 8 bits para correr redes en celulares es el de Jacob y otros (2017), en la sección de lecturas.

*Diagrama: **Cuantizar.** Un modelo de 2,6 millones de parámetros ocupa unos 10,5 MB en float32, 5,2 MB en float16 y 2,6 MB en enteros de 8 bits. Para pasar un peso a entero se elige una escala (0,8 / 127 = 0,0063): el peso 0,37 se guarda como 59 y se recupera como 0,3717, con un error de 0,0017.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-diagrama-3))

En el navegador, la pieza que faltaba era la tarjeta gráfica. **WebGPU** es la interfaz que permite a una página web usar la GPU del equipo para cálculo general, y no solo para dibujar. Chrome y Edge la incluyeron en mayo de 2023 (versión 113), Firefox en julio de 2025 (versión 141, primero en Windows) y Safari en septiembre de 2025 (versión 26). Sobre ella hay bibliotecas que corren modelos ya entrenados en el navegador, de modo que una app puede detectar objetos con la cámara del lector sin servidor y sin enviar nada: **ONNX Runtime Web** ejecuta modelos en ONNX (*Open Neural Network Exchange*), un formato abierto para intercambiar redes entre bibliotecas; **TensorFlow.js** es la biblioteca de Google para entrenar y correr redes en JavaScript; **MediaPipe** es el conjunto de soluciones ya hechas de Google (manos, caras, objetos) que también corre en la página; y **Transformers.js** lleva al navegador los modelos de la biblioteca Transformers de Hugging Face. Cómo se programa la GPU por dentro (WebGPU y CUDA) se explica en el curso de [Computación paralela](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html), y servir modelos en producción, con servidores, colas y balanceo de carga, en el de [IA en producción](https://aaramirez.github.io/mlops/05-servir-modelos.html).

## Evaluar con datos propios: luz, ángulo y fondos que no vio el modelo

> **Imagínalo así.** Un alumno que saca 10 en el examen que ensayó en clase y se hunde con otro examen de la misma materia. El primero mide cuánto memorizó; el segundo, cuánto aprendió. Un detector se evalúa con el segundo: con imágenes que no vio, del lugar donde va a trabajar.

El capítulo 8 midió el detector con la métrica correcta (precisión, exhaustividad, AP) pero con datos fáciles: la misma mesa, la misma luz, el mismo fondo con los que se calibró. Un sistema que va a funcionar en otro lugar necesita otra pregunta: **¿cuánto baja la precisión cuando cambian las condiciones?** Los cambios típicos son la **luz** (más o menos intensa, con sombras, de día o de noche), el **fondo** (cuando se parece al objeto, el detector no distingue), el **ángulo** y la distancia de la cámara, y el **ruido** del sensor. En visión por computador esto se llama **cambio de dominio** (*domain shift*): el sistema se entrenó o se calibró en un dominio y se usa en otro.

Los datos del lugar son lo único que sirve para medirlo. El flujo es el mismo del final del capítulo 8: juntar imágenes del lugar real (en distintos momentos del día), anotarlas, **separar** un conjunto de prueba que nunca se use para ajustar nada, y calcular precisión, exhaustividad y AP **por condición**: de día y de noche, con la cámara limpia y con el vidrio empañado. Un solo número promedio esconde la condición en que el sistema falla justo cuando importa.

El laboratorio siguiente lo hace con el detector de la app. Cambia la luz, el fondo y el ruido del video y mira el AP con 8 cuadros. Con la luz de siempre, el AP del paño es 1,0; con luz 0,2 es 0,51, y sobre madera clara 0,00. Recalibrar el umbral de color con datos del lugar recupera mucho de lo perdido en el paño, pero no es gratis: en la madera con mucha luz, la calibración nueva empeora el resultado.

> **Laboratorio interactivo: Cambia la luz y el fondo de un video de prueba y mira cuánto baja la precisión del detector**
>
> El detector de la app sobre el video de muestra con la luz, el fondo y el ruido que elijas. A la izquierda, un cuadro con las cajas (verdes: aciertos; naranjas: falsas; punteadas: objetos perdidos); a la derecha, la curva del AP contra la luz para los dos fondos, que se dibuja al pulsar el botón de barrido. Con la luz de siempre el detector acierta los diez objetos (en el cuadro 70 con una falsa, que aparece como caja naranja). Prueba «Poca luz»: pierde la ficha verde. Prueba «Madera clara»: pierde las dos monedas doradas, M2 y M5, que se parecen al color de la mesa. Después baja la «distancia de color al fondo» (la calibración) de 40 a 20 y mira qué recupera y qué empeora.
>
> Es el detector clásico del capítulo 8, el mismo de la app, con condiciones que no vio cuando se calibró (la distancia de 40 se eligió con el paño y la luz de siempre). Con luz 0,4 pierde la ficha verde, que se acerca al color del paño; con 0,2 el AP baja a 0,51 sobre paño y a 0,00 sobre madera. Baja la «distancia de color al fondo» a 20 y a luz 0,2 el AP del paño vuelve a 0,93: recalibrar con datos del lugar recupera lo perdido. Sobre madera clara, con la luz de siempre, el AP es 0,83: pierde las dos monedas doradas, M2 y M5, porque se parecen al color de la mesa. Sube el ruido a 30 y con luz 0,4 el AP del paño baja a 0,86. El barrido mide 8 cuadros del video en cada punto. La conclusión no es que el detector sea malo, sino que se evaluó en un lugar y falla en otro: hay que medir con datos del lugar donde va a funcionar.
>
> Se usa en la página: https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-lab-2

*Diagrama: **El mismo detector en otro lugar.** AP según la luz, con 8 cuadros del video, para el paño oscuro y la madera clara, con la calibración de siempre (40) y con una nueva (20). Con luz 1,0 y paño el AP es 1,0; con luz 0,2 baja a 0,51, y a 0,00 sobre madera. Recalibrar a 20 recupera el paño (0,93 con luz 0,2) pero en la madera con mucha luz empeora (0,73 con luz 1,2).* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-diagrama-4))

El mismo experimento, con el detector real, es la práctica de abajo: genera la mesa con varias luces y los dos fondos y cuenta cuántos de los diez objetos encuentra YOLO11.

### Práctica (en la terminal): Mide YOLO11 con otra luz y otro fondo

Sigues en la carpeta `vision`, con `ultralytics` instalado ([capítulo 8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)). Este script genera la mesa del curso con cinco niveles de luz y los dos fondos (usa `mesa.py`, que ya tienes), detecta y compara con la verdad de la escena. Como YOLO11 no tiene las clases «moneda» ni «ficha», un acierto es cualquier caja que se solape con un objeto (IoU de 0,5 o más), sin mirar la clase.

1. Guarda este script como `robustez.py`:

```
"""robustez.py: cuánto baja la detección de YOLO11 nano cuando cambian la luz y el fondo de la mesa (capítulo 11).

Uso:  python robustez.py [confianza]
Para cada fondo y cada luz genera la mesa con mesa.py, detecta y compara con la verdad (las diez cajas de la escena).
Como YOLO11 no tiene las clases «moneda» ni «ficha», un acierto es cualquier caja con IoU >= 0,5 con un objeto.
"""
import sys

from ultralytics import YOLO

from mesa import mesa, objetos

conf = float(sys.argv[1]) if len(sys.argv) > 1 else 0.25
modelo = YOLO("yolo11n.pt")
verdad = [(x - r, y - r, x + r, y + r) for _, _, x, y, r in objetos(None)]   # cajas (x1, y1, x2, y2)

def iou(a, b):
    ix = max(0, min(a[2], b[2]) - max(a[0], b[0]))
    iy = max(0, min(a[3], b[3]) - max(a[1], b[1]))
    inter = ix * iy
    return inter / ((a[2] - a[0]) * (a[3] - a[1]) + (b[2] - b[0]) * (b[3] - b[1]) - inter)

print(f"confianza >= {conf}; la mesa tiene {len(verdad)} objetos")
print(f"{'fondo':8s} {'luz':>4s} {'cajas':>6s} {'aciertos':>9s} {'falsas':>7s} {'perdidos':>9s}")
for madera in (False, True):
    for luz in (0.2, 0.4, 0.6, 1.0, 1.5):
        img = mesa(madera=madera, luz=luz)
        cajas = [c.xyxy[0].tolist() for c in modelo(img, conf=conf, verbose=False)[0].boxes]
        usados, aciertos = set(), 0
        for c in cajas:
            mejor = max(range(len(verdad)), key=lambda k: -1 if k in usados else iou(c, verdad[k]))
            if mejor not in usados and iou(c, verdad[mejor]) >= 0.5:
                usados.add(mejor)
                aciertos += 1
        print(f"{'madera' if madera else 'paño':8s} {luz:4.1f} {len(cajas):6d} {aciertos:9d} {len(cajas) - aciertos:7d} {len(verdad) - aciertos:9d}")
```

2. Ejecútalo con la confianza de siempre y bajándola:

```
# Windows, macOS y Linux
python robustez.py
python robustez.py 0.1
```

3. Prueba con una foto tuya de tu escritorio, sin personas, a distintas horas del día, con la misma cámara: pásasela a `detectar.py` del capítulo 8 y mira cuántos objetos reconoce cada vez.

**Qué observar:** con ultralytics 8.4.233 y confianza 0,25, sobre el paño con la luz de siempre YOLO11 encuentra 9 de los 10 objetos (la taza vista desde arriba no la reconoce); con luz 0,6 encuentra 7, con 0,4 y 0,2 ninguno, y con luz 1,5 solo 6, porque la imagen se satura. Sobre la madera clara encuentra 6 con luz 1,0, 2 con 0,6 y ninguno con 0,4 o menos. Bajar la confianza a 0,1 recupera parte (paño con luz 0,4: 4 aciertos, y 9 con 0,6), pero no con luz 0,2. Moraleja: aquí ninguna de las condiciones es exótica; un detector bueno en promedio puede dejar de servir con una luz o un fondo que nadie imaginó, y solo se sabe midiendo.

## Fallos típicos y ataques adversariales

Los fallos de una app de visión se repiten tanto que conviene tener una lista para revisar:

- **Cambio de luz o de cámara**: lo que acabas de medir.
- **Objetos que el modelo no conoce**: el detector nombra lo más parecido que sabe. Las monedas de la mesa son «pelotas» y la taza es una «señal de alto» con 0,02 de confianza (capítulo [8](https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html)).
- **Oclusiones**: un objeto parcialmente tapado puntúa bajo; dos objetos que se tocan pueden fundirse en una caja (como M4 y M5 en el capítulo [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html)).
- **Objetos muy chicos o muy lejanos**: tienen pocos píxeles, y por debajo de cierto tamaño ningún detector acierta.
- **Fondos que se parecen al objeto**: camuflaje, o un cartel con la foto de un objeto, que el detector toma por el objeto.
- **Datos de entrenamiento sesgados**: el modelo aprende lo que se le mostró; si faltaron casos, falla en esos casos (sección siguiente).
- **Errores de la tubería**: identidades que se intercambian al cruzarse, cuentas dobles o conteos que se pierden (capítulo [10](https://aaramirez.github.io/vision-por-computador/10-seguimiento.html)).

Un grupo aparte son los **ataques adversariales** (*adversarial attacks*): entradas diseñadas a propósito para engañar al modelo. En 2013, Szegedy y otros observaron que una pequeña alteración, invisible al ojo, podía hacer que una red clasificara mal una imagen. Goodfellow y otros (2014) mostraron un método rápido para fabricarla: sumar a la imagen un ruido de tamaño 0,007 (en una escala de 0 a 1), calculado a partir del gradiente de la red. Una foto que la red clasificaba como «panda» con 57,7 % de confianza pasó a «gibón» con 99,3 %, sin que una persona vea la diferencia. La alteración no tiene que ser digital: Brown y otros (2017) diseñaron un **parche adversarial** (*adversarial patch*) que se puede imprimir y poner junto a un objeto, y que hace que el clasificador ignore lo demás; Eykholt y otros (2018; en arXiv desde 2017) lograron, con alteraciones físicas sobre una señal de alto, que clasificadores de señales de tránsito la leyeran como otra.

No existe una defensa completa. Lo que se hace es reducir el riesgo: **no dar al atacante acceso al modelo** ni a sus puntuaciones, **no confiar en un solo modelo ni en una sola cámara** para decisiones de seguridad, **dejar a una persona en el circuito** cuando un error cuesta caro y **registrar y revisar** los casos en que el sistema duda o cambia de opinión. Para una app que cuenta objetos en una puerta, un ataque no es el primer riesgo; para un sistema que decide quién entra a un edificio o que conduce un vehículo, sí.

## Cámaras y personas: reconocimiento facial, vigilancia y sesgo

Hasta aquí la app cuenta **objetos**. Cuando en la imagen hay **personas**, el problema cambia de naturaleza: una cámara con visión por computador puede identificar quién es cada una, seguir sus movimientos, inferir su estado de ánimo o armar un registro de dónde estuvo. Eso es distinto de contar cuántas cruzaron una puerta.

El **reconocimiento facial** (*face recognition*) compara una cara con una base de caras conocidas para decir de quién es (identificación) o si es quien dice ser (verificación). Es una de las aplicaciones más medidas y más controvertidas de la visión por computador, por dos razones.

La primera es el **sesgo** (*bias*). En 2018, el estudio *Gender Shades* (Buolamwini y Gebru) evaluó tres sistemas comerciales de clasificación de género sobre un conjunto equilibrado por género y tono de piel: el error llegaba a 34,7 % en mujeres de piel oscura y era de 0,8 % como máximo en hombres de piel clara. En 2019, el Instituto Nacional de Estándares y Tecnología de los Estados Unidos (*National Institute of Standards and Technology*, NIST) midió 189 algoritmos de reconocimiento facial, casi todos comerciales, y encontró que la tasa de falsos positivos variaba, entre grupos demográficos, con frecuencia en factores de 10 hasta más de 100. Las diferencias vienen de los datos de entrenamiento (que representan peor a algunos grupos), de las condiciones de captura y del propio algoritmo, y por eso la receta de la sección anterior vale doble: medir **por grupo**, con datos del lugar, y no solo el promedio.

La segunda razón es el **uso**. Un falso positivo en un conteo de objetos es una cuenta mal hecha; en reconocimiento facial usado por la autoridad o por una empresa puede ser una persona detenida, rechazada o vigilada por error. La **vigilancia** masiva cambia además cómo se comportan las personas. Por eso muchas leyes regulan o limitan estos usos. El [Reglamento (UE) 2024/1689](https://www.boe.es/buscar/doc.php?id=DOUE-L-2024-81079), la ley europea de inteligencia artificial, prohíbe en su artículo 5, apartado 1, letra h, el uso de sistemas de identificación biométrica remota «en tiempo real» en espacios de acceso público **con fines de aplicación de la ley** (la policía, por ejemplo), salvo excepciones tasadas: la búsqueda de víctimas de delitos graves, la prevención de una amenaza inminente y la localización de sospechosos de delitos graves. Otros usos del reconocimiento facial no caen en esa prohibición, pero pueden ser de alto riesgo o quedar bajo otras reglas, como las de protección de datos. Las normas varían de un país a otro y cambian; antes de instalar una cámara con personas en la imagen, consulta la ley de protección de datos personales de tu país.

*Diagrama: **Tres preguntas antes de instalar una cámara.** Si no hay personas en la imagen, queda la pregunta de qué datos se guardan. Si las hay, la pregunta clave es si hace falta saber quién es cada una. Si basta con contar o medir un flujo, se procesa en el equipo y se descarta la imagen; si hace falta identificar, es reconocimiento facial, con motivo legal, consentimiento, evaluación de sesgo por grupo, revisión humana y, en algunos usos y lugares, prohibición.* ([ver el diagrama](https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html#11-diagrama-5))

La app de este curso hace lo primero: cuenta sin identificar, procesa en el equipo y nunca guarda ni envía una imagen. Ese es el patrón de diseño que conviene como punto de partida: **la mínima información que resuelva el problema**. El tema se desarrolla a fondo en los cursos de [IA responsable](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html) (sesgo y equidad) y de [Ética y sociedad de la computación](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html) (privacidad y vigilancia).

## Hacia dónde va el área: modelos fundacionales de visión y modelos de visión y lenguaje

Todo el curso siguió una línea: de un método para cada tarea (un umbral, un *watershed*, un detector, un seguidor) a un modelo entrenado que sirve para varias. La tendencia actual lleva eso más lejos con los **modelos fundacionales** (*foundation models*): modelos muy grandes, entrenados con enormes cantidades de datos sin una etiqueta específica, que se adaptan a muchas tareas con poco o ningún entrenamiento adicional.

En visión hay varios ejemplos que ya viste o verás:

- **ViT** (*vision transformer*, 2020) aplicó el Transformer a la imagen partida en parches de 16 × 16 píxeles y mostró que las redes convolucionales no eran la única opción.
- **CLIP** (2021) aprendió a emparejar imágenes y textos con unos 400 millones de pares de imagen y texto tomados de internet. El resultado: se puede pedir «una foto de una moneda» sin haber entrenado nunca una clase «moneda», comparando la imagen con la frase. Es la base de la detección de vocabulario abierto que aparece entre las preguntas del capítulo 8.
- **DINOv2** (2023) aprendió rasgos visuales de propósito general sin etiquetas, que sirven para clasificar, segmentar o medir profundidad sin ajuste.
- **SAM** (2023), del capítulo [7](https://aaramirez.github.io/vision-por-computador/07-segmentacion.html), segmenta cualquier objeto a partir de un clic.
- Los **modelos de visión y lenguaje** (*vision-language models*, VLM) conectan un codificador de imagen con un modelo de lenguaje, de modo que se les puede preguntar sobre una imagen en lenguaje natural: «¿cuántas monedas hay sobre la mesa y cuál es la dorada?». LLaVA (2023) es un ejemplo abierto.

Para una app como la del curso, el cambio práctico es que muchas etapas que hoy se programan a mano (qué es un objeto, a qué clase pertenece) se podrán pedir con una frase, y que el detector se podrá ajustar con muy pocos ejemplos. Lo que **no** cambia es lo que dice este capítulo: se evalúa con datos del lugar, se mide por condición y por grupo, y la decisión de dónde no instalar la cámara sigue siendo humana. Un modelo más capaz no vuelve inocua una vigilancia; la hace más eficaz.

## La idea clave

**Un sistema de visión es una tubería de etapas, y su calidad se mide con los datos del lugar donde va a funcionar.** Cada etapa entrega su resultado a la siguiente, así que un error pequeño al principio se amplifica; el tiempo se va casi todo en la detección, y se baja detectando menos veces, achicando la imagen o el modelo, cuantizando o usando la GPU; la precisión se mide por condición (luz, fondo, ángulo) y por grupo de personas, porque un promedio esconde dónde falla. Y cuando en la imagen hay personas, la pregunta ya no es solo si funciona, sino si debe instalarse: procesar en el equipo, contar sin identificar y guardar lo mínimo es el punto de partida.

## Pruébate

### Pruébate

- **La app procesa cada cuadro en 17 ms y el presupuesto de 15 cuadros por segundo es de 67 ms. ¿Sobra tiempo? ¿Cuándo dejaría de sobrar?**
  Respuesta: Sobra: usa un cuarto del presupuesto. Dejaría de sobrar con un modelo más grande o con una CPU más lenta (YOLO11 nano en una CPU de escritorio tarda unos 117 ms por cuadro, más que el presupuesto), y entonces conviene detectar cada N cuadros o achicar la imagen.
- **¿Por qué detectar cada 3 cuadros mantiene el conteo y cada 4 ya lo pierde?**
  Respuesta: Entre detecciones, el filtro de Kalman predice la posición con la velocidad que aprendió. Con 3 cuadros la ficha (de 20 px) avanza unos 10 px y el IoU entre dos cajas desplazadas así es 0,33, todavía sobre el mínimo de 0,3; con 4 avanza unos 13 px y el IoU baja a 0,2, de modo que la asociación falla y cada detección parece un objeto nuevo. Con 6 avanza unos 20 px, su propio tamaño, y el IoU cae a cero.
- **Un modelo pesa 5,2 MB en float16. ¿Cuánto pesaría en enteros de 8 bits, y qué hay que comprobar después?**
  Respuesta: Unos 2,6 MB (la mitad, un byte por parámetro en lugar de dos). Hay que comprobar el AP con datos propios antes y después, porque cada peso se redondea y el redondeo puede costar precisión.
- **Un detector da AP de 1,0 en el laboratorio y 0,0 sobre madera con poca luz. ¿Es un mal detector?**
  Respuesta: No necesariamente: es un detector evaluado en un solo dominio. Lo que revela es que no se midió con datos del lugar de uso. La solución es recoger datos de las condiciones reales, medir por condición y recalibrar o reentrenar.
- **¿Por qué un ataque adversarial puede funcionar aunque la imagen se vea igual para una persona?**
  Respuesta: Porque la red no ve como una persona: responde a patrones numéricos en los píxeles, y una alteración diminuta pero calculada en la dirección en que más cambia la salida basta para cruzar la frontera entre dos clases.
- **¿Qué diferencia técnica y ética hay entre contar personas en una puerta y reconocerlas?**
  Respuesta: Contar solo necesita saber que hay una identidad distinta por cada cruce y se puede hacer en el equipo descartando la imagen; reconocer exige comparar la cara con una base de caras de personas, tiene tasas de error distintas según el grupo y puede tener consecuencias graves para una persona si se equivoca, por eso requiere base legal, consentimiento, medición del sesgo y revisión humana.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **aprendizaje federado** y cómo permite mejorar un modelo con las imágenes de muchos dispositivos sin juntar esas imágenes en un servidor?
   Pista: busca «federated learning on-device vision».
2. ¿Qué técnicas hay, además de la cuantización, para adelgazar un modelo: la **poda** (*pruning*) y la **destilación** (*knowledge distillation*)?
   Pista: busca «model compression pruning distillation quantization».
3. ¿Cómo se detecta que los datos de producción cambiaron respecto de los de entrenamiento (la **deriva de datos**) y se avisa antes de que el sistema falle?
   Pista: busca «data drift detection computer vision monitoring».
4. ¿Qué es la **privacidad diferencial** y qué relación tiene con un sistema de cámaras que cuenta personas?
   Pista: busca «differential privacy video analytics».
5. ¿Qué hacen las **tarjetas de modelo** (*model cards*) y las **hojas de datos** (*datasheets for datasets*) para documentar los límites y los sesgos de un sistema?
   Pista: busca «model cards for model reporting» y «datasheets for datasets».

## Para saber más

### Para saber más

- [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference](https://arxiv.org/abs/1712.05877) · el artículo de Jacob y otros (2017) sobre el esquema de enteros de 8 bits para correr redes en celulares, en inglés
- [Gender Shades](http://proceedings.mlr.press/v81/buolamwini18a.html) · el estudio de Buolamwini y Gebru (2018) sobre el sesgo en el análisis facial comercial, en inglés
- [NISTIR 8280: Face Recognition Vendor Test, efectos demográficos](https://nvlpubs.nist.gov/nistpubs/ir/2019/NIST.IR.8280.pdf) · el informe del NIST (2019) sobre diferencias de error entre grupos, en inglés
