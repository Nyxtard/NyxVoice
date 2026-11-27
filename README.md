# NyxVoice

**Quita el ruido de fondo de tu micrófono en tiempo real, y limpia tus audios y videos.**
Gratis, sin anuncios y todo en tu PC: tu voz no se sube a internet.

NyxVoice usa **DeepFilterNet**, un modelo de inteligencia artificial que separa
tu voz del ruido (teclado, ventilador, tráfico, perros, eco de la habitación…),
y funciona sin tarjeta gráfica NVIDIA.

---

## Descargar

1. Ve a **[Releases](https://github.com/Nyxtard/NyxVoice/releases/latest)** y
   descarga **`NyxVoice-Setup-<versión>.exe`**.
2. Ejecútalo y sigue los pasos. Si ya tienes una versión anterior, se instala
   encima (tus ajustes se conservan).
3. Instala también **[VB-Audio Virtual Cable](https://vb-audio.com/Cable/)**
   (gratis): es el «cable» que lleva tu voz ya filtrada a Discord, Zoom, Meet u
   OBS. El instalador te ofrece abrir su página si no lo tienes.

**Requisitos:** Windows 10 u 11 de 64 bits.

> Windows puede mostrar un aviso de «editor desconocido» porque la app todavía
> no está firmada digitalmente. Es normal en programas pequeños: pulsa
> «Más información» → «Ejecutar de todas formas».

---

## Cómo usarlo en llamadas y streams

1. En NyxVoice elige tu **Micrófono (entrada)** y, como **Salida**,
   `CABLE Input (VB-Audio Virtual Cable)`.
2. Pulsa **Activar filtro** (o usa el atajo **Ctrl + Alt + N**).
3. En Discord, Zoom, Meet u OBS, en la configuración de audio, elige como
   micrófono `CABLE Output (VB-Audio Virtual Cable)`.

Mantén NyxVoice abierto (puede quedar en la bandeja, junto al reloj) y el filtro
activado. Si en esas apps eliges tu micrófono real, los demás te escucharán sin
filtro.

---

## Qué hace

### Supresión de ruido (en vivo)
- Filtro de ruido en tiempo real con **intensidad ajustable** (0–100 dB).
- **Monitor en vivo:** nivel y espectrograma de tu micrófono antes y después del filtro.
- **Probar micrófono:** grábate y compara con y sin filtro.
- **Avanzado** (opcional): reducir estática, compresor de voz y compatibilidad con navegadores.
- **Atajo global Ctrl + Alt + N** con aviso en pantalla y sonido (se pueden apagar en Ajustes).
- Sigue funcionando en la **bandeja del sistema** y puede **iniciar con Windows**.
- El micrófono solo se abre con el filtro activo.

### Limpiar grabación (archivos)
- Limpia **audios** (MP3, WAV, M4A, AAC, FLAC, OGG, MKA), el sonido de **videos**
  (MP4, MOV, MKV, AVI, WEBM, con varias pistas de audio) y **grabaciones de tu voz**,
  sin límite de duración.
- **Cola:** suelta varios archivos y se limpian uno por uno; «Guardar todos» los guarda juntos.
- **Ajusta el resultado** al instante, sin volver a procesar: Voz, Fondo (empieza en 0 %) y
  Compresor; en «Más ajustes», Reducir estática y Claridad (con reconstrucción de agudos por IA).
- **Quitar pitidos:** si detecta un pitido que se oye, te avisa y lo quitas con un clic.
- **Quitar clics y chasquidos** de boca en los silencios (activado por defecto, en Ajustes).
- Guarda en WAV, MP3, FLAC o M4A, o el video con el sonido limpio.
  Por defecto en `Documentos\NyxVoice\Audios` y `Documentos\NyxVoice\Videos`.

### Además
- Interfaz en español e inglés, adaptable a ventanas pequeñas y con tamaño ajustable
  (Ajustes o Ctrl + / Ctrl −).
- Avisa si hay una versión nueva (solo consulta el número de la última versión en
  GitHub; no envía datos).

---

## Privacidad

Todo el procesamiento ocurre en tu PC. NyxVoice no sube tu voz, tus audios ni tus
videos a ningún servidor. La única conexión es la consulta opcional de
actualizaciones (se puede apagar en Ajustes).

- Ajustes: `%APPDATA%\noise-suppressor\config.json`
- Registro de errores: `%LOCALAPPDATA%\NyxVoice\registro.txt`

---

## Compilar desde el código

Necesitas [Rust](https://rustup.rs) y, en Windows, las herramientas de compilación de
Visual Studio (C++).

```bash
cargo build --release
# El programa queda en target/release/NyxVoice.exe
```

- La primera compilación tarda varios minutos (DeepFilterNet usa `tract-onnx`).
- DeepFilterNet va incluido en `vendor/DeepFilterNet/` (no está en crates.io).
- FFmpeg 8.1 (compilación LGPL v3) está en `vendor/ffmpeg/`; al compilar, `build.rs`
  lo copia junto al `.exe`. Para distribuir la app, las carpetas `ffmpeg` e `ia` deben
  ir junto a `NyxVoice.exe` (el instalador ya las incluye).
- Instalador: con [Inno Setup 6](https://jrsoftware.org/isinfo.php), ejecuta
  `instalador\crear-instalador.bat` → `instalador\salida\NyxVoice-Setup-<versión>.exe`.

El código usa librerías multiplataforma, pero por ahora NyxVoice solo se publica y
prueba en Windows.

---

## Licencia y créditos

**NyxVoice** © 2026 Nyxtard. Todos los derechos reservados. Puedes usarlo gratis,
también para trabajo; no se permite venderlo ni redistribuirlo como propio. Lee
[LICENCIA-NYXVOICE.txt](LICENCIA-NYXVOICE.txt).

Incluye software de terceros, cada uno con su licencia
([LICENCIAS-DE-TERCEROS.txt](LICENCIAS-DE-TERCEROS.txt)):

- [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) — Hendrik Schröter (MIT / Apache 2.0)
- [FFmpeg](https://ffmpeg.org) 8.1, compilación LGPL v3
- Modelo AP-BWE para la reconstrucción de agudos (carpeta `ia`)

VB-Audio Virtual Cable es un programa de [VB-Audio](https://vb-audio.com) y se
descarga desde su página oficial; NyxVoice no lo incluye.

---

## Apoyar NyxVoice

NyxVoice es gratis y sin anuncios. Si te sirve, puedes apoyarlo en
**[Ko-fi](https://ko-fi.com/nyxtard)** ☕ — también desde la app, en «Acerca de».
