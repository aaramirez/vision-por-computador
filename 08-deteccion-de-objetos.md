---
titulo: "Detección de objetos"
curso: "Visión por computador"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/vision-por-computador/08-deteccion-de-objetos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
