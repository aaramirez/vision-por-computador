---
titulo: "Geometría de cámaras y calibración"
curso: "Visión por computador"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/vision-por-computador/04-geometria-de-camaras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
