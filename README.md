# Portfolio

Sitio estático de Matías Cipriano. HTML, CSS y JavaScript, sin framework y sin paso de build. Se puede abrir `index.html` directo en el navegador.

## Editar el contenido

El texto está en `index.html`.

La antigüedad en PagoTIC sale de `script.js`, usando el atributo `data-desde` de `#antiguedad` (`2022-07-04`). Esa fecha no se muestra: en la página solo se ve el tiempo transcurrido, en años, meses, días, horas, minutos y segundos. Las unidades en cero se omiten, salvo los segundos. El texto de adentro del elemento es el respaldo si JavaScript no corre; si cambiás `data-desde`, actualizá también ese texto.

Con la página abierta, el valor se refresca solo cada segundo mientras la pestaña está visible. Si el sistema pide menos movimiento, queda el valor de ese momento y no sigue actualizándose.

Para probar el cálculo: `node tests/antiguedad.js`.

Las certificaciones están en `#certificaciones` de `index.html`, con los logos en `assets/` (`assets/GenAI-logo.png` y `assets/UTN-logo.png`) y los enlaces externos de verificación. Para sumar otra certificación, duplicá uno de los `<li>` dentro de `.tarjetas`.

El pie (rock, la línea del alambre y el cierre) está al final de `index.html`. Colores y tipografía, en `styles.css`.

## GitHub Pages

En el repositorio: Settings > Pages > Deploy from a branch > main / root.

`.nojekyll` está para que Pages publique los archivos como están, sin pasarlos por Jekyll. Después del merge a `main`, el sitio queda en `https://barduek.github.io/portfolio/`.
