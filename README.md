# Sigma fp: anamorphic 6K and Gyroflow stabilization with fpSup

*English first — [versión en español más abajo](#español).*

## English

### Summary

The Sigma fp can record a 2x anamorphic "pseudo 6K" of 3024×4030 at 23.976 to 25 fps as CinemaDNG to an SSD, using the fpSup module Sensor Lab-IMX410. It works at 10-bit uncompressed (about 369 MB/s at 23.976 fps) and at 12-bit with Lossless (about 234 MB/s at 23.976 fps and 270 MB/s at 25 fps, measured). Desqueezed, the picture is about 6016–6048×4020, i.e. 6K, and covers the full sensor width with every line.

The footage can also be stabilized in DaVinci Resolve with Gyro2 data and the fpSup Gyroflow OFX plugin, using the patch in this branch, which makes the plugin handle non-square pixels. **The patch is not yet in Bei's official release.**

The idea is the same as Magic Lantern's 1x3 mode on Canon EOS cameras: read every sensor line, store fewer columns so the data rate fits the media, and restore the aspect ratio in post. Here 1 column in 2 is kept (1x2). Facts are marked *verified* (measured in camera, in the DNGs or in Resolve) or *assumed* (inferred from code or documentation).

### How the image is formed

![Sensor Lab Quick Set with the mode set for 12-bit](quickset-3024x4020-12bit.jpg)

*The fp's Quick Set with the mode set for 12-bit:* DC OG; RES CUSTOM 3024×4020 · 1x1+RW; FPS 23.976; RECIPE 12B 1×1 (RS 25.3 ms); FORMAT DNG 12bit; MB/s 443 uncompressed and LL ~292, the Lossless estimate; ASPECT AUTO (3:2). The QR slot stores the configuration.

1. **Sensor:** full readout, 6048 × 4040, no binning (every BIN at 1). Gyro2 metadata: mode 231, `read_w` 6048, 4040 lines, bin 1×1, HMAX 445. *Verified.*
2. **ISP:** halves the width (RWZM 1/2), giving 3024 columns. *Assumed:* that it drops columns rather than averaging them comes from Bei's notes.
3. **DNG:** 3040×4030 stored, DefaultCropSize 3024×4020, DefaultScale 1.9893 : 1. *Verified.*
4. **Post:** stretch 2x horizontally: 6016 px (6048 with Resolve's 2x) by 4020, about 1.5:1.

SENSOR HBIN 2 (`12h2`, the sensor bins 2 columns into 1) would give the same size; it is not tested yet. Neither variant improves rolling shutter.

### Camera setup

| Module | Reference version | State |
| --- | --- | --- |
| Sensor Lab-IMX410 | 0.1.5test or later | **Enabled** |
| QS-Share | 0.1.9test or later | Enabled |
| Res-Custom | yours | **Disabled** (cannot be active together with Sensor Lab) |
| Lossless | 0.3.15test or later | OFF for 10-bit, ON for 12-bit |
| Gyro2 | yours | Enabled to stabilize |

Modules are switched in MENU → SYSTEM → fpSup → SupManager (applies after restart). Add **RECIPE**, **FORMAT**, **MB/s** and **DC** to the Quick Set with the fp's QS editor. Then, in CINE mode with CinemaDNG:

1. **DC:** OG.
2. **RES:** **3K** preset (exactly 3024 wide).
3. **RES → AEL:** unlock **RATIO**, raise only **HEIGHT** to **4030** (maximum).
4. **RECIPE:** the one Sensor Lab proposes, `12b` with every BIN at 1.
5. **FORMAT:** 10 bit (Lossless off) or 12 bit (Lossless ON).
6. **FPS:** 23.976 up to 25.
7. **Monitoring:** Sensor Lab **ASPECT = AUTO**; Desqueeze module (MENU → SHOOT 2) **Off**.

### Measured results (*verified* in the DNGs)

| | 10-bit, 23.976 fps | 12-bit + Lossless, 23.976 fps | 12-bit + Lossless, 25 fps |
| --- | --- | --- | --- |
| Recorded length | 25.7 s (617 frames) | 45.2 s (1084 frames) | 10 min 4 s (15,110 frames) |
| Gaps or duplicates | 0 | 0 | 0 |
| Size per frame | 15.4 MB | 18.5 MB raw / ~4.9 MB compressed | 18.5 MB raw / ~5.8 MB compressed |
| Compressed frames | — | 64 % | 60.5 %, steady |
| Average rate | ~369 MB/s | ~234 MB/s | ~270 MB/s (camera estimate LL 311) |

The SSD sustains about 380 MB/s (Bei's measurements): 10-bit only fits at 23.976 fps; 12-bit + Lossless has margin at 25 fps. *Assumed:* heavy detail or high ISO compresses less.

### DaVinci Resolve

Resolve ignores DefaultScale. *Verified.*

1. Clip Attributes → Video → **Pixel Aspect Ratio = Cinemascope (2.0)**, on all footage.
2. Timeline about 1.5:1, e.g. **6048×4020**; Image Scaling = **Scale entire image to fit**.

To stabilize (patched plugin): apply **fpSup Gyroflow**, tick **"Disable Gyroflow's stretch"**, **do not load a lens profile**, and enter the focal length by hand if the lens has no contacts. *Verified.* Alternative, also verified: PAR **Square** with the box **unticked** (the plugin desqueezes). BRAW files converted with cDNG Raw Convert also desqueeze and stabilize correctly.

### The plugin fix

- **Bug:** with the official plugin (2.1.1, fpSup v0.1.10) these takes show a huge zoom. `lens_data` in `common/src/fsg2.rs` used one focal length in pixels for both axes (fx = fy) and fixed `pixel_aspect_ratio` at 1. With pixels twice as wide, Gyroflow assumed twice the vertical angle and cropped far too much.
- **Fix:** `cdng.rs` reads **DefaultScale** (0xC61E); one value per take, because Lossless can drop the tag on compressed frames; it goes into `pixel_aspect_ratio`, and the camera matrix and lens fit are computed on the desqueezed picture (one focal length, centre at half the desqueezed width). Square-pixel files are unchanged. New test with the 12-bit take's data.
- **Status:** works in Resolve on macOS. Windows not tested.
- **Build it yourself:** this branch, or apply [`plugin-anamorfico-final-6fa9883.patch`](plugin-anamorfico-final-6fa9883.patch) on `feature/cdng-makernote` (commit `f0ad113`), then `just ofx deploy` (Rust and just). Back up the official `/Library/OFX/Plugins/fpSupGyroflow.ofx.bundle` first.

### Limitations

Above 25 fps, takes longer than 10 min, SENSOR HBIN 2, moiré of ISP ÷2 and the plugin on Windows are not tested. 4040 height is not available (Sensor Lab stops at 4030). 1x3 (2016×4040) does not work. No rolling-shutter improvement.

### Credits

- **Bei ([ijigen/fpSup](https://github.com/ijigen/fpSup))**: Sensor Lab-IMX410, QS-Share, Lossless, Gyro2, fpSup-Merge and the fpSup Gyroflow plugin. Everything that makes this possible is Bei's work.
- **Jose**: Desqueeze module. **Gyroflow**: the stabilization engine. The idea comes from Magic Lantern's crop_rec 1x3.
- Testing and plugin patch: PDelondo, with help from Claude.

---

## Español

### Resumen

La Sigma fp puede grabar un «pseudo 6K» anamórfico 2x de 3024×4030 de 23,976 a 25 fps en CinemaDNG a SSD, con el módulo Sensor Lab-IMX410 de fpSup. Funciona en 10 bits sin comprimir (unos 369 MB/s a 23,976 fps) y en 12 bits con Lossless (unos 234 MB/s a 23,976 fps y 270 MB/s a 25 fps, medidos). Desapretada, la imagen sale a unos 6016–6048×4020, 6K, y cubre todo el ancho del sensor con todas sus líneas.

Además se estabiliza en DaVinci Resolve con los datos de Gyro2 y el plugin OFX fpSup Gyroflow, con el parche de esta rama, que hace que el plugin entienda el píxel no cuadrado. **El parche todavía no está en la versión oficial de Bei.**

La idea es la del modo 1x3 de Magic Lantern en las EOS: leer todas las líneas, guardar menos columnas para que la tasa quepa y recuperar la proporción en postproducción. Aquí se guarda 1 de cada 2 columnas (1x2). Los datos van marcados como *comprobado* (medido en cámara, en los DNG o en Resolve) o *supuesto* (deducido del código o la documentación).

### Cómo se obtiene la imagen

![Quick Set de Sensor Lab con el modo configurado a 12 bits](quickset-3024x4020-12bit.jpg)

*Quick Set de la fp con el modo configurado a 12 bits:* DC OG; RES CUSTOM 3024×4020 · 1x1+RW; FPS 23.976; RECIPE 12B 1×1 (RS 25,3 ms); FORMAT DNG 12bit; MB/s 443 sin comprimir y LL ~292, la estimación con Lossless; ASPECT AUTO (3:2). La casilla QR guarda la configuración.

1. **Sensor:** lectura completa, 6048 × 4040, sin agrupar (todos los BIN a 1). Metadatos de Gyro2: modo 231, `read_w` 6048, 4040 líneas, bin 1×1, HMAX 445. *Comprobado.*
2. **ISP:** reduce el ancho a la mitad (RWZM 1/2): 3024 columnas. *Supuesto:* que descarte columnas en lugar de promediarlas sale de las notas de Bei.
3. **DNG:** 3040×4030 guardados, DefaultCropSize 3024×4020, DefaultScale 1,9893 : 1. *Comprobado.*
4. **Postproducción:** se estira 2x en horizontal: 6016 px (6048 con el 2x de Resolve) por 4020, unos 1,5:1.

SENSOR HBIN 2 (`12h2`, el sensor junta 2 columnas en una) daría el mismo tamaño; está sin probar. Ninguna variante mejora el rolling shutter.

### Configuración de la cámara

| Módulo | Versión de referencia | Estado |
| --- | --- | --- |
| Sensor Lab-IMX410 | 0.1.5test o posterior | **Activado** |
| QS-Share | 0.1.9test o posterior | Activado |
| Res-Custom | la tuya | **Desactivado** (no puede ir activo con Sensor Lab) |
| Lossless | 0.3.15test o posterior | OFF para 10 bits, ON para 12 bits |
| Gyro2 | la tuya | Activado para estabilizar |

Los módulos se cambian en MENU → SYSTEM → fpSup → SupManager (se aplica al reiniciar). Añade **RECIPE**, **FORMAT**, **MB/s** y **DC** al Quick Set con el editor de la fp. Después, en CINE con CinemaDNG:

1. **DC:** OG.
2. **RES:** preset **3K** (3024 de ancho exactos).
3. **RES → AEL:** abre el candado de **RATIO** y sube solo **HEIGHT** a **4030** (el máximo).
4. **RECIPE:** la que propone Sensor Lab, `12b` con todos los BIN a 1.
5. **FORMAT:** 10 bit (sin Lossless) o 12 bit (Lossless ON).
6. **FPS:** de 23.976 hasta 25.
7. **Visor:** Sensor Lab **ASPECT = AUTO**; módulo Desqueeze (MENU → SHOOT 2) **Off**.

### Resultados medidos (*comprobado* en los DNG)

| | 10 bits, 23,976 fps | 12 bits + Lossless, 23,976 fps | 12 bits + Lossless, 25 fps |
| --- | --- | --- | --- |
| Duración | 25,7 s (617 fotogramas) | 45,2 s (1084 fotogramas) | 10 min 4 s (15.110 fotogramas) |
| Huecos o repetidos | 0 | 0 | 0 |
| Tamaño por fotograma | 15,4 MB | 18,5 MB / ~4,9 MB comprimido | 18,5 MB / ~5,8 MB comprimido |
| Fotogramas comprimidos | — | 64 % | 60,5 %, estable |
| Tasa media | ~369 MB/s | ~234 MB/s | ~270 MB/s (la cámara estimaba LL 311) |

La SSD admite unos 380 MB/s (medidas de Bei): los 10 bits solo caben a 23,976 fps; los 12 bits + Lossless van con margen a 25 fps. *Supuesto:* con mucho detalle o ISO alta se comprime menos.

### DaVinci Resolve

Resolve no lee el DefaultScale. *Comprobado.*

1. Clip Attributes → Video → **Pixel Aspect Ratio = Cinemascope (2.0)**, en todo el material.
2. Timeline de unos 1,5:1, p. ej. **6048×4020**; Image Scaling = **Scale entire image to fit**.

Para estabilizar (plugin parcheado): aplica **fpSup Gyroflow**, marca **«Disable Gyroflow's stretch»**, **no cargues perfil de lente** y pon la focal a mano si el objetivo no tiene contactos. *Comprobado.* Alternativa, también comprobada: PAR **Square** con la casilla **desmarcada** (desaprieta el plugin). Los BRAW convertidos con cDNG Raw Convert también se desaprietan y estabilizan bien.

### El arreglo del plugin

- **Fallo:** con el plugin oficial (2.1.1, fpSup v0.1.10) estas tomas salen con un zoom enorme. `lens_data` en `common/src/fsg2.rs` usaba una sola focal en píxeles para los dos ejes (fx = fy) y fijaba `pixel_aspect_ratio` en 1. Con píxeles el doble de anchos, Gyroflow suponía el doble de ángulo vertical y recortaba muchísimo.
- **Arreglo:** `cdng.rs` lee el **DefaultScale** (0xC61E); un valor por toma, porque Lossless puede quitar la etiqueta en los fotogramas comprimidos; va a `pixel_aspect_ratio`, y la matriz de cámara y el ajuste de lente se calculan sobre la imagen desapretada. Con píxel cuadrado nada cambia. Test nuevo con los datos de la toma de 12 bits.
- **Estado:** funciona en Resolve en macOS. Windows sin probar.
- **Compilarlo:** esta rama, o aplica [`plugin-anamorfico-final-6fa9883.patch`](plugin-anamorfico-final-6fa9883.patch) sobre `feature/cdng-makernote` (commit `f0ad113`) y ejecuta `just ofx deploy` (Rust y just). Antes, copia de seguridad de `/Library/OFX/Plugins/fpSupGyroflow.ofx.bundle`.

### Limitaciones

Sin probar: más de 25 fps, tomas de más de 10 min, SENSOR HBIN 2, moiré del ISP ÷2 y el plugin en Windows. La altura 4040 no está disponible (Sensor Lab llega a 4030). El 1x3 (2016×4040) no funciona. El rolling shutter no mejora.

### Créditos

- **Bei ([ijigen/fpSup](https://github.com/ijigen/fpSup))**: Sensor Lab-IMX410, QS-Share, Lossless, Gyro2, fpSup-Merge y el plugin fpSup Gyroflow. Todo lo que lo hace posible es trabajo suyo.
- **Jose**: módulo Desqueeze. **Gyroflow**: motor de estabilización. La idea viene del crop_rec 1x3 de Magic Lantern.
- Pruebas y parche del plugin: PDelondo, con ayuda de Claude.
