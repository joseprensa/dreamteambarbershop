# Revisión de artículos — 1 de diciembre de 2026

Estado: implementación local comprobada, pendiente de subir la rama y revisar un PR. Producción no se ha modificado en esta ronda.

Repositorio: `joseprensa/dreamteambarbershop`. Base: `f7aa945d1bb0589ac810921383948402461b6a49`, main al clonar. Rama: `codex/expand-barber-guides`. Firebase sigue siendo `dreamteambarbershop-99ca0`, con `public/` como salida estática. Booksy, FormSubmit, GA4 y AdSense conservan sus destinos/configuración.

## Seis guías nuevas

| Artículo | Contenido | Vista local |
|---|---|---|
| How to Explain the Haircut You Want | Fotos útiles, largo superior/laterales, rutina y confirmación antes de cortar | [Leer](http://127.0.0.1:4186/how-to-ask-for-a-haircut.html) |
| How to Tell When Your Haircut Needs Maintenance | Cambios de forma, esfuerzo al peinar y mantenimiento frente a crecimiento | [Leer](http://127.0.0.1:4186/when-to-get-a-haircut.html) |
| Preparing Your Child for a Barbershop Visit | Explicar la visita, elegir el momento, acordar el corte y comunicar necesidades de comodidad | [Leer](http://127.0.0.1:4186/kids-first-haircut.html) |
| Taper vs. Fade: What to Discuss With Your Barber | Altura, largo mínimo, conexión con la parte superior y referencias visuales | [Leer](http://127.0.0.1:4186/taper-vs-fade.html) |
| Choosing a Styling Product: Hold, Finish and Wash-Out | Acabado, fijación, aplicación y retirada del producto | [Leer](http://127.0.0.1:4186/styling-product-guide.html) |
| Growing Out a Short Haircut Without Losing the Plan | Objetivo, límites del recorte, ajustes de forma y etapas intermedias | [Leer](http://127.0.0.1:4186/growing-out-short-hair.html) |

## Seis guías revisadas

- `hairtipsandroots.html`: distingue eliminar puntas dañadas de acondicionar el pelo; añade un ejemplo de consulta para conservar largo.
- `hairtype.html`: separa necesidades del cuero cabelludo, textura y grosor; añade lectura de etiquetas y prueba de un cambio a la vez.
- `beardhealth.html`: organiza limpieza, comodidad de la piel, desenredado y forma. Retira la numeración incompleta anterior.
- `beardgrowth.html`: propone objetivos realistas y una consulta de contorno; no promete crecimiento ni plazos.
- `healthyscalp.html`: aporta un registro sencillo de productos/síntomas y diferencia cuidado cotidiano de evaluación profesional.
- `itchyscalp.html`: retira remedios caseros y recomendaciones de aceites como tratamiento; añade cuándo buscar atención y qué información llevar.

Cada guía tiene cinco secciones, índice accesible sin JavaScript, unos dos o tres minutos de lectura, fecha real de revisión, enlaces internos y una llamada a reservar. Se conserva el inglés del sitio. Los textos tienen entre 359 y 415 palabras; la revisión prioriza decisiones prácticas, ejemplos y límites claros, sin atribuir una revisión médica o autoría profesional ficticia.

El índice muestra doce guías en cuatro categorías. La portada conserva seis tarjetas seleccionadas. El menú muestra dos lecturas por categoría y un enlace a todas las de ese tema; en móvil puede desplazarse sin ocultar los últimos destinos. Sitemap, canonical, descripciones y datos estructurados reflejan las nuevas rutas. Las seis URLs editoriales anteriores siguen activas; los cuatro textos legales de origen permanecen idénticos.

Se reutilizan fotos existentes con descripciones visuales comprobadas. Se elimina la foto de aceite del artículo de picor y sus dos WebP sin uso; ese artículo usa una imagen existente del cuero cabelludo. Se retiran también su entrada de manifiesto y su insumo del optimizador. No hay librerías, servicios ni scripts nuevos en el sitio.

## Fuentes consultadas

Las afirmaciones sobre piel y cabello incluyen enlaces de lectura en los artículos correspondientes; son orientación general de cuidado, sin diagnóstico ni tratamiento personalizado.

- [AAD: Tips for healthy hair](https://www.aad.org/public/everyday-care/hair-scalp-care/hair/healthy-hair-tips)
- [AAD: Hair styling without damage](https://www.aad.org/public/diseases/hair-loss/hair-care/styling)
- [AAD: A dermatologist’s top tips for a healthy beard](https://www.aad.org/public/everyday-care/skin-care-secrets/face/healthy-beard)
- [AAD: Is your dry scalp something more serious?](https://www.aad.org/public/everyday-care/hair-scalp-care/scalp/dry-scalp-conditions)
- [AAD: 10 reasons your scalp itches and how to get relief](https://www.aad.org/public/everyday-care/itchy-skin/itch-relief/relieve-scalp-itch)
- [AAD: How to treat dandruff](https://www.aad.org/public/everyday-care/hair-scalp-care/scalp/treat-dandruff)
- [Wahl: guía ilustrada de corte y degradado](https://wahlusa.com/media/wahl-home-haircutting.pdf)
- [Cleveland Clinic: Is Olive Oil Good for Your Hair?](https://health.clevelandclinic.org/olive-oil-for-hair)

## Comprobaciones

- Build y comprobador estático: 19 HTML, títulos únicos, 817 referencias locales, 54 enlaces Booksy verificados y cero assets huérfanos. Presupuestos de HTML/CSS/JS/WebP respetados.
- Chrome 158, Playwright 1.65.2 externo al proyecto: 28 grupos aprobados. Índice y doce artículos a 320/390/768/1440 px (52 combinaciones), portada a cuatro anchos y menú ampliado a 320/390 px.
- Texto fuente completo conservado en el HTML generado; comparación adicional de las cuatro políticas con la base Git sin diferencias de contenido.
- Índices por temas, relacionados, galería/teclado, menú, validación de email, medición de reservas con stub y consentimiento, navegación sin JS, 404 y archivos técnicos.
- Cero errores JavaScript o recursos locales fallidos. Todos los destinos externos y métodos diferentes de GET bloqueados en las pruebas; no se enviaron formularios, reservas, eventos reales ni impresiones publicitarias.
- Inspección visual adicional de índice y guía nueva en el navegador integrado. Capturas y resultado: `docs/evidence/2026-12-01/content/`.

Esta ronda no mide Lighthouse público, tráfico, posiciones, reservas completadas ni ingresos. No se garantizan mejoras de AdSense ni de indexación por añadir contenido.

## Publicación y reversión

Para subir la rama falta una sesión GitHub con escritura: la conexión devuelve `push:false` y el navegador muestra “Sign in”. Se prepara `docs/PULL_REQUEST_DRAFT.md`; no se crea un PR ficticio ni se usa otra cuenta/repositorio.

Tras subirla: abrir PR contra main, dejar que el workflow valide y cree el preview Firebase aislado de siete días, comprobarlo y presentar SHA/PR/preview al propietario. El usuario exige aprobación final antes de producción en su prompt maestro, apartado “Fase 3 — Pruebas y publicación”. No se ha solicitado ni recibido esa aprobación para esta ronda.

Riesgo principal: cambian títulos y texto de seis URLs existentes; buscadores y lectores deben reevaluarlos. Las páginas nuevas heredan la integración publicitaria de los artículos existentes, por lo que las posiciones automáticas se deben observar después del despliegue. El índice sigue sin cargar AdSense. No se alteran ajustes de cuenta, consentimiento, DNS ni hosting.

Reversión: si aún no se publica, cerrar el PR conserva la versión actual. Si se publica y hay una regresión, restaurar la release Firebase anterior del site correcto. Alternativa de código: crear un revert del merge de este PR, reconstruir y validar antes de desplegar. La base recuperable es el SHA completo indicado arriba; evitar reset/force-push sobre main.


## Autorización recibida — 11 de diciembre de 2026

El propietario solicitó expresamente «publica los nuevos articulos». Esta aprobación sustituye el estado pendiente de aprobación descrito arriba para la ronda editorial. Se completa la subida/PR y se ejecuta el workflow manual con su SHA revisado. La prueba de chips de AdSense permanece sin iniciar y requiere su aprobación separada. La bitácora de publicación registrará el resultado real y sus verificaciones.
