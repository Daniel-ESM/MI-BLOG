# Cómo probar este borrador y siguientes pasos

He creado un borrador del sitio en la rama `feature/portfolio-daniel` con una estructura mínima y lógica para cargar tus medios desde Google Drive.

Qué contiene el commit

- `index.html`: página principal con hero, sección About y Media.
- `assets/css/style.css`: estilos básicos.
- `assets/media.js`: archivo de configuración donde debes pegar los FILE_IDs de tus archivos en Drive.
- `about.md`: marcador de posición para tu About (yo puedo convertir tu Google Doc y hacer commit del Markdown si me lo indicas).

Cómo ver la página localmente / en GitHub Pages

1. Si quieres ver la página directamente en GitHub Pages:
   - Ve a Settings → Pages del repositorio y activa Pages desde la branch `feature/portfolio-daniel` (o mergea la rama a `main` y activa Pages desde `main`).
   - GitHub generará la página y te dará la URL pública.

2. Para una vista rápida sin activar Pages puedes usar la vista del archivo `index.html` en la rama (GitHub muestra un preview básico), o clonar el repo y abrir `index.html` en tu navegador.

Qué debes hacer ahora (pasos sencillos)

1. Sustituye los placeholders en `assets/media.js` con los FILE_IDs reales de tu carpeta Drive:
   - `imageId`: FILE_ID de la imagen de portada.
   - `audios`: array con objetos `{ fileId: 'FILE_ID', title: 'Nombre' }`.
   - `videos`: array con objetos `{ fileId: 'FILE_ID', title: 'Nombre' }`.

2. Si quieres que convierta tus audios a MP3 y los suba como nuevos archivos en Drive, sube los MP3s a la carpeta (o súbelos tú con ffmpeg) y pégame los FILE_IDs; yo haré update del PR para usarlos.

3. Revisión y PR:
   - Ya estoy en la rama `feature/portfolio-daniel`. Puedo continuar y terminar la integración (convertir About, optimizar imágenes, generar WebP/varios tamaños si me pasas la imagen original) o esperar tus MP3s para mejorar compatibilidad.

Necesitas ayuda para extraer FILE_IDs desde tus enlaces de Drive?

- Pega aquí el enlace "Obtener enlace" que te da Drive y yo extraigo el FILE_ID y lo coloco en `assets/media.js` por ti.

Si quieres que continúe ahora, dime si quieres que yo:
- Reemplace los placeholders con los FILE_IDs (pégamelos aquí) y haga commits finales (sí/no).
- Convierta y optimice la imagen de portada en varios tamaños (si me das el fichero original) (sí/no).

