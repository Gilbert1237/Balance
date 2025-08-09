# Balance Bienes Raíces — Portal (Vite + React)

Este zip contiene un prototipo listo para publicar en **Vercel**.

## Instrucciones rápidas

1. Descarga y descomprime el ZIP.
2. Abre una terminal dentro de la carpeta y ejecuta:
   ```bash
   npm install
   npm run dev
   ```
   Abre http://localhost:5173

3. Para publicar en Vercel:
   - Crea cuenta en https://vercel.com
   - Arrastra esta carpeta a un repositorio (GitHub recomendado) y conéctalo en Vercel, o usa `vercel` CLI.
   - Build command: `npm run build`
   - Output: `dist` (Vercel lo detecta solo).

> El diseño usa **Tailwind por CDN** para simplificar. Para producción con Tailwind real, hay que configurar PostCSS + Tailwind (no requerido para probar).

## ¿Qué incluye?
- Filtros por tipo y precio
- Cards de propiedades
- Modal de detalles con contacto y mapa placeholder

## Próximos pasos (opcionales)
- Integrar Google Maps JS con API Key
- Panel de administración con persistencia
- Login real (Firebase/NextAuth)
- Subida de imágenes (Cloudinary)
