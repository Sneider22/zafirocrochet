<div align="center">

# Zafiro Crochet 🧶

Tienda en línea y panel de administración de **Zafiro Crochet**, una marca de piezas tejidas a mano en Caracas, Venezuela. Los clientes exploran el catálogo y envían su pedido por WhatsApp; la administradora gestiona productos, precios, ofertas y pedidos desde un panel privado, sin tocar código.

<a href="https://zafirocrochet.vercel.app/"><img src="docs/badges/tienda.svg" alt="Tienda: zafirocrochet.vercel.app" height="28"></a>
<a href="https://www.instagram.com/zafirocrochet_ve/"><img src="docs/badges/instagram.svg" alt="Instagram: @zafirocrochet_ve" height="28"></a>

</div>

---

## Capturas

| Inicio | Catálogo | Producto | Carrito |
| :---: | :---: | :---: | :---: |
| <a href="docs/screenshots/01-inicio.jpg"><img src="docs/screenshots/01-inicio.jpg" width="190" alt="Inicio con carrusel de creaciones"></a> | <a href="docs/screenshots/02-catalogo.jpg"><img src="docs/screenshots/02-catalogo.jpg" width="190" alt="Catálogo con categorías tipo historias"></a> | <a href="docs/screenshots/03-producto.jpg"><img src="docs/screenshots/03-producto.jpg" width="190" alt="Detalle de producto con galería"></a> | <a href="docs/screenshots/04-carrito.jpg"><img src="docs/screenshots/04-carrito.jpg" width="190" alt="Carrito con envío por WhatsApp"></a> |

| Login (admin) | Catálogo (admin) | Checklist (admin) | Respaldo |
| :---: | :---: | :---: | :---: |
| <a href="docs/screenshots/05-login.jpg"><img src="docs/screenshots/05-login.jpg" width="190" alt="Login con usuario y contraseña"></a> | <a href="docs/screenshots/06-catalogo-admin.jpg"><img src="docs/screenshots/06-catalogo-admin.jpg" width="190" alt="Gestión del catálogo desde el panel de administración"></a> | <a href="docs/screenshots/07-checklist.jpg"><img src="docs/screenshots/07-checklist.jpg" width="190" alt="Lista de pedidos pendientes con semáforo de estatus"></a> | <a href="docs/screenshots/08-respaldo.jpg"><img src="docs/screenshots/08-respaldo.jpg" width="190" alt="Exportación de respaldo del catálogo en JSON"></a> |

<sub>Vista en celular. Haz clic en una captura para verla en tamaño completo.</sub>

---

## Funcionalidades

### Tienda

- Inicio con carrusel animado de las creaciones; cada foto abre su producto.
- Categorías estilo *historias destacadas* de Instagram, con foto de portada y contador generados a partir del catálogo.
- Búsqueda en tiempo real con sugerencias, tolerante a acentos.
- Sección de ofertas dinámica: muestra los productos que la administradora marque en oferta.
- Detalle de producto con galería de fotos, descripción y selector de cantidad.
- Carrito persistente con opción de caja de regalo.
- Envío del pedido a WhatsApp con el detalle formateado y un saludo según la hora del día.

### Panel de administración

- Acceso con usuario y contraseña mediante **Supabase Auth**.
- Crear, editar y eliminar productos, con varias fotos y varias categorías por producto.
- Marcar o quitar ofertas con un toque; el precio anterior se calcula automáticamente.
- Pedidos pendientes con semáforo de estatus: 🔴 por empezar, 🟡 en proceso, 🟢 listo.

### Rendimiento y seguridad

- **Row Level Security** en Supabase: el catálogo es de lectura pública y solo la administradora puede modificarlo.
- Las fotos se cargan a medida que se hace scroll (*lazy loading*).
- Las fotos subidas desde el panel se ajustan automáticamente a 1600 px antes de guardarse (de ~8 MB a ~500 KB, sin diferencia visible).

---

## Tecnologías

| Capa | Herramienta |
| :--- | :--- |
| Frontend | React 18 + Vite |
| Estilos | Tailwind CSS |
| Base de datos | Supabase (PostgreSQL + Row Level Security) |
| Autenticación | Supabase Auth |
| Imágenes | Supabase Storage |
| Iconos | Lucide React |
| Despliegue | Vercel |

---

## Estructura del proyecto

<details>
<summary>Ver la organización de carpetas</summary>

```text
zafirocrochet/
├── index.html                 Punto de entrada de Vite
├── src/
│   ├── App.jsx                Estado de la tienda, carga del catálogo desde Supabase y carrito
│   ├── main.jsx               Montaje de la aplicación
│   ├── index.css              Estilos globales y utilidades de Tailwind
│   ├── components/
│   │   ├── Header.jsx               Encabezado con búsqueda y acceso al carrito
│   │   ├── Hero.jsx                 Carrusel de creaciones
│   │   ├── InfoBar.jsx              Barra de información de la marca
│   │   ├── CatalogSection.jsx       Catálogo con categorías tipo historias
│   │   ├── OffersSection.jsx        Productos en oferta
│   │   ├── SuggestionsSection.jsx   Sugerencias de productos
│   │   ├── ProductCard.jsx          Tarjeta de producto
│   │   ├── ProductDetailModal.jsx   Detalle con galería y cantidad
│   │   ├── CartModal.jsx            Carrito, caja de regalo y envío por WhatsApp
│   │   ├── AdminModal.jsx           Panel de administración y pedidos pendientes
│   │   ├── ProductFormModal.jsx     Crear y editar productos
│   │   ├── FaqSection.jsx           Preguntas frecuentes
│   │   ├── WhatsAppFAB.jsx          Botón flotante de WhatsApp
│   │   └── Toast.jsx                Avisos breves
│   ├── lib/
│   │   ├── supabase.js        Cliente de Supabase
│   │   ├── imageUtils.js      Ajuste de las fotos a 1600 px antes de subirlas
│   │   └── searchUtils.js     Búsqueda tolerante a acentos
│   └── data/products.js       Catálogo de respaldo
├── public/                    Logo, fotos de productos y del empaque
├── docs/
│   ├── screenshots/           Capturas de este README
│   └── badges/                Etiquetas del encabezado y del autor
├── .env.example               Variables de entorno de Supabase
├── tailwind.config.js
└── vite.config.js
```

</details>

---

## Autor

Desarrollado por **Sneider Araque**.

<a href="https://github.com/Sneider22"><img src="docs/badges/github.svg" alt="GitHub: Sneider22" height="28"></a>

---

Sigue a la marca en Instagram [(@zafirocrochet_ve)](https://www.instagram.com/zafirocrochet_ve/)

&copy; Zafiro Crochet · Caracas, Venezuela
