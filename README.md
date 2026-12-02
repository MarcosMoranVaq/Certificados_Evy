# Generador de constancias — GitHub Pages

Aplicación estática en HTML, CSS y JavaScript. Usa `pdf-lib` desde CDN para escribir el nombre del alumno sobre la primera página de la plantilla PDF, sin rasterizarla. La plantilla original se conserva como fondo vectorial/imagen y los elementos preexistentes no se redibujan.

## Archivos que debes subir

En la **raíz** del repositorio:

```text
tu-repositorio/
├── index.html
└── plantilla.js      (contiene la plantilla PDF incrustada)
```

La plantilla va incrustada en `plantilla.js`, así que no se necesita servidor ni que el alumno seleccione archivos. `Agradecimiento.pdf` es solo el original por si necesitas regenerar `plantilla.js`.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube `index.html` y `Agradecimiento.pdf` a la raíz del repositorio y confirma los cambios (*Commit changes*).
3. En el repositorio, abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` (o la rama que uses) y la carpeta `/(root)`. Pulsa **Save**.
6. Espera a que GitHub Pages publique el sitio. Abre la URL que aparece en esa misma sección.

## Ajustar la posición del nombre

Abre la página publicada y despliega **Ajuste fino de posición y tamaño**:

- **X**: centro horizontal del nombre, en puntos PDF, medido desde el borde izquierdo.
- **Y**: línea base del texto, en puntos PDF, medida desde el borde inferior.
- **Ancho máximo**: ancho disponible para el nombre. La aplicación reduce el tamaño de letra automáticamente si hace falta.
- **Tamaño máximo**: tamaño de letra inicial en puntos.

Los valores iniciales (`X=862`, `Y=316`, ancho 840, tamaño 44) ya están calibrados para la plantilla de 1728×1296 pt (centro de la línea punteada). Ajusta X/Y unos puntos y vuelve a generar hasta que el nombre quede centrado sobre la línea amarilla. Los cambios se aplican al siguiente PDF generado; no modifican la plantilla original.

## Probar en Visual Studio Code

Puedes abrir `index.html` directo o con **Live Server**; ambos funcionan.

## Notas

- La plantilla debe ser un PDF válido y contener al menos una página.
- Se usa la primera página de la plantilla y se conserva el tamaño/orientación que tenga el PDF.
- El navegador necesita conexión a internet para descargar `pdf-lib` desde jsDelivr.
- El nombre se procesa localmente en el navegador; no se envía a un servidor.
- Para obtener el mejor resultado, usa la plantilla PDF original/exportada en alta calidad, no una captura de pantalla.
