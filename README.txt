NUTRIIQ 4.0 — PAQUETE DE ACTUALIZACIÓN

Archivos incluidos:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg

IMPORTANTE ANTES DE ACTUALIZAR
1. Conserva la copia JSON que has exportado desde NutriIQ 3.0.
2. No borres los datos de Safari/Chrome ni el almacenamiento del navegador.
3. Esta versión mantiene la clave local nutriiq-data-v1 para intentar conservar los datos existentes.
4. La primera carga añade el perfil de pareja si falta; comienza vacío y separado del perfil principal.
5. La restauración de copias se mantiene disponible desde Ajustes.

MEJORAS IMPLEMENTADAS EN ESTA ENTREGA
- Creación automática del segundo perfil si no existe, con selección independiente.
- Exportación/importación compatible con el contenedor de perfiles y con copias de un solo perfil.
- Pantalla de sesión independiente a pantalla completa para fuerza, WOD y HYROX.
- Inicio directo de WOD/HYROX generado (ya no se limita a copiar estaciones al cuadro de texto).
- Cronómetro de sesión, pausa/reanudación y registro de estaciones, cargas/resultados y parciales.
- Guardado de resultados en el historial al finalizar.
- Nuevos campos de medidas corporales: cuello, cintura baja, cadera, pecho, brazo y muslo.
- Gráficas sencillas de peso, cintura y grasa cuando existen al menos dos registros.
- Nueva versión de caché del service worker.

PENDIENTE / NO INCLUIDO AÚN
- IA generativa externa real. El asistente sigue siendo local; conectar un modelo requiere backend seguro y configuración explícita de API/coste.
- Sincronización entre distintos iPhone. Los datos siguen siendo locales por navegador/dispositivo.
- Fotografías de progreso y paneles analíticos avanzados.
- Prueba real de restauración con la copia personal del usuario: no importar hasta conservar una copia adicional.

La sintaxis JavaScript se ha comprobado con Node.js. Esto no sustituye las pruebas funcionales en Safari/iPhone.
