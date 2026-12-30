# Mi Agenda

Agenda personal de Alan García: semana, mes, año, hábitos, pendientes, repaso del día y avisos en el celular.

**Abrir la agenda:** https://alanmgarciag1-punto.github.io/mi-agenda/

## Cómo funciona
- **Página:** un solo archivo `index.html`, publicado con GitHub Pages.
- **Datos:** Supabase (tablas protegidas; solo la cuenta de Alan puede leer y escribir).
- **Sincronización en vivo:** lo que se cambia en un equipo aparece al instante en los demás.
- **Avisos:** app instalable en el iPhone (`manifest.json`, `sw.js`) con notificaciones enviadas por una función de Supabase.
- **Mantener activa:** `.github/workflows/mantener-activa.yml` hace una consulta cada 3 días para que Supabase no se pause.

## Archivos
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La agenda completa |
| `sw.js` | Recibe y muestra los avisos |
| `manifest.json` | Permite instalarla como app |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Íconos de la app |

Última actualización: 30 de diciembre de 2026.
