---
titulo: "Filtros, bordes, umbrales y morfología"
curso: "Visión por computador"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/vision-por-computador/02-filtros-bordes-y-regiones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
