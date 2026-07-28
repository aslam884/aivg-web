# AIVG-WEB

Sitio web corporativo estático de **AIVG S.A.S. — AECOM Inversiones Visión Global S.A.S.**, reorganizado para funcionar en GitHub Pages sin frameworks ni dependencias externas.

## Estructura

```text
AIVG-WEB/
├── index.html
├── nosotros.html
├── servicios.html
├── portafolio.html
├── contacto.html
├── privacy.html
├── data-treatment.html
├── terms.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── manifest.webmanifest
├── .nojekyll
├── AUDITORIA-TECNICA.md
└── assets/
    ├── css/
    │   ├── style.css
    │   ├── responsive.css
    │   └── animations.css
    ├── js/
    │   ├── app.js
    │   ├── slider.js
    │   └── contact.js
    ├── images/
    ├── icons/
    ├── fonts/
    └── videos/
```

## Publicación en GitHub Pages

1. Cree un repositorio, por ejemplo `AIVG-WEB`.
2. Suba **el contenido de esta carpeta** a la rama `main`.
3. En GitHub abra **Settings → Pages**.
4. En **Build and deployment**, seleccione **Deploy from a branch**.
5. Seleccione la rama `main` y la carpeta `/ (root)`.
6. Guarde y espere la URL de publicación.

Las rutas de CSS, JavaScript, imágenes y páginas son relativas, por lo que funcionan tanto en un dominio propio como en una ruta de proyecto del tipo `usuario.github.io/AIVG-WEB/`.

## Dominio corporativo

Los metadatos SEO, `robots.txt` y `sitemap.xml` usan como URL de producción:

```text
https://www.inversionesvisionglobal.com/
```

Cuando el dominio esté configurado en GitHub Pages, cree el archivo `CNAME` desde la interfaz de GitHub o agregue uno que contenga:

```text
www.inversionesvisionglobal.com
```

Antes de activar el dominio, configure los registros DNS indicados por GitHub. No se incluye un archivo `CNAME` automático para evitar bloquear una publicación de prueba en `github.io` cuando el DNS aún no esté listo.

Si se publicará únicamente bajo `github.io`, sustituya el dominio de producción en:

- etiquetas `canonical` y Open Graph de las páginas HTML;
- `robots.txt`;
- `sitemap.xml`;
- datos estructurados JSON-LD.

## Formularios

GitHub Pages no ejecuta PHP ni un backend. Los formularios:

- validan campos en el navegador;
- preparan un mensaje para WhatsApp;
- permiten preparar un correo mediante `mailto:`;
- no almacenan información en el servidor del sitio;
- incorporan un campo honeypot básico contra automatización.

Para registrar oportunidades automáticamente se recomienda integrar un servicio de formularios o una API segura, sin exponer claves en el repositorio.

## Contenido que debe validarse antes de producción

- NIT y datos societarios oficiales.
- Titularidad del dominio y correos corporativos.
- Políticas legales con asesoría jurídica colombiana.
- Certificaciones vigentes y alcance de cada certificado.
- Fotografías propias, autorizaciones y experiencia contractual verificable.
- Enlaces oficiales de redes sociales.

## Pruebas locales

Desde la carpeta raíz:

```bash
python -m http.server 8000
```

Abra `http://localhost:8000/`. No pruebe el sitio abriendo los archivos con `file://`, porque el comportamiento puede diferir del entorno de GitHub Pages.

## Validación incluida

La entrega fue revisada con auditoría estática, comprobación de sintaxis JavaScript, servidor HTTP local y pruebas automatizadas en Chromium para escritorio y móvil. El resultado final fue:

- 9 páginas HTML: 0 errores y 0 advertencias estructurales.
- 3 módulos JavaScript: sintaxis válida.
- 21 rutas HTTP representativas: estado 200.
- Pruebas de navegación, diálogos, portafolio y formularios: 0 errores de consola.

Consulte `AUDITORIA-TECNICA.md` para el detalle y las limitaciones de Lighthouse.

## Mantenimiento

- Mantenga nombres de archivo en minúsculas y sin espacios.
- Use rutas relativas, por ejemplo `assets/images/archivo.webp`.
- Comprima nuevas imágenes en WebP y conserve un JPG de respaldo cuando sea necesario.
- Añada dimensiones, `alt`, `loading="lazy"` y `decoding="async"` a las imágenes nuevas.
- Actualice `sitemap.xml`, canonical y datos estructurados al crear páginas.
- No publique credenciales, tokens, llaves API ni datos personales en el repositorio.
