# signals

Proyecto integrador de procesamiento digital de señales (ESCOM-IPN).

| carpeta | problema | notebook |
|---|---|---|
| 01-dtmf | Decodificación DTMF del número telefónico | dtmf_telefono.ipynb |
| 02-sismografo | Clasificación terremoto vs prueba nuclear | sismografo.ipynb |
| 03-voz | Identificación de la vocal por formantes | voz_vocal.ipynb |
| 04-muestreo | Muestreo y aliasing (sismo 3 Hz vs interferencia 15 Hz) | muestreo_aliasing.ipynb |
| 05-polos-ceros | Respuesta en frecuencia, impulso y estabilidad en el plano Z | polos_ceros.ipynb |
| 06-filtro-digital | Filtro IIR pasa-bajas equivalente (bilineal) | filtro_digital.ipynb |

Todos los notebooks implementan FFT, Goertzel y demás algoritmos desde cero, sin `scipy.signal` ni `numpy.fft`.

## Reporte

[Reporte_Proyecto_Integrador.pdf](Reporte_Proyecto_Integrador.pdf): portada, índice, introducción, objetivos, desarrollo de los seis problemas con código y ecuaciones, conclusiones y referencias.
