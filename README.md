# Propital · home real con recorrido en video

Maqueta para revisión interna: es la home actual de propital.com con su portada reemplazada por un recorrido en video que avanza con el scroll. Parte de una imagen estática y pasa al video (fachada, entrada a un departamento y vista de la ciudad con la cordillera). Todo lo demás (proyectos, cifras, servicios, simulador, pie) es el contenido y diseño reales del sitio, capturados a la fecha de la maqueta. El menú y la barra de puntos aparecen al terminar el recorrido.

- El edificio del video fue **generado con IA** y no corresponde a un proyecto real. Esta versión no lleva rótulo en pantalla: antes de usarla fuera de revisión interna hay que agregar "Imágenes referenciales" y el aviso correspondiente.
- Es una captura estática: los componentes que dependen de JavaScript del sitio (menú móvil, carruseles, simulador interactivo) no responden.
- Imágenes de proyectos y precios cargan desde propital.com; son referenciales y cambian con el catálogo.
- Sin formularios; los botones de contacto llevan a https://www.propital.com/contacto.
- Archivos: `index.html`, `recorrido-hd-v3.mp4` (escritorio, 1080p), `recorrido-m-v3.mp4` (celular, vertical 9:16), imágenes de arranque `hero-*`, `fonts/` y `vercel.json` (caché larga; al cambiar un video, cambia el sufijo de versión).


## Efectos de scroll
La maqueta carga el JS real de propital.com (hidratado sobre el HTML capturado): se mantienen los efectos de scroll del sitio (escenario fotografico fijo por escena, barra de lectura, contadores, guia lateral, menu movil). La analitica de terceros (PostHog, GA, Pixel) queda bloqueada por CSP.

<!-- redeploy 2026-12-17T01:57:23Z -->
