# Perfumería Occidente — Catálogo

Catálogo público sin carrito. React + Vite, Firestore en `perfumeriaoccidentepage`, GitHub Pages en `/perfocc/`.

## Desarrollo

`npm ci`, `npm run dev`, `npm test`, `npm run build`.

## Administración

Los dueños editan productos y tiendas desde el panel existente: https://perfumeriaoccidente-16d77.web.app/?view=catalog

La API autenticada del panel administra esta base de datos. El público solo puede leer productos publicados y tiendas activas. No se incluyen credenciales privadas en este repositorio.

## Contenido inicial

Tres productos marcados como muestra con precios ilustrativos. Seis sucursales sin teléfonos, horarios ni direcciones inventados. Completar desde el panel antes de usar comercialmente.

Las notas se editan por salida, corazón y fondo. El panel puede extraer notas de un párrafo de Fragrantica o intentar leer una URL de Fragrantica.es; si la fuente bloquea la lectura se usa la entrada manual. El administrador revisa y guarda el resultado.

## Fuentes de las muestras

- Odyssey Mandarin Sky Elixir: https://www.fragrantica.es/perfume/Armaf/Odyssey-Mandarin-Sky-Elixir-106709.html
- Khamrah: https://lattafa.com/product/khamrah/ — fotografía de muestra: https://luxurysouq.au/collections/lattafa
- Club de Nuit Intense Man: https://es.armaf.eu/products/club-de-nuit-intense-for-man

Las fotografías iniciales ilustran los productos; reemplazarlas por material comercial propio al preparar el catálogo real. No se importan reseñas ni puntuaciones de terceros.

## Publicación

Push a `main` ejecuta pruebas, compilación y despliegue de GitHub Pages. Las reglas Firestore se administran aparte desde Firebase CLI; el workflow de Pages no contiene privilegios para modificarlas.
