# Tema Shopify "Nurve": plantilla para una tienda de un solo producto

Tema de Shopify hecho a mano para vender **un solo producto** con una página de producto larga, pensada para tráfico de anuncios: portada, página de producto tipo embudo, carrito lateral, packs con descuento, reseñas, FAQ, comparativa y páginas legales en español (España).

Viene con los textos de Nurve, una pulsera despertador que vibra, como ejemplo. Cámbialos por los tuyos.

---

## 1. Lo que necesitas

| Qué | Para qué | Precio |
| --- | --- | --- |
| Cuenta de Shopify | La tienda. Para probar, una "development store" gratis en [Shopify Dev](https://dev.shopify.com). Para vender, una tienda normal con plan | Prueba gratis / plan para vender |
| Cuenta de GitHub | Tener tu copia del tema | Gratis |
| Claude Code o Claude Cowork | Que Claude haga los cambios por ti | Con tu plan de Claude |
| Node.js + Shopify CLI | Subir los cambios desde tu ordenador (opcional si usas la conexión con GitHub) | Gratis |

## 2. Instalación paso a paso (Mac)

Pega esto en la Terminal, una línea cada vez:

```bash
# 1. Homebrew (si no lo tienes)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Node.js, Git y Shopify CLI
brew install node git
npm install -g @shopify/cli@latest

# 3. Claude Code
npm install -g @anthropic-ai/claude-code

# 4. Descarga el tema (cambia la URL por la de tu copia)
git clone https://github.com/<USUARIO>/<REPO>.git mi-tienda
cd mi-tienda
```

En Windows: instala Node.js desde nodejs.org y Git desde git-scm.com, y luego los mismos comandos `npm install` y `git clone`.

## 3. Ponerlo en tu tienda

Elige **una** de las dos formas:

**A. Conectar GitHub (la más fácil, sin terminal)**
1. En tu GitHub, haz tu propia copia de este repositorio (botón **Fork**, o pide que te lo transfieran).
2. En Shopify: **Tienda online → Temas → Añadir tema → Conectar desde GitHub**, elige el repositorio y la rama `main`.
3. Cada cambio que subas a GitHub aparece solo en ese tema. Y lo que cambies en el editor de Shopify se guarda en GitHub.

**B. Con Shopify CLI**
```bash
shopify theme push --store TU-TIENDA.myshopify.com --unpublished --theme "Mi tema"
```
La primera vez se abre el navegador para iniciar sesión. Copia el enlace de vista previa que te da al final.

## 4. Lo que tienes que crear en el panel de Shopify

El tema es solo el diseño. Esto vive en la tienda y hay que hacerlo a mano:

1. **El producto**: Productos → Añadir producto. Título, precio, fotos, estado **Activo**. En "Listado en motores de búsqueda" pon el identificador de URL `nurve-wristband` (o cambia ese nombre en `templates/index.json`, ver `CLAUDE.md`). En "Plantilla de tema" elige **funnel**.
2. **Packs**: si quieres "2 por X €", crea en Descuentos un descuento automático "Importe de descuento en productos" con cantidad mínima, y pon el mismo importe en el tema (ver `CLAUDE.md`, "Packs").
3. **Menú**: Tienda online → Navegación (o Contenido → Menús) → Main menu.
4. **Páginas**: en Tienda online → Páginas crea una página por cada plantilla del tema y elígela en "Plantilla de tema": `page.legal-notice` (aviso legal, con identificador `aviso-legal`), `page.cookies`, `page.contact`, `page.about`, `page.withdrawal` (formulario de desistimiento) y `page.track-order` (seguimiento del pedido). Las políticas (privacidad, devoluciones, envío, condiciones) van en Configuración → Políticas.
5. **Imágenes**: algunas fotos de la tienda original estaban en el panel de Shopify, no en el tema, y saldrán vacías. Súbelas desde el editor del tema (Tienda online → Temas → Personalizar).

## 5. Lo que tienes que rellenar con tus datos

Busca estos huecos y cámbialos (o pídeselo a Claude):

- `[TU NOMBRE O EMPRESA]`, `[TU NIF]`, `[TU DIRECCIÓN COMPLETA]`, `[TU TELÉFONO]` en `templates/page.legal-notice.json` y `templates/page.contact.json`
- `hola@tudominio.com` en las páginas legales, el contacto y la FAQ
- La marca "Nurve", los textos, precios, reseñas y fotos del producto
- El logo y el favicon (`assets/favicon.svg`, `assets/favicon-32.png`, `assets/apple-touch-icon.png`)

Las reseñas y cifras de ejemplo ("más de 10.000 clientes") son de Nurve. No las uses tal cual: en la UE poner reseñas o cifras que no son tuyas es publicidad engañosa.

## 6. Hacer cambios con Claude

Abre la carpeta del tema y arranca Claude:

```bash
cd mi-tienda
claude
```

Claude lee `CLAUDE.md` solo y sabe cómo está hecho el tema. Pídele cosas en lenguaje normal, por ejemplo:

- "Cambia la marca a X y el producto a Y en toda la tienda"
- "Reescribe la FAQ para mi producto"
- "Pon el precio a 29,95 € y ajusta los packs"
- "Sube los cambios a mi tienda TU-TIENDA.myshopify.com"

Con Claude Cowork: abre esta carpeta como proyecto y pídeselo igual.
