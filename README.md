# Transcriptor musical braille

Convierte partituras de musicografía braille (.brf, .bra, .txt) a MusicXML, con la letra de las obras vocales, y de MusicXML a braille (.bra o .brf).

Abre también los archivos .bmml de BME2 (Braille Music Editor 2): toma las notas, la letra, las ligaduras, la digitación y los matices que BME2 guarda junto a cada signo, y vuelve a escribir la música en braille con el código elegido (Manual Internacional o BANA 2015), o la exporta a MusicXML, MuseScore, LilyPond o MIDI.

Abre asimismo los archivos .ply del BME original (Braille Music Editor 1): notas, acordes, silencios, ligaduras, digitación, matices, picados y encabezado. El compás se deduce de la duración de los compases.

Los textos de la partitura van en el braille: dentro de la música, con el signo de palabra (Manual Internacional 10-1 a 10-9, o BANA en los .brf); los títulos de sección («Modo 2», «Trio»), centrados en su propio renglón. Al abrir un archivo braille también se leen. En guitarra, las posiciones y cejillas («VII», «C VII», «½C II») se escriben con sus signos y su línea de continuidad.

Exporta también la partitura en tinta a PDF (A4), lista para presentar trabajos (necesita conexión a internet).

También trabaja con LilyPond:

- Braille → LilyPond (.ly), además de MusicXML.
- LilyPond (.ly) → braille.
- LilyPond → MusicXML y MusicXML → LilyPond.

Copia facsimilar (Formato): cada sistema de la tinta empieza una sección en braille y se marca el cambio de página impresa, con los saltos que traen los MusicXML y los archivos de MuseScore.

Interfaz: una sola partitura abierta, con barra de menús (Alt o F10): Archivo (abrir cualquier formato, guardar braille y exportar), Edición, Formato, Ver, Reproducir y Ayuda.

Idiomas: español, inglés, portugués de Brasil, francés, italiano, catalán, gallego, vasco y alemán (Ver › Idioma de la aplicación). El braille de los títulos y la letra sigue el idioma de la aplicación o el que se elija en Formato › Braille del texto. Las traducciones están en `index.html`, en el bloque `I18N`: cada texto en español es la clave.

Estado: en desarrollo, publicado para pruebas.

Usar en línea: https://soluciones-accesibles.github.io/transcriptor-musical-braille/ (también se puede descargar el archivo `index.html` y abrirlo directamente en Chrome o Edge, sin conexión).

En desarrollo (`fuente/`): modo libro (separa texto y ejemplos musicales de un libro braille, con la digitación p i m a en líneas aparte) y exportación a MuseScore (.mscz). Todavía no están en la página.

## Licencia

Software libre bajo la licencia GNU GPL 3.0 (ver `LICENSE`). Desarrollado por Soluciones Accesibles.

El sonido de piano es el Salamander Grand Piano V2 (Yamaha C5), grabado por Alexander Holm, licencia CC BY 3.0.
Cuerdas, maderas, metales, arpa, timbales y triángulo: VSCO 2 Community Edition (Versilian Studios), dominio público (CC0); órgano grabado por Simon Dalzell (Ivy Audio). Son las mismas grabaciones del Anotador Musical Braille.
Batería (todo el kit: bombo, caja, aro, toms, hi-hat, platillos y cencerro) y voces sin letra («Aah» y «Ooh», las mismas de Corole): banco MS Basic de MuseScore (FluidR3 de Frank Wen, FluidR3Mono de Michael Cowgill, adaptado por S. Christian Collins), licencia MIT.
El sonido de guitarra clásica son muestras de «quartertone» (Freesound), tomadas de tonejs-instruments (Nicholaus Brosowsky), licencia CC BY 3.0.

Contacto: Soluciones Accesibles, solucionesaccesibles@hotmail.com
