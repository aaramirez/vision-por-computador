---
titulo: "La app completa: rendimiento, evaluación y uso responsable"
curso: "Visión por computador"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/vision-por-computador/11-la-app-completa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
