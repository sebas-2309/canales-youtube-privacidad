# Resumen público de los canales

`resumen.json` alimenta el widget de Android de los canales. Lo genera cada 2 horas, y cada vez que cambia el estado de un video, una acción de GitHub del repositorio privado de los canales (`widget-resumen.yml`). Esta rama se reemplaza en cada publicación.

Solo contiene datos que ya son públicos en YouTube (suscriptores, vistas, último video publicado) y el estado del video de hoy de cada canal, sin títulos de videos que no han salido.
