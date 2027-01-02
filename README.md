# Firma-SVL

## Clonar el repositorio y activar GitHub Pages

### 1. Clonar el repositorio
1. En GitHub, abre el repositorio y haz clic en **<> Code** para copiar la URL (HTTPS o SSH).
2. Abre tu terminal, ve a la carpeta donde guardas tus proyectos y ejecuta:
   ```bash
   git clone [https://github.com/TU-USUARIO/TU-REPO.git](https://github.com/TU-USUARIO/TU-REPO.git)
   cd TU-REPO

## Añadir o actualizar jugadores

El widget lee automáticamente la plantilla desde Dropbox (`kob.txt`) y construye las tarjetas de forma dinámica en un contenedor de `240px` de alto, con bucle infinito, arrastrar y soltar (`pointerdown`/`pointermove`/`pointerup`), soporte para rueda (`wheel`) y pausa al pasar el cursor.

### 1. Actualizar la lista de jugadores
1. Abre `kob.txt` en Dropbox y añade o edita la entrada del jugador siguiendo el formato existente del archivo.
2. Guarda los cambios; el widget se actualizará automáticamente en el siguiente ciclo de carga.

### 2. Preparar la foto del jugador (`fotos/`)
Para mantener la estética de cromo y evitar cortes de cabeza o bordes rotos:

- **Formato y fondo:** guarda el retrato en `fotos/` preferiblemente como **PNG con canal alfa limpio** (sin fondo sólido ni halos blancos/negros alrededor del pelo, manos o brazos).
- **Cascada de extensiones:** si no hay un `.png` disponible, el sistema busca en cascada `.jpg`, `.jpeg` y `.webp`.
- **Fallback automático:** si no existe ninguna imagen para el jugador, se muestra un marcador de posición con sus iniciales.
- **Equipación coherente:** si partes de una foto con otra camiseta, unifica el diseño visual usando la misma equipación de referencia del repositorio antes de subirla (y verifica en el foro que la camiseta corresponda a la temporada vigente).

### 3. Revisión visual en el carrusel
- Comprueba que el encuadre funcione dentro del contenedor al `90%` de altura.
- Si notas recorte en la coronilla o restos de fondo en los bordes, ajusta `object-position` y `scale` en la regla CSS correspondiente de la tarjeta en lugar de recortar agresivamente el PNG original.
