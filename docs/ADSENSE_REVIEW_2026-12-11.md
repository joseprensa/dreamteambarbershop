# Revisión de AdSense — 11 de diciembre de 2026

Alcance exclusivo: `dreamteambarbershop.com`. El propietario pidió mejoras en Google AdSense y confirmó este dominio. La cuenta se revisó por la interfaz del navegador; las cifras financieras, identidad y datos privados permanecen en el chat y no se exportan a este repositorio.

## Estado comprobado

- Informe filtrado al dominio: 11 de noviembre–10 de diciembre de 2026, comparado con 12 de octubre–10 de noviembre de 2026. Se revisaron plataformas y formatos. El informe Top pages no devolvió resultados: no atribuir rendimiento a URLs concretas a partir de ese informe vacío.
- Se consultó el centro de políticas. Auto ads y Auto optimize estaban activos; Auto optimize tenía 50% de tráfico, aplicación automática del ganador y cero tipos bloqueados. Estos ajustes globales no se modificaron.
- Configuración leída: banners activos, multiplex desactivado, seis como máximo de banners; enlaces y chips de intención activos y anclas de intención desactivadas. Anclas normales y viñetas activos. Se conservaron las doce áreas excluidas ya existentes.
- El preview insertaba un chip junto al texto inicial y mostraba un banner dentro de una tarjeta de servicio. No se hicieron clics en publicidad real.
- El ads.txt público coincide con el publisher existente. El sitemap tiene seis guías editoriales; la guía nueva `how-to-ask-for-a-haircut.html` sigue devolviendo 404. La rama editorial local permanece sin publicar; esto se verificó mediante HTTP sin ejecutar scripts.

Evidencia pública sin datos de cuenta: `evidence/2026-12-11/public-adsense-check.json`.

## Borrador preparado: una sola variable

Nombre en la interfaz: **Dream Team - Sin chips - 2026-12-11**.

- Original: chips de intención activos.
- Variante: únicamente `Allow ad intent chips to be placed at the end of paragraphs on your pages` desactivado. Los enlaces de intención siguen activos y las anclas de intención siguen desactivadas.
- Se conservan banners, separación existente, formatos superpuestos y áreas/páginas excluidas.
- La confirmación muestra una división del 50% de tráfico y un plazo de 90 días.
- `Automatically choose winner?` se dejó desactivado para esta prueba manual. Esto no desactiva la aplicación automática de otras pruebas que Google pueda gestionar por Auto optimize.
- La vista previa dejó de mostrar los chips junto a los párrafos; el último botón **Run experiment** no se pulsó. No se creó ni activó un experimento con esta sesión.

Hipótesis: comprobar si reducir las interrupciones visuales de los chips compensa su ingreso y mejora la experiencia. La prueba puede bajar los ingresos; no constituye una mejora económica demostrada. Evaluar el resultado de ingresos del sitio en el experimento y las señales disponibles de lectura/reservas. Un clic hacia Booksy no es una reserva. Con poco tráfico no fijar un ganador tras unos días ni prometer que habrá evidencia concluyente.

Reversión, si se aprueba y ejecuta: usar **Keep original** en el experimento para conservar la configuración inicial. [Google explica el seguimiento y la reversión](https://support.google.com/adsense/answer/6321880?hl=en).

## Restricción observada en el control de densidad

Se exploró un borrador de densidad que se descartó íntegramente antes de preparar el actual. El control de máximo de banners tenía rango 6–16: no permitía una variante de cuatro. El ajuste heredado de separación mostraba índice 3 y 830px; una interacción normal en la pista produjo índice 20 y 220px. No asumir una correspondencia lineal con el valor heredado ni intentar forzar atributos/estado interno. Se salió con **Discard**: ninguno de esos valores se guardó en producción o en el borrador actual.

## Paso pendiente y autorización

El prompt maestro del propietario exige no alterar cuentas sin aprobación expresa y pedir aprobación final antes de cambios en producción. La prueba afectaría al tráfico real: presentar el único cambio, el posible descenso de ingresos y la reversión, y obtener la aprobación final antes de **Run experiment**. No confundir preparar la interfaz con activar la prueba.

Al retomar, leer la pestaña y comprobar el dominio, nombre y ganador automático desactivado. Si el borrador se perdió, reconstruirlo desde la configuración vigente y verificar que solo cambie la opción de chips. Tras aprobarse, pulsar **Run experiment** y verificar un estado de ejecución real; registrar identificador/fecha/alcance sin copiar datos financieros al repo público. No iniciar otra prueba ni aplicar un ganador automáticamente para resolver un fallo de navegación.

Las guías nuevas siguen en la rama local. Su publicación requiere completar el acceso/PR/preview y su aprobación de producción independiente; la autorización de esta prueba no sustituye esa publicación.
