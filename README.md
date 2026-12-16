# NutriIQ 2.0

Aplicación web progresiva (PWA) personal para iPhone, con almacenamiento local.

## Incluye
- Panel de inicio con resumen diario de calorías, proteína, peso y entrenamientos.
- Biblioteca de alimentos con valores orientativos por 100 g, categorías, búsqueda y filtros por tienda.
- Registro de alimentos con cálculo automático de kcal y macros según gramos.
- Alimentos propios y favoritos.
- Generador orientativo de menú semanal editable y sustitución de alimentos de la misma categoría.
- Lista de la compra.
- Biblioteca de ejercicios con filtros por modalidad y material.
- Generador de rutinas de fuerza según división, días, duración y material disponible.
- Constructor manual de rutinas.
- Generador funcional y HYROX, registro de resultados.
- Seguimiento corporal, historial, mejores cargas y copias JSON.
- Migración compatible con la clave `nutriiq-data-v1` y el esquema de datos de NutriIQ 1.0.

## Actualización segura desde NutriIQ 1.0
1. Antes de actualizar, abre NutriIQ 1.0 en el mismo navegador y dispositivo donde están tus datos.
2. Entra en **Ajustes → Exportar copia de seguridad JSON** y guarda el archivo en Archivos/iCloud Drive.
3. En GitHub, abre el repositorio NutriIQ y sustituye los archivos de la raíz por los cuatro archivos incluidos: `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg`.
4. Mantén el mismo repositorio, la misma URL de GitHub Pages y la misma rama/carpeta de publicación. No crees otro repositorio ni cambies el dominio si quieres conservar el almacenamiento local del navegador.
5. Espera a que GitHub Pages termine el despliegue. Abre la URL en Safari y recarga. Si aparece la versión anterior, cierra la pestaña, vuelve a abrirla y recarga una vez más para que el nuevo service worker actualice la caché.
6. Comprueba perfil, registros, rutinas, mediciones e historial. Conserva el JSON hasta verificarlo todo.

La aplicación mantiene la clave local `nutriiq-data-v1`; el nuevo código amplía el esquema sin eliminar los campos existentes. La copia JSON es una protección adicional, no debe omitirse.

## Archivos
- `index.html`: aplicación completa.
- `manifest.webmanifest`: configuración PWA.
- `sw.js`: caché offline versión 2.
- `icon.svg`: icono.

## Límites importantes
- Los datos se almacenan en `localStorage` del navegador y no se sincronizan automáticamente entre Safari, Chrome ni dispositivos. Usa siempre el mismo navegador y origen para acceder a los mismos datos.
- Los valores nutricionales son referencias orientativas por 100 g, no una base de datos oficial de marcas. Comprueba las etiquetas del producto, especialmente en alimentos envasados, y diferencia peso crudo/cocinado y escurrido.
- El menú generado es una propuesta inicial y sus gramajes no garantizan por sí solos el cumplimiento exacto de objetivos. Revisa las sumas y adapta según producto y preparación.
- Las rutinas son propuestas generales; ajusta cargas, técnica, volumen y descansos a tu nivel, material y estado físico.
