# DESVELO

![DESVELO: piano vertical, edición EH KOM](DESVELO-banner.jpg)

**EH KOM · Piano de desván para Organelle S2**

Un piano vertical antiguo, encontrado bajo el polvo. A una tecla le corresponde una nota. El desgaste viene del timbre: madera, cinta y un poco de aire entre las notas. No de un arpegio ni de un delay forzado al arrancar.

### Instalación
Descarga [`DESVELO_07_EHKOM.zip`](https://github.com/fragmentalabs/desvelo/releases/tag/r07), descomprímelo y copia la carpeta `DESVELO-07` entera dentro de `Patches`. Abre el patch desde el menú del Organelle. Conserva cualquier revisión anterior en su propia carpeta.

### Tres páginas, un solo loop
Gira el selector para navegar. Los cuatro potenciómetros editan la página activa; lleva cada mando hasta el valor mostrado para recogerlo sin saltos.

1. **Piano.** Resolución, cola al soltar, edad del timbre y octava. Para probarlo: toca una misma nota y sube Edad sin tocar la octava.
2. **Cinta.** Velocidad (50–100 %), textura (Cinta/Vinilo/Motor/AM), color y nivel del ruido. A 100 % el piano suena a velocidad natural. Para oír la diferencia entre las cuatro texturas, deja Color al 75 % y prueba Nivel al 65 %. Para apagar el ruido, baja Nivel a 0 %.
3. **Ecos.** Banco A: Level, Repeats, Size, Spread. Banco B: Scan, Modify y Manual/Auto. Pulsa brevemente el selector para alternarlos. Para probarlo: toca una frase, espera y usa Scan para recuperarla de la memoria. Con Level a cero no hay eco audible.

### AUX
- **Un toque:** empieza a grabar el piano en estéreo.
- **Otro toque:** termina y reproduce la toma.
- **Dos toques rápidos durante PLAY:** detienen loop, notas, ruido y ecos. La siguiente nota vuelve a abrir el sonido.
- **Mantén 4 segundos:** restaura los ajustes de fábrica y vuelve a Piano, sin borrar ni parar la toma en curso.

Las páginas no son pistas: la toma es única, de hasta 12 segundos, y se guarda en RAM. No se graban LINE IN, el ambiente ni los ecos.

### r07
Reverse retirado. Velocidad orientada de 50 % a la izquierda a 100 % a la derecha. Cuatro perfiles de ruido sintetizados, con color y nivel. Nuevo transporte AUX.

### Créditos y verificación
Patch en Pure Data Vanilla. Banco de piano basado en [Meta Piano (CC0)](https://github.com/facebookincubator/Meta-open-sound). Las texturas de ruido son sintetizadas. [Generation Loss MKII](https://www.chasebliss.com/generation-loss-mkii) y [Vinyl](https://www.izotope.com/products/vinyl) son referencias de carácter. La página Ecos toma ideas de la memoria de [Habit](https://www.chasebliss.com/habit), sin ser un clon.

DSP comprobado a 44,1 y 48 kHz en Pure Data. No se ha verificado aquí la ejecución en un Organelle físico.

**Sugerencias:** se aceptan ideas y avisos en Issues y en los comentarios de Patchstorage.
