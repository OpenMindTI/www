# OpenMind — www.openmind.com.ar

Sitio público de **OpenMind**, publicado con GitHub Pages en https://www.openmind.com.ar.

| Archivo | Ruta publicada | Descripción |
|---|---|---|
| `index.html` | `/` | Landing con el logo y animación de red neuronal. |
| `politica-de-privacidad.html` | `/politica-de-privacidad` | Política de Privacidad (requerida por Google para el uso de sus APIs vía OAuth). |
| `terminos-del-servicio.html` | `/terminos-del-servicio` | Términos del Servicio (requeridos por Google para el uso de sus APIs vía OAuth). |
| `assets/` | `/assets/` | Logo, favicon y estilos compartidos (`site.css`). |
| `CNAME` | — | Dominio personalizado de GitHub Pages. |

Las URLs sin `.html` las resuelve GitHub Pages, así que `/politica-de-privacidad` sigue funcionando igual que en el sitio anterior de Google Sites.

Los borradores del sitio corporativo están en el repositorio privado `OpenMindTI/wwwpre`.

## Ver localmente

```bash
python -m http.server 8000
# abrir http://localhost:8000/
```

Contacto de privacidad: privacy@openmind.com.ar
