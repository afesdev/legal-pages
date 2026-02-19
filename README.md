# Anota – Páginas legales

Repositorio con las páginas legales de **Anota** para la Pantalla de consentimiento de OAuth de Google y uso público.

## Contenido

| Archivo | Descripción |
|--------|-------------|
| `index.html` | Portada con enlaces a Política de Privacidad y Condiciones del Servicio |
| `politica-privacidad.html` | Política de Privacidad |
| `condiciones-servicio.html` | Condiciones del Servicio |

## Desplegar en Vercel

1. Este repo es solo HTML estático. En [Vercel](https://vercel.com): **New Project** → Importar este repositorio.
2. No hace falta cambiar **Root Directory**: la raíz del repo ya es la carpeta correcta.
3. Deploy. Vercel servirá los archivos automáticamente.

## URLs resultantes (ejemplo)

Si el proyecto se llama `anota-legal`:

- Inicio: `https://anota-legal.vercel.app/`
- Política de Privacidad: `https://anota-legal.vercel.app/politica-privacidad.html`
- Condiciones del Servicio: `https://anota-legal.vercel.app/condiciones-servicio.html`

Usa los dos últimos enlaces en **Google Cloud Console** → APIs y servicios → Pantalla de consentimiento de OAuth (Política de privacidad y Términos del servicio).

## Contacto en los HTML

En ambos documentos legales aparece `soporte@anota.click`. Sustituye por tu correo real si es necesario.
