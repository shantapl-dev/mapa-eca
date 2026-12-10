# Respaldo de datos ECA
- `escuelas.json` (raíz) es la fuente única de datos: la leen el mapa y el bot, y la editan los responsables.
- Cada edición queda como un commit ("ECA: <nombre> actualizó <escuela>"). El historial de Git conserva todas las versiones.
- Esta carpeta guarda una copia diaria (acción de GitHub) además de la de hoy.
- Para restaurar: abrir el archivo de la fecha deseada, copiar su contenido y pegarlo en `escuelas.json`, o pedírselo a Claude.
