# NutriIQ

Aplicación web progresiva (PWA) personal para iPhone. Incluye registro de alimentación, objetivos de calorías y macronutrientes, generador orientativo de menú semanal, lista de compra, favoritos, constructor de rutinas de fuerza, WOD funcional, sesiones HYROX, registro de resultados, seguimiento corporal y copias JSON.

## Archivos
- `index.html`: aplicación completa.
- `manifest.webmanifest`: configuración instalable.
- `sw.js`: caché offline de la aplicación.
- `icon.svg`: icono.

## Publicación en GitHub Pages
1. Abre el repositorio `NutriIQ` en GitHub.
2. Sube estos cuatro archivos a la raíz del repositorio. El archivo principal debe llamarse exactamente `index.html`.
3. En **Settings → Pages**, configura **Deploy from a branch**, rama `main`, carpeta `/(root)` y guarda.
4. Espera a que GitHub Pages publique el sitio y abre la URL del repositorio.
5. En iPhone, abre la web con Safari → Compartir → Añadir a pantalla de inicio.

## Datos y copias
Los datos se guardan en `localStorage` del navegador/dispositivo. Usa **Ajustes → Exportar copia de seguridad JSON** con regularidad. La copia no se sincroniza automáticamente con iCloud. No borres los datos de Safari sin exportar antes.

## Importante
Los cálculos nutricionales son estimaciones generales. El menú es una propuesta editable, no una dieta clínica ni un cálculo automático de gramajes. Comprueba cantidades, ingredientes y alérgenos. Esta versión no sincroniza datos entre dispositivos ni consulta bases de datos externas de alimentos o ejercicios.
