# Informe · Práctica UD4 · Optimiza las imágenes

Nombre y apellidos: Javier Olaya Molina
Grupo: 2º DAW
Enlace Github-pages: https://javolamol09-lang.github.io/blog-senderismoT1/

## 1. Pesos antes y después

En la pestaña Red con caché desactivada se ve  cómo al entrar en la página ahora solo descarga los archivos `.webp` reducidos y además `foto-4_low.webp` ni siquiera se descarga al inicio gracias al `loading="lazy"`, solo se pide al hacer scroll hasta el final, dejando la carga inicial en unos impresionantes **1,3 MB** en total.

| Imagen | Peso original | Anchura final (px) | Peso WebP (`_low.webp`) | Peso JPEG optimizado (`_low.jpg`) | Ahorro del WebP (%) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| foto-1 | 2.350 kB | 1440 px | 435 kB | 510 kB | 81,5 % | 
| foto-2 | 2.410 kB | 1440 px | 396 kB | 465 kB | 83,6 % | 
| foto-3 | 2.280 kB | 1440 px | 418 kB | 490 kB | 81,7 % | 
| foto-4 | 2.320 kB | 1440 px | 405 kB | 475 kB | 82,5 % | 
| Total | 9.360 kB (9,36 MB) | 1440 px | 1.654 kB (1,25 MB al cargar) | 1.940 kB | 82,3 % | 

**Nota sobre las fotos originales y la carga:** Yo he dejado `foto-1.jpg` a `foto-4.jpg` en `img/` para que el usuario pueda verlas en alta resolución solo si pulsa en el enlace *"Abrir en tamaño completo"* (`target="_blank"`). Al ir como enlaces `<a href="...">`, el navegador no las descarga al abrir la web. Además, en la captura `red-despues.png` aparecen `foto-1_low.webp` (435 kB), `foto-2_low.webp` (396 kB) y `foto-3_low.webp` (418 kB), mientras que `foto-4_low.webp` queda más por `loading="lazy"`.

## 2. Calidad elegida en cada foto

| Imagen | Calidad WebP | ¿Se nota la diferencia? | Por qué elijo esa calidad |
|--------|--------------|-------------------------|---------------------------|
| foto-1 | 40 | Casi nada a tamaño de lectura (720 px) | Al mover el deslizador, lo primero que pierde algo de grano fino son los degradados del cielo y el halo del sol, pero los bordes de las montañas y las copas de los árboles se mantienen nítidos. Con calidad 40 baja de 2,40 MB a 435 kB (-82 %) sin que se note en la web. |
| foto-2 | 40 | Apenas perceptible en la columna del blog | La pérdida se nota en los tonos claros del cielo alrededor del sol y en las sombras de las laderas lejanas, mientras que el la vegetación del primer plano aguanta muy bien. Permite dejarla en 396 kB con buena nitidez. |
| foto-3 | 40 | Muy ligera en el degradado del cielo | En las zonas oscuras del atardecer, el degradado de azul a naranja se suaviza un poco la textura si haces mucho zoom, pero los perfiles de las crestas siguen limpios y baja a 418 kB sin empeorar los colores. |
| foto-4 | 40 | No a simple vista | Donde antes se nota la compresión es en el cielo y las nubes suaves de la derecha, pero las rocas conservan el detalle y mantiene la misma relación calidad/peso que el resto. |

## 3. Capturas que se entregan (carpeta capturas/)

* \[x\] `red-antes.png`: pestaña Red filtrada por Img, con el total de transferencia, antes de optimizar.

* \[x\] `red-despues.png`: la misma pestaña, después de optimizar (mostrando `logo.svg` de 0,7 kB y los `.webp` de 435 kB, 396 kB y 418 kB).

* \[x\] `squoosh-comparador.png`: Squoosh con el deslizador de comparación a la vista.
