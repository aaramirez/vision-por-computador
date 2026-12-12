---
titulo: "Reconstrucción 3D: estructura a partir del movimiento"
curso: "Visión por computador"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/vision-por-computador/06-reconstruccion-3d.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
