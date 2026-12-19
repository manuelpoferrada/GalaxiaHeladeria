# Heladería Cafetería Galaxia · Web

Página web responsive de **Heladería Cafetería Galaxia** (Calle la Corredera, 23, Montilla, Córdoba).

## Características

- Diseño **100% responsive** adaptado a móvil (desde 320px), tablet y escritorio.
- Cabecera fija con navegación adaptativa y menú móvil desplegable (`Escape` para cerrar).
- Barra de acciones rápidas fija en móvil (Llamar, WhatsApp, Cómo llegar) y botón flotante de WhatsApp en escritorio.
- Indicador de estado **Abierto / Cerrado** calculado en tiempo real según el horario de Montilla (`Europe/Madrid`).
- Carrusel de novedades con soporte táctil y flechas de navegación dinámicas.
- Carta interactiva con buscador instantáneo, pestañas por categoría y filtros rápidos.
- Optimización de carga: logotipo externo en `images/image_11.png` (eliminando base64 embebido de 1,26 MB), `loading="lazy"` en imágenes secundarias y `decoding="async"`.

## Estructura

```text
.
├── index.html
├── images/
│   ├── image_1.png
│   └── ... (image_11.png)
├── .gitignore
└── README.md
```

## Despliegue en Vercel

1. Sube este repositorio a GitHub.
2. En [Vercel](https://vercel.com/), haz clic en **Add New → Project**.
3. Importa el repositorio de GitHub.
4. Deja **Framework Preset** en `Other` y **Build Command** vacío (sitio estático).
5. Haz clic en **Deploy**.
