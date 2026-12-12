---
titulo: "Tabla de contenido"
curso: "Visión por computador"
url: https://aaramirez.github.io/vision-por-computador/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
